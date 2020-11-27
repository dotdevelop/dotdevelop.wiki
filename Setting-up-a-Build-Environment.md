### Installing an operating system
Building DotDevelop (DD) first of all requires an operating system with the necessary packages for compiling the languages in which DD is written, then the appropriate .Net or Mono infrastructure in which these operate.  Currently .Net is changing very rapidly as the various .Net Frameworks converge to a common .Net 5 (released in Preview Nov 2020).  The purpose of this guide is to describe how to set up a small range of popular Linux OS distributions and install the necessary software environment to be able to compile the current DotDevelop source code, initially using the open source Mono platform. 

The Linux distributions to be covered are:-  
1.   Ubuntu/Debian  (APT package manager)
2.   Arch linux   (pacman package manager)
3.   CentOS/RHEL  (RPM package manager)

The mono-project (https://www.mono-project.com/download) has prebuilt packages for Mono for all the above platforms (except for Arch, which has user-built packages in the AUR (https://aur.archlinux.org) which are, in general, derived from the debian ones above).  Setting up is straightforward, but there are a number of differences which make a separate page for each distro worthwhile.  The following have been tested in virtual machines using both VMware and VirtualBox.

 * [[Linux Mint (Ubuntu)]]  

 * [[Manjaro (Arch)]]  

 * [[CentOS (Fedora)]]  


