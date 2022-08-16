# Abstract

`Last-tool` is a bundle of utilities meant to facilitate the installation and continuous maintenance of a **LAST** machine.

The main utility in the bundle is `last-tool`, but there are some additional special-purpose [tools](tools) that come with the bundle.


# Theory of operation

`last-tool` tries to "_do the right thing_".  This may sound presumptious, but it's a best-effort :-)

* The workload is split into a series of _sections_.
* Each _section_ has a pre-defined _policy_.
* `last-tool` can either **show**, **check** or **enforce** the _policies_ of either all or just for a specified list of _sections_.
* The _sections_ are inter-dependant.  For example, one can only enforce the policy for the **last-software** section if and only if:
  1. The network works (the [network](sections#network) _section_ was enforced).
  2. The _git_ package is installed (the [ubuntu-packages](sections#ubuntu-packages) _section_ was enforced).
  3. This, in turn, works only if _apt_ works (the [apt](sections#apt) _section_ has been enforced)
* If we're sure we can disregard the inter-dependencies (e.g. we're sure that they have already been enforced before), we can run `last-tool` with the `--nodeps` (or `-n`) flag, to make things happen faster.

The following command will show all the currently defined sections and their dependencies:

```bash
root@last06w:/home/ocs# last-tool list-sections
```
Output:
```
[INFO]    Section              Description                                                      Requires
[INFO]    -------              -----------                                                      --------
[INFO]    apt                  Configures Apt                                                   network
[INFO]    bios                 Manages the machine's BIOS settings                              
[INFO]    catalogs             Handles the LAST catalogs                                        filesystems network
[INFO]    filesystems          Manages the exporting/mounting of filesystems                    network ubuntu-packages
[INFO]    hostname             Manages stuff related to the machine's host name                 
[INFO]    last-software        Manages our own LAST software                                    user ubuntu-packages
[INFO]    matlab               Manages the MATLAB installation                                  user apt last-software
[INFO]    network              Configures the LAST network                                      
[INFO]    postgres             Maintains PostgreSQL on last0                                    network
[INFO]    profile              Manages profile files                                            
[INFO]    ssh                  Configures ssh client                                            user hostname ubuntu-packages
[INFO]    time                 Manages the LAST project time syncronization                     network
[INFO]    ubuntu-packages      Manages additional Ubuntu packages needed by LAST                apt
[INFO]    user                 Manages the "ocs" user  
```

# When do we use `last-tool`?
## Installation

We get our machines pre-installed with Ubuntu Linux, v20.04 from the vendor and the Weizmann IT department.
* We consider this as being the **_basic_** installation.
* We consider a fully operational machine as having an **_operational_** installation.

We use `last-tool` to bring the **_basic_** installation to an **_operational_** one.

## Maintenance
`last-tool` can also be used on a daily basis, in order to update the machine whenever:
* A new version of `last-tool` is available (e.g. one that also installs the database on last0)
* New last-software has been developed and we want to get the current machine up-to-date.

# Getting help

There is a main-level help and each _section_ can have it's own specific help.  At this point-in-time this is what you get:

```bash
root@last06w:/home/ocs# last-tool --help
```
Output:
```
[SECT] Global help

    The LAST installation policy is anything and everything that differentiates a LAST installation
     from a vanilla Ubuntu installation (network, packages, matlab, LAST software, etc.)

    This tool either checks or enforces the LAST installation policy.

    Usage: last-tool [[flag] ...] <mode> [[section] ...] 

     Flags:
     -h|--help:        show this help and exit
     -v|--version:     show version info and exit
     -q|--quiet:       be silent (default: verbose)
     -n|--nodeps:      don't do section dependencies (default: dependant sections will be added)
     -c|--container:   select a LAST container (default: first valid container in LAST_CONTAINER_PATH, currently "/last0/LAST-CONTAINER"))

     Running <mode>:
      One running <mode> must be selected from the following (no default):
        check:                Checks if the current machine complies with the LAST installation policy
        enforce:              Enforces the LAST installation policy upon the current machine
        show-env|env:         Shows some information about the available installation resources
        show-policy|policy:   Prints out the LAST policy for the seected section(s)
        list-sections:        Just list all the available sections

     Sections:
      The workload is split into (possibly inter-dependant) sections.
      - To get a list of the defined sections run:
          $ last-tool list-sections
      - To select a subset of all the defined sections, just list them as arguments
         after the running <mode> (default: run all the defined sections)


[SECT] last-software

    Usage:
        last-tool enforce|check|policy last-software -l|--list
            - lists the managed LAST software repositories

        last-tool enforce last-software [[-r|--repo <repo>] ...] [-R|--reclone]
            - clones or pulls the specified repos (default: all repos).
            - with --reclone, discards local changes and re-clones the repository(ies) - DANGEROUS

    Flags:
        -l|--list         - list the LAST software repos
        -r|--repo <repo>  - add <repo> to the selected list (default: all repos)
        -R|--reclone      - discard local changes and re-clone the (selected) repos - OUCH!


```

## How to figure out the output

When we run `last-tool` we get output either form `last-tool` itself or from other utilities that `last-tool` calls internally.

Lines produced by `last-tool` will _ALWAYS_ start with a bracketed qualifier.  In real-life the word within the brackets will be colored but, in solidarity with our color-challenged friends, they are brought here in black-and-white :-)
* `[ OK ]` - (green) A success line.  Something good has happened, and we're proud of it.
* `[INFO]` - (white) An FYI line.
* `[WARN]` - (yellow) A warning line. Something non-fatal happened, but we should be aware of it.
* `[FAIL]` - (red) A failure line.  Something failed miserably. `last-tool` will keep going in order to do all that can be done.
* `[SECT]` - (blue) Denotes the start of output for a new _section_.

Lines without a bracketed qualifier originate from utilities that `last-tool` runs.  As an example, when we run `last-tool --nodeps enforce last-software` we get the output from `git` as each repository is pulled.

# Where's all the stuff?
`last-tool` uses
* [Configuration files](#configuration_files)
* [Containers](#containers)
* [Repositories](#repositories) (`apt` and `github`)

## Configuration files
The static configuration information needed by `last-tool` resides in files under the `/usr/local/share/last-tool/files` directory.  They are part of the `last-tool` Debian package that gets installed on each LAST machine.

The idea is that files with a well known destination in the Linux file system reside under `root`.  Other, which are `last-tool` specific, reside in the upper directory (some re-organization needed).

Here they are (well, at least _were_, today :-)

```bash
ocs@last0:~$ tree /usr/local/share/last-tool/files
```
Output:
```
/usr/local/share/last-tool/files/
├── github-repos
├── github-tokens
├── info
├── last-pipeline.service
├── last.sh
├── last-syncer
├── MACmap
├── matlab-releases
│   └── R2020b
│       ├── file-installation-keys
│       └── licenses
│           ├── 18-c0-4d-82-1d-ff
│           ├── 18-c0-4d-82-1e-0b
│           ├── b4-2e-99-a8-6b-c6
│           ├── d8-5e-d3-03-d9-b5
│           ├── d8-5e-d3-03-d9-b6
│           ├── d8-5e-d3-03-d9-c7
│           ├── d8-5e-d3-03-d9-c9
│           ├── d8-5e-d3-03-dc-1a
│           ├── d8-5e-d3-04-14-d3
│           ├── d8-5e-d3-04-dc-0a
│           ├── d8-5e-d3-04-dc-21
│           ├── d8-5e-d3-04-dc-23
│           ├── d8-5e-d3-04-dc-31
│           ├── d8-5e-d3-04-dc-39
│           ├── d8-5e-d3-04-df-72
│           ├── d8-5e-d3-04-e0-e0
│           ├── d8-5e-d3-04-ed-ec
│           ├── d8-5e-d3-04-ed-ee
│           ├── d8-5e-d3-05-04-74
│           ├── d8-5e-d3-05-04-c9
│           ├── d8-5e-d3-05-0a-fc
│           └── d8-5e-d3-05-0b-41
├── root
│   ├── etc
│   │   ├── apt
│   │   │   └── sources.list.d
│   │   │       └── last-container.list
│   │   └── matlab
│   │       └── debconf
│   ├── home
│   │   └── ocs
│   └── usr
│       └── share
│           └── applications
│               ├── CME2.desktop
│               ├── google-chrome.desktop
│               └── matlab.desktop
└── ubuntu-packages
```

All the gorry details, for the [configuration](configfiles) aficionados.

## Containers
A `container` is a directory with a well defined contents.  It contains stuff that:
* Is needed by the LAST installation
* Cannot be directly reached on the Internet (e.g. via `apt` repositories).  Things like:
  * Software packages like _nomachine_ and the _QHY_ SDK.
  * The _WINE_ **_C:_** contents.
* Is too bulky to be delivered within the `last-tool` Debian package.  Most prominently, the Astronomical catalogs.

`last-tool` searches for containers along the path defined by the **`LAST_CONTAINER_PATH`** environment variable, so it can be set on a per-run fashion.

It works like this (see [lib/container.sh](https://github.com/blumzi/LAST_tools/blob/main/lib/container.sh)):
* The initial **`LAST_CONTAINER_PATH`** is taken from the environment
* If there is a disk with the pre-defined label **`LAST-CONTAINER`**, it is mounted and the mount point is _appended_ to **`LAST_CONTAINER_PATH`**.  This will automatically detect and use USB disk drives attached to the current machine.
* The default container resides in `/last0/data2/LAST-CONTAINER` on `last0`, and is auto-mounted to the other **LAST** machines in `/last0/LAST-CONTAINER`.  If it is available (i.e. last0 is up and the network and automount work :-), it is _appended_ to **`LAST_CONTAINER_PATH`**.
* Once the **`LAST_CONTAINER_PATH`** has been constructed, `last-tool` searches for what it needs along it (e.g. catalogs, MATLAB licenses, packages, etc.)

## Repositories

# What next?
* The various `last-tool` [sections](sections) in detail.
* Other [tools](tools) in the bundle.
* [Tips and tricks](tips_and_tricks)
* [Packaging](packaging), delivery and installation.
* What [version](versioning) is installed on this machine?
* `last-tool` source code organization
* What does the [future](future) hold?