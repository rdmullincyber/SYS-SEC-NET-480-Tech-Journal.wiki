# Milestone 4 Bare Metal Provisioning with FOG 

## 10/4/20

Starting off this project as usual. I head over to the assignment and I watch the videos required for each part, I usually watch them first and then go over them again as I go along, so without further ado.

## 4.1 Baseline centos

This is something that I know how to do very easily by now, I head over two the second data storage on my ESXi webclient, I go to the foster synology share, and then I grab the CentOS DVD that I need to take. I click upload and now I wait for it to move over onto my data storage. Once that was done, I then began to modify the settings for it, it has 1 cpu, 2 GB of memory, 2 Hard Discs, one with 16 GB,  the default but I made it thin provisioned, while the second one is 30 GB, thin provisioned as well. I initially configured it to be under the VM network, but it will change to LAN at a later point. I then put the CentOS iso under my CD/DVD media, with that done, I can begin to install CentOS and update it. 

When the installation began. I had to male sure to do the following:
**Choose the infrastructure server**
**Choose the 16 GB Virtual Disk**
**Turn on the network so the updates can be pushed as I am installing**
**Give the root accounts a password and make a Deployer account, both of these ended up having the same password for ease of access currently**

With that done, the installation completed, I logged onto my Root account and then did **yum -y update** to ensure my VM was up to date.

Once done, I begin to create the base snapshot for use later. I don't need to install VM tools, as it comes pre installed, however I need to clean out the yum cache by doing **yum clean all** followed by **sys-unconfig** which unconfigured the VM and turns off the VM.

Once down, I disconnected the CD/DVD drive by connecting it to the Host Device, and then create an snapshot of the VM, once again named Base.

Once created, I then put the CentOS box on the 480-WAN box. Now I created a DHCP server in a previous part of the lab, and when I turn on the box, I should be able to automatically connect to it and it should give me an IP. With that, I am done with the first part of this lab!

## 4.2 Powershell, PowerCLI and vCenter Connection

The next part is using those snapshots and create a space for them to store them as their own VMs which would be known as Linked Clones. First thing we need to do on the xUbuntu box is downloading powershell and powercli, this is because within the VMware interface, we can not create a clone from a snapshot. We also are going to be learning how to use PowerCLI later down the line so better do it now rather than later. 

The first difference with PowerCLI, is SNAP. Much like how Ubuntu has APT packages and Redhat has YUM package, SNAP can be used as well, this time on any version of Linux to my understanding. It is interesting as when you use SNAP the package is put in a VM where it cant use all of the systems resources. The first order of business is to download Powershell using SNAP by using this command:

**Sudo snap install powershell --classic**

With that, we just wait until its done. Next we need to download microsoft visual studio code, which is a text editor we can run powershell within, once again using snap we use this command:

**Sudo snap install code --classic**

While this downloads I took a look into snap files. They are stored on the /var/lib/snapd directory and when running the files, they are mounted to the root directory /snap/. Within /snap/, there is the /core/ directory, and within their is the virtual file system used by active snaps. You also want to use the sudo command when downloading snaps because this ensure the command you install will have root administrative access, which if it doesn’t can cause some problems.

Anyways, now that this is done, we need to install an extension for vis studio to be able to understand and process powershell commands. For this we use:

**code --install-extension ms-vscode.Powershell**

To get a powershell cli now, all we have to do is type in pwsh. Once inside we need to install a module that will allow mess around with powershell. We use the command: 

**Install-Module VMWare.PowerCLI -Scope CurrentUser**

Once done, to verify the installation, I used the command G**et-Module VMWare-PowerCLI -ListAvailable**. Once that registers as being there, I then do the command **Set-PowerCLIConfiguration -InvalidCertificateAction Ignore**, because we do not have a CA and it will not run correctly if we don't specify this. To ignore the participation info, we need to run another command, this time **Set-PowerCLIConfiguration -ParticipateInCeip $false -Scope CurrentUser**. Next to connect to VMCenter, we need to do **Connect-VIServer -Server vcenter.ryan.local**. After, asking me for my credentials for this server, being administrator@vsphere.local, I was able to connect and then run the **Get-VM** command showing off all of my VMs and completing this section of the lab!

# 10/5/20

## 4.3 Creating Base VMs with PowershellCLI

We need to extract the Base snapshots from the virtual machines here, we need to be careful here as we are essentially be tricking VMware to be able to do this.

If we were to create a link clone, it would only capture the snapshot and refer to the image that has gone before, making it a child, which is great for diskspace and speed. However, once the parent is deleted, it is essentially clone. First things first we need to create alink clone to a VM and then make a linked clone off of that. Starting off first we are doing CentOS..

