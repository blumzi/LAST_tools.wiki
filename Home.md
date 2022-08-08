# Welcome to the **last-tool**  wiki!

`Last-tool` is a bundle of utilities meant to facilitate the installation and the continuous maintenance of a **LAST** machine.

The main utility in the bundle is `last-tool`, but there are some additional special-purpose tools that come with the bundle.


## Theory of operation

`last-tool` tries to "_do the right thing_".  This may sound presumptious, but it's a best-effort :-)

* The workload is split into a series of _sections_.
* Each _section_ has a pre-defined _policy_.
* `last-tool` can either **show**, **check** or **enforce** these _policies_.

## Getting help

There is a main-level help and each _section_ can have it's own specific help.  At this point-in-time this is what you get:

```bash
root@last06w:/home/ocs# last-tool --help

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