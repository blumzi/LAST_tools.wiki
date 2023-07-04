# Why sections?
Well, `last-tool` takes care of a lot of things, it would make a huge script if all the sources were in the same file.  It seemed logical to split them into _sections_, each dealing with one specific aspect of all the install/maintain cycle.

It's also a reasonable development strategy for adding things further down the road.

# What does a _section_ do?
Each and every section:
* Registers itself with `last-tool` while (optionally) providing a set of pre-requisites (see [example](https://github.com/blumzi/LAST_tools/blob/99c56521b1385ae364ce9e329028057633eb4115/sections/last-software.sh#L7))
* Can (optionally) provide a _helper_ method that shows section-specific help (e.g. [last_software_helper](https://github.com/blumzi/LAST_tools/blob/99c56521b1385ae364ce9e329028057633eb4115/sections/last-software.sh#L20))
* Can (optionally) provide an _arg_parser_ method that parses section-specific command-line arguments (e.g. [last_software_arg_parser](https://github.com/blumzi/LAST_tools/blob/99c56521b1385ae364ce9e329028057633eb4115/sections/last-software.sh#L39))
* Must provide and _policy-shower_ method (e.g. [last_software_policy](https://github.com/blumzi/LAST_tools/blob/99c56521b1385ae364ce9e329028057633eb4115/sections/last-software.sh#L222))
* Must provide a _policy-checker_ method (e.g. [last_software_check](https://github.com/blumzi/LAST_tools/blob/99c56521b1385ae364ce9e329028057633eb4115/sections/last-software.sh#L173)).  This function returns the number of errors it found.
* Must provide a _policy-enforcer_ method (e.g. [last_software_enforce](https://github.com/blumzi/LAST_tools/blob/99c56521b1385ae364ce9e329028057633eb4115/sections/last-software.sh#L75))

# How and when are section methods executed?
When running `last-tool` one needs to supply a _running-mode_ argument, either _policy_, _check_ or _enforce_.  This is what selects which methods will run.  If one just asked for help (with `-h` or `--help`) only the helper method will run.

After specifying the _running-mode_ one can supply one or more _section_ names (to get the list use `last-tool list-sections`).  These will become the _selected_sections_.  If no such list is specified, `last-tool` will use all the registered _sections_.

The _selected_sections_ will be topologically sorted as to accomodate their inter-dependencies.  Afterwards the methods selected by the _running-mode_ will be called in the apropriate order.

# Tachles
These are the (currently) registered _sections_, in alphabetical order
## Apt
### Required sections
* [network](#network)

### Policy
* Install and maintain the local _apt_ sources lists and their respective _keys_.  This is the basis for installing the various Linux packages on the **_LAST_** machines
* Make _apt_ use the Weizmann Institute's http proxy
* Use Google's software repository and keys
* Disable _apt_ auto-update.

### Details
#### Sources
* For Ubuntu packages we use the default sources file (`/etc/apt/sources.list`)

* We add the following sources (in `/etc/apt/sources.list.d`):
  * Google (`google.list`) for things like `google-chrome`
  * Postgres administration tools (`pgadmin4.list` and `pgdg.list`)
  * Visual code IDE (`vcode.list`)

#### HTTP proxy
We edit the `Acquire::http::Proxy` lines in `/etc/apt/apt.conf`

#### Updates
We set both entries to `0` in `/etc/apt/apt.conf.d/20auto-upgrades`.

## Bios
Tries to check or change the machine's BIOS.  Nothing much we can do though :-(
### Required sections
* None
### Details
This is an example of a machine (last03e) that doesn't have the right amount of memory installed.

Command:
```bash
sudo last-tool check bios
```
Output:
```bash
[SECT] Bios
[WARN] Wake-up is: Power Switch
[FAIL] The machine has only 4 DIMMs of 32 GB each (instead of 8)
```
The warning is just a reminder of our wish to be able to set the BIOS to auto-boot when the power comes ON.  Unfortunately, we have not found a way to make it work( yet?).  It needs to be done manually.

## Catalogs
Installs or maintains the Astronomical catalogs needed by **_LAST_**.
### Required sections
* [filesystems](#filesystems)
* [network](#network)
### Policy
Make sure the Astronomical catalogs needed by **_LAST_** are _installed_ locally and kept _up-to-date_ on each-and-every machine.  They need to be installed locally for performance considerations.
### Details
The _GAIA_ and _MergedCAT_ catalogs are huge (half a TB).  Copying them is time consuming, so the source lookup sequence is:
* A locally mounted LAST-CONTAINER (can be a removable disk)
* A network accessible neighbor.  If `last-tool` is invoked on a machine within the Neot Smadar network (10.23.1.x) it will try to use the LAST-CONTAINER from last0 (auto-mounted).  If `last-tool` is invoked on a machine within the Neot Smadar Mockup network (10.23.3.x, at Weizmann), it will try to use _euler1_.

After a source is located the copy will be done with `rsync`.  If more than 1000 files need to be copied, they will be split into chunks of 1000 each and parallel `rsync` processes will be used.

By using `rsync` we take care of situations when just a few files were updated and only they need to be copied over.

The _check_ method uses an `rsync` dry-run to check if files need to be copied to the local machine.

## Filesystems
Manages the access to local and remote storage.

### Required sections
* [network](#network)
* [ubuntu-packages](#ubuntu-packages)

### Policy
The **_LAST_** machine names come in pairs, i.e. `last<M#><side>`, where:
* `<M#>` is the mount number (zero padded to two positions)
* `<side>` is either **e** (i.e. east) or **w** (i.e. west)

Each **_LAST_** machine:
* Mounts its local filesystems on `/last<M#><this-side>/data{1,2}`
* Remotely mounts the peer machine's filesystems on `/last<M#><other-side>/data{1,2}`
* Auto-mounts the **LAST-CONTAINER** from **last0** on `/mnt/last0/LAST-CONTAINER`


### Details
Each **_LAST_** machine is equipped with local storage:
```bash
lsblk 
```
Output:
```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
...
sda           8:0    0  12.8T  0 disk 
└─sda1        8:1    0  12.8T  0 part /last03e/data1
sdb           8:16   0  12.8T  0 disk 
└─sdb1        8:17   0  12.8T  0 part /last03e/data2
sdc           8:32   0   5.5T  0 disk 
└─sdc1        8:33   0   5.5T  0 part /last03e/data
nvme0n1     259:0    0 232.9G  0 disk 
├─nvme0n1p1 259:1    0   512M  0 part /boot/efi
└─nvme0n1p2 259:2    0 232.4G  0 part /
```
There are:
* Two 12.8TB HDDs (`sda` and `sdb`) - _Science_ storage (catalogs, images, etc.)
* One SSD (`nvme0n1`) - _Operational_ storage (hold the operating system, home dirs, etc.)

The central machine (**_last0_**) also has local storage
```bash
lsblk
```
Output:
```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
...
sda           8:0    0 931.5G  0 disk /last0/data1
sdb           8:16   0   5.5T  0 disk /last0/data2
nvme0n1     259:0    0 465.8G  0 disk 
├─nvme0n1p1 259:1    0   512M  0 part /boot/efi
└─nvme0n1p2 259:2    0 465.3G  0 part /
```
Again,
* The `nvme0n1` SSD holds the _operational_ storage
* The two HDDs `sda` and `sdb` hold the _science_ storage

This `last-tool` section manages the following Linux configuration files:
* `/etc/fstab` - local and remote mounting of filesystems
* `/etc/exports` - exporting of local filesystems for NFS mount from remote machines
* `/etc/auto.master.d/last0.autofs` - Instructs `autofs` to service accesses to `/last0` using the `/etc/auto.last0` map.
* `/etc/auto.master.d/auto.last0` - Instructs `autofs` how and where to mount paths under `/last0`

When using `last-tool enforce filesystems` the above mentioned configuration files are created and the relevant subsystems are restarted.

When using `last-tool check filesystems` it check the configuration files are correct and that the actual storage is mounted accordingly.
For example:
```bash
sudo last-tool --nodeps check filesystems
```
Output (on last01e):
```
[SECT] Filesystems
[ OK ] Directory /last01e/data exists
[ OK ] Directory /last01e/data1 exists
[ OK ] Directory /last01e/data2 exists
[ OK ] Directory /last01w/data1 exists
[ OK ] Directory /last01w/data2 exists
[ OK ] Entry for /last01e/data in /etc/fstab exists and is valid
[ OK ] Entry for /last01e/data1 in /etc/fstab exists and is valid
[ OK ] Entry for /last01e/data2 in /etc/fstab exists and is valid
[ OK ] Entry for /last01w/data1 in /etc/fstab exists and is valid
[ OK ] Entry for /last01w/data2 in /etc/fstab exists and is valid
[ OK ] Entry for /last01e/data1 in /etc/exports exists and is valid
[ OK ] Entry for /last01e/data2 in /etc/exports exists and is valid
[ OK ] Local filesystem /last01e/data is mounted (used: 1.1T, avail: 11T, percent: 9%)
[ OK ] Local filesystem /last01e/data1 is mounted (used: 1.9T, avail: 3.3T, percent: 37%)
[ OK ] Local filesystem /last01e/data2 is mounted (used: 1.5T, avail: 11T, percent: 13%)
[ OK ] Remote filesystem /last01w/data1 is mounted (used: 1.7T, avail: 3.5T, percent: 34%)
[ OK ] Remote filesystem /last01w/data2 is mounted (used: 1.8T, avail: 11T, percent: 15%)

```
## Hostname
Takes care of everything related to host names
### Required sections
* None
### Configuration files
* [MACmap](https://github.com/blumzi/LAST_tools/wiki/configfiles#MACmap)
### Modus operandi
All **_LAST_** machines and power switches have one single Ethernet interface.  This allows for a _one-to-one_ relation between their Ethernet MAC address and, respectively, their IP address and host name.

#### Local machine's host name
* The local machine's MAC address is looked up in the configuration file and the corresponding host name is set via `hostnamectl set-hostname ${hostname}`
#### The `hosts` file
At this point-in-time we use a static _name-to-IPaddress_ (and vice-versa) scheme, by using `/etc/hosts`.  In the future we may opt for a centralized/dynamic scheme like using DNS.

The file is generated every time we use `last-tool enforce hostname`.  It will contain:
* Entries for `localhost`
* Some customary IPv6 addresses
* Entries for all the lines in the MACmap file for the `10.23` network(s)

When we use `last-tool check hostname` it will:
* Check the current machine's name is `last<mount#><side>`, where
  * `<mount#>` is a zero padded number in [1..12]
  * `<side>` is either 'e' or 'w'
* Check there are `/etc/hosts` entries for all the expected **_LAST_** machines
* The current machine's hostname is an alias of `localhost`

## Last-software
Manages the software developed by the **_LAST_** software team.
### Required sections
* [user](#user)
* [ubuntu-packages](#ubuntu-packages)
### Configuration files
* [github-repos](https://github.com/blumzi/LAST_tools/wiki/configfiles#github-repos)
* [github-tokens](https://github.com/blumzi/LAST_tools/wiki/configfiles#github-tokens)
### Details
Each and every **_LAST_** machine is actually a development machine.  This means that on every machine `last-tool` maintains the `git` development repositories.

This _section_ can parse its own specific command-line arguments, as reflected by the following help message:
```bash
last-tool --help enforce last-software
```
Output:
```
...
[SECT] last-software

    Usage:
        last-tool enforce|check|policy last-software -l|--list [-s|--space <name>]
            - lists the managed LAST software repositories

        last-tool enforce last-software [[-r|--repo <repo>] ...] [-R|--reclone] [-s|--space <name>]
            - clones or pulls the specified repos (default: all repos).
            - with --reclone, discards local changes and re-clones the repository(ies) - DANGEROUS

    Flags:
         -l|--list         - list the LAST software repos
         -r|--repo <repo>  - add <repo> to the selected list (default: all repos)
         -R|--reclone      - discard local changes and re-clone the (selected) repos - OUCH!
         -e|--extras       - Handle the 'extras' (see below)
        -ne|--no-extras    - Do not handle the 'extras' (see below)
         -s|--space <name> - Workspaces are defined by their github-repos map (in /usr/local/share/last-software/files)
                              This flag selects github-repos.<name> (default: github-repos)

```
### Workspaces
A workspace is a set of repositories, each with specific checkout parameters (e.g. branch, tag, etc.) which all work in unison to produce a coherent **LAST** software environment, as detailed in a `github-repos` file.

The default `github-repos` file resides in `/usr/local/share/last-software/files/github-repos`.  This mapping is reserved for the **production** workspace.

Another file may be specified with the `--space name` flag, which will select the file `/usr/local/share/last-software/files/github-repos.name`.
We can thus maintain a variety of workspaces selectable by their name, each pertaining to different feature we are developing.

### Scenarios
Here are some possible scenarios for using this section

#### Get a list of repositories
```bash
sudo last-tool --nodeps check last-software --list
```
Output:
```bash
[SECT] Last-software

 Repository                               URL                                                                    Flags
 ==========                               ===                                                                    =====
 AstroPack                                https://github.com/EranOfek/AstroPack.git                              branch:dev1
 LAST/LAST_iOptronCEM120                  https://github.com/EastEriq/LAST_iOptronCEM120.git                     branch:mastrolindo
 LAST/LAST_tinycontrolIPpowerSocket       https://github.com/EastEriq/LAST_tinycontrolIPpowerSocket.git          branch:master
 LAST/LAST_ZWOASICamera                   https://github.com/EastEriq/LAST_ZWOASICamera.git                      branch:mastrolindo
 LAST/LAST_CelestronFocusMotor            https://github.com/EastEriq/LAST_CelestronFocusMotor.git               branch:mastrolindo
 LAST/LAST_USBserial                      https://github.com/EastEriq/LAST_USBserial.git                         branch:master
 LAST/LAST_QHYccd                         https://github.com/EastEriq/LAST_QHYccd.git                            branch:mastrolindo
 LAST/LAST_XerxesMount                    https://github.com/EastEriq/LAST_XerxesMount.git                       branch:mastrolindo
 LAST/LAST_OCS                            https://github.com/PolishookDavid/LAST_OCS.git                         branch:mastrolindo
 LAST/LAST_Messaging                      https://github.com/EastEriq/LAST_Messaging.git                         branch:main
 LAST/LAST_EnvironmentArduinoSensors      https://github.com/EastEriq/LAST_EnvironmentArduinoSensors.git         branch:master
 LAST/LAST_MountArduinoSensors            https://github.com/EastEriq/LAST_MountArduinoSensors.git               branch:master
 LAST/LAST_AtikCamera                     https://github.com/EastEriq/LAST_AtikCamera.git                        branch:main
 LAST/LAST_config                         https://github.com/EranOfek/LAST_config.git                            branch:mastrolindo
 LAST/LAST_Handle                         https://github.com/EastEriq/LAST_Handle.git                            branch:mastrolindo
 LAST/LAST_EnclosureControl               https://github.com/EastEriq/LAST_EnclosureControl                      branch:main
 LAST/LAST_tools                          https://github.com/blumzi/LAST_tools                                   branch:main
```
_Note_: The first column is the name of the repository.  It can be used to specify one or more repositories.


#### Update the AstroPack
This will `git pull` the AstroPack repository, trying to bring the local repository to the same level as the one at github.

_NOTE_: In order to keep-up with changing github tokens this _section_ will run a `git config --local remote.origin.url <URL>` where `<URL>` contains the current token.

Run:
```bash
sudo last-tool --nodeps enforce last-software --repo AstroPack
```
A successful run will output something like:
```bash
[SECT] Last-software
[INFO] Fetching the LAST software from github ...
[INFO] Pulling from https://github.com/EranOfek/AstroPack.git into "/home/ocs/matlab/AstroPack" ...
remote: Enumerating objects: 162, done.
remote: Counting objects: 100% (102/102), done.
remote: Compressing objects: 100% (23/23), done.
remote: Total 162 (delta 82), reused 95 (delta 78), pack-reused 60
Receiving objects: 100% (162/162), 42.90 KiB | 578.00 KiB/s, done.
Resolving deltas: 100% (107/107), completed with 46 local objects.
From https://github.com/EranOfek/AstroPack
   48d6430e..17ff26b7  dev1          -> origin/dev1
 * [new branch]        chen_planner1 -> origin/chen_planner1
[ OK ] Pulled from "https://github.com/EranOfek/AstroPack.git" into "/home/ocs/matlab/AstroPack".
```
_NOTE_:  This may fail in some cases:
* When there are uncommited changes in the local AstroPack repository.  Consult the developer (we all know who that is).  If the local changes are not important, run the same command again while adding the `--reclone` command-line argument.
* The local AstroPack repository contains commits that cannot be automatically merged with the contents at github.  Again, talk to the developer and possibly use `--reclone`.

_NOTE_: This may succeed but you still may be in trouble when:
* There are local commits which can be automatically merged with the github contents.  This may seem OK but consider doing the same as in the previous cases.
#### Re-clone **ALL** the repositories
```bash
sudo last-tool --nodeps enforce last-software --reclone
```
This will (according to the configuration file):
* Remove **ALL** the directories in `~ocs/LAST`
* Clone **ALL** the repositories.
* In each repository, checkout the specified branch or tag

#### Re-clone only the AstroPack
```bash
sudo last-tool --nodeps enforce last-software --reclone --repo AstroPack
```
This will:
* remove the contents of `~ocs/LAST/AstroPack`
* clone `https://github.com/EranOfek/AstroPack.git` into `~ocs/LAST/AstroPack`
* check out the `dev1` branch

## Matlab

## Network
This section maintains a **_LAST_** machine's network configuration.

### Required sections
* None

### Configuration file
[MACmap](https://github.com/blumzi/LAST_tools/wiki/configfiles#macmap)

### Details
We chose to use a static network definition scheme, i.e. each **_LAST_** machine has its own configuration.  The alternative would have been to use a DHCP service.  We may still go that way, but not just yet.

There are quite a number of ways for configuring the network on an Ubuntu 20.04 LTS machine, such as `netplan`, `NetworkManager`, etc.

We chose to use `netplan`.  It is configured by a _YAML_ file (in our case `/etc/netplan/99_last_network.yaml`).  Here's how it looks on the machine last03e:
```bash
network:
  version: 2
  renderer: networkd
    ethernets:
      enp67s0:
        dhcp4: false
        addresses:
         - 10.x.y.5/24
        gateway4: 10.x.y.254
        nameservers:
            addresses: [a.b.c.d, x.y.z.u]
            search: [wisdom.weizmann.ac.il, wismain.weizmann.ac.il, weizmann.ac.il]
```
Basically it says:
* We'll use `networkd` as the renderer of this network configuration
* We only configure the interface `enp67s0`, because that's the only one a **_LAST_** machine has.
* We don't use DHCP
* We apply one IPv4 address to the interface (derived from the MAC address and the MACmap).  The netmask is always /24.
* The gateway is derived from the IP adress netpart and the hostpart 254 (that's the way we do things round here :-)
* The name servers (DNS) and name search extensions are standard for the Weizmann Institute
When we use `last-tool enforce network`

Whenever we run `last-tool enforce network`:
* The _YAML_ file is created based on the MACmap configuration
* `netplan` is called to enforce it (`netplan apply`)

Checking the network is a bit more elaborate.  Besides checking that the expected IPv4 address is configured on the Ethernet, it will also check reachability of a set of network assest we need for the regular **_LAST_** operations.  Here's what it may look like:

```bash
sudo last-tool check network
```
We get:
```bash
[SECT] Network
[ OK ] Interface enp67s0 is properly configured
[ OK ] Interface "enp67s0" is UP
[ OK ] last-network: Can ping "last0".
[ OK ] WIS-network:  Succeeded reaching the weizmann.ac.il network (got the http://euler1.weizmann.ac.il/catsHTM page)
[ OK ] Internet:     Succeeded reaching the Internet (got the http://google.com page)
[ OK ] last0 is reachable (ping)
[ OK ] last01e is reachable (ping)
[ OK ] last01w is reachable (ping)
[ OK ] last02e is reachable (ping)
[ OK ] last02w is reachable (ping)
[ OK ] last06e is reachable (ping)
[FAIL] last06w is NOT reachable (ping)
[ OK ] last08e is reachable (ping)
[ OK ] last08w is reachable (ping)
[ OK ] pswitch01e is reachable (wget st0.xml)
[ OK ] pswitch01w is reachable (wget st0.xml)
[ OK ] pswitch02e is reachable (wget st0.xml)
[ OK ] pswitch02w is reachable (wget st0.xml)
[FAIL] pswitch06e is NOT reachable (wget st0.xml)
[FAIL] pswitch06w is NOT reachable (wget st0.xml)
[ OK ] pswitch08e is reachable (wget st0.xml)
[ OK ] pswitch08w is reachable (wget st0.xml)
```
The bits in parantheses show what was actually tried.

There may be quite a few reasons why things may FAIL:
* The asset is down
* The network to Neot Smadar may be dead
* The remote web server may be down
* Bad luck :-)

## Postgres
We use the postgres DBMS (DataBase Management System) to store **_LAST_** stuff.  It is installed and runs only on `last0`.  Any of the other **_LAST_** machines that wants to store/retrieve anything to/from the database can do this via the network interface.

## Profile

## Ssh
Makes ssh work as expected on a **_LAST_** machine.

### Required sections
* [user](#user)
* [hostname](#hostname)
* [ubuntu-packages](#ubuntu-packages) (because the ssh-server is not installed by default)

### Policy
We need `ssh` to:
* Work password-less between machines (specifically, the OCS messenger won't work otherwise).
* Not ask any questions (like for unknown hosts)

### Details
There are a few aspects:
#### Client-side configuration
We configure the client (in `/etc/ssh/ssh_config`) to give up connections if the server does not reply within one minute (4 attempts at 15 seconds intervals).

_NOTE_:
  Scripts that don't want to wait one minute if the other side is dead may want to use the `timeout` tool.

#### Keys
When using `last-tool enforce ssh`
* The pre-defined SSH public keys are installed on the machine and added to the `authorized-keys` file.  This ensures password-less access between the **_LAST_** machines.
* We use `ssh-keyscan` to update the `known-hosts` file

## Time
Ensures the time is synchronized on all the **_LAST_** machines.
### Required sections
* [network](#network)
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
### Required sections
* [apt](#apt)
### Policy
Makes sure **_ALL_** the Ubuntu packages needed for an operational **_LAST_** installation are installed
### Configuration file
[ubuntu-packages](https://github.com/blumzi/LAST_tools/wiki/configfiles#ubuntu-packages)
### Details
This _section_ uses `apt` to check or install the packages listed in the configuration files.

The packages are installed _one-by-one_ in order to isolate failures.  If they we installed _all-at-once_ we would have an _all-or-nothing_ situation, failing to install one of them would fail the whole transaction.

## User
