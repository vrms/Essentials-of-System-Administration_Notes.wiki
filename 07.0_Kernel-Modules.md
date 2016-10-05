### Kernel Modules

- The Linux kernel makes **extensive use of modules**, which contain important software that can be loaded and unloaded as needed after a Linux system starts
- Many kernel modules incorporate device drivers to control hardware (either inside the system or attached peripherally)  
- Others can control network protos, support different filesystem types and fulfil many other purposes 
- Parameters can be specified when loading modules to control their behavior  
  
This architecture results into great flexibility & agility in responding to changing conditions and needs  
  
By the end of this chapter, you should be able to: 
- List the advantages of utilizing kernel modules
- Use `insmod`, `rmmod` & `modprobe` to load and unload kernel modules 
- Know how to use `modinfo` to find out information about kernel modules
