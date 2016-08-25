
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