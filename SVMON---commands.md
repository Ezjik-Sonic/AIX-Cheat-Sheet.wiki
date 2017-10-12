Выводим статистику памяти процессов с добавлением информации об используемых ключах запуска. 
-----
#### Было

	# svmon -P -O unit=auto | head
		Unit: auto

		-------------------------------------------------------------------------------
		     Pid Command          Inuse      Pin     Pgsp  Virtual
		10223676 java           188.05M    63.8M       0K  180.96M
		 7143672 BESClient      134.87M    40.5M       0K  108.84M
		 7733496 rmcd           124.63M    77.3M       0K  123.03M
		 8650798 topas_nmon     120.49M    63.5M       0K  115.08M
		 9568296 IBM.MgmtDomai  117.53M    70.0M       0K  115.98M
		 6291682 smitty         115.80M    63.5M       0K  114.61M



#### Стало

	# svmon -P -O unit=auto | awk 'NR > 4'| perl -nlae '$psname=`ps -o args -p $F[0]|tail -n1`; printf "pid:$F[0]\tInuse:$F[2]\tPin:$F[3]\tpgs:$F[4]\tVirtual:$F[5]\tproc_name:$F[1]\t\targs:$psname"' | head
		pid:10223676    Inuse:188.05M   Pin:63.8M       pgs:0K  Virtual:180.96M proc_name:java          args:/var/opt/tivoli/ep/_jvm/jre/bin/java -Xmx384m -Xminf0.01 -Xmaxf0.4 -Dcom.ibm.jsse2.sp800-131=off -Dcom.ibm.jsse2.overrideDefaultProtocol=SSL_TLSv2 -Xbootclasspath/a:/var/opt/tivoli/ep/runtime/core/eclipse/plugins/com.ibm.rcp.base_6.2.3.20110824-0615/rcpbootcp.jar:/var/opt/tivoli/ep/lib/com.ibm.logging.icl_1.1.1.jar:/var/opt/tivoli/ep/lib/jaas2zos.jar:/var/opt/tivoli/ep/lib/jaasmodule.jar:/var/opt/tivoli/ep/lib/lwidiag.jar:/var/opt/tivoli/ep/lib/lwinative.jar:/var/opt/tivoli/ep/lib/lwinl.jar:/var/opt/tivoli/ep/lib/lwirolemap.jar:/var/opt/tivoli/ep/lib/lwisecurity.jar:/var/opt/tivoli/ep/lib/lwitools.jar:/var/opt/tivoli/ep/lib/passutils.jar:../../runtime/agent/lib/cas-bootcp.jar -Xverify:none -cp eclipse/launch.jar:eclipse/startup.jar:/var/opt/tivoli/ep/runtime/core/eclipse/plugins/com.ibm.rcp.base_6.2.3.20110824-0615/launcher.jar com.ibm.lwi.LaunchLWI
		pid:7143672     Inuse:134.87M   Pin:40.5M       pgs:0K  Virtual:108.84M proc_name:BESClient             args:/opt/BESClient/bin/BESClient
		pid:7733496     Inuse:124.63M   Pin:77.3M       pgs:0K  Virtual:123.03M proc_name:rmcd          args:/opt/rsct/bin/rmcd -a IBM.LPCommands -r -S 1500
		pid:8650798     Inuse:120.48M   Pin:63.5M       pgs:0K  Virtual:115.08M proc_name:topas_nmon            args:/usr/bin/topas_nmon  -f -y SCPU=on -y PCPU=on -s 60 -ydays_file=1 -a 7 -yoverwrite=1 -o /var/nmon/ -T -V -P -M -N -^ -L -A -w 4 -l 150 -I 0.1 -d -ypersistent=1 -youtput_dir=/var/nmon/ -ystart_time=10:46:01,Oct11,2017
		pid:9568296     Inuse:117.53M   Pin:70.0M       pgs:0K  Virtual:115.98M proc_name:IBM.MgmtDomai         args:/usr/sbin/rsct/bin/IBM.MgmtDomainRMd
		pid:6291682     Inuse:115.80M   Pin:63.5M       pgs:0K  Virtual:114.61M proc_name:smitty                args:smitty nim
		pid:6881496     Inuse:113.71M   Pin:63.5M       pgs:0K  Virtual:110.98M proc_name:topasrec              args:/usr/bin/topasrec  -L -s 300 -R 1 -r 6 -o /var/perf/daily/ -ypersistent=1 -O type=bin -ystart_time=10:46:00,Oct11,2017
		pid:6160616     Inuse:113.11M   Pin:63.5M       pgs:0K  Virtual:113.04M proc_name:rpc.mountd            args:/usr/sbin/rpc.mountd
		pid:9371712     Inuse:113.08M   Pin:63.5M       pgs:0K  Virtual:111.94M proc_name:IBM.ConfigRMd         args:/usr/sbin/rsct/bin/IBM.ConfigRMd
		pid:5963790     Inuse:112.62M   Pin:63.5M       pgs:0K  Virtual:112.55M proc_name:rpc.statd             args:/usr/sbin/rpc.statd -d 0 -t 50





