# What are services?

Linux services are entities created, managed and monitored by the `systemd` daemon.  It has a configuration file that instructs `systemd` how to do all these wonderful things.

Usually a _service_:
* Can be **`enabled/disabled`** or **`started/stopped`** manually (or programatically) by using `systemctld`.
* Will be automatically **`started`** when the machine boots and **`stopped`** when it shuts down.
* If `systemd` is instructed to do so, it will **`monitor`** the service and restarted it if it ever dies.

The list of **_LAST_** services is rather short, but may be growing in the future.


## last-pipeline
This service runs the **_LAST_** pipeline which basically waits for images to be taken and processes them (is this the utmost simplification, or what? :-)

The service is enabled by default, so it will be started when the machine boots and stopped when it shuts down.

As with all services, to get the current status use:
```bash
systemctl status last-pipeline
```
and get something like:
```bash
ocs@last10e:~$ systemctl status last-pipeline
● last-pipeline.service - LAST pipeline service
     Loaded: loaded (/etc/systemd/system/last-pipeline.service; linked; vendor preset: enabled)
     Active: active (running) since Wed 2023-07-12 05:53:51 UTC; 1h 12min ago
   Main PID: 544109 (last-pipeline)
      Tasks: 142 (limit: 309042)
     Memory: 124.8G
     CGroup: /system.slice/last-pipeline.service
             ├─544109 /bin/bash /usr/local/share/last-tool/bin/last-pipeline start
             ├─544110 /bin/bash /usr/local/bin/last-matlab -nodisplay -batch D=pipeline.DemonLAST; D.Logger.Console=false; D.Logger.Syslog.ProgName='last-pipeline'; D.DataDir=1; D.main('Stop>
             ├─544138 /usr/local/MATLAB/R2020b/bin/glnxa64/MATLAB -nodisplay -batch D=pipeline.DemonLAST; D.Logger.Console=false; D.Logger.Syslog.ProgName='last-pipeline'; D.DataDir=1; D.mai>
             └─546080 /usr/local/MATLAB/R2020b/bin/glnxa64/matlab_helper /dev/pts/8 no

Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] pipeline.DemonLAST try error: SWITCH expression must be a scalar or a character vector. / funname: convert.angular @ line: 241
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] Exception: id=MATLAB:badSwitchExpression msg=SWITCH expression must be a scalar or a character vector.
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=1; FunName=convert.angular; line=241
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=2; FunName=AstroWCS.interm2native; line=780
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=3; FunName=AstroWCS.xy2sky; line=668
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=4; FunName=astrometrySubImages; line=262
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=5; FunName=singleRaw2proc; line=349
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=6; FunName=multiRaw2procCoadd; line=381
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=7; FunName=DemonLAST.main; line=1551
Jul 12 06:13:18 last10e last-pipeline[544138]: [ERR] pipeline.DemonLAST: 20 images moved to failed directory
troPack/matlab/startup/startup
```

Wow, there's a BUG to fix, joy!

