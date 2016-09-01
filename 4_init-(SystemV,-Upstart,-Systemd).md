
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
  

The Starting and stopping services with `service` is only effective during the current session of the system and do not survive a reboot. To cause a particular service to be turned on or not during system initialization, on Red Hat-based systems one uses chkconfig (or relevant packages on deb/ubuntu systems) as described earlier.  
  
On Debian-based systems the above utilities will work only if you have installed the sysvinit-utils and chkconfig packages, as in: `$ sudo apt-get install sysvinit-utils chkconfig`  
  
However, recent versions of Ubuntu no longer package chkconfig so one uses the  
   `update-rc.d` utility   
  
The equivalent of the service utility would be:  
   `$ sudo invoke-rc.d cups [ status | start | stop ]`  
  
  
## Upstart

... a black hole yet

## Systemd

features of the systemd system and session manager include:
- compatibility with SysVinit scripts
- faster boot time than previous systems
- aggressive parallelization capabilities
- Uses socket and D-Bus activation for starting services
- Replaces shell scripts with programs
- Offers on-demand starting of daemons
- Keeps track of processes using cgroups
- Supports creating snapshots and restoring of the system state
- Maintains mount and automount points
- Implements an elaborate transactional dependency-based service control logic
- Can work as a drop-in replacement for SysVinit.

in opposition to Upstart and SysVinit systemd uses .service files Instead of bash scripts. Furthermore, systemd sorts all daemons into their own Linux cgroups (control groups).  

## **4.13 systemctl** 

... is the main utility for managing services  
  
basic syntax is: `$ systemctl [options] command [name]`  
  
- show status of everything that systemd controls:
`$ systemctl`
- show all available services:
`$ systemctl list-units -t service --all`
- show only active services:
`$ systemctl list-units -t service`
- Start or activate one or more units
`$ sudo systemctl start foo` 
`$ sudo systemctl start foo.service` 
`$ sudo systemctl start /path/to/foo.service`
- To stop (deactivate):
`$ sudo systemctl stop foo.service`
- enable/disable a service:
`$ sudo systemctl enable sshd.service`
`$ sudo systemctl disable sshd.service`  
  

_some systemctl commands in the above can be run as non-root user, others require running as root or with sudo._  
  
SysVinit to Systemd Cheatsheet at **https://fedoraproject.org/wiki/SysVinit_to_Systemd_Cheatsheet**  
  
  

