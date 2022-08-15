# The allmighty configuration files
As any other respectable subsystem, `last-tool` has some files that configure its _sections_.  The files are delivered by the `last-tool` Debian package into the `/usr/local/share/last-tool/files` directory.  Most `last-tool` sections use one specific file, some use a few.

Whenever any of the files is changed the `last-tool` Debian package needs to be made, copied to the LAST machines and updated.

## `MACmap`
The LAST machines (and power switches) have one single Ethernet interface each.  This allows a one-to-one relationship between the actual machine and its Ethernet MAC address. From this relationship we can uniquely derive:
* The machine's host name and optional list of aliases (`last-tool enforce hostname`)
* The machine's IP address for its single network interface (`last-tool enforce network`)
* Other MAC-based stuff (e.g. Matlab licenses) (`last-tool enforce matlab`)

For security reasons we will not show the real contents of our MACmap, but it basically goes like this:
```
#
# This file maps MACs to IP addresses and host names. It is used
# to generate /etc/hosts (and other) files on the LAST computers.
#
# Empty lines are ignored and '#'s start comments. Each line
# consists of three white-space separated fields:
# MAC IP-address hostname(s)
#

# Power switches:
a1:b1:c1:d1:e1:f1	10.x.y.z1	pswitch01e SWITCH1 pswitch1
a2:b2:c2:d2:e2:f2	10.x.y.z2	pswitch01w SWITCH2 pswitch2
...

# Computers:
a3:b3:c3:d3:e3:f3       10.x1.y1.1      last01e	last1
a4:b4:c4:d4:e4:f4	10.x1.y1.2	last01w	last2
...
B4:2E:99:A8:6B:C6       10.x1.y1.25     last0

#	Controllers
a5:b5:c5:d5:e5:f5	10.x1.y1.101	roofcontrol roof

```
### Caveats
* We add LAST machines at odd times, basically as we add mounts.  Each time a machine is added the MACmap **MUST** be updated and diseminated to all the existing machines (i.e. the last-tool Debian package **MUST** be re-made and updated on all the LAST machines
* The MAC addresses **MUST** be exact, otherwise lots of **^%$%&%$** happens.

## `git-repos`
This file is used by `last-tool enforce last-software`.  It looks like this:
```
#
# This is the master list of the LAST software repositories on Github.  Each line
#  MUST have four space-separated fields:
#
#   <repo-name> <repo-url> <checkout-info> <repo-token-name>
#
# The checkout-info column is a comma-separated list of:
#  branch:<branch-name>
#  tag:<tag-name>
# or
#  the keyword "none"
#
# Token names:
#   "Development"
#   "DiChecco"
#
# Caveat:
#   The fields MUST NOT contain spaces or tabs
#

# Name                              URL                                                                 Checkout-Info          Token-name
AstroPack                           https://github.com/EranOfek/AstroPack.git                           branch:dev1            Development
LAST/LAST_iOptronCEM120             https://github.com/EastEriq/LAST_iOptronCEM120.git                  branch:mastrolindo     Development
LAST/LAST_tinycontrolIPpowerSocket  https://github.com/EastEriq/LAST_tinycontrolIPpowerSocket.git       branch:master          Development
LAST/LAST_ZWOASICamera              https://github.com/EastEriq/LAST_ZWOASICamera.git                   branch:mastrolindo     Development
LAST/LAST_CelestronFocusMotor       https://github.com/EastEriq/LAST_CelestronFocusMotor.git            branch:mastrolindo     Development
LAST/LAST_USBserial                 https://github.com/EastEriq/LAST_USBserial.git                      branch:master          Development
LAST/LAST_QHYccd                    https://github.com/EastEriq/LAST_QHYccd.git                         branch:mastrolindo     Development
LAST/LAST_XerxesMount               https://github.com/EastEriq/LAST_XerxesMount.git                    branch:mastrolindo     Development
LAST/LAST_OCS                       https://github.com/PolishookDavid/LAST_OCS.git                      branch:mastrolindo     Development
LAST/LAST_Messaging                 https://github.com/EastEriq/LAST_Messaging.git                      branch:main            Development
LAST/LAST_EnvironmentArduinoSensors https://github.com/EastEriq/LAST_EnvironmentArduinoSensors.git      branch:master          DiChecco
LAST/LAST_MountArduinoSensors       https://github.com/EastEriq/LAST_MountArduinoSensors.git            branch:master          DiChecco
LAST/LAST_AtikCamera                https://github.com/EastEriq/LAST_AtikCamera.git                     branch:main            DiChecco
LAST/LAST_config                    https://github.com/EranOfek/LAST_config.git                         branch:mastrolindo     Development
LAST/LAST_Handle                    https://github.com/EastEriq/LAST_Handle.git                         branch:mastrolindo     Development
LAST/LAST_EnclosureControl          https://github.com/EastEriq/LAST_EnclosureControl                   branch:main            DiChecco
LAST/LAST_tools                     https://github.com/blumzi/LAST_tools                                branch:main            Development
```
The file needs to be updated whenever:
* A repository is added or removed
* The checkout information (branch and/or tag) are changed
* The github access token name changes

The changes are picked up by the following runs of `last-tool enforce last-software`.

## `git-tokens`
Is a well kept secret, available on a need-to-know basis, and you don't need to know.  Shuffle off!

## ubuntu-packages
A list of all the Ubuntu 20.04 packages needed by an operational LAST installation.  Blank lines and comments are ignored.

The current contents can be seen [here](https://github.com/blumzi/LAST_tools/blob/main/files/ubuntu-packages).
