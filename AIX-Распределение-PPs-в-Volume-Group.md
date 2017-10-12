Ручное перераспределения PPs в Volume Group
====
Ситуация, при попытке расширения volume в "зеркальной" VG возникает ошибка:
```
	root@NIM(/export/mksysb)# chfs -a size=+1G /export/mksysb
	0516-404 allocp: This system cannot fulfill the allocation request.
	        There are not enough free partitions or not enough physical volumes
	        to keep strictness and satisfy allocation requests.  The command
	        should be retried with different allocation characteristics.
```


Хотя в данной VG еще есть нераспредленные PPs.

		root@NIM(/export/mksysb)# lsvg vg_NIM | grep "FREE PP"
		MAX LVs:            256                      FREE PPs:       29 (7424 megabytes)

Данная ошибка возникла из-за нехватки PPs для создания COPY 2, посколько FREE PPs есть только на одном из дисков

	root@NIM(/export/mksysb)# lsvg -p vg_NIM
	vg_NIM:
	PV_NAME           PV STATE          TOTAL PPs   FREE PPs    FREE DISTRIBUTION
	hdisk1            active            519         0           00..00..00..00..00
	hdisk0            active            519         0           00..00..00..00..00
	hdisk2            active            519         0           00..00..00..00..00
	hdisk3            active            546         29          00..00..00..27..02


Наша конфигурция VG
-----
В вольюме находится 4 физических диска из которых собран первый рейд.

	root@NIM(/export/mksysb)# lsvg -l vg_NIM
	vg_NIM:
	LV NAME             TYPE       LPs     PPs     PVs  LV STATE      MOUNT POINT
	loglv00             jfs2log    1       2       2    open/syncd    N/A
	lv_lpp              jfs2       60      120     2    open/syncd    /export/lpp_source
	lv_spot             jfs2       12      24      2    open/syncd    /export/spot
	lv_mksysb           jfs2       844     1688    4    open/syncd    /export/mksysb
	lv_nfs              jfs2       120     240     2    open/syncd    /export/nfs


Данные диски являются физическими, а по историческим причинам, диски на hdisk0-2 как RAID 0.

	root@NIM(/export/mksysb)# lsdev -Cc disk
	hdisk0 Available 00-00-00 SAS RAID 0 Disk Array
	hdisk1 Available 01-00-00 SAS RAID 0 Disk Array
	hdisk2 Available 02-00-00 SAS RAID 0 Disk Array
	hdisk3 Available 03-00-00 SAS Disk Drive


К сожалению попытка выполнить reorgvg так же не увенчалась успехом, мы получили похожую ошибку что места для данной операции не достаточно.

	root@NIM(/home/root)# reorgvg vg_NIM lv_mksysb
	0516-404 allocp: This system cannot fulfill the allocation request.
	        There are not enough free partitions or not enough physical volumes
	        to keep strictness and satisfy allocation requests.  The command
	        should be retried with different allocation characteristics.
	0516-990 reorgvg: Unable to create new allocation for
	        logical volume lv_mksysb.

Поскольку, согласну ману, мы должны иметь как минимум по 1 свободному PP на каждом диске
> At least one free physical partition (PP) must exist on the specified volume group for the reorgvg command to run successfully. For mirrored logical volumes, one free PP per physical volume (PV) is required in order for the reorgvg command to maintain logical volume strictness during execution; otherwise the reorgvg command still runs, but moves both copies of a logical partition to the same disk during its execution.


План перераспределения свободных PPs в ручную
----- 

Для этого на немобходимо:
1. Сделать Бекап данных 
1. Определить физически свободные PPs на hdisk3  
1. Выбрать PPs для миграции
1. Переместить COPY 1
1. Переместить COPY 2

Сделать Бекап данных 
-----
В нашем случае мы отправили все данные на ленточную библиотеку

Определить физически свободные PPs на hdisk3  
-----
> Данный шаг является опциональным и необходим только для ручного указания физических адресов назначения.