In the ESXi GUI (vcenter.cyber.local one)  we need to create a new folder known as BASE-VMS. Once that is done we go into our Linux powershell module that we installed last time to create a variable to hold our base vms. I went with: 

**$basevm = Get-VM - Name “centos7.2003”**

When we run this command now, it should grab us just that centos box, I ran it to verify if it works and it did. Since it is currently powered on, we want to only clone the base snapshot, so we go ahead and create another variable to do that.

**$snapshot = Get-Snapshot -VM $basevm -Name “Base”**

Once again, I run the $snapshot variable afterwords to make sure it works and it does! Our next stop involves creating a new host to store this. We will do this command:

**$vmhost = Get-VMHost - Name super15.cyber.local**

This will fetch us our vmhost! But we are not done yet we need to get our datastores next. We use the Get-DataStore command to show our Datastores and see which one has more space. After that we create another variable:

**$dstore = Get-Datastore -Name datastore1-super1**

That works, so now we need to create yet another variable that will grab our folder:

**$folder = Get-Folder -Name “BASE-VMS”**

Another variable, to create a newlink clone with our vms:

**$newvm = New-VM -Name “centos.7.base.f20.linked” -VM $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore -Location $folder**

After using this command, the new vm should pop up in our BASE-VMS folder on vcenter.ryan.local! For me I got a strange error at first saying that my host needed to be connected… which it was. But running it again worked that time! Anyways, in the vcenter.ryan.local ESXi GUI I hop in the folder and then right click on it to create a clone of this linked-clone. I named it centos.7.base.f20 and dropped it into the BASE-VMS folder. I made sure to have it be connected to my super15.cyber.local, had this one store to datastore1 since that has more space currently and mader it thinned provision. With that I finished and allowed the cloning process to take place. Once done, I created a snapshot of .base.f20 called base yet again! After that, I deleted the .linked vm and everything should be set for centos. All I need to do now is do this with my three other vms that have bases!

To do this, I ended up creating a script, it looked something like this:

**$basevm = Get-VM -Name "$basevmq"**

**$snapshotq = Read-Host -Prompt 'Which snapshot would you like to use'**

**$snapshot = Get-Snapshot -VM $basevm -Name "$snapshotq"**

**$vmhostq = Read-Host -Prompt 'What is your VMhost name'**

**$vmhost = Get-VMHost -Name "$vmhostq"**

**$dstoreq = Read-Host -Prompt 'What is your dstore name'**

**$dstore = Get-Datastore -Name "$dstoreq"**

**$folderq = Read-Host -Prompt 'What is your folder name'**

**$folder = Get-Folder -Name "$folderq"**

**$newvmq = Read-Host -Prompt 'what do you want to name your new vm'**

**$newvm = New-VM -Name "$newvmq" -VM $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore -Location $folder**

**Write-Host "Complete"$basevmq = Read-Host -Prompt 'Which VM would you like to use'**

I will upload the script as well, but it went through all of the prompts I did above, but all you have to do is type in the information and not the whole command, I dod need to have my ESXi right next to me to get the right names so it can definitely be better but it worked for right now. After that I followed the rest of the things I needed to do such as cloning the links and make a regular base, and then deleting the cloned links. Once done I made sure to run:

**Get-VM -Location BASE-VMS | Get-Snapshot | select VM, Name**

To show off all of my base vms! Meaning I am done with this part of the milestone!

## 4.4 Creating Base VMs with PowershellCLI
 
Now for what I am going into to be believing is the hard part of the lab, well the first part at least, I need to begin the installation of FOG, onto my CentOS box. I need to configure FOG to have the IP have 10.0.17.5, a gateway of 10.0.17.2, Set DNS to be my DC which would 10.0.17.3. Not only that but on my DC I need to create records for my FOG machine. First let me take care of the CentOS box. As for most CentOS boxes, I use the command nmtui to give me a ui to set up any network configurations, as well as setting up the hostname. In the edit a connection tab, I set these terms:

**IP: 10.0.17.5/24**
**Gateway: 10.0.17.2**
**DNS: 10.0.17.4**
**Search domains: ryan.local**

And then under the set system hostname, I set the hostname to be fog. I then activate the connection on and off for the network settings to restart quickly. Now onto adjusting my DC box, I SSH into my DC using xubuntu and the command ssh Administrator@dc. Once in, I need to set up records for this new box by running these two commands:

**Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "ryan.local" -AllowUpdateAny -IPv4Address "10.0.17.3" -TimeToLive 01:00:00**

**Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -TimeToLive 01:00:00 -AgeRecord -PtrDomainName "vcenter.ryan.local"**

Once I ran both of these commands, I then decided to add a sudo user named ryan to my centos box:

