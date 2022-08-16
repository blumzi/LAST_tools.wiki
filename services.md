# What are services?

Linux services are entities created, managed and monitored by the `systemd` daemon.  It has a configuration file that instructs `systemd` how to do all these wonderful things.

Usually a _service_:
* Can be enabled/disabled or started/stopped manually (or programatically) by using `systemctld`.
* Will be automatically started when the machine boots and stopped when it shuts down.
* If `systemd` is instructed to do so, it will be monitored and restarted it if it ever dies.

The list of **_LAST_** services is rather short, but may be growing in the future.

## last-pipeline
This service runs the **_LAST_** pipeline which basically waits for images to be taken and processes them (is this the utmost simplification, or what? :-)
