# Why sections?
Well, `last-tool` takes care of a lot of things, it would make a huge script if all the sources were in the same file.  It seemed logical to split them into _sections_, each dealing with one specific aspect of all the install/maintain cycle.

It's also a reasonable development strategy for adding things further down the road.

# What does a _section_ do?
Each and every section:
* Is registered with `last-tool` while providing a set of pre-requisite _sections_ (optional)
* Can (optionally) provide a helper method that shows section-specific help (e.g. [last_software_helper](https://github.com/blumzi/LAST_tools/blob/99c56521b1385ae364ce9e329028057633eb4115/sections/last-software.sh#L20)
* Can (optionally) provide an arg_parser method that parses section-specific command line arguments (e.g. `last_software_arg_parser`)
* Must provide and policy shower method (e.g. `last_software_policy`)
* Must provide a policy checker method (e.g. `last_software_check`).  This function returns the number of errors it found.
* Must provide a policy enforcer method (e.g. `last_software_enforce`)

# How and when are section methods executed?
When running `last-tool` one needs to supply a _running-mode_ argument, either _policy_, _check_ or _enforce_.  This is what selects which methods will run.  If one just asked for help (with `-h` or `--help`) only the helper method will run.

After specifying the _running-mode_ one can supply one or more _section_ names (to get the list use `last-tool list-sections`).  These will become the _selected_sections_.  If no such list is specified, `last-tool` will use all the registered _sections_.

The _selected_sections_ will be topologically sorted as to accomodate their inter-dependencies.  Afterwards the methods selected by the _running-mode_ will be called in the apropriate order.

# Tachles
These are the (currently) registered _sections_, in alphabetical order
## Apt
## Bios
## Catalogs
Installs or maintains the Astronomical catalogs needed by LAST.
### Requires
* [filesystems](#filesystems)
* [network](#network)
### Policy
Make sure the Astronomical catalogs needed by LAST are installed locally on each-and-every machine.  They need to be installed locally for performance considerations
### Details
The _GAIA_ and _MergedCAT_ catalogs are huge (half a TB). Copying them is time consuming, so the source lookup sequence is:
* A locally mounted LAST-CONTAINER (can be a removable disk)
* A network accessible neighbor.  If `last-tool` is invoked on a machine within the Neot Smadar network (10.23.1.x) it will try to use the LAST-CONTAINER from last0 (auto-mounted).  If `last-tool` is invoked on a machine within the Neot Smadar Mockup network (10.23.3.x, at Weizmann), it will try to use _euler1_.

After a source is located the copy will be done with `rsync`.  If more than 1000 files need to be copied, they will be split into chunks of 1000 each and parallel `rsync` processes will be used.

By using `rsync` we take care of situations when just a few files were updated and only they need to be copied over.

The _check_ method uses an `rsync` dry-run to check if files need to be copied to the local machine.

## Filesystems
## Hostname
## Last-software
## Matlab
## Network
## Postgres
## Profile
## Ssh
## Time
### Requires
* [network](#network)
Ensures the time is synchronized on all the LAST machines.
# Policy
Sometime ago we thought of using an on-site GPS-based time server from SiTech, but that didn't happen.

We synchronize with the Weizmann NTP server (ntp.weizmann.ac.il).
# Details
To check the status, use:
```bash
ocs@last03e:~$ sudo last-tool -n check time
```
You get:
```
[SECT] Time
[ OK ] NTP server(s) (sitechntp,ntp.weizmann.ac.il) are properly configured in "/etc/systemd/timesyncd.conf".
[ OK ] The systemd-timesyncd service is running
[ OK ] NTP is synchronized
[ OK ] The timezone is UTC
```
Don't worry about `sitechntp`, it is ignored by the NTP client.  The important thing is to get **OK** on all lines, specially the _NTP is synchronized_ one.

If anything is not **OK**, try:
```bash
ocs@last03e:~$ sudo last-tool -n enforce time
```
and then check again.

## Ubuntu-packages
### Requires
* [apt](#apt)
### Policy
Makes sure **_ALL_** the Ubuntu packages needed for an operational LAST installation are installed
### Configuration file
[ubuntu-packages](https://github.com/blumzi/LAST_tools//wiki/configfiles#ubuntu-packages)
### Details
This _section_ uses `apt` to check or install the packages listed in the configuration files
## User