Вывод по USER и процессам
-----
	# svmon -U -O process=on,unit=auto
		Unit: auto
		===============================================================================
		User                                 Inuse      Pin     Pgsp  Virtual
		root                               453.68M  127.48M       0K  398.29M

		-------------------------------------------------------------------------------
		     Pid Command          Inuse      Pin     Pgsp  Virtual
		10223676 java           188.05M    63.8M       0K  180.96M
		 7143672 BESClient        91.4M     264K       0K    65.6M
		 7733496 rmcd             14.9M    13.9M       0K    13.3M
		 3866748 j2pg             13.6M    13.4M       0K    13.6M
		 8650798 topas_nmon       10.3M      16K       0K    5.30M
		 4260076 shlap64          8.37M     192K       0K    8.32M
		 9568296 IBM.MgmtDomai    7.84M    6.52M       0K    6.30M
		 6946818 dsmc             7.68M     200K       0K    4.93M
		.......
		daemon                             112.62M    63.5M       0K  112.55M

		-------------------------------------------------------------------------------
		     Pid Command          Inuse      Pin     Pgsp  Virtual
		 5963790 rpc.statd      112.62M    63.5M       0K  112.55M
		nagios                             110.62M    63.5M       0K  110.56M

		-------------------------------------------------------------------------------
		     Pid Command          Inuse      Pin     Pgsp  Virtual
		 8519684 nrpe           110.62M    63.5M       0K  110.56M
		bin                                     0K       0K       0K       0K
		sys                                     0K       0K       0K       0K
		adm                                     0K       0K       0K       0K
		......



Посмотреть все открытые файлы процессом
-----
		# svmon -P 10944552 -O filename=on,format=nolimit
			Unit: page

			-------------------------------------------------------------------------------
			     Pid Command          Inuse      Pin     Pgsp  Virtual
			10944552 vi               28271    16244        0    28190

			    Vsid      Esid Type Description              PSize  Inuse   Pin Pgsp Virtual
			    9000         d work text or shared-lib code seg  m   1063   371    0    1063
			   20002         0 work kernel segment               m    692   644    0     692
			  a50925         1 clnt code,/dev/hd2:49313          s     75     0    -       -
			                        /usr/bin/edit
			  a90a29         3 work working storage             sm     47     0    0      47
			  970997         f work working storage             sm     41     0    0      41
			  a50a25         2 work process private             sm     22     4    0      22
			  f201f2         - clnt /dev/hd2:131692              s      5     0    -       -
			                        /usr/lib/nls/msg/EN_US/ex.cat
			  a30923         - clnt /dev/hd1:4107                s      1     0    -       -
			                        /home/root/.vi_history
			  930813         - clnt /dev/hd9var:267              s      0     0    -       -
			                        /var/tmp/Ex44552



Увидеть все PID  процессов которые используют данный сегмент памяти.
-----
	# svmon -S 9b001b -O pidlist=on,filename=on,format=nolimit
		Unit: page

		    Vsid      Esid Type Description              PSize  Inuse   Pin Pgsp Virtual
		  9b001b  90020014 work shared library               s    354     0    0     354
		                   pid(s)=10944564, 9830568, 9240776, 8847460, 7143672, 6946818,
		                   pid(s)=6357232, 5898434, 5767344, 5701806, 5505196, 5439658,
		                   pid(s)=5374122, 4915454, 4260076

Пример от IBM - ТОП15 процессов по потреблению памятм
-----
	# svmon -Pt15 | perl -e 'while(<>){print if($.==2||$&&&!$s++);$.=0 if(/^-+$/)}'
		-------------------------------------------------------------------------------
		     Pid Command          Inuse      Pin     Pgsp  Virtual 64-bit Mthrd  16MB
		10223676 java             48140    16328        0    46325      N     Y     N
		 7143672 BESClient        34527    10370        0    27863      Y     Y     N
		 7733496 rmcd             31906    19794        0    31495      N     Y     N
		 8650798 topas_nmon       30835    16244        0    29460      N     N     N
		 9568296 IBM.MgmtDomai    30088    17910        0    29692      N     Y     N
		 6291682 smitty           29644    16244        0    29339      N     N     N
		 6881496 topasrec         29102    16244        0    28412      N     N     N
		 6160616 rpc.mountd       28955    16244        0    28938      N     N     N
		 9371712 IBM.ConfigRMd    28949    16259        0    28657      N     Y     N
		 5963790 rpc.statd        28832    16244        0    28813      N     N     N
		10813602 m_mon_op         28779    16244        0    28502      N     N     N
		 9306194 IBM.ServiceRM    28703    16261        0    28639      N     Y     N
		 9764896 ksh              28672    16244        0    28352      N     N     N
		 8388626 IBM.DRMd         28665    16267        0    28632      N     Y     N
		 9699368 IBM.HostRMd      28655    16254        0    28586      N     Y     N


Увидеть потребляемый размер памяти без учета shared library регионов.
-----
	# svmon -Pt15 -O filtercat=exclusive
		Unit: page

		-------------------------------------------------------------------------------
		     Pid Command          Inuse      Pin     Pgsp  Virtual
		10223676 java             16790       16        0    14976
		 7143672 BESClient        12812       48        0     6201
		 7733496 rmcd              3770     3544        0     3359
		 3866748 j2pg              3232     3168        0     3232
		 8650798 topas_nmon        2672        4        0     1356
		 4260076 shlap64           2142       48        0     2131
		 9568296 IBM.MgmtDomai     1952     1660        0     1556
		 6946818 dsmc              1945       48        0     1241
		 6291668 smitty            1395        4        0     1108
		 4653206 dog               1136      576        0     1136
		 5898434 aso               1041       48        0      870
		 6881496 topasrec           994        4        0      332
		 5832912 nfsd               992       64        0      992
		 6160616 rpc.mountd         828        4        0      812
		 9371712 IBM.ConfigRMd      801        4        0      509

