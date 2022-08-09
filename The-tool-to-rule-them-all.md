# Abstract

`Last-tool` is a bundle of utilities meant to facilitate the installation and continuous maintenance of a **LAST** machine.

The main utility in the bundle is `last-tool`, but there are some additional special-purpose tools that come with the bundle.


# Theory of operation

`last-tool` tries to "_do the right thing_".  This may sound presumptious, but it's a best-effort :-)

* The workload is split into a series of _sections_.
* Each _section_ has a pre-defined _policy_.
* `last-tool` can either **show**, **check** or **enforce** the _policies_ of either all or just for a specified list of _sections_.
* The _sections_ are inter-dependant.  For example, one can only enforce the policy for the **last-software** section if and only if:
  1. The network works (the **network** _section_ was enforced).
  2. The _git_ package is installed (the **ubuntu-packages** _section_ was enforced).
  3. This, in turn, works only if _apt_ works (the **apt** _section_ has been enforced)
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

# Where does `last-tool` get the information it needs
## Containers
## Configuration files

# What next?
## The various `last-tool` [sections](sections) in detail.
## Other [tools](tools) in the bundle.
## [Tips and tricks](tips_and_tricks)
## [Packaging](packaging), delivery and installation.
## What [version](versioning) is installed on this machine?
## `last-tool` source code organization
## What does the [future](future) hold?