Поиск свободных PPs на hdisk3

	root@NIM(/home/root)# lspv -M hdisk3 | egrep "hdisk[0-9]:[-0-9]+$"
	hdisk3:379-405
	hdisk3:497
	hdisk3:534

Или так:

	root@NIM(/home/root)# lslv -p hdisk3 lv_mksysb | grep FREE
	FREE   FREE   FREE   FREE   FREE   FREE   FREE   FREE   FREE   FREE     379-388
	FREE   FREE   FREE   FREE   FREE   FREE   FREE   FREE   FREE   FREE     389-398
	FREE   FREE   FREE   FREE   FREE   FREE   FREE   USED   USED   USED     399-408
	USED   USED   USED   USED   USED   USED   USED   USED   USED   FREE     488-497
	USED   USED   USED   USED   USED   USED   FREE   USED   USED   USED     528-537

Как видим, мы имеем 27 свободных PPs в диапозоне  `hdisk3:379-405` и еще по одному PP `hdisk3:497` и `hdisk3:534`.
Для разделения этого пространства возьмем 14 PPs с 379 по 392 адреса.

Выбрать PPs для миграции 
-----
В нашем случае мы хотим расширить файловую систему `/export/mksysb` , по-этому LP для миграции ищем на ней.
Пройдясь командой `lslv -p hdiskX lv_mksysb` по всем дискам из данной VG мы нашли диск данные на котором полностью принадлежат вольюму lv_mksysb, по-этому было решено перемищать LP именно с него.

	root@NIM(/home/root)# lslv -p hdisk0 lv_mksysb | egrep "(USED|FREE)" > Если вывод пуст, то значит на диске нету нераспределнных или принадлежащих другому мольюму PPs .

Раз мы будем перемещать данные на партиции с 379-392(физические адреса) то для простоты возьмем данные из этого же диапозона с диска hdisk3 379-392(физические и логические в данном случае нумерация совпадает). 



Дальше, зная адреса LP которые необходимо переместить, мы должны узнать какая COPY там лежат. 


	root@NIM(/home/root)# lspv -M hdisk0 | egrep "lv_mksysb:(379|380|381|382|383|384|385|386|387|388|389|390|391|392):"
	hdisk0:379      lv_mksysb:379:1
	hdisk0:380      lv_mksysb:380:1
	hdisk0:381      lv_mksysb:381:1
	hdisk0:382      lv_mksysb:382:1
	hdisk0:383      lv_mksysb:383:1
	hdisk0:384      lv_mksysb:384:1
	hdisk0:385      lv_mksysb:385:1
	hdisk0:386      lv_mksysb:386:1
	hdisk0:387      lv_mksysb:387:1
	hdisk0:388      lv_mksysb:388:1
	hdisk0:389      lv_mksysb:389:1
	hdisk0:390      lv_mksysb:390:1
	hdisk0:391      lv_mksysb:391:1
	hdisk0:392      lv_mksysb:392:1


Получается, что во всех этих LP хранится 1 копия данных. Так-же, можно проверить где лежит вторая копия

	root@NIM(/home/root)# lslv -m  lv_mksysb | egrep "^0(379|380|381|382|383|384|385|386|387|388|389|390|391|392)"
	0379  0379 hdisk0            0452 hdisk2
	0380  0380 hdisk0            0453 hdisk2
	0381  0381 hdisk0            0454 hdisk2
	0382  0382 hdisk0            0455 hdisk2
	0383  0383 hdisk0            0456 hdisk2
	0384  0384 hdisk0            0457 hdisk2
	0385  0385 hdisk0            0458 hdisk2
	0386  0386 hdisk0            0459 hdisk2
	0387  0387 hdisk0            0460 hdisk2
	0388  0388 hdisk0            0461 hdisk2
	0389  0389 hdisk0            0462 hdisk2
	0390  0390 hdisk0            0463 hdisk2
	0391  0391 hdisk0            0464 hdisk2
	0392  0392 hdisk0            0465 hdisk2


