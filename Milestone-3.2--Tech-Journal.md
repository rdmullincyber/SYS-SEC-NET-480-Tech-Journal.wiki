# Milestone 3.2 Reflections:

## Week 3

### 09/21/20

This part of the lab looks relatively easy, which I am thankful for after the last part. Much like everything else I have done so far, I am starting off in the VMWare ESXi GUI, and uploading yet another OS, this time it is the VMware-VCSA, and once again, I received it from the same place, the foster-synology share folder. 

This time though I am not spinning up a new VM! I am going into xubuntu-wan and clicking on the CD/DVD drive and choosing the Data Store option. I am choosing the VMware-VCSA iso I just uploaded and with that done, I load up my xubuntu box yet again.

Once in, the CD icon should appear on my screen, I click on it, put in my credentials, and now I should be able to run the CD. To do this I open up terminal, and navigate to the cd by:

**cd /media/ryan/VMware\ VCSA/**

Once in, I use these commands:

**cd vcsa-ui-installer/**

**cd lin64/**
**./installer**

This opens up a web GUI, and from here on out I just follow what the GUI is telling me to do. I click on the install button, and click next until I need to put in my ESXihost, which for me is **super15.cyber.local**. I actually had some difficulty here, stemming from the fact that I was putting a . after the super, causing me to think I was losing my mind! Thaknfully, I got it after a bit. The credentials needed are the ones I use to log in, so I wont list them here. I click ok on the pop up and get brought into the Set Up appliance VM. I name the vm, vcenter and set the root password. I allow the default size, and choose datastore 2, which I make sure is thin provisioned! Next, for my network settings, I set the network to be 480-WAN, list the FQDN as vcenter.ryan.local, and the IP as 10.0.17.3 with a subnet mask of 24 and a gateway of 10.0.17.2 and DNS as 10.0.17.4. I click finish and proceed to wait!

Once done, I proceed into the upgrade step, I click next until I need to synchronize time with an NTP server, which I set to be pool.ntp.org. After syncing, I create a new SSO domain, vsphere.local, and set up a password to go with it. I dont send VM ware my data and go through with the upgrade where I need to wait again!

Now that it is done, I should be able to go to my VMware GUI through my xubuntu box now, I search for vcenter.ryan.local and I get to the landing page, where I then proceed to put in my vsphere.local login, and after a moment I am in! I reset all my warnings to green, and then right click vcenter.ryan.local to create a new Datacenter, being 480-ryan. I then click on 480-ryan to add a host, which will be my super15.cyber.local server, my credentials remain the same, and then I go through the rest of the default options. With that done, I can now access my VM's inside of a VM! How weird!

