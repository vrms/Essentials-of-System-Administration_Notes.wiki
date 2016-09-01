### 5.) Linux Filesystem Tree Layout

There are many kinds of files available for a Linux system. They differ by purpose, size, ownership and sharing, and volatility. 
As a result, coherent organization of the entire directory tree is very important as is its standardization among differnet Linux distributions (to the extent possible.)  
  
  
this chapter tackles:  
  
- describing why Linux requires the organization of one big filesystem tree, and what the major considerations are for how it is done  
- showing the role played by the **Filesystem Hierarchy Standard**  
- Describing what must be available @boot in the root directory (**/**), and what can be available only once the system has started   
- Explaining the main subdirectory trees regarding purpose & content  
  
  
Linux, like all UNIX-based operating systems, consists of one big filesystem tree  
  
subdirictories of root (**/**) can be (and often are) on different physical devices (incl. network devices)  
As those are mounted into the Linux filesystem at the appropriate mountpoints the physical location does not matter in the least (neither to the system, nor to any of its applications)  
  
the internal logic of that directory tree has been unified as much as possible over time  
  
  
talking about how files and data are organized in the one big directory tree, it is important to learn some taxonomy on what kind of information has to be read and written. In particular there are two kinds of distinctions:
  
**1. Shareable vs. non-shareable**  
  



**2. Variable vs. static**