**adduser ryan**
**passwd ryan**
**usermod -ag wheel ryan**

I then decided to exit out and then relog in as ryan to test not only my ip, but ran a nslookup on my dc and some other IPs to see if I got it working, which I did! Now That I am done with that, I can move onto the next step, I need to configure disks.

We are using the second hard drive here for all of our Fog stuff, in particular the disk where its path location is dev/sdb too. This is because compared to our other disk, being at /dev/sda, we have almost double the space available to use for all of our fog images. We will also being configuring linux in a way, to mount a directory /images to our first partition of that second harddrive. We will be using the command fdisk to configure our drive here, this will also need to be done under root. We start off this process by doing the command:

**fdisk /dev/sdb**

Once in, we will be creating a new partition. It asks us for help, I reject it, it then asks whether or not this will be a primary partition type, which is what we are after, I confirm this by pressing p. Afterwards it asks for a partition number, which will be the number 1, followed by a default sector which is 2048 and a Last sector which will be 62914559. Once done with this the partition is created, and all we need to do now is press w for the writing to commence. By doing fdisk -l again we can see our newly partitioned drive, /dev/sdb1. We need to format it now though, and to do this we do the command:

**mkfs.ext4 /dev/sdb1**

Once we are done formatting, we need to configure a line in a file called fstab by doing this:

**nano /etc/fstab**

This is supposedly very dangerous and if I mess up it would cause my VM not to boot, so I write this additional line at the very bottom of the document:

**/dev/sdb1	/images	ext4	defaults	0 0**

In order, we listed the device to be mounted, the mount directory, the file system, options associated with the mount, the dump utility which 0 disables check and the order for file system check at boot, which at 0 disables checking. Ext4 mount options is a  file system which incorporates scalability and reliability for large file systems. Ext44 modifies important data structures of the filesystem which has an improved design and performance.

However before moving on I need to create a new directory called /images, and then mount -a it correctly. Now if I write files to /images it would write it to the second disk.

I can now begin the fog installation process! First off we need to get git:

**sudo yum install git**

Once I did this, I am going to create a directory for the fog installation called fog install. After that I cloned the fog installer off of git by doing this command:

**git clone https://github.com/fogproject/fogproject.git**

Once I am done cloning the installation, I cd into a /bin file and then run this command to install:

**sudo ./installfog.sh**

However, the video suggests I do some housekeeping first, which I will obviously do first. First order of business, taking care of SELINUX, a bane of my existence in Sec440:

**setenforce 0**

This puts it into permissive mode, which if not can cause a lot of issues. Also the installation tells me to disable iptables, or my firewall, which is not fun so I need to look up which permissions to give to my firewall to allow Fog to work. After some sleuthing around, and confirming by looking ahead a bit in the video, I think I found theses commands to help me:

**firewall-cmd --permanent --add-service=ftp**
**firewall-cmd --permanent --add-service=https**
**firewall-cmd --permanent --add-service=dhcpv6-client**
**firewall-cmd --permanent --add-service=mountd**
**firewall-cmd --permanent --add-service=mysql**
**firewall-cmd --permanent --add-service=nfs**
**firewall-cmd --permanent --add-service=proxy-dhcp**
**firewall-cmd --permanent --add-service=rpc-bind**
**firewall-cmd --permanent --add-service=ssh**
**firewall-cmd --permanent --add-service=tftp**
**firewall-cmd --permanent --add-service=http**
**firewall-cmd --reload**

I don't exactly know why FOG will need all of these, but cross referencing the FOG wiki, and the video these were the ports that were meant to be open. I also made the /images directory to be able to have data written to it by the fog project web application. I did this by:

**chown -R root:fogproject /images**

At this time, I feel comfortable enough to install FOG. I navigate to  /foginstall/fogproject/bin and once inside I run the ./installfog.sh script as sudo. When running the installer, it asked me to disable SELinux, I said yes. It then asked me if I wanted to turn off the firewall and for this I said no. It asked me for my version of LInux, I choose centOS. I did normal installation method, said no to change the default network interface and to setting up a DHCP server, then said no to install additional packages. I did say yes to HTTPS however. At this point It gave me the windows dhcp server options that I will need to set, so I copy that into a txt document to set up next.

I RDP’d into my DC, since I feel like a GUI would be more helpful here, and then navigated to my scope options uinde my DHCP configuration of my windows server. Here is where I need to find Option 66 and 67. I enable option 66 and set my string value as 10.0.17.5, the fog machine’s IP. I also enable option 67 and set the boot file to be undionly.kpxe. I decided to look up the power shell command and they would look something like this:

