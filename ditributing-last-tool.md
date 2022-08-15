# Spreading the goodness
Sometimes `last-tool` needs to be updated and spread around to all the installed LAST machines.  This is how to do it.

## Changing the deliverable contents
These are the types of `last-tool` anticipated development activities
* Changing or adding _sections_
* Changing or adding sections
* Updating the configuration files
* Adding tools
* Other, unanticipated, activities

At this point-in-time all the `last-tool` files are ASCII text editables.

The changes may be made on any LAST machine, but `last0` has a few more tricks up its sleeve.

## Building the deliverable Debian package

In `~ocs/matlab/LAST/LAST_tool`:
* Run:
```bash
ocs@last0:~/matlab/LAST/LAST_tools$ make
```
You get:
```
/bin/rm -rf packaging
test -r files/github-tokens
mkdir -m 755 -p packaging/last-tool-1.0.0/usr/local/share/last-tool packaging/last-tool-1.0.0/usr/local/bin packaging/last-tool-1.0.0/etc/profile.d
tar cf - --exclude=LAST-CONTAINER ./bin ./lib ./files ./sections | (cd packaging/last-tool-1.0.0/usr/local/share/last-tool ; tar xf -)
chmod 755 packaging/last-tool-1.0.0/usr/local/share/last-tool/*	
ln -sf /usr/local/share/last-tool/bin/last-tool packaging/last-tool-1.0.0/usr/local/bin/last-tool
ln -sf /usr/local/share/last-tool/bin/last-matlab packaging/last-tool-1.0.0/usr/local/bin/last-matlab
ln -sf /usr/local/share/last-tool/bin/last-hosts packaging/last-tool-1.0.0/usr/local/bin/last-hosts
ln -sf /usr/local/share/last-tool/bin/last-pswitch packaging/last-tool-1.0.0/usr/local/bin/last-pswitch
ln -sf /usr/local/share/last-tool/bin/last-lights packaging/last-tool-1.0.0/usr/local/bin/last-lights
ln -sf /usr/local/share/last-tool/bin/last-watch-fits packaging/last-tool-1.0.0/usr/local/bin/last-watch-fits
ln -sf /usr/local/share/last-tool/bin/last-fetch-from-github packaging/last-tool-1.0.0/usr/local/bin/last-fetch-from-github
ln -sf /usr/local/share/last-tool/files/last.sh packaging/last-tool-1.0.0/etc/profile.d/last.sh
mkdir -m 755 packaging/last-tool-1.0.0/DEBIAN
install -m 644 debian/control packaging/last-tool-1.0.0/DEBIAN/control
install -m 644 debian/changelog packaging/last-tool-1.0.0/DEBIAN/changelog
install -m 755 debian/rules packaging/last-tool-1.0.0/DEBIAN/rules	
cd packaging; dpkg-deb --build last-tool-1.0.0
dpkg-deb: building package 'last-tool' in 'last-tool-1.0.0.deb'.
mv packaging/*.deb .
make clean
make[1]: Entering directory '/home/ocs/matlab/LAST/LAST_tools'
/bin/rm -rf packaging
make[1]: Leaving directory '/home/ocs/matlab/LAST/LAST_tools'
```


### _NOTE_
When this page was writen the list of LAST hosts was:
```bash
last-hosts
```
Output
```bash
last0 last01e last01w last02e last02w last08e last08w 10.23.3.12 10.23.3.13
```

## Copying the package to the LAST machines

Run:
```bash
for host in $(last-hosts); do timeout 2 scp last-tool-1.0.0.deb ${host}:/tmp; done
```
Output:
```bash
last-tool-1.0.0.deb                                                                      100%  151KB 132.3MB/s   00:00    
last-tool-1.0.0.deb                                                                      100%  151KB  55.7MB/s   00:00    
last-tool-1.0.0.deb                                                                      100%  151KB  59.3MB/s   00:00    
last-tool-1.0.0.deb                                                                      100%  151KB  10.6MB/s   00:00    
last-tool-1.0.0.deb                                                                      100%  151KB  59.5MB/s   00:00    
last-tool-1.0.0.deb                                                                      100%  151KB  55.8MB/s   00:00    
last-tool-1.0.0.deb                                                                      100%  151KB  55.4MB/s   00:00
```
This will copy the Debian package `last-tool-1.0.0.deb` to all the LAST machines that are currently alive.

