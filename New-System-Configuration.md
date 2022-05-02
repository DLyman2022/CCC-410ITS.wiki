### Configuration (Part 1)
To follow these steps, make sure you are running VMWare Workstation, and that you have a fair amount of space available. I had to use about 80-150 GBs of space to support a handful of VMs (listed at [[New System Inventory]]).

Realistically, there was not a whole lot to do because I just went through using ISOs (supplied either by the websites themselves or if you have access to some ISOs through Champlain, you can obtain them there). Compared to using vCenter/SuperMicro and other related software, you do not have to run through the same instructions found in [[System Configuration]]. Here are some basic steps:

## Adding a VM + Configurations 
First thing's first-- creating a new VM requires you to hit File --> New Virtual Machine (as shown below):
![image](https://user-images.githubusercontent.com/54783242/166299290-a18e283c-7dfc-4ded-aea8-15a5e4af090f.png)

In this case, we want to follow these steps:

1) Choose Typical (You can choose Custom in other cases, but this only covers Typical)
2) If you have an installer disk, you can use that-- but in this case `Installer disc image file (iso)` is what we want to choose (if not already preselected).
3) Browse to where the ISO is (whichever you want to deploy), and on the next screen, give it a name (either one that identifies it and a project you are working on, or just an identifier if you aren't working on one)
4) On the next page, I personally have used a maximum disk size of somewhere between 20-30 GBs, and personally, split it into multiple files. 
5) You can either choose to `Finish` or change/add/delete some Hardware (beef up how much memory, change the Network Adapter, add or decrease the number of processors, et cetera)
6) Voila! Just wait for it start up. 
