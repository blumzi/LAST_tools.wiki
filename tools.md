# Additional tools

The tools delivered by the `last-tool` Debian package are linked to `/usr/local/bin`, so they're in everybody's PATH. As a rule, all their names start with **`last-`**, so it is quite easy to know who they are.

To get a list just type:

```bash
ocs@last0:~$ last-<TAB><TAB>
```
and you get:
```
last-fetch-from-github  last-lights  last-matlab  last-pswitch  last-tool  last-watch-fits
```

Let's talk about them one-by-one!

## The github fetcher [(source)](https://github.com/blumzi/LAST_tools/blob/main/bin/last-fetch-from-github)
This is a stand-alone tool, i.e. it has it's own help, you're welcome to try it :-)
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

## The light bringer [(source)](https://github.com/blumzi/LAST_tools/blob/main/bin/last-lights)
## Our very own MATLAB wrapper [(source)](https://github.com/blumzi/LAST_tools/blob/main/bin/last-matlab)
## The power switch ruler [(source)](https://github.com/blumzi/LAST_tools/blob/main/bin/last-pswitch)
## Just bring on those `FITS` [(source)](https://github.com/blumzi/LAST_tools/blob/main/bin/last-watch-fits)