To get the service's log, use `journalctl` (which has a plethora of flags and options, for your enjoyment) for the `last-pipeline` systemctl unit.
Something like:
```
ocs@last10e:~$ journalctl -q -u last-pipeline --since 2023-07-11
```
will produce:
```
Jul 11 00:21:55 last10e last-pipeline[433859]: [ERR] pipeline.DemonLAST try error: Cannot open the specified file. / funname: xxhash @ line: 27
Jul 11 00:21:55 last10e last-pipeline[433859]: [ERR] Exception: id=MATLAB:mexFunction:cannotOpenFile msg=Cannot open the specified file.
Jul 11 00:21:55 last10e last-pipeline[433859]: [ERR] stack: Ind=1; FunName=xxhash; line=27
Jul 11 00:21:55 last10e last-pipeline[433859]: [ERR] stack: Ind=2; FunName=AstroDb.insert; line=679
Jul 11 00:21:55 last10e last-pipeline[433859]: [ERR] stack: Ind=3; FunName=DemonLAST.main; line=1653
Jul 11 00:21:56 last10e last-pipeline[433859]: [22B blob data]
Jul 11 00:21:56 last10e last-pipeline[433859]: Unknown error occurred.
Jul 11 00:21:56 last10e last-pipeline[433859]: Error in io.files.moveFiles (line 94)
Jul 11 00:21:56 last10e last-pipeline[433859]:         movefile(Source, Destination{Ifile});
Jul 11 00:21:56 last10e last-pipeline[433859]: Error in pipeline.DemonLAST/main (line 1716)
Jul 11 00:21:56 last10e last-pipeline[433859]: [2B blob data]
Jul 11 00:52:07 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000261, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230710______log__Pipeline_.log
Jul 11 02:19:22 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000261, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230710______log__Pipeline_.log
Jul 11 04:15:37 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000261, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230710______log__Pipeline_.log
Jul 11 07:12:20 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000047, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230710______log__Pipeline_.log
Jul 11 09:23:34 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000069, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230710______log__Pipeline_.log
Jul 11 13:31:00 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000573, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230711______log__Pipeline_.log
Jul 11 15:50:35 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000270, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230711______log__Pipeline_.log
Jul 11 17:45:41 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000272, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230711______log__Pipeline_.log
Jul 11 19:49:42 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000272, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230711______log__Pipeline_.log
Jul 11 21:58:54 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000272, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230711______log__Pipeline_.log
Jul 12 02:00:35 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000272, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230711______log__Pipeline_.log
Jul 12 04:57:55 last10e last-pipeline[433860]: LogFile: Switching file, current size: 10000272, MaxFileSize: 10000000 - /last10e/data1/archive/LAST.01.10.01/log/LAST.01.10.01_20230711______log__Pipeline_.log
Jul 12 05:53:42 last10e last-pipeline[433860]: [ERR] pipeline.DemonLAST try error: Cannot open the specified file. / funname: xxhash @ line: 27
Jul 12 05:53:42 last10e last-pipeline[433860]: [ERR] Exception: id=MATLAB:mexFunction:cannotOpenFile msg=Cannot open the specified file.
Jul 12 05:53:42 last10e last-pipeline[433860]: [ERR] stack: Ind=1; FunName=xxhash; line=27
Jul 12 05:53:42 last10e last-pipeline[433860]: [ERR] stack: Ind=2; FunName=AstroDb.insert; line=679
Jul 12 05:53:42 last10e last-pipeline[433860]: [ERR] stack: Ind=3; FunName=DemonLAST.main; line=1653
Jul 12 05:53:43 last10e last-pipeline[433860]: [22B blob data]
Jul 12 05:53:43 last10e last-pipeline[433860]: Unknown error occurred.
Jul 12 05:53:43 last10e last-pipeline[433860]: Error in io.files.moveFiles (line 94)
Jul 12 05:53:43 last10e last-pipeline[433860]:         movefile(Source, Destination{Ifile});
Jul 12 05:53:43 last10e last-pipeline[433860]: Error in pipeline.DemonLAST/main (line 1716)
Jul 12 05:53:43 last10e last-pipeline[433860]:                                         'AddColValues',[AllSI(1).Key.CAMNUM AllSI(1).Key.MOUNTNUM ...
Jul 12 05:53:43 last10e last-pipeline[433860]: [2B blob data]
Jul 12 05:53:58 last10e last-pipeline[544138]: AstroPack startup addpath count: 32
Jul 12 05:53:58 last10e last-pipeline[544138]: AstroPack startup done: /home/ocs/matlab/AstroPack/matlab/startup/startup
Jul 12 05:53:58 last10e last-pipeline[544137]: AstroPack startup addpath count: 32
Jul 12 05:53:58 last10e last-pipeline[544137]: AstroPack startup done: /home/ocs/matlab/AstroPack/matlab/startup/startup
Jul 12 06:12:11 last10e last-pipeline[544137]: [ERR] pipeline.DemonLAST try error: Cannot open the specified file. / funname: xxhash @ line: 27
Jul 12 06:12:11 last10e last-pipeline[544137]: [ERR] Exception: id=MATLAB:mexFunction:cannotOpenFile msg=Cannot open the specified file.
Jul 12 06:12:11 last10e last-pipeline[544137]: [ERR] stack: Ind=1; FunName=xxhash; line=27
Jul 12 06:12:11 last10e last-pipeline[544137]: [ERR] stack: Ind=2; FunName=AstroDb.insert; line=679
Jul 12 06:12:11 last10e last-pipeline[544137]: [ERR] stack: Ind=3; FunName=DemonLAST.main; line=1657
Jul 12 06:12:11 last10e last-pipeline[544137]: [22B blob data]
Jul 12 06:12:11 last10e last-pipeline[544137]: Unknown error occurred.
Jul 12 06:12:11 last10e last-pipeline[544137]: Error in io.files.moveFiles (line 94)
Jul 12 06:12:11 last10e last-pipeline[544137]:         movefile(Source, Destination{Ifile});
Jul 12 06:12:11 last10e last-pipeline[544137]: Error in pipeline.DemonLAST/main (line 1751)
Jul 12 06:12:11 last10e last-pipeline[544137]:                             io.files.moveFiles(RawImageList, FN_Sci_Groups(Igroup).genFull('FullPath',FailedPath));
Jul 12 06:12:11 last10e last-pipeline[544137]: [2B blob data]
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] pipeline.DemonLAST try error: SWITCH expression must be a scalar or a character vector. / funname: convert.angular @ line: 241
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] Exception: id=MATLAB:badSwitchExpression msg=SWITCH expression must be a scalar or a character vector.
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=1; FunName=convert.angular; line=241
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=2; FunName=AstroWCS.interm2native; line=780
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=3; FunName=AstroWCS.xy2sky; line=668
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=4; FunName=astrometrySubImages; line=262
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=5; FunName=singleRaw2proc; line=349
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=6; FunName=multiRaw2procCoadd; line=381
Jul 12 06:13:17 last10e last-pipeline[544138]: [ERR] stack: Ind=7; FunName=DemonLAST.main; line=1551
Jul 12 06:13:18 last10e last-pipeline[544138]: [ERR] pipeline.DemonLAST: 20 images moved to failed directory

```

To disable the _service_ (will not be started at boot) use:
```bash
systemctl disable last-pipeline
```
and to enable (will be started at boot) it use:
```bash
systemctl enable last-pipeline
```

To stop the service use:
```bash
systemctl stop last-pipeline
```
and to start it use:
```bash
systemctl start last-pipeline
```
## postgresql
This is our database management server.  It should be running perpetually, ONLY on **last0**.

This is a typical status query:
```
root@last0:/home/ocs# systemctl status postgresql
● postgresql.service - PostgreSQL RDBMS
     Loaded: loaded (/lib/systemd/system/postgresql.service; enabled; vendor preset: enabled)
     Active: active (exited) since Sun 2022-09-11 17:02:42 UTC; 3 weeks 3 days ago
   Main PID: 2116 (code=exited, status=0/SUCCESS)
      Tasks: 0 (limit: 76928)
     Memory: 0B
     CGroup: /system.slice/postgresql.service

Sep 11 17:02:42 last0 systemd[1]: Starting PostgreSQL RDBMS...
Sep 11 17:02:42 last0 systemd[1]: Finished PostgreSQL RDBMS.
```
## grafana
We use grafana to visualize the data gathered from our sensors.  To see them, point your browser to `10.23.1.25:3000`.

This is a typical status:

```
systemctl status grafana-server
● grafana-server.service - Grafana instance
     Loaded: loaded (/lib/systemd/system/grafana-server.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2022-10-04 12:39:19 UTC; 1 day 20h ago
       Docs: http://docs.grafana.org
   Main PID: 2208940 (grafana-server)
      Tasks: 70 (limit: 76928)
     Memory: 154.1M
     CGroup: /system.slice/grafana-server.service
             └─2208940 /usr/sbin/grafana-server --config=/etc/grafana/grafana.ini --pidfile=/run/grafana/grafana-server.pid --packaging=deb cfg:default.paths.logs=/var/log/gr>
```
## last-meteologger

Runs *only* on last0. It's task is to run a matlab session which periodically reads from Davis and Arduino environment sensors, and from the enclosure PLC, and records all their data continuously to the postgres database `last-operational`.

Normal status:

