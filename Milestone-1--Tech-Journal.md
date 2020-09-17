# Project 1 Network Redundancy Reflections:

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


# Milestone 1 Hypervisor Setup Reflections:

Apologies in advanced if I don't know exactly what to put here, so I am just going to try to put my feelings into the two separate weeks due to me not having the best memory of what days I worked on what, for future reflections due to them only being one week, I will make sure to properly note each day I work on this! Without further ado,

## Week 1

Immediately after class start, I went to work. By now I know most of the basics that I need to for ESXi, assigning the correct network cards and tasks such as that. However, not long after that my first roadblock occurs, VYOS. VYOS I do not remember being the most difficult interface to work with, my problem lies in the fact that I am now almost a year removed from using it. I took SEC-350 in the Fall Semester 2019, unlike how most of the students I know took it in Spring 2020 semester. For every task such as setting up host name, assigning network information, and sadly, remembering how to save changes, I had to look up reference too. Luckily, after going through all my previous lab documentation for VYOS, within an hour or two, all of the skills started to come back to me. I was able to set up VYOS2, in only about 10 minutes compared to the 2 hours it took for VYOS1. The other VM's though, the two xubunutu boxes and the CentOS box is second nature at this point and was able to be setup swiftly in no time.

Now that everything was set up, I did some basic tasks to see if I had full network connectivity. The LAN could communicate with the rest of the LAN, and the same with the boxes on the WAN. I remembered at this point I needed to set up NAT rules for both VYOS boxes in order to get them to communicate with one another, so I went to work on that. My only main issue at this point was I HAD the correct rule needed for the LAN/WAN to communicate, I just made them destination rather than source rules. With the slight configurations needed to get them to work under source rules, such as the outbound-interface and the source IP address, my whole network could now communicate with one another.

Still feeling like I wanted to continue working before I had to attend my next class, I started to go to work on setting up SSH and HTTP configurations on Web01. Enabling services such as SSH and HTTP pose no threat to me at this point, especially considering how making sure the network firewalls used to be my biggest challenge, due to how many times I forgot to configure it to allow the services to work. Once I knew the services were up and running, I hopped back on over to the VYOS boxes to make the destination rules for port forwarding. Thankfully, I documented these two rules well so getting them to work took little to no time. At this point I had to attend my next class so I took an unwilling break.

2 hours later, I decided I still had enough energy to want to try and push through the rest of the assignment. I first decided to set up MFA on Web01, I was unoriginal and decided to go with Google's MFA on CentOS, mainly due to the wealth of documentation that was present. My only real issue here was the amount of typing I had to do to get it to work on my phone! Due to the way the VM's work, I couldnt get a full scan of the QR code that appeared on the CentOS box, meaning I had to manually put in the code in order for Google Authenticator to register it. After that, I followed the rest of the steps such as configuring the SSHD and SSHD_Config files and gave it a test! It didn't work! I checked over everything, seeing if I just messed up an input when I realized, I messed up the manual key. So I had to completely redo the initialization of the Google MFA and made 100% sure what I was putting in was correct, and thankfully it was! I now had MFA working perfectly on my Root and my User account. I then realized though that it wanted Root SSH disabled, so I had to go and turn that off, whoops.

Lastly, I decided to set up VRRP. Once again, thanks to the VYOS wiki, this was incredibly well documented. Overall it only took about three lines for both a VRRP on WAN and LAN to get them started. Assigning a VRID, Group Name, interface and the Virtual IP was all I had to do to get it to work! At this point, I didn't want to test any of it, I am far enough I head I was thinking so I decided to take a break for the rest of the week.

## Week 2

After a break, I decided it is time to start testing my environment and seeing if everything worked according as planned. My first test, curling the VRRP and my master VYOS box. At the time, my master VYOS box was VYOS1 with VYOS2 being the backup. Anyway, I curled the VRRP IP, success! Curl the VYOS1 IP, success! Curl the VYOS2 box, nothing occured, which according to the demo video provided made sense to me as it was simply the back up. Check to see if the ARP table was populated and sure enough! The VYOS1 and VRRP box shared the same MAC address. Thinking how smooth this was going so far, I then turned off the VYOS1 box and went to see if the network was redundant, and this is where the fun begins. Nothing worked now! I couldn't curl either IP now to get to web01, but pinning both boxes worked as well as the ARP table signifying that the transition happened. I went everywhere, checked the xubunutu wan network configuration, checked over both boxes NAT rules, checked the configuration the VYOS boxes, even completely re setting up the VRRP but nothing was working! It was then where it hit me, the web01 box. I checked the network configuration and there was the problem. The default gateway was still pointing to VYOS1! It couldn't use the VRRP or VYOS2 because the default gateway was not the VRRP IP. I swiftly fixed the addressing issues, and then everything began to work again! I could curl the VRRP and VYOS2 now, as well as using SSH! This took me a very long time to figure out, about 2 hours of troubleshooting but now I could see the light at the end of the tunnel, well that is what I thought at least.

I went into the last phase of testing, checking to see if I could tracepath and arp on the LAN box while using the backup VYOS box. Here is where I was getting very strange problems, ARP worked, but not only did it take a very long time, but it also did not properly list the VRRP as my gateway on the LAN ubuntu box (Which I changed after realizing the web01 snafu!). Not only that but I could tracepath to the class gateway, but it only listed ??? as my path. This was another problem where try as I might, I couldn't figure out the issue, both VYOS boxes were set up the same, heck if I attempted to tracepath on web01 it worked perfectly! I had no clue what was going on here. I looked into VRRP priority listings, and even with changing priority it didnt work. At this point I decided to reset all my boxes, and when I did that, VYOS2 became the Master while VYOS1 became the the backup. Realizing this, before deciding to change priority, I went ahead and retried everything but having the master/backup roles switched, and nonetheless, it worked perfectly now. Shocked, I decided to switch it back to the normal way of Master and Backup and it worked there as well! I have no clue how this ended up fixing itself, maybe it was dumb luck, but the LAN demo worked now as well. I decided though to keep VYOS2 as Master and VYOS1 as backup simply due to the fact thats is how it was when it decided to work, and I didn't feel like tempting fate. With my demo's done I recorded what I had to and started to write my wiki pages as I am doing now! Overall the project was a very nice way to get back into the process after a break, and it gave me the confidence that I can successfully do these projects from home.

# Link to Milestone 1 Demo:
[[Milestone 1   Demo]]