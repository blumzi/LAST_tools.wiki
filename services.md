# What are services?

Linux services are entities created, managed and monitored by the `systemd` daemon.  It has a configuration file that instructs `systemd` how to do all these wonderful things.

Usually a _service_:
* Can be enabled/disabled or started/stopped manually (or programatically) by using `systemctld`.
* Will be automatically started when the machine boots and stopped when it shuts down.
* If `systemd` is instructed to do so, it will be monitored and restarted it if it ever dies.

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
ocs@last02e:~$ systemctl status last-pipeline
● last-pipeline.service - LAST pipeline service
     Loaded: loaded (/etc/systemd/system/last-pipeline.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Thu 2022-08-11 11:25:31 UTC; 4 days ago
    Process: 2676738 ExecStart=/usr/local/share/last-tool/bin/last-pipeline start (code=exited, status=143)
    Process: 2679329 ExecStop=/usr/bin/pkill -f last.pipeline.runPipeLAST (code=exited, status=1/FAILURE)
   Main PID: 2676738 (code=exited, status=143)

Aug 11 11:25:29 last02e last-pipeline[2676739]: AstroPack startup addpath count: 23
Aug 11 11:25:29 last02e last-pipeline[2676739]: AstroPack startup done: /home/ocs/matlab/AstroPack/matlab/startup/startup
Aug 11 11:25:29 last02e last-pipeline[2676740]: AstroPack startup addpath count: 23
Aug 11 11:25:29 last02e last-pipeline[2676740]: AstroPack startup done: /home/ocs/matlab/AstroPack/matlab/startup/startup
```

Unfortunately, it's dead :-(.  It'll take a while till it will run smoothly, let's be patient!

To disable the _service_ use:
```bash
systemctl disable last-pipeline
```
and to enable it use:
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