**Set DHCP Option 66 Set-DhcpServerv4OptionValue -ScopeId "10.0.17.0" -OptionId 066 -Value "10.0.17.5"**
**Set DHCP Option 67 Set-DhcpServerv4OptionValue -ScopeId "10.0.17.0" -OptionId 067 -Value "\tftpboot\undionly.kpxe"**

Now that I am done with that, I continue with my install by pressing Y. I now wait for the installation to complete. I actually got an error message here and needed to uninstall a version of MySQL. From listening to the video, I thought I had to install it ahead of time, not realizing that FOG would get that for me while do the installation. Because of this I had to remove the version of mysql I installed as well as remove the /var/lib/mysql/* folder to completely clean it. Once I did that, the installation was able to go through again and be completed!

At this point I navigate to my Fog server to see if it works:

**https://10.0.17.5/fog/management**

When I got to the page, I installed the update that is asked me to. Once I finished the install I went back to my terminal and continued the Installer. This took FOREVER by the way but there were no difficulties. Anyways once done I was able to login to my Fog Server! Everything was set up correctly and now it was up to me to change the default user password by clicking on users, listing out all of the users and then clicking on fog. From there I am in a menu to be able to change my password and with that, I recorded the deliverable of me showing off the dashboard of my fog server!

## 4.5 Capture and Deploy

To start off I need to create a linked clone of my xubuntu base system. To do this I simply ran my script again from 4.3 to create a linked clone of xubuntu.base.f20. I am going to be launching this server and putting its content within the fog data store. We will be able to use DHCP later to deploy it, which is pretty cool. First I need to open up the settings and for my case, make sure this xubuntu-fog--capture-target is connected to 480-WAN, not only that but i need to force it to boot into the bios next time it gets launched. Now that I did that, I wait to launch it. I am going to create an image on my Fog server. Once in here I need to go to the images tab and once in here we will click on Create New Image. Within here I named my new image xubuntu.20.04-f20 and I make sure to change the OS to Linux as well as choosing my image type to be Multiple Partition Image - Single Disk (Not Resizeable). After this, I create the image.

Next thing I need to do is boot the Fog target set it to DHCP and register it. So I begin to boot up the VM and once in the BIOS I Navigate to the boot menu. I move the launch from Network boot from VMware VMXNET3 option to the top and then press F10 to save our options. This will have it boot to the DHCP when we reset, and when we do, you need to quickly do an input on the fog menu when it pops up! If you dont it would boot normally, this got me a couple of times and was pretty annoying to have to deal with. Anyways you are going to want to navigate down to quick registration, and then have it go through the registration process. Once it is done, and begins to reboot makes sure you turn off the VM quickly. After turning it off configure the settings for it to boot to the menu once more.

Now navigate to the host management tab back in the FOG GUI, and under List All hosts, our VM’s MAC Address should be there. For me it was unable to identify what OS it was, but in the end it didn’t really matter too much. Anyway, click on the host and then choose the host image, for me this was xubuntu.20.04-f20. Now navigate to the tasks menu, here is where we are going to create our capture task.Click on our host and then click on the yellow arrow pointing upwards, this will cause the VM, when booted through DHCP to capture its image for it to later be deployed. Now all we do is wait!

Or so I thought! Had some technical bugs here, first time around, it just stopped halfway through the process with little to no reason, so I needed to make another new linked-clone and image and repeat the process… until I accidentally reset my DHCP server halfway through causing it to not work again! Third time's the charm though, so all we have to do is do everything again and look at our host… but its not there! This time I forgot to move the linked-clone to 480-WAN, one more time! Fourth time everything went right here, everything went smooth all the way through and I was able to get my image captured!

Now we need to create a new VM, we follow the steps that we have done previously when creating a new VM, however we named it xubuntu-fog-deploy, put it on datastore-1, set compatibility to ESXi 6.5, have the OS be Linux and the version be Ubuntu x64, gave it 2 GB of memory and set it to 480-WAN. Once done with this, I finished creating the VM and made sure it would boot at BIOS again. In the bios I made sure to have it boot from Network boot from VMware VMXNET3, so when we reboot the system, it will take us to the FOG menu once more!

Again, move quickly down to Deploy Image, enter in your FOG credentials and choose the xubuntu image! After a bit of waiting, the image was deployed, the system rebooted and this time I let it have it boot from the hard disk, and when I did… an Xubuntu image was there! I could log in with the credentials I gave it and I also pinged google for a test, and with that all I had to do was repeat this process once more with Centos!

The process was largely the same here, with the exception of creating a linked-clone with the centos7 base I made, changing all the xubuntu naming conventions to be centos, and when it came to creating the VM. I needed to choose Centos 7 as the version of Linux, but besides that, this one was smooth sailing! Just took a bit longer than xubuntu. With that I am done with the lab!