Ну и для того что бы убедиться что там лежит именно вторая копия.

	root@NIM(/home/root)# lspv -M hdisk2 | egrep "lv_mksysb:(379|380|381|382|383|384|385|386|387|388|389|390|391|392):"
	hdisk2:452      lv_mksysb:379:2
	hdisk2:453      lv_mksysb:380:2
	hdisk2:454      lv_mksysb:381:2
	hdisk2:455      lv_mksysb:382:2
	hdisk2:456      lv_mksysb:383:2
	hdisk2:457      lv_mksysb:384:2
	hdisk2:458      lv_mksysb:385:2
	hdisk2:459      lv_mksysb:386:2
	hdisk2:460      lv_mksysb:387:2
	hdisk2:461      lv_mksysb:388:2
	hdisk2:462      lv_mksysb:389:2
	hdisk2:463      lv_mksysb:390:2
	hdisk2:464      lv_mksysb:391:2
	hdisk2:465      lv_mksysb:392:2


План по перемещению PPs
-----

> **Важно! Перед выполнением данной операции убедитьсь в наличии актуального бекапа данных.**

	migratelp lv_mksysb/379/1 hdisk3/379
	migratelp lv_mksysb/380/1 hdisk3/380
	migratelp lv_mksysb/381/1 hdisk3/381
	migratelp lv_mksysb/382/1 hdisk3/382
	migratelp lv_mksysb/383/1 hdisk3/383
	migratelp lv_mksysb/384/1 hdisk3/384
	migratelp lv_mksysb/385/1 hdisk3/385
	migratelp lv_mksysb/386/1 hdisk3/386
	migratelp lv_mksysb/387/1 hdisk3/387
	migratelp lv_mksysb/388/1 hdisk3/388
	migratelp lv_mksysb/389/1 hdisk3/389
	migratelp lv_mksysb/390/1 hdisk3/390
	migratelp lv_mksysb/391/1 hdisk3/391
	migratelp lv_mksysb/392/1 hdisk3/392


> **Следует отметить, что если не будет указана COPY то по умолчанию будет использоваться 1. А так-же, указания адресов PPs назначения на hdisk является не обязательным, если адреса назначения не указаны, они будут выбраны внутренней политикой диска.**

Проверяем что удалось удачно мигрировать
-----

	root@NIM(/home/root)# lslv -m  lv_mksysb | egrep "^0(379|380|381|382|383|384|385|386|387|388|389|390|391|392)"
	0379  0379 hdisk3            0466 hdisk2
	0380  0380 hdisk3            0467 hdisk2
	0381  0381 hdisk3            0468 hdisk2
	0382  0382 hdisk3            0469 hdisk2
	0383  0383 hdisk3            0470 hdisk2
	0384  0384 hdisk3            0471 hdisk2
	0385  0385 hdisk3            0472 hdisk2
	0386  0386 hdisk3            0473 hdisk2
	0387  0387 hdisk3            0474 hdisk2
	0388  0388 hdisk3            0475 hdisk2
	0389  0389 hdisk3            0476 hdisk2
	0390  0390 hdisk3            0477 hdisk2
	0391  0391 hdisk3            0478 hdisk2
	0392  0392 hdisk3            0479 hdisk2

Теперь,  COPY 1 находится на диске hdisk3 , а не hdisk0.


Увеличиваем размер FS
-----

	chfs -a size=+3584M /export/mksysb

Было 
-----
	root@NIM(/home/root)# lsvg -l vg_NIM | grep mksysb
	lv_mksysb           jfs2       844     1688    4    open/syncd    /export/mksysb

Стало
-----
	root@NIM(/home/root)# lsvg -l vg_NIM | grep mksysb
	lv_mksysb           jfs2       858     1716    4    open/syncd    /export/mksysb

