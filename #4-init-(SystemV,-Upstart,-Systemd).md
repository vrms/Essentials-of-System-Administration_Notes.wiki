
@System start of a Linux System many different tasks have to be executed in a cooperative fashion and in the right order. 

Device recognition & initialization, launching system services, filesystems have to be made available, starting important management processes and the system must be made available for users to login. 

All those tasks have to executed in the right sequence and as fast as possible

## init  

**init** (`/sbin/init` to be precise) is the first user-level process that runs on your system and continues to run until the shutdown. It's considered the parent of all user processes, although technically that is not true as other processes are started directly by the kernel as well.  

**init** 
- coordinates the later stages of the boot process  
- configures all aspects of the environment
- starts the processes needed for logging into the system
- works closely with the kernel cleaning up after processes when they terminate

there are 2 **init** methods around ... the original (now legacy) SystemV, Upstart and Systemd.
many wars have been fought around whether Upstart or systemd is regardied to be the best idea.  

At present is seems **systemd** has "_won the war_" as it is been adopted by all major (enterprise) Distributions (RHEL as well as debian family)

** #4.3 SysVinit runlevels

**Runlevel 0** reserved for the system halt state  
**runlevel 1** for single-user mode  
**runlevel 6** for system reboot  

The remaining runlevels are used to define what services are running for a normal system and different distributions define them somewhat differently.

RHEL **runlevel 2** running system without networking, nor X  
RHEL **runlevel 3** includes networking  
RHEL **runlevel 5** includes networking and X  
**runlevel 4** is not used

## 4.6 chkconfig
...  queries and configures which runlevel each system services has to run in

weirdly on my system (vagrant ubuntu 1404) all chkconfig commands (i.e. `chkconfig --list cron` which should show the runlevel `cron` is supposed to run in) return a "_chkconfig: command not found_" error
 .... seems all this does not exist any longer (at least in ubuntu)  
  
was replaced by **sysv-rc-conf** which provides equivalent functionality  
i.e. `sysv-rc-conf --list [service_name]` returns the run levels the [service_name] runs on

## 4.7 Services

services trigger scripts living in `/etc/init.d`

**basic command** `sudo service [service_name] [start, stop, restart, status]`  

**status of all existing services** `sudo service --status-all`