## Re-installing the package on the machines
Run:
```bash
~ocs/bin/asroot --cmd "dpkg --remove last-tool; dpkg --install /tmp/last-tool-1.0.0.deb"
```
This will loop over all the machines that are currently alive (respond to ssh) and:
* First remove the currently installed `last-tool` package
* Then install the package that was just copied to `/tmp`

You can specify a subset of machines (e.g. `last01e` and `last02w`), with
```bash
~ocs/bin/asroot --host last01e --host last02w --cmd "dpkg --remove last-tool; dpkg --install /tmp/last-tool-1.0.0.deb"
```
Output:
```bash
asroot: last01e
(Reading database ... 267599 files and directories currently installed.)
Removing last-tool (1.0) ...
dpkg: warning: while removing last-tool, directory '/usr/local/share' not empty so not removed
dpkg: warning: while removing last-tool, directory '/usr/local/bin' not empty so not removed
Selecting previously unselected package last-tool.
(Reading database ... 267503 files and directories currently installed.)
Preparing to unpack /tmp/last-tool-1.0.0.deb ...
Unpacking last-tool (1.0) ...
Setting up last-tool (1.0) ...

asroot: last02w
(Reading database ... 355561 files and directories currently installed.)
Removing last-tool (1.0) ...
dpkg: warning: while removing last-tool, directory '/usr/local/share/last-tool/sections' not empty so not removed
dpkg: warning: while removing last-tool, directory '/usr/local/share/last-tool/bin' not empty so not removed
dpkg: warning: while removing last-tool, directory '/usr/local/bin' not empty so not removed
Selecting previously unselected package last-tool.
(Reading database ... 355465 files and directories currently installed.)
Preparing to unpack /tmp/last-tool-1.0.0.deb ...
Unpacking last-tool (1.0) ...
Setting up last-tool (1.0) ...

```

You can now check that the latest version is installed on all LAST machines with:
```bash
~ocs/bin/asroot --cmd "last-tool --version"
```

Output:
```bash
asroot: last0
Git-repo:      https://github.com/blumzi/LAST_tools
Git-branch:    main
Git-commit:    https://github.com/blumzi/LAST_tools/commits/99c5652
Build-time:    Mon 15 Aug 2022 12:34:21 UTC
Build-machine: last0

asroot: last01e
Git-repo:      https://github.com/blumzi/LAST_tools
Git-branch:    main
Git-commit:    https://github.com/blumzi/LAST_tools/commits/99c5652
Build-time:    Mon 15 Aug 2022 12:34:21 UTC
Build-machine: last0

asroot: last01w
Git-repo:      https://github.com/blumzi/LAST_tools
Git-branch:    main
Git-commit:    https://github.com/blumzi/LAST_tools/commits/99c5652
Build-time:    Wed 10 Aug 2022 14:08:43 UTC
Build-machine: last0

asroot: last02e
Git-repo:      https://github.com/blumzi/LAST_tools
Git-branch:    main
Git-commit:    https://github.com/blumzi/LAST_tools/commits/99c5652
Build-time:    Wed 10 Aug 2022 14:08:43 UTC
Build-machine: last0

asroot: last02w
Git-repo:      https://github.com/blumzi/LAST_tools
Git-branch:    main
Git-commit:    https://github.com/blumzi/LAST_tools/commits/99c5652
Build-time:    Mon 15 Aug 2022 12:34:21 UTC
Build-machine: last0

asroot: last08e
Git-repo:      https://github.com/blumzi/LAST_tools
Git-branch:    main
Git-commit:    https://github.com/blumzi/LAST_tools/commits/99c5652
Build-time:    Wed 10 Aug 2022 14:08:43 UTC
Build-machine: last0

asroot: last08w
Git-repo:      https://github.com/blumzi/LAST_tools
Git-branch:    main
Git-commit:    https://github.com/blumzi/LAST_tools/commits/99c5652
Build-time:    Wed 10 Aug 2022 14:08:43 UTC
Build-machine: last0
```