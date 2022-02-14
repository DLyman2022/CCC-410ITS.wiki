### Setting up pfSense and configuring it. 
We had to configure this by using vCenter and deploying this from an .iso file. To do this, we are going to quickly go through the steps to configure pfSense. 

1) Using either vCenter (or Supermicro ESXi... take your pick) ==> Select the ``Virtual Machines`` tab, and click ``Create/Register VM``. Since we are working with the pfSense iso for this one, we will create this VM with the following settings:
   * When selecting compatibility, choose ESXi 6.5, click "Other" for the Guest OS family
   * When selecting the version, choose FreeBSD (64-bit)
   * When selecting storage, put this on datastore2 (you might not have to do this if you're not doing it in an enterprise, but that's what I had to do)
   * Put at least 2 GiB (Gigabytes) of RAM (2000 MB)
   * Under Hard disk 1, maximize the options and select Thin Provision over Thick Provision
   * Add a second network adapter, putting the first on VM Network and the second on 350-Internal.
   * CDROM should use the ISO file and point to the pfSense ISO.
   * If done correctly, it should look like this:
![image](https://user-images.githubusercontent.com/54783242/153786121-a717156b-5dbb-4a6c-83a9-5f1ff58e0d94.png)
* You mostly need to deal with pfSense default configurations, but you will point the CD drive to the host device afterward. Do a snapshot, call it Base (or otherwise), in case any issues happen along the way. 
* Afterwards, before we can configure this in a web browser, we need to set the following (to comply with [[System Inventory]]):
1) em0 should have a DHCP address. If your interfaces aren't assigned already, make sure WAN is em0 and LAN is em1.
2) For WAN/em0, set a static IP (Using 192.168.3.X, where X is a number you choose) with a /24 Subnet. Set the gateway to 192.168.3.250 when prompted.
3) For LAN/em1, set the static IP to 10.0.17.5 with a /24 Subnet-- but make sure you select no for DHCP at this point in time. The rest of the configuration will begin after we start configuring management (mgmt1).
### pfSense configuration through GUI
Afterward, assuming there is access to http://10.0.17.5, use the basic pfSense credentials (typically provided by default passwords by your professor or otherwise). 

Going through the Setup Wizard and do the following: 
1) Hostname will be set to pfSense
2) Domain (if you have it set): yourname.local
3) Primary DNS Server: 1.1.1.1 (If we get one created, we will eventually change this)
4) Uncheck the box that restricts RFC1918 Private Networks (Typically checked by default)
5) Make sure the admin password you set/create is copied down somewhere and secure (don't do password123)

