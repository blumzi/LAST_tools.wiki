# Additional tools

The tools delivered by the `last-tool` Debian package are linked to `/usr/local/bin`, so they're in everybody's PATH. As a rule, all their names start with **`last-`**, so it is quite easy to know who they are.

To get a list just type:

```bash
ocs@last0:~$ last-<TAB><TAB>
```
and you get:
```
last-askpass            last-ds9                last-hosts              last-matlab-R2022a      last-tool
last-asocs              last-ds9-feeder         last-lights             last-backup
last-asroot             last-fetch-from-github  last-matlab             last-pswitch
```

Let's talk about them one-by-one!

## last-fetch-from-github
This is a stand-alone [tool](https://github.com/blumzi/LAST_tools/blob/main/bin/last-fetch-from-github), i.e. it has it's own help, you're welcome to try it :-)
```bash
ocs@last0:~$ last-fetch-from-github -h
```
Output:
```
    This tool clones (or pulls) the LAST software from github.

    Usage: last-fetch-from-github [[-r|--repo <repo>] ...] [-R|--reclone] [-d|--dir dir] [-c|--check] [-t|--token-file dir]
           last-fetch-from-github --help

     -c|--check:         check only, don't enforce
     -d|--dir <dir>:     fetch into the specified dir (default: current directory)
     -t|--token-file:    specify a file containing the github tokens (default: /usr/local/share/last-tool/files/github-tokens)
     -h|--help:          show this help
     -r|--repo <repo>:   specify repositories (default: all repositories)
     -R|--reclone:       discard local changes and re-clone the selected repositories (default: all) - DANGEROUS!!!

     NOTE: This tool must be run as ocs

     The following directories will contain the respective repo contents:

       /home/ocs/matlab/AstroPack                           https://github.com/EranOfek/AstroPack.git
       /home/ocs/matlab/LAST/LAST_AtikCamera                https://github.com/EastEriq/LAST_AtikCamera.git
       /home/ocs/matlab/LAST/LAST_CelestronFocusMotor       https://github.com/EastEriq/LAST_CelestronFocusMotor.git
       /home/ocs/matlab/LAST/LAST_config                    https://github.com/EranOfek/LAST_config.git
       /home/ocs/matlab/LAST/LAST_EnclosureControl          https://github.com/EastEriq/LAST_EnclosureControl
       /home/ocs/matlab/LAST/LAST_EnvironmentArduinoSensors https://github.com/EastEriq/LAST_EnvironmentArduinoSensors.git
       /home/ocs/matlab/LAST/LAST_Handle                    https://github.com/EastEriq/LAST_Handle.git
       /home/ocs/matlab/LAST/LAST_iOptronCEM120             https://github.com/EastEriq/LAST_iOptronCEM120.git
       /home/ocs/matlab/LAST/LAST_Messaging                 https://github.com/EastEriq/LAST_Messaging.git
       /home/ocs/matlab/LAST/LAST_MountArduinoSensors       https://github.com/EastEriq/LAST_MountArduinoSensors.git
       /home/ocs/matlab/LAST/LAST_OCS                       https://github.com/PolishookDavid/LAST_OCS.git
       /home/ocs/matlab/LAST/LAST_QHYccd                    https://github.com/EastEriq/LAST_QHYccd.git
       /home/ocs/matlab/LAST/LAST_tinycontrolIPpowerSocket  https://github.com/EastEriq/LAST_tinycontrolIPpowerSocket.git
       /home/ocs/matlab/LAST/LAST_tools                     https://github.com/blumzi/LAST_tools
       /home/ocs/matlab/LAST/LAST_USBserial                 https://github.com/EastEriq/LAST_USBserial.git
       /home/ocs/matlab/LAST/LAST_XerxesMount               https://github.com/EastEriq/LAST_XerxesMount.git
       /home/ocs/matlab/LAST/LAST_ZWOASICamera              https://github.com/EastEriq/LAST_ZWOASICamera.git
```

This tool is what `last-tool` actually uses when you **check** or **enforce** the _last-software_ section, with, for example:
```
last-tool --nodeps enforce last-software
```

Why is it a separate tool?
* Because it is very large and deserves its own executable :-)
* It needs to be run as _ocs_ (and not _root_, like `last-tool` usually does)

