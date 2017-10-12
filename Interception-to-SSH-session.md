# Перхват потока пользователя в SSH
*****
Указываем truss на PID ssh сессии пользователя с сохранением вывода в файл
-----
	truss -o FILENAME  -rall -t kread -p PID &

Запускаем парсинг файла
----
```perl
tail -f FILENAME | perl -ne 'next if /kread\(3,.**\d{1,4}/ ... /kread/ ; next if /(sleeping...|kread)/; ~s/^\s{2}//g;s/\s{2}/_/g;s/\s//g;s/\\n/\n/g;s/_/ /g;s/\\r/\r/g;s/\\b//g;s/\[\w/ /g;s/1B/ => /g;print'
```


## Пример

Подключаемся к LPAR, смотрим активные сессии SSH и начинаем перехват.
-----
	root@TESTLPAR(/home/root)# id
		uid=0(root) gid=0(system) groups=2(bin),3(sys),7(security),8(cron),10(audit)
	root@TESTLPAR(/home/root)# who
		root        pts/0       Oct 12 14:46     (machinename1)
		TESTUSER     pts/1       Oct 12 15:08     (machinename2)
	root@TESTLPAR(/home/root)# ps -ef | grep ssh
	 TESTUSER  4849914 24838216   0 15:08:50      -  0:00 sshd: TESTUSER@pts/1
	    root  6422644  3932282   0   Aug 02      -  0:00 /usr/sbin/sshd
	    root 19595434 24445110   0   Oct 10      -  0:00 /usr/sbin/sftp-server -m /etc/ssh/sshd_config
	    root 21364834  6422644   0 14:46:34      -  0:00 sshd: root@pts/0
	    root 24445110  6422644   0   Oct 10      -  0:00 sshd: root@notty
	    root 24838216  6422644   0 15:08:50      -  0:00 sshd: TESTUSER [priv]
	root@TESTLPAR(/home/root)# truss -o /tmp/ssh_autit  -rall -t kread -p 4849914 &
	[1] 10485766


Парсим файл и выводим на экран. Парсер покажет все что пользователь вводит и видет у себя на экране. Включая все спец символы типа: удаления символа и т.д.
-----
	root@TESTLPAR(/home/root)# tail -f /tmp/ssh_autit | perl -ne 'next if /kread\(3,.*\d{1,4}/ ... /kread/ ; next if /(sleeping...|kread)/; ~s/^\s{2}//g;s/\s{2}/_/g;s/\s//g;s/\\n/\n/g;s/_/ /g;s/\\r/\r/g;s/\\b//g;s/\[\w/ /g;s/1B/ => /g;print'
		TESTUSER@TESTLPAR(/home/TESTUSER)# id
		uid=304(TESTUSER) gid=213(TESTUSER) groups=1(staff),300(wheel)
		echo test 123
		test 123
		TESTUSER@TESTLPAR(/home/TESTUSER)# cat file  =>   =>  ls
		file
		TESTUSER@TESTLPAR(/home/TESTUSER)# ls
		file
		TESTUSER@TESTLPAR(/home/TESTUSER)# cat file
		is the contents of the file
		TESTUSER@TESTLPAR(/home/TESTUSER)#
		TESTUSER@TESTLPAR(/home/TESTUSER)# ^L
		TESTUSER@TESTLPAR(/home/TESTUSER)#
		TESTUSER@TESTLPAR(/home/TESTUSER)#
		TESTUSER@TESTLPAR(/home/TESTUSER)# bash
		TESTUSER@TESTLPAR(/home/TESTUSER)# ls
		file
		TESTUSER@TESTLPAR(/home/TESTUSER)# cat file
		is the contents of the file
		TESTUSER@TESTLPAR(/home/TESTUSER)# ps -ef | head
		     UID      PID     PPID   C    STIME    TTY  TIME CMD
		    root        1        0   0   Aug 02      -  0:05 /etc/init
		    root  1900774        1   0   Aug 02      - 15:36 /usr/sbin/syncd 60
		    root  1966106  3932282   0   Aug 02      -  0:00 /usr/sbin/nimsh -s -c
		    root  2228398        1   0   Aug 02      -  0:00 /usr/ccs/bin/shlap64
		    root  2687154        1   0   Aug 02      -  0:00 /usr/lib/errdemon
		    root  2949274  3932282   0   Aug 02      -  1:01 /usr/sbin/aixmibd
		    root  3276812  3932282   0   Aug 02      -  0:42 sendmail: accepting connections
		    root  3408018  3932282   0   Aug 02      -  0:00 /usr/sbin/portmap
		    root  3473576  3932282   0   Aug 02      -  0:00 /usr/sbin/hrd
		TESTUSER@TESTLPAR(/home/TESTUSER)# ps -ef | grep file =>   =>   =>   =>  TEST
		 TESTUSER  4849914 24838216   1 15:08:50      -  0:00 sshd: TESTUSER@pts/1
		 TESTUSER  6881524 19202174   2 15:16:55  pts/1  0:00 ps -ef
		 TESTUSER 19202174 24641572   1 15:16:21  pts/1  0:00 bash
		 TESTUSER 24641572  4849914   0 15:08:50  pts/1  0:00 -bash
		    root 24838216  6422644   0 15:08:50      -  0:00 sshd: TESTUSER  riv]

		root@TESTLPAR(/home/root)# ps -ef | grep
		root@TESTLPAR(/home/root)# fg
		truss -o /tmp/ssh_autit -rall -t kread -p 4849914


