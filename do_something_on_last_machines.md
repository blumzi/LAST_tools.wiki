# Reasoning
Sometimes you may want to do something on all the **LAST** machines.  That sounds quite nifty but has a lot of caveats:
* **`Q`**: What if not all the machines are currently up-and-running?  Will the command be remembered and retried on the machines that are currently down
* **`A`**: NO
<sp>

* **`Q`**: What if things fail? For example, I tried to **`last-tool --nodeps enforce last-software`** on all the machines and it failed on two of them :-(. Will it be retried?  Will the outcome be reverted?  
* **`A`**: Well, tough luck, you broke it => you need to fix it :-(

# Tools
These are the currently available tools
## **`last-hosts`**
Enumerates the currently known **LAST** machines.  Not those that are currently up, just all the ones that have been installed.
Run:
```
last-hosts
```
You get:
```
last0 last01e last01w last02e last02w last06e last06w last08e last08w
```
Please note that **_last0_** is included.

## **`asocs`** and **`asroot`**
These tools will loop (serially) over the list of hosts produced by **`last-hosts`** (see above) and run a command on each of them.

The difference is that **`asocs`** will run the command as the user `ocs` and **`asroot`** will run the command as the super-user (**_DANGEROUS_**, you have been warned)

These tools are uncomfortable by design:
* They only exist on **_last0_**
* They need to be specified by full path
* They will not be githubbed, for obvious reasons
* At some point-in-time we hope to have something better

### Usage
Try:
```
~/bin/asocs --help
```
You get:
```
  Usage: asocs [[--host <host>] ...] -c|--cmd command

  Runs the specified command as ocs
   on the specified hosts (default: last0,last01e,last01w,last02e,last02w,last06e,last06w,last08e,last08w)
```

### Notes
* Both tools use _`ssh`_
* Both tools will loop over all the currently known machines unless you specify a subset (with one or more `--host` arguments)
* The commands are attempted under a timeout constraint (currently 5 seconds) in order to skip machines that are down (or catatonic)
* You get both the `stdout` and `stderr` of the command

### Examples

#### Which machines are up and for how long
You type:
```
ocs@last0:~$ ~/bin/asocs --cmd uptime
```
You get (YMMV, please note that **_last06e_** and **_last06w_** were down):
```
asocs: last0
 16:03:41 up 31 days,  3:11,  2 users,  load average: 2.94, 2.92, 2.99

asocs: last01e
 16:03:42 up 17 days, 22:24,  2 users,  load average: 0.78, 0.68, 0.64

asocs: last01w
 16:03:42 up 31 days,  3:11,  1 user,  load average: 7.78, 5.51, 5.27

asocs: last02e
 16:03:43 up 31 days,  3:11,  1 user,  load average: 0.08, 0.07, 0.08

asocs: last02w
 16:03:44 up 28 days,  8:40,  1 user,  load average: 0.32, 0.42, 0.44

asocs: last06e
ssh: connect to host last06e port 22: No route to host

asocs: last06w
ssh: connect to host last06w port 22: No route to host

asocs: last08e
 16:03:52 up 12 days,  9:14,  1 user,  load average: 12.40, 8.18, 7.08

asocs: last08w
 16:03:53 up 12 days,  9:14,  2 users,  load average: 4.44, 5.03, 5.34
```

#### Pull from all git repositories

```
~/bin/asroot -c "last-tool --nodeps enforce last-software"
```