The tool uses the [github-repos](https://github.com/blumzi/LAST_tools/blob/main/files/github-repos) and [github-tokens](https://github.com/blumzi/LAST_tools/blob/main/files/you-wish-dont-you) files.

## last-lights
At the Neot Smadar observatory we currently have three lights which can be turned on/off via the power-switches. This [tool](https://github.com/blumzi/LAST_tools/blob/main/bin/last-lights) can either show the current status or turn the lights ON/OFF.  This is the help:
```bash
ocs@last0:~$ last-lights -h
```
Output:
```
    At the LAST observatory (Neot Smadar) we have some lights controlled by 
     remote controlled power switches.

    This tool controls the power switches and lets the user:
     - Get the status of the sockets where the lights are connected
     - Turn ON/OFF the lights, either all at once or just the specified list.

    Usage:
        last-lights <power-switch-name>
            - Gets the current status of the light hooked to the specified power-switch

        last-lights on|off|toggle [[<power-switch-name>] ... ]
            - Turn ON, OFF or TOGGLE either ALL the lights (when no power-swithces are specified)
               or just on the power-switches specified as arguments.

    Notes:
        - Power switches may be addressed either by their hostname or ip-address.
        - Valid <switch-name>s: pswitch02w, 02w, 2w, 11e, 05W, etc.
```

So, to see the status of all the lights, use:
```bash
ocs@last0:~$ last-lights
```
You get something like this:
```
pswitch08w socket2=off # light
pswitch02e socket6=off # LightMid
pswitch02w socket1=off # projecto
```

To turn ON the lights on pswitch02e:
```bash
ocs@last0:~$ last-lights on 02e
```
To turn all lights off:
```bash
ocs@last0:~$ last-lights off
```
To toggle the lights on pswitch02e and pswitch08w:
```bash
ocs@last0:~$ last-lights toggle 02e 08w
```

## last-matlab
This [tool](https://github.com/blumzi/LAST_tools/blob/main/bin/last-matlab) is a wrapper around the regular `matlab` application.  It currently only slightly alters the environment before running `matlab`.  In the future we may want to tweak `matlab`'s arguments as well.

The help message shows the difference between the original and the altered environments, like so:
```bash
ocs@last0:~$ last-matlab --help
```
Output:
```
        
    Runs matlab (in the current directory) with some OCS-specific environment settings.

        10,11c10,11
        < LANG=en_IL
        < https_proxy=http://bcproxy.weizmann.ac.il:8080
        ---
        > LANG=en_US
        > https_proxy=
        21c21
        < http_proxy=http://bcproxy.weizmann.ac.il:8080
        ---
        > http_proxy=

    Usage:

        last-matlab [[arg] ...]
```
## last-pswitch
This [tool](https://github.com/blumzi/LAST_tools/blob/main/bin/last-pswitch) talks to the remotely controlled power switches, of which we have two per LAST mount.

This is the help message:
```bash
ocs@last0:~$ last-pswitch --help
```
You get:
```
    The LAST project uses specific (6-socket) IP power switches, with specific devices
     plugged into pre-defined sockets, reflected in the sockets' names.

    Usage:
        last-pswitch <switch-name> [<socket-name> ...]
            - Gets the values of the named socket(s) (default: all sockets)

        last-pswitch <switch-name> [<socket-name> ...] on|off|toggle
            - Turns ON, turns OFF or toggles the specified socket(s)

    Notes:
        - Power switches may be addressed either by their hostname or ip-address.
        - Valid <switch-name>s: pswitch02w, 02w, 2w, 11e, 05W, etc.
        - To get a list of the socket names on a specific switch use:

            $ last-pswitch <switch-name> [show]
```

`last-pswitch` can _read_, _set_ or _toggle_ the state of specific sockets on any given power switch.  When showing the current state, `last-pswitch` gets the socket labels (if any were defined using the switch's web interface).

To get the current status of pswitch08w:
```bash
ocs@last0:~$ last-pswitch 08w
```
Output:
```
socket1=on      # Out0
socket2=off     # light
socket3=on      # last08w
socket4=on      # last08e
socket5=off     # cam SW
socket6=off     # cam NW
```

To toggle the power to socket6 of pswitch08w (cam NW):
```bash
ocs@last0:~$ last-pswitch 08w socket6 toggle
```

To turn off the power to the computer on socket4 (last08e):
```bash
ocs@last0:~$ last-pswitch 08w socket4 off
```

## last-ds9
[This](https://github.com/blumzi/LAST_tools/blob/main/bin/last-ds9) tool opens ``ds9`` viewers for the four cameras on the current mount (two on the current machine and two on the peer machine).

As soon as an image is added to the ``new`` imaging area of a camera, the [``last-ds9-feeder``](services#last-ds9-feeder) service will render it on the respective ``ds9`` viewer.  If the viewer is not open, the image will not be displayed.

## last-backup

This tool backs-up source directories onto a backup area at the Weizmann Institute.

Intended use:
* Manually when we need to backup something
* Automatically via the [``last-products-watcher``](services#last-rsync-watcher) service
* Periodically, the `ocs` user's crontab calls `last-backup --remove` daily.  This is the **daily sweep**.

**LAST** visits:
* Directories under `/<hostname>/data[12]` containing products of the **LAST** pipeline.
* A successful **LAST** pipeline run creates a `.status` file with a `ready-for-transfer` line (including a time stamp).
* As soon as the `ready-for-transfer` line is written to the `.status` file, the visit becomes a backup candidate.  The `last-products-watcher` service catches this event and initiates a `last-backup` of the visit.
* A successful `last-backup` adds a `transfered` line to the `.status` file.
* The **daily sweep** backs up visits that were not already `transfered` (missed by the `last-products-watcher` or simply failed for any reason)

Usage:
```
ocs@last12w:~$ last-backup --help

    Usage: last-backup [flags] -s|--source|-f|--from <source-directory> [ -t|--to|--target [<user@host>:]<target-directory> ]

    Either one or more <source-directories> may be specified with --source.
    If no <source-directories> were specified, all the directories named */proc/* under /last01e/data[12] will
     be considered

    Every <source-directory> will be recursivelly synchronized with the <target-directory>.
    Both source and target may reside on the current machine.

    This utility:
    - Uses an rsync 'dry-run' to get the list of files that differ between the source and the target directories (the workload).
    - Splits the workload into chunks (maximum as many as the number of parallel processes)
    - Starts the relevant number of rsync processes, one-per-chunk
    - Waits for all the rsync processes to end.

    Exclusion pattern:
        --exclude '*/raw' --exclude '*_sci_proc_Image_*' --exclude '*_sci_proc_Mask_*' --exclude '*_sci_proc_PSF_*'

    Flags:
     -h|--help        - Show usage and exit

     Source/destination:
     -s|--source      - Specifies a source-directory (may be repeated)
     -f|--from        - Same as -s|--source
     -t|--to|--target - Specifies the target-directory (default: last@marvin.weizmann.ac.il:/BIGDATA/last/data/temp)
     -F|--full        - Full backup, exclude only */raw (ignores the exclusion pattern)

    Resources:
     -j|--jobs N      - Run upto N jobs (default: 1) in parallel
     -p|--processes   - Specifies the number of processes to use per job (default: 1)
     -x|--extra       - Specifies additional arguments to rsync (e.g. --exclude=...)
     -a|--age         - Specifies the aging period in hours (default: 36)

     -r|--remove      - Remove source directory if it has been:
                        - successfully transfered
                        - ready-for-transfer for more than 36 hours

    Status:
     -S|--status      - Show current status
     -R|--running     - Show running backup processes
     -v|--verbose     - Bee more talkative (can be repeated to increase verbosity)

    Cruelty:
     -k|--kill        - Kills all existing last-backup processes

```

* If not specified, the default target area is used (see `-t|--to`).
* One or more backup candidates may be specified (see `-s|--source` or `-f|--from` in the usage above.  If none are specified `last-backup` will search the local storage for **LAST** visits as candidates for backup and/or removal (if `-r|--remove` was specified)
* The resulting list of candidates is classified into
  * backup candidates - **LAST** visits that are `ready-for-transfer` but not `transfered`
  * removal candidates - **LAST** visits that 
    * are marked as `transfered`
    * verify as the same against the backup area 
    * have been `ready-for-transfer` for more than the aging period

A `job` is created for each backup candidate:
* The workload is deduced via an ``rsync`` _dry-run_ (gets a list of the files that differ from the backup area)
* The workload is split into as many chunks as the number of processes to be used (see `-p|--processes`, default: `1`)
* The processes are executed in parallel
* The full details of the command that has been used, its statistics and exit status can be found on the backup area, in a `.info-...` directory.

Up to as many `jobs` as specified with `-j|--jobs` (default: `1`) are run in parallel

The `last-backup` tool waits for all the `jobs` to end

## last-requeue-failed

When the **LAST** pipeline fails to process a file, it moves it from the per-camera `new/` directory into a sibling `failed/` directory (both live directly under `archive/LAST.01.NN.CC/`, alongside `raw/`, `proc/`, etc.) instead of leaving it for re-processing. `last-requeue-failed` moves files back from `failed/` into `new/`, filtered by a reference-time threshold, so the pipeline picks them up again.

Intended use:
* Manually, after fixing whatever caused a batch of pipeline failures, to requeue the affected files for reprocessing.
* Runs locally on whichever **LAST** machine holds the data — it does not ssh out to other hosts.
* Can target one or more cameras (numbered 1-4, the last field of a `LAST.01.NN.CC` tag). A requested camera not physically present on the current host is skipped with a warning, not an error — so the same invocation can be used uniformly across `e` and `w` hosts.

Usage:
```
ocs@last05e:~$ last-requeue-failed --help

Usage: last-requeue-failed --newer<XY> TIMESPEC -c CAMERAS [-n] [-l LOGFILE] [-h]

  Moves files from failed/ into new/, within the archive directory of each
  requested camera on this host, for files whose reference time is newer
  than TIMESPEC. Only files directly inside failed/ are considered (no
  recursion). A file already present in new/ under the same name is left
  in failed/ untouched (never overwritten).

  --newerat TIMESPEC   file's access time is newer than TIMESPEC
  --newerBt TIMESPEC   file's birth time is newer than TIMESPEC
  --newerct TIMESPEC   file's inode change time is newer than TIMESPEC
  --newermt TIMESPEC   file's modification time is newer than TIMESPEC
                       (exactly one of the above is required; TIMESPEC is
                       passed straight to find(1), so anything find/date
                       accepts works, e.g. "2 days ago", "2026-07-15 14:00".
                       This host's clock is UTC.)

  -c, --cameras LIST   comma-separated camera numbers to process, each in
                       {1,2,3,4} (the last field of a LAST.01.NN.CC tag).
                       A camera not physically present on this host is
                       skipped with a warning, not an error.
  -n, --dry-run        show what would be moved; move nothing
  -l, --log FILE       log file (default: /tmp/last-requeue-failed_<timestamp>_<pid>.log)
  -h, --help           show this help message

Examples:
  # Preview only: what would move for cameras 1 and 2, modified in the last 2 days
  last-requeue-failed --newermt '2 days ago' -c 1,2 -n

  # Actually requeue camera 1's files modified in the last 2 days
  last-requeue-failed --newermt '2 days ago' -c 1

  # All four cameras, using an absolute UTC cutoff (e.g. since a known outage start)
  last-requeue-failed --newermt '2026-07-18 20:00:00' -c 1,2,3,4

  # Use inode change time instead of modification time
  last-requeue-failed --newerct '6 hours ago' -c 3

  # Custom log file instead of the default /tmp location
  last-requeue-failed --newermt '1 day ago' -c 2,4 -l /var/log/last-requeue-failed_manual.log
```

* `--newerXY` mirrors `find`(1)'s own `-newerXY` predicate (`X` = access/Birth/change/modify, `Y` = literal time), so it inherits `find`'s date parsing rather than reimplementing it — anything `find`/`date` accepts works, including relative strings like `"2 days ago"`.
* Only files directly inside `failed/` are considered (no recursion into subdirectories).
* A file already present under the same name in `new/` is left untouched in `failed/` (never overwritten) and logged as a skipped collision.
* Since `failed/` and `new/` are siblings on the same filesystem, moving a file is a fast local rename, not a copy.
* Guarded by a single-instance lock (`/var/lock/last-requeue-failed.lock`) so overlapping runs don't race.
* Not (yet) part of the `last-tool` Debian package — it's installed ad hoc via `last-asroot` (see [Distribution](distributing-last-tool)). Source: [`bin/last-requeue-failed`](https://github.com/blumzi/LAST_tools/blob/main/bin/last-requeue-failed).

# ``last-hosts``
Produces a list of the **LAST** hosts.

Usage:
```bash
ocs@last12w:~$ last-hosts --help

    Usage: last-hosts [-h|--help] [-d|--deployed] [-l|--lab] [-s|--stored] [-a|--all]

    Produces a list of the currently installed (not necessarily running) machines.
    -h|--help:     Shows this help and exits
    -d|--deployed: Lists only the LAST machines that are known as deployed (default)
    -l|--lab:      Lists only the LAST machines in the lab
    -s|--stored:   Lists only the LAST machines in storage
    -a|--all:      List all LAST machines
```

Example:
```bash
ocs@last12w:~$ last-hosts --deployed
last0 last01e last01w last02e last02w last03e last03w last04e last04w last05e last05w last06e last06w last08e last08w last10e last10w
```
Useful for:
* Knowing what's currently deployed.
* Looping over a list of machines

# ``last-asocs``
Usage:
```bash
ocs@last12w:~$ last-asocs --help

  Usage: last-asocs [-t|--timeout seconds] [[-H|--host <host>] ...] -c|--cmd command

  Runs the specified command as ocs
   on the specified hosts (default: last0,last01e,last01w,last02e,last02w,last03e,last03w,last04e,last04w,last05e,last05w,last06e,last06w,last08e,last08w,last10e,last10w)
```

Loops over a list of **LAST** hosts and runs the specified command on each of them (in the specified order).

If no hosts are specified, the list produced by the command ``last-hosts --deployed`` is used.

A subset of the **LAST** machines can be specified with one or more ``--host`` flags, as in:
```bash
ocs@last12w:~$ last-asocs --host last0 --host last01e --cmd uptime
[INFO] >>> on last0
 11:59:46 up 1 day, 19:42,  5 users,  load average: 0.27, 0.46, 0.60
[INFO] >>> on last01e
 11:59:47 up 4 days, 16:27,  2 users,  load average: 2.41, 2.27, 1.97
```

If the command contains more than one word, the argument should be quoted (_remember_: single quotes prevent expansion of file names and variables, while double quotes allow them, see ``man bash``).

The default timeout is 2 seconds (to quickly skip over downed machines).  A different value can be specified with the ``--timeout`` parameter.

Example:
```bash
ocs@last12w:~$ last-asocs --host last10e --cmd 'ps aux | grep -i last- | grep -v grep'
ocs      1485639  0.0  0.0   9764  2488 ?        Ss   Mar21   0:00 /bin/bash /usr/local/share/last-tool/bin/last-ds9-feeder start
ocs      1485700  0.0  0.0  10280  2856 ?        S    Mar21   0:00 /bin/bash /usr/local/share/last-tool/bin/last-ds9-feeder start
ocs      1485717  0.0  0.0  10280  2856 ?        S    Mar21   0:00 /bin/bash /usr/local/share/last-tool/bin/last-ds9-feeder start
ocs      1485722  0.0  0.0   9764  1440 ?        S    Mar21   0:00 /bin/bash /usr/local/share/last-tool/bin/last-ds9-feeder start
ocs      1485730  0.0  0.0   9764  1440 ?        S    Mar21   0:00 /bin/bash /usr/local/share/last-tool/bin/last-ds9-feeder start
ocs      2666993  0.0  0.0   9768  3916 pts/11   S    06:21   0:00 /bin/bash /usr/local/bin/last-matlab
```
# ``last-asroot``
Usage:
```bash
ocs@last12w:~$ last-asroot --help

  Usage: last-asroot [-t|--timeout seconds] [[-H|--host <host>] ...] -c|--cmd command

  Runs the specified command as root
   on the specified hosts (default: last0,last01e,last01w,last02e,last02w,last03e,last03w,last04e,last04w,last05e,last05w,last06e,last06w,last08e,last08w,last10e,last10w)
```

Exactly the same as [``last-asocs``](tools#last-asocs) but runs the command as the user ``root`` (superuser, **BEWARE**)