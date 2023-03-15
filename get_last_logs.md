# Background
All the ``last`` [tools](tools) produce various messages (infos, warnings, etc.).  These messages are stored in the machine's running log and can be retrieved anytime.

Each of the **LAST** machines keeps the running log in the file ``/var/log/syslog``, and archives a week's worth of logs in ``/var/log/syslog.[1-7].gz``.  All these files are owned by the ``superuser`` so you'll need ``sudo`` to access them.

# To get the messages from the running log
Use
```bash
ocs@last02e:~$ sudo grep last- /var/log/syslog
```

# To get the messages from all log files (including the archived ones)
Use
```bash
ocs@last02e:~$ sudo zgrep last- /var/log/syslog*

/var/log/syslog.7.gz:Mar  8 17:30:46 localhost last-parallel-rsync: [INFO] Source: "/last02e/data2/archive/LAST.01.02.02/2022/07"
/var/log/syslog.7.gz:Mar  8 17:30:46 localhost last-parallel-rsync: [INFO] Target: "last@marvin.weizmann.ac.il:/BIGDATA/last/data/temp"
/var/log/syslog.7.gz:Mar  8 17:30:46 localhost last-parallel-rsync: [INFO] Gathering list of files ...
/var/log/syslog.7.gz:Mar  8 17:30:47 localhost last-parallel-rsync: [ OK ] The source and target directories are synchronized
/var/log/syslog.7.gz:Mar  8 17:30:47 localhost last-parallel-rsync: [FATAL] Chunks  have failed to synchronize!
/var/log/syslog.7.gz:Mar  8 17:31:28 localhost last-parallel-rsync: [INFO] Source: "/last02e/data2/archive/LAST.01.02.02/2022/08"
/var/log/syslog.7.gz:Mar  8 17:31:28 localhost last-parallel-rsync: [INFO] Target: "last@marvin.weizmann.ac.il:/BIGDATA/last/data/temp"
/var/log/syslog.7.gz:Mar  8 17:31:28 localhost last-parallel-rsync: [INFO] Gathering list of files ...
/var/log/syslog.7.gz:Mar  8 17:31:29 localhost last-parallel-rsync: [INFO] Splitting workload among  processes ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #1 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #2 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #3 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #4 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #7 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #5 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #8 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #6 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #10 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:31:31 localhost last-parallel-rsync: [INFO] Synchronizing chunk #9 (of 10) ...
/var/log/syslog.7.gz:Mar  8 17:47:39 localhost last-parallel-rsync: [ OK ] Chunk #10 (of 10) succeeded (3.997 Mbps, speedup 2.04)
/var/log/syslog.7.gz:Mar  8 17:50:51 localhost last-parallel-rsync: [ OK ] Chunk #1 (of 10) succeeded (4.202 Mbps, speedup 2.02)
/var/log/syslog.7.gz:Mar  8 17:51:33 localhost last-parallel-rsync: [ OK ] Chunk #4 (of 10) succeeded (4.070 Mbps, speedup 2.02)
/var/log/syslog.7.gz:Mar  8 17:51:41 localhost last-parallel-rsync: [ OK ] Chunk #5 (of 10) succeeded (3.978 Mbps, speedup 2.05)
/var/log/syslog.7.gz:Mar  8 17:51:46 localhost last-parallel-rsync: [ OK ] Chunk #9 (of 10) succeeded (4.016 Mbps, speedup 2.02)
/var/log/syslog.7.gz:Mar  8 17:51:55 localhost last-parallel-rsync: [ OK ] Chunk #6 (of 10) succeeded (3.988 Mbps, speedup 2.02)
/var/log/syslog.7.gz:Mar  8 17:51:59 localhost last-parallel-rsync: [ OK ] Chunk #2 (of 10) succeeded (3.979 Mbps, speedup 2.02)
/var/log/syslog.7.gz:Mar  8 17:52:01 localhost last-parallel-rsync: [ OK ] Chunk #8 (of 10) succeeded (3.972 Mbps, speedup 2.02)
/var/log/syslog.7.gz:Mar  8 17:52:26 localhost last-parallel-rsync: [ OK ] Chunk #3 (of 10) succeeded (3.894 Mbps, speedup 2.02)
/var/log/syslog.7.gz:Mar  8 17:52:29 localhost last-parallel-rsync: [ OK ] Chunk #7 (of 10) succeeded (3.880 Mbps, speedup 2.02)
```