```
ocs@last0:~$ systemctl status last-meteologger
● last-meteologger.service - LAST meteo logging service
     Loaded: loaded (/etc/systemd/system/last-meteologger.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2022-09-22 15:08:00 UTC; 1 weeks 4 days ago
   Main PID: 1153515 (last-meteologge)
      Tasks: 124 (limit: 76928)
     Memory: 1001.6M
     CGroup: /system.slice/last-meteologger.service
             ├─1153515 /bin/bash /usr/local/share/last-tool/bin/last-meteologger start
             ├─1153516 /bin/bash /usr/local/bin/last-matlab -nodisplay -batch addpath("/home/ocs/matlab/AstroPack/matlab/startup");startup_LAST(false>
             ├─1153536 /usr/local/MATLAB/R2020b/bin/glnxa64/MATLAB -nodisplay -batch addpath("/home/ocs/matlab/AstroPack/matlab/startup");startup_LAS>
             └─1154507 /usr/local/MATLAB/R2020b/bin/glnxa64/matlab_helper /dev/pts/1 no

Sep 22 15:08:17 last0 last-meteologger[1153536]: 15:08:17.725 [INF] DbConnection: open: Url: jdbc:postgresql://last0:5432/last_operational
Sep 22 15:08:18 last0 last-meteologger[1153536]: 15:08:18.024 [INF] DbConnection: open: connect OK: jdbc:postgresql://last0:5432/last_operational
Sep 22 15:08:18 last0 last-meteologger[1153536]: 15:08:18.040 [INF] DbConnection: open done
Sep 23 15:24:29 last0 last-meteologger[1153536]: LogFile: Switching file, current size: 10000101, MaxFileSize: 10000000 - ~/log/AstroPackLog.log
Sep 25 06:18:49 last0 last-meteologger[1153536]: LogFile: Switching file, current size: 10000043, MaxFileSize: 10000000 - ~/log/AstroPackLog.log
Sep 26 21:13:08 last0 last-meteologger[1153536]: LogFile: Switching file, current size: 10000049, MaxFileSize: 10000000 - ~/log/AstroPackLog.log
Sep 28 12:07:19 last0 last-meteologger[1153536]: LogFile: Switching file, current size: 10000046, MaxFileSize: 10000000 - ~/log/AstroPackLog.log
Sep 30 03:01:38 last0 last-meteologger[1153536]: LogFile: Switching file, current size: 10000043, MaxFileSize: 10000000 - ~/log/AstroPackLog.log
Oct 01 17:55:58 last0 last-meteologger[1153536]: LogFile: Switching file, current size: 10000049, MaxFileSize: 10000000 - ~/log/AstroPackLog.log
Oct 03 08:50:09 last0 last-meteologger[1153536]: LogFile: Switching file, current size: 10000046, MaxFileSize: 10000000 - ~/log/AstroPackLog.log
```

Hints for checking the database (may be moved elsewhere):

- using `psql --host=localhost --dbname=last_operational`

- example queries: latest 4 points written

```
select * from sensors.arduino_in order by tstamp desc limit 4;
select * from sensors.arduino_out order by tstamp desc limit 4;
select * from sensors.davis order by tstamp desc limit 4;
select * from sensors.enclosure order by tstamp desc limit 4;
```

## last-rsync-watcher

Runs on all **LAST** machines (excluding ``last0``).

Waits for the pipeline to mark directories as ``ready-for-transfer`` and copies/synchronizes them to a machine at the Weizmann Institute (currently _``marvin``_, eventually _``euler1``_).

The utility uses the ``inotifywait`` mechanism to sense when files named ``.status`` get changed.  If the file:
* contains a line with ``ready-for-transfer``, but
* does not contain a line with ``transfered``

a transfer is initiated, using the ``last-parallel-rsync`` utility.

Normal status:
```
ocs@last12w:~$ systemctl status last-rsync-watcher
● last-rsync-watcher.service - LAST image synchronization watcher
     Loaded: loaded (/etc/systemd/system/last-rsync-watcher.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2023-02-15 13:05:44 UTC; 3s ago
   Main PID: 479868 (last-rsync-watc)
      Tasks: 3 (limit: 154332)
     Memory: 2.2M
     CGroup: /system.slice/last-rsync-watcher.service
             ├─479868 /bin/bash /usr/local/share/last-tool/bin/last-rsync-watcher start
             ├─479875 /bin/bash /usr/local/share/last-tool/bin/last-rsync-watcher start
             └─479876 inotifywait --event close_write --monitor --recursive --format %w%f /last12w/data1 /last12w/data2

Feb 15 13:05:44 last12w systemd[1]: Started LAST image synchronization watcher.
```

## last-rsync-catchup
This utility will be called periodically (daily at day-time) via ``cron``.

It will attempt to upload to WIS pipeline products that were not uploaded by the ``last-rsync-watcher`` as soon as the were produced.
Instead of watching for ``.status`` files being writen, it searches for ``.status`` files that contain a ``ready-for-transfer`` but not a ``transfered entry``.