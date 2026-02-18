# What are services?

Linux services are entities created, managed and monitored by the `systemd` daemon.  It has a configuration file that instructs `systemd` how to do all these wonderful things.

Usually a _service_:
* Can be  or **`started/stopped`** manually (or programatically) by using `systemctl start|stop <service>`.
* If **`enabled/disabled`** it will be automatically **`started`**/**`not-started`** when the machine boots and **`stopped`**/**`not-stopped`** when it shuts down.
* If `systemd` is instructed to do so, it will **`monitor`** the service and restarted it if it ever dies.

The list of **_LAST_** services is rather short, but may be growing in the future.


## last-pipeline
There actually are two services which run the **_LAST_** pipeline which basically waits for images to be taken and processes them (is this the utmost simplification, or what? :-)

The services are named `last-pipeline1` and `last-pipeline2`

We have a special utility named `last-pipeline` that facilitates the handling of the services on the **_LAST_** units.

The status of the **_LAST_** pipeline is defined as follows:
| State | Currently | Next boot |
|-----------|-------|-------|
|`ALWAYS-ON`|running|started|
|`ALWAYS-OFF`|not running|not started|
|`ON`|running|not started|
|`OFF`|not running|not started|
|`ambiguous`|running/not-runing|started/not-started|

The `last-pipeline` utility can be instructed to work on one or more of the **_LAST_** units (with one or more `-H host` argument(s)).  If not instructed otherwise, it will work on all the deployed units (as produced by `last-hosts --units --deployed`)

To get some help:
```bash
$ last-pipeline -h
```
You get:
```bash

    Show usage:
        last-pipeline [-h|--help] 

    Get status:
        last-pipeline [[-H host] ... ] [status]

    Turn on/off for the current boot session
        last-pipeline [[-H host] ... ] on|off

    Always run/do-not-run the pipeline (across system boots)
        last-pipeline [[-H host] ... ] always-on|always-off 
```

To get the status (on all units):
```bash
$ last-pipeline status
```
You get:
```
[SECT] last01e:
[ OK ] LAST pipeline is ON

[SECT] last01w:
[ OK ] LAST pipeline is ALWAYS-OFF

[SECT] last02e:

[SECT] last02w:
[ OK ] LAST pipeline is ON

[SECT] last03e:
[ OK ] LAST pipeline is ON

[SECT] last03w:
[ OK ] LAST pipeline is ON

[SECT] last04e:
[ OK ] LAST pipeline is ON

[SECT] last04w:
[ OK ] LAST pipeline is ON

[SECT] last05e:
[ OK ] LAST pipeline is ON

[SECT] last05w:
[ OK ] LAST pipeline is ON

[SECT] last06e:
[ OK ] LAST pipeline is ALWAYS-ON

[SECT] last06w:
[ OK ] LAST pipeline is ON

[SECT] last08e:
[ OK ] LAST pipeline is ON

[SECT] last08w:
[ OK ] LAST pipeline is ALWAYS_OFF

[SECT] last10e:
[ OK ] LAST pipeline is ON

[SECT] last10w:
[ OK ] LAST pipeline is ON
```

Let's say we have a new version of the pipeline installed on `last01e`. The pipeline is _experimental_ so we want the option to reboot the machine if things go wrong.

At boot-time we don't want the pipeline to be automatically started (as it may misbehave).
```bash
$ last-pipeline -H last01e on
```
After a while we may want it to be automatically started at boot-time, but still only on `last01e`, with:
```bash
$ last-pipeline -H last01e always-on
```
When it is stable enough we may want to make it always run, on all the **_LAST_** units, with:
```bash
$ last-pipeline always-on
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
## ~~last-meteologger~~ **OBSOLESCED -- replaced by last-safety-demon or something like that, but that will be obsolesced too**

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

## last-products-watcher

Runs on all **LAST** machines (excluding ``last0``).

Waits for the pipeline to mark directories as ``ready-for-transfer`` and backs them up to a machine at the Weizmann Institute (currently _``marvin``_).

The utility uses the ``inotifywait`` mechanism to sense when files named ``.status`` get changed.  If the file:
* contains a line with ``ready-for-transfer``, but
* does not contain a line with ``transfered``

a transfer is initiated, using the ``last-backup`` utility.

Normal status:
```
ocs@last12w:~$ systemctl status last-products-watcher
● last-rsync-watcher.service - LAST image synchronization watcher
     Loaded: loaded (/etc/systemd/system/last-products-watcher.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2023-02-15 13:05:44 UTC; 3s ago
   Main PID: 479868 (last-products-watc)
      Tasks: 3 (limit: 154332)
     Memory: 2.2M
     CGroup: /system.slice/last-rsync-watcher.service
             ├─479868 /bin/bash /usr/local/share/last-tool/bin/last-products-watcher start
             ├─479875 /bin/bash /usr/local/share/last-tool/bin/last-products-watcher start
             └─479876 inotifywait --event close_write --monitor --recursive --format %w%f /last12w/data1 /last12w/data2

Feb 15 13:05:44 last12w systemd[1]: Started LAST image synchronization watcher.
```

## last-products-catchup
This utility will be called periodically (daily at day-time) via ``cron``.

It will attempt to upload to WIS pipeline products that were not uploaded by the ``last-products-watcher`` as soon as the were produced.
Instead of watching for ``.status`` files being writen, it searches for ``.status`` files that contain a ``ready-for-transfer`` but not a ``transfered entry``.

## ~~last-enclosurelogger~~ **OBSOLESCED and disabled**: to be removed from last-tool's management.

Runs a matlab process, which monitors the status of the enclosure via the `obs.enclosure` class, and pushes the results to postgresql.

# Services **not yet managed** by last-tool

Additional services are being added since mid 2024, and they are not yet covered by last-tool - in the sense that there are no last-tool clauses for installing them correctly on new machines, to check their sanity and so on. This is **bad**.

## redis-stack-server

[Redis](https://redis.io/) is the in-memory database which we use to cache all operational parameters of the observing Units,
so that they can be monitored by external clients. Additionally, we use Redis on last0 as a functional mailbox through which
Units post target requests, which are fulfilled by the Scheduler process running on last0.

This service (and the associated redis software) is installed on all LAST hosts. Specifics are described in https://github.com/blumzi/LAST_tools/issues/42.

## hostinfo-to-redis

This service enables a timer, which gets some host parameters like disk occupancy, available memory, CPU temperature, every 5 seconds,
and writes them to specific hashes to the local Redis database. As such these parameters an be monitored and logged by clients
piggybacking Redis.

This service is installed on all LAST hosts. Specifics are described in [this Readme file](https://github.com/EastEriq/LAST_SuperunitMonitoring/tree/main/nodejs/system#hostinfo-to-redis---on-all-last-hosts).

## cpuusage-to-redis
This service gets the total CPU usage averaged on a 5 seconds period, and 
writes it to the local Redis database too. Since the averaging process (using `mpstat`) must run continuously, this service
needs to be distinct from the previous.

This service is installed on all LAST hosts. Specifics are described in [this Readme](https://github.com/EastEriq/LAST_SuperunitMonitoring/tree/main/nodejs/system#cpuusage-to-redis---on-all-last-hosts) too.

## dictatorZorg
This service enables a webserver on last0. The webserver is built on `nodejs`, listens on port 8000, and was set up mainly
to serve webpages with realtime monitoring information about the observatory.

This service is installed only on last0. Specifics are described in https://github.com/blumzi/LAST_tools/issues/54 and in
 [the Readme](https://github.com/EastEriq/LAST_SuperunitMonitoring/tree/main/nodejs/system#dictatorzorg---only-on-machines-serving-web-content-last0) mentioned above, too.

## clickhouse

Really, I do not know who installed it and how, but it is used as a database by the pipeline as well as by some of the following services.

## redis_to_clickhouse
The role of this service is to create historic logs of certain operational variables. Technically,
this service is subscribed to all keyspace changes in the local Redis database, filters them according to some predefined
criterion, and pushes the new values to certain clickhouse
tables on last0. Analytic tools (to be built) will peruse these historical logs, and produce appropriate synoptic reports
(see https://github.com/EastEriq/LAST_SuperunitMonitoring/issues/16).

This service is intended for all LAST hosts attached to telescopes and also last0, for logging host health parameters like CPU or disk info, monitored by the processes described above, as well as, in future, control data known only to last0 (like, meteorology).

Specifics are described for now in [this Readme](https://github.com/EastEriq/LAST_SuperunitMonitoring/blob/main/python/Readme.md).

## LAST_nightly_report

Timer, runs once every morning at 04:30 UT, on last0 only. It launches a batch matlab instance which generates the synoptic night operations report, using
the data which was stored during the previous night in the clickhouse database. The resulting html report is then served by Zorg.
See https://github.com/EastEriq/LAST_SuperunitMonitoring/tree/main/synoptics.

## last-too-daemon

A daemon that listens for ToO alerts and processes them for automated scheduling. The daemon is a simple python while loop that runs on last0 and can be managed via systemctl using `last-too-daemon` which runs `src/ingest_agent.py` in the background.

Dedicated repo: https://github.com/RuslanKonno/LAST_TL

## LAST_Scheduler

A demon which runs the matlab process containing the `telescope.Scheduler` object, which dispatches the observation targets
to the LAST Units requesting them. On last0 only. Installation details are described in https://github.com/PolishookDavid/LAST_OCS/tree/gledmagicwater/Scheduler-service.

This service reserves the udp port 12000, on which it listens for LAST_Messenger datagrams.

## last_enclosure_control

A demon which runs the matlab process containing the `obs.enclosure` object, which handles the communication with the enclosure PLC.
This demon implements the second level safeties of the enclosure, like commanding the roof to close at sunrise, or if there is no
communication between the demon and the PLC, or between last0.

This service reserves the udp port 12001, on which it listens for LAST_Messenger datagrams. Enclosure commands can be sent to the demon by means of it, like e.g. for opening or closing a section.

This service is installed only on last0. Specifics are described in this
[Readme](https://github.com/EastEriq/LAST_EnclosureControl/blob/main/last-enclosure-service/Readme.md)
and in the [install notes](https://github.com/EastEriq/LAST_EnclosureControl/blob/main/last-enclosure-service/install.md)

## motion

[motion](https://motion-project.github.io/) is a convenient tool for streaming webcam videos. Actually, something more than that (for instance it can detect image changes and record movies when triggered), but anyway convenient for us and very easily installed.

We run motion as a service on all computers on which we have webcams installed. Currently this means {last0, last1e, last1w, last5e, last5w. last6w, last8e}, but the list could change anytime.
We have configured motion on each of these hosts for webstreaming the video content on port 8080.
[This readme](https://github.com/EastEriq/LAST_SuperunitMonitoring/blob/main/motion/Readme.md) describes various details.

We then use dictatorZorg (see above) as an aggregator and port forwarder, so that it serves a dedicated webpage (on port 8000, in turn),
so that the video content is visible by any host in WIS.

## last-deadUnitWatchdog

This service is intended for detecting the situation described known as
[dead Unit master](https://github.com/EranOfek/LAST_issues/issues/144) and
to correct it, recreating the Unit master matlab process, and reissuing
the last observation command.

[This readme](https://github.com/PolishookDavid/LAST_OCS/blob/gledmagicwater/UnitWatchdog/Readme.md) describes how it is installed.

The service is installed on all **east** last computers, which are the ones on which the matlab Unit master is run.
