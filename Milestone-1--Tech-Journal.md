# Milestone 1 Reflections:

## Week 1

### 09/03/20

As soon as we were able to, I hopped into View portal and immediately went to work. Funnily enough, before working on my own time I already had a small error getting into the super micro-ipmi GUI! The wrong password was assigned to me, but thankfully that got worked out very quickly and I was able to get right into working no problem. As with all of my Username/Passwords, I put them in a Document for easy tracking, I know this isn't the most secure, but I believe I am pretty safe currently here on my home network. Before working, I began to watch all of the videos provided in order to get a good sense of what I should be doing first in an unfamiliar setting.

Alright, now to mount the VMWare iso, we need to go to virtual media, and then click CD-ROM image, here is where we need to put the share host: foster-synology.cyber.local. The Path to image, which should be easily accessible through the file explorer, the most important thing here though is to add .iso to the end of it! Then you put in the User/Pass for the file share, being 480guest and the password provided to us. You should be able to mount and then you are good to go. I suffered some difficulties here for some unknown reasons though. If I were to guess anything, maybe I did not type .iso correctly? That or the password. Whatever it was, I got it to work after minimal troubleshooting.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/ISOMOUNT.PNG]]

After that, I went into the HTML5 interface for remote control, rebooted my system and got into the boot menu by pressing F11 on the virtual keyboard, chose the VMware iso and then sat through the loading times to get to the ESXI Installation. I forgot to take pictures during this set up due to me being preoccupied with other work at the moment, so you will see my configurations for this at the end of the process.

At the ESXI installation, I followed the onscreen instructions given to me and then choose the smallest SSD to install ESXI on. Both SSD's were about the same size, so I ended up just choosing the second one provided to us. I also assigned my password to the Root user account! This password will also be used to sign on the web browser of VMWare ESXI.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Super15.PNG]]

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Super15confiig.PNG]]


Once Installation has finished, I assigned my new IP 192.168.3.40, assigned super15 to be the hostname and then applied the changes. Once done I was able to type in https://super15.cyber.local to access the VMWare ESXI web browser page.

Finally I made a new storage system to use called datastore2-super15 in order to store all of my VM’s on, and renamed the first storage system to datastore1-super15 which is where the OS is held.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/datastore.PNG]]

With that, I decided to take a break, unknowingly will be much longer than anticipated.


## Week 2

### 09/10/20

After my week break, I went right into work again after our class meeting this week.

I went into the datastore2 storage system I created, and made a folder named isos. Now with the folder made, I went to go upload two isos, being VYOS and xubuntu. The process was simple enough, once I clicked upload I just went back into the 480share folder and from there, I uploaded both of them, they took a little bit to get copied over, but overall nothing too difficult.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/isofolder.PNG]]

With that done, I went to the networking section of ESXi to create two new virtual switches. I named the first one 480-WAN, and the second one 480-LAN. Within both I needed to remove the uplink. A simple process again, taking little to no time. I now have to do a similar process, but this time with the port groups. I made a 480-WAN port group and had it link to the 480-WAN switch, this process was quite simple and just following the GUI. I needed to do this once more with the 480-LAN, simply following the steps previously listed, but using the LAN items.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/vswitch.PNG]]

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/vport.PNG]]

I can now go into the process of booting up the VYOS box. All we needed to do to complete this, is right click on the Virtual Machines tab of ESXi and click New Virtual Machine, where a GUI would then appear. With the first step, you can go right on and click next. When you get to the second box, you would want to name it, I named mine 480-fw15. After that you need to choose a compatibility, ESXi 6.5 will work fine. Next you will need to assign a GuestOS, this will be Linux while  the version would be Debian 10. For the next step you will choose your largest SSD, but due to how close both of these are, for me I just went and choose the second one. Now its time to customize settings, 1024 MB memory, 8 GB storage Thin Provisioned, now add two more Network Adapters, having three overall now. Assign VM Network, 480-WAN and 480-LAN here. For the CD-Drive, make sure you choose your VYOS ISO. Make sure all of your adapters and your ISOs are properly connected and now you should be able to spin up your VM no problem. You may need to right click on your VM and make sure your ISO is loaded, I needed to do this in order to get it to work.

Open up your VM, log into VYOS and now its time to configure this for cloning purposes. Everything should be correctly interfaced already, but if you need to make sure you **show interface** either in the normal VYOS menu or in the **configure** menu. Now we need to install the image, just use the command **install image** and go through the standard configurations. Once this process is done, reboot your system. 

Now that this is done, go into **configure** and begin deleting the interface's hw-id, by doing **delete interfaces ethernet ethX hw-id** where X is the number for your said interface. With that done, for your eth0, set up DHCP by doing the **set interfaces ethernet eth0 dhcp**. It is time to **commit** and then **save**, and with that, you can now take a snapshot of your system, right click your VM in your Virtual Machines tab and click take a snapshot.

Now at this point, we can begin to assign interfaces, default gateways, DNS and Hostname information for your VYOS box. Additionally, you will need to make a NAT source rule in order to have the ubuntu box to communicate with the internet.

### Default Gateway

**set protocols static route 0.0.0.0/0 next-hop 192.168.3.250**

### Network Interface

**delete interfaces ethernet eth0 address dhcp**

**set interfaces ethernet eth0 address 192.168.3.55/24**

**set interfaces ethernet eth1 address 10.0.17.2/24**

### Nat Rules

**set nat source rule 10**

**set nat source rule 10 description "NAT to Cyber"**

**set nat source rule 10 outbound-interface eth0**

**set nat source rule 10 source address 10.0.17.0/24**

**set nat source rule 10 translation address masquerade**

### DNS

**set system name-server 192.168.4.5**

**set service dns forwarding allow-from 10.0.17.0/24**

**set service dns forwarding listen-address 10.0.17.2**

**set service dns forwarding system**

### Hostname

**set system host-name <hostname>**

Make sure once all of this is done, you **commit** and then **save**, all of the configurations done here are based on the network assignments given to me. The VYOS box is now complete

To make the xubuntu box, you follow most of the steps for making the VYOS box, but choosing the xubuntu ISO instead of the VYOS ISO. Also, we will need to adjust the Virtual Hardware a bit differently too. 3072 MB memory, Two thin provisioned 16 GB Hard Disks, base VM Network for the adapter and choose the xubuntu for CD/DVD Media. Once this has been done, boot up the xubuntu box, and go through the installation process. 

Once this process has been completed, use **sudo apt-get install git** and then clone the 480 share by doing **git clone https://github.com/gmcyber/480share**. Once you have the folder, ** cd 480share/** and then do **less ubuntu-sealer.sh**, with this you should be able to sudo and then do **chmod +x ubuntu-sealer.sh** so you can run the script by doing **./ubuntu-sealer.sh**. After this process is done, you can remove the folder by using *rm -rf**. You can now turn off the box, and go back into the settings of the VM and create a snapshot. Once that is done, you can CD/DVD iso and change the Network adapter to the WAN. Finally, you can go back into the VM and adjust the network interface to your needed assignments by using the GUI. Once done you should be able to fully connect to the internet, making this assignment complete.
 
# Link to Milestone 1 Demo:
[[Milestone 1   Demo]]