# Milestone 7 Deploying and Post Provisioning of Blue15 Linux Server

This lab picks up right after last week, now that we got the BLUE15 lan up and running, alongside the blue15 firewall, we can begin to add machines to the network via DHCP. However, some things need to be taken care of ahead of time.

Xubuntu-wan can not communicate with anything on the BLUE15 lan network, so we need to set up a new static route that will allow communication between the two. To accomplish these VYOS commands were ran:

```VYOS
Set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
commit
save
```

What this does, is whenever any traffic is trying to communicate with any device on the 10.0.5.0/24 network, it will direct all traffic to 10.0.17.200, which is the eth0 address, or the 480WAN interface of the blue15 firewall. Now that this is set up, our XUBUNTU box can now SSH into the blue15 firewall! Not only will we need this for later, but we will need this communication in order to ssh into our future centos and ubuntu boxes. This ended up taking me a little bit to figure out, originally I had 0.0.0.0 direct to 10.0.17.200, which caused a lot of issues, mainly that not all communication with the 10.0.5.0 subnet would actually go through. However, after a bit of messing around, I was able to find out this specific command to use.

Moving along, we need to create 3 centos linked clone boxes. To do this, I decided to use my cloner script from last week, primarily the one that uses the data fields from the json. However, there is one primary difference from last week. Last weeks JSON file had the preferred network set to **480WAN** however this week it is set to the **BLUE15** subnet, a minor difference but an important one if you are following through with my previous documentation.

We used the cloner script to create centos-1, centos-2 and centos-3. We are once again using our Base snapshots which we have used for all of our linked clones in the past. Now that this is done, our primary objective here is to turn on the centos boxes, however not just yet. You see, the centos boxes have our BLUE15LAN hooked up now, but it still has the base virtual network adapter setup. I simply removed this using the ESXi GUI, since I figured that it would be the easiest way to take care of these small problems. Once that is done we can turn on the VMS by running this command:

```Powershell
Get-VM -Name centos-* | Start-VM
```

By doing this, all of the VMS will turn on at once! The next task is we need to wait and see if the centos boxes get their assigned IP’s. To do this, we will use the getIP function I created last week, by running these commands:

```Powershell
getIP -vmname centos-1
getIP -vmname centos-2
getIP -vmname centos-3
```

It may not show up right away, so there is a chance you will need to wait around a bit for the IP addresses to update. After a few minutes, the IPs show up! So far so good, nothing has popped up as a major issue so far.

Next, we need to ssh back into our vyos box and see if the DHCP IPs are truly being leased. To do this I ran this command:

```Bash
ssh vyos@10.0.5.2
```

And once inside:

```VYOS
show dhcp server statistics
show dhcp server leases
```

This gives us the needed information, such as the percentage of how many leases are being used, as well as the specific leases that are currently out and about and what machines currently have them.

Now that this is done, we can proceed on with the plan to push our SSH keys over to our centos boxes. To start this, we need to create a new ansilbe_provision, this one I named ansible_provision_3, which will be linked at the bottom for better visualization, but I will go over the differences right here. The provision is the same as it was last week, however with a few main differences. First, I added a [centos_server] section, which lists the IPs of my centos boxes alongside the hostname, I got this data from the getIP command earlier. Next, I made a new sections [linux:server:children] and this is where I put centos_server. I am doing this primarily for playbook usage later, essentially data field references. I also need this in order to properly do an ansible ping test, which will be our first task. It looks like this below, but again at the bottom of the document is the actual file.

```TXT
[vyos]
10.0.17.102 hostname=fw-blue15 wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

[centos_server]
10.0.5.87 hostname=centos-1
10.0.5.85 hostname=centos-2
10.0.5.86 hostname=centos-3

[linux_server:children]
centos_server

[vyos:vars]
ansible_python_interpreter="/usr/bin/python3"
#ansible_connection=network_cli
#ansible_network_os=vyos
```
With this created, we can now run an ansible ping test to see if I can connect to my centos boxes via SSH. To do this we ran this command:

```bash
ansible centos_server -m ping -i ansible_provision_3.txt -u deployer --ask-pass
```
ansible calls the usage of the ansible command, centos_server refers to only use those IP’s in the centos_server section, -m ping signifies we want to use a ping command, ansible_provision_3.txt is our path to our provision text with our datafields, -u deployer signifies the user and --ask-pass is needed to use the command, since without it, the command will not go through. With this explained, the command should be able to go through just fine, which it does! With this done, we can begin the process to pass the ssh key over to centos.

We need to create our public key, to do that on our xubuntu box I ran the command

```Bash
ssh-keygen -o
```

Doing this generates the key, where we need to put in the path where this key will be saved alongside a passphrase. After that is done, we need to store the ssh key to the ssh agent, which will allow us to ssh into our centos boxes without the need of a password down the line. This is the command we ran.

```bash
eval $(ssh-agent)
ssh-add
```
With this section done, we can go ahead and create the ansible playbook to push our ssh keys, centos-ssh.yml. For this, I followed the video tutorial, and it will be posted below, but I will go over all of the commands listed. We start off with the name of what we are doing, which I named push key, and it will affect the centos_server machines. It is able to know these machines since we need to run the provision alongside with it. Our next task was to create the ssh directory, which it is able to navigate to /home/deployer and create the .ssh directory. It knows this since we explicitly state that what we want to create is a directory, we also set 0700 to it to have specific read/write access, this being the owner has read write and execute access.. Next we create the authorized_keys file in our .ssh directory. It follows the above layout, but this time we are explicitly stating that we are creating, or “touch” the file. Our next task is we need to copy over xubuntu’s key block over to our centos boxes. This is done by using the blockinfile. Which adds lines to a file. Its destination is the autorized_keys file we created in the previous section and we get our key information by using cata against our xubuntu’s id_rsa.pub file. Onto the next part, is create a sudoers dropin file 480, we create a new file the /etc/sudoers.d directory and then create a sployer entry within that 480 file which will allow deployer to sudo without the use of a password. Here is it what it looks like, but the file can be found at the bottom of the page.

```YAML
#Playbook adds delpoyer public key
- name: push key
  hosts: centos_server
  tasks:
    - name: create .ssh directory if it is not there
      file:
        path: /home/deployer/.ssh
        state: directory
        mode: 0700
    - name: create authorized_keys file
      file:
        path: /home/deployer/.ssh/authorized_keys
        state: touch
        mode: 0644
    - name: copy key block and append to authorized_keys
      blockinfile:
        dest: /home/deployer/.ssh/authorized_keys
        block: ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCffIKT2yBsYN975Gfa+YzmHxVJXSmmoWu7G24UGmstzd0nqbbibxtEyBAcUUsTPLjyEFfHAfdAg/k3SM867cFSHeLY6Ble8h0UvmIyiKpHBjDvOY1tCoE8YXnBmKLAeOmzHkmaPYTpX1fug4i4tT5bVIYNXwqcPgn1RdViRr2JVaPPL396RN1gSOe6UpF/pkyXu+MxDM+4KsmBemIWCpGHwdposHZFdzGhm4yYVt3Zxydtjj9bLJOvx5HBCBPcfEgLgXW1drXw3iUIQ7a5W74lEsc0lFuDOUGlEwCpNTCCDuec/+UQxFZnTJ7AbSbwSG7ulx0Nu2uh0oHNmLopOD1AbolLVKl0DsE8l2QsSDxQNUrxSEcscmxGRjEdx5nXikTcvsCTvKdfd+oqGcKNg9dOpdl8RDGjVQBAAkETVLtHA9ohS/66KhPLhG6FYn1ao452ykbw5hNPKR4hP4zRcX35QlmHzFKf5/yWRD9/bPAU+jKmfwcdzHE5SNWO5hkwgSs= ryan@xubuntu-wan
    - name: create sudoers dropin file for 480
      file:
        path: /etc/sudoers.d/480
        state: touch
        mode: 0440
      become: yes
    - name: create deployer entry in /etc/sudoers.d/480
      blockinfile:
        path: /etc/sudoers.d/480
        block: "deployer  ALL=(ALL) NOPASSWD: ALL"
      become: yes
```

With the playbook made, I can now run an anisble-playbook command to execute these changes:

```Bash
ansible-playbook -i ./ansible_provision_3.txt -u delpoyer -K --ask-pass centos-ssh.yml
```

Ansible-playbook signifies we are using a playbook with ansible, -i ./ansible_provision_3.txt points to the path with our provision data fields, -u deployer is the user we want to use, -K makes us a sudo user, --ask-pass to use our password to sign in, which is crucial, and centos-ssh.yml our the changes that will be run against the machine. We run this and now we wait, and thankfully everything went through! With this done, I should be able to now ssh into my vyos box, without the need of a password and then sudo without a password by doing this command:

```Bash
ssh deployer@10.0.5.85
sudo -i
```

Thankfully it works and now I can move onto the last part of the centos box, making our dhcp static routes!

To start every ansible process we need to start with a provision, this one being anisble_provision_4.txt. This takes our template from 3, but adds a little bit once more. After each field within our centos_server section, we add lan_ip=10.0.5.x, where the x represents whatever static IP I want to change that machine to. Next we added a new sections, [centos_server:vars], with device=ens192 under it, this is primarily used as a datafield for later, so we do not need to specit what interface we want to configure each time. This also signifies we are only doing this to our centos server boxes. Lastly, we added [linux_server:vars] with a few data fields under here. Gateway=10.0.5.2, the gateway for our BLUE15 network, prefix=24, how long each subnet is, name_Server=10.0.5.2, our name server for the network, domain=ryan.local, the domain I would want these boxes to connect to and anisble_user=deployer, to signify the user I want to specify:

```TXT
[vyos]
10.0.17.102 hostname=fw-blue15 wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

[centos_server]
10.0.5.87 hostname=centos-1 lan_ip=10.0.5.11
10.0.5.85 hostname=centos-2 lan_ip=10.0.5.12
10.0.5.86 hostname=centos-3 lan_ip=10.0.5.13

[centos_server:vars]
device=ens192

[linux_server:children]
centos_server

[linux_server:vars]
gateway=10.0.5.2
prefix=24
name_server=10.0.5.2
domain=ryan.local
ansible_user=deployer

[vyos:vars]
ansible_python_interpreter="/usr/bin/python3"
#ansible_connection=network_cli
#ansible_network_os=vyos
```

Next, onto our playbook, centos-networking. Once again, this will only affect the hosts in our centos_server, our first task is to change our boxes hostname. We can use the command hostname, followed by name with the field {{hostname}}, this will pull each individual hostname that matches the IP it is currently communicating with and apply it to the box. Every command here has become:yes here too, this makes it so all of the commands are run as a sudo user. Next, we are adding our host to the /etc/host file, this is done by using lineinfile, which changes the line 127.0.1.1 and puts in our {{hostname}}, much like how the command operated above. Next, for our networking script, however, much like our previous lab, we will be using a jinja file to be handling all of these adjustments. Our source is the files/centos/ifcfg-script.j2 and it will affect our /etc/sysconfig/network-scripts/ifcfg-{{device}} which should be our ens192 interface. Once the script is done being applied, the box will reboot and apply the changes.

```YAML
#Connfigures blueteaam ubuntu networking
- name: ubuntu_networking
  hosts: ubuntu_server
  tasks:
    - name: ubuntu_server
      hostname:
        name: "{{hostname}}"
      become: yes
    
    - name: add host to hosts file
      lineinfile:
        path: /etc/hosts
        line: '127.0.1.1   {{hostname}}'
      become: yes 

    - name: add host to cloud file 2
      blockinfile:
        path: /etc/cloud/cloud.cfg
        block: | 
          preserve_hostname: false
          hostname: {{hostname}}
      become: yes

    - name: push over the networking scripts
      template:
        src: files/ubuntu/ifcfg-script.j2
        dest: '/etc/netplan/00-installer-config.yaml'
        mode: 0644
        owner: root
        group: root
        force: yes
      become: yes
    
    - name: restart networking
      shell: "netplan apply && reboot"
      become: yes
      async: 1
      poll: 0
```

However, lets go over our jinja file right now, ifcfg-script.j2. TYPE=Ethernet will signify we are changing our ethernet interface information. PROXY_METHOD gets rid of the usage of a proxy. Same with BROWSER_ONLY getting rid of a proxy for browsers. BOOTPROTO = no means we are not using a specific boot protocol. DEFROUTE=yes tells the network manager that this connection should be assigned a default route. IPV4_FAILURE_FATAL=no says it should not fail trying to get an IPV4 address. IPV6INT=no says there should not be an ipv6 interface assigned. The next section is then personalized for each individual box, signifying its device ens, IP address, prefix, gateway, nameserver and domain name. The jinja file will be applied to each individual box and will make sure to apply the centos-1 information will be applied to the centos-1 box and nothing else. That is why we are using these {{}} fields instead of statically applying everything.

```Jinja
TYPE=Ethernet
PROXY_METHOD=none
BROSWER_ONLY=no
BOOTPROTO=none
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INT=no
NAME="{{ device }}"
DEVICE="{{ device }}"
ONBOOT=yes
IPADDR="{{ lan_ip }}"
PREFIX="{{ prefix }}"
GATEWAY="{{ gateway }}"
DNS1="{{ name_server }}"
DOMAIN="{{ domain }}"
```
We can now apply our anisble playbook, the command looked something like this:

```bash
ansible-playbook -i ansible_provision_4.txt centos-networking.yml
```

This will run a ansible-playbook, this one being centos-networking.yml using the ansible_provision_4.txt data fields. You may notice it looks pretty barren compared to the other commands, will this is because we no longer need to signify passwords while using SSH and we already defined the deployer user within the playbook! This should run fine, however for me, due to a myriad of random spelling errors, this took a bit to fully go through, however after a bit of debugging, I was able to get it working just fine! To make sure it is working, I used the getIP function again to make sure the IP changed over, and it did! Not only that, but I physically went to each box to see if the hostname changed as well. Thankfully, it did! Now we need to get moving onto the Ubuntu side of things. 

We have not used regular Ubuntu at this point, so our first order of business was to import the Ubutnu iso from our foster-synology folder. I stored this iso within datastore-2 and then went through the process to create a new virtual machine. I named the server Ubuntu, ESXi 6.7 for compatibility, Linux OS with Ubuntu x64 as the OS version. Once again, I stored the Virtual Machine to be stored on datastore-2. I gave my machine 2gb of memory, a 16 and 30 gb thin provisioned hard disk and then set the network adapter to be VM network. I made the CD/DVD drive point to my ubuntu iso, and with that I was able to get this machine to begin installation.

This ended up taking a very long time, but it ended up completing after sometime, I made a deployer user here and then I needed to get ready to clone this machine. To do this, I referenced back to the xubuntu-wan sysprep set up and cloned from github:

```Bash
git clone https://github.com/gmcyber/480/share
cd 480share/
nano ubuntu-sealer.sh
#Changed apt-get install open-vm-tools openssh-server from apt-get install open-vm-tools-desktop openssh- server
sudo -i
chmod +x ubuntu-sealer.sh
./ubuntu-sealer.sh
```

This will sysprep my Ubuntu box hopefully, which will allow me to clone it with little to no problem, this takes a little bit but once done, I delete the 480share directory and shutdown my system. Once done, I create a Base snapshot which will allow me to begin creating linked clones off of Ubutnu.

Now on my xubuntu box, I run my cloning script from earlier to create ubuntu-1 and ubuntu-2, and much like as in the top of the document, I need to adjust the network adapters to only be my BLUE15 network. II run the Get-VM command again to turn on my VMS:

```Powershell
Get-VM -Name Ubuntu-* | Start-VM
```

Once they are turned on, I go ahead and check to see if they get an IP…. which they do. A weird bug occured here, they both had the same IP address, now I don’t know if that is because I may have sysprepped incorrectly or what, but no matter what, they always had the same IP address, I needed to do something so I had to resort to going back to both of my boxes. On both of my boxes, I ran this command to get rid of my machineid, have it get reassigned and then reboot the system, by doing this, it makes them unique and therefore getting two different IPs. This was the commands I needed to run:

```Bash
sudo rm /etc/machine-id
sudo systemd-machine-id-setup
sudo reboot
```

Now when I go ahead and do the getIP function, I was able to get both of them to have a unique IP! I once again checked back with my fwblue15 server and they are both there just as they were earlier! Now we begin the ssh push process like before.

This time, with ansible_provision_5.txt, we follow what we did above, but fit it to be with our new ubuntu boxes. You can see the similarities below, instead of centos_server, it is now ubuntu_server and ubuntu_server is now under the linux_sever:children section. Besides those changes, they are essentially the same:

```TXT
[vyos]
10.0.17.102 hostname=fw-blue15 wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

[ubuntu_server]
10.0.5.89 hostname=Ubuntu-1
10.0.5.88 hostname=Ubuntu-2

[linux_server:children]
ubuntu_server

[vyos:vars]
ansible_python_interpreter="/usr/bin/python3"
#ansible_connection=network_cli
#ansible_network_os=vyos
```

Speaking of the same, our ping looks very similar as well:

```Bash
ansible centos_server -m ping -i ansible_provision_5.txt -u deployer --ask-pass
```
This is the same ansible ssh ping from earlier, but using our new provision txt file that has our ubuntu servers. Now this should have run smoothly, but it did not. I mentioned earlier I had to run that machine id command twice, but they were not at the same time, I needed to do it on the other box at this moment. You see when testing this before recording the demo, I got assigned an IP I already had previously, which caused issues that I could only think of fixing by resetting machine ID. Luckily, that did the trick., and I was able to do the ssh ping. I ran my ssh-add command again just to make sure everything works as well. With the ssh ping going through, we need to make a new playbook!

Our new playbook, ubuntu-ssh.yml once again looks similar to our last one, with the only new changes being the hosts affecting the ubuntu_server and not the centos_server. Everything else is almost 1:1:

```Yaml
#Playbook adds delpoyer public key
- name: push key
  hosts: ubuntu_server
  tasks:
    - name: create .ssh directory if it is not there
      file:
        path: /home/deployer/.ssh
        state: directory
        mode: 0700
    - name: create authorized_keys file
      file:
        path: /home/deployer/.ssh/authorized_keys
        state: touch
        mode: 0644
    - name: copy key block and append to authorized_keys
      blockinfile:
        dest: /home/deployer/.ssh/authorized_keys
        block: ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCffIKT2yBsYN975Gfa+YzmHxVJXSmmoWu7G24UGmstzd0nqbbibxtEyBAcUUsTPLjyEFfHAfdAg/k3SM867cFSHeLY6Ble8h0UvmIyiKpHBjDvOY1tCoE8YXnBmKLAeOmzHkmaPYTpX1fug4i4tT5bVIYNXwqcPgn1RdViRr2JVaPPL396RN1gSOe6UpF/pkyXu+MxDM+4KsmBemIWCpGHwdposHZFdzGhm4yYVt3Zxydtjj9bLJOvx5HBCBPcfEgLgXW1drXw3iUIQ7a5W74lEsc0lFuDOUGlEwCpNTCCDuec/+UQxFZnTJ7AbSbwSG7ulx0Nu2uh0oHNmLopOD1AbolLVKl0DsE8l2QsSDxQNUrxSEcscmxGRjEdx5nXikTcvsCTvKdfd+oqGcKNg9dOpdl8RDGjVQBAAkETVLtHA9ohS/66KhPLhG6FYn1ao452ykbw5hNPKR4hP4zRcX35QlmHzFKf5/yWRD9/bPAU+jKmfwcdzHE5SNWO5hkwgSs= ryan@xubuntu-wan
    - name: create sudoers dropin file for 480
      file:
        path: /etc/sudoers.d/480
        state: touch
        mode: 0440
      become: yes
    - name: create deployer entry in /etc/sudoers.d/480
      blockinfile:
        path: /etc/sudoers.d/480
        block: "deployer  ALL=(ALL) NOPASSWD: ALL"
      become: yes
```

Now to run the ansible playbook!:

```Bash
ansible-playbook -i ./ansible_provision_5.txt -u deployer -K --ask-pass ubuntu-ssh.yml
```

Same command explanation applies here from what I said above, with the notable changes being the provision and the yml. This ran perfectly fine for me the first time, and once again, I was able to ssh into and sudo without a password, this time to the ubuntu server boxes! Now to the final stretch, where it also holds a lot of differences.

One last similarity though, our last new provision, ansible_provision_6.txt. It appears similar to our number 4 provision used to statically route our centos boxes, but with our ubuntu address, hostnames, and their new lan_ips. Also new is the device ens160 being used instead, as these devices are being used on our Ubuntu boxes. Besides that, pretty similar to our number 4 provision, but with an Ubuntu flair to it:

```TXT
[vyos]
10.0.17.102 hostname=fw-blue15 wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

[ubuntu_server]
10.0.5.89 hostname=Ubuntu-1 lan_ip=10.0.5.14
10.0.5.88 hostname=Ubuntu-2 lan_ip=10.0.5.15

[ubuntu_server:vars]
device=ens160

[linux_server:children]
ubuntu_server

[linux_server:vars]
gateway=10.0.5.2
prefix=24
name_server=10.0.5.2
domain=ryan.local
ansible_user=deployer

[vyos:vars]
ansible_python_interpreter="/usr/bin/python3"
#ansible_connection=network_cli
#ansible_network_os=vyos
```

Now onto our ubuntu-networking.yml. At the start, it is pretty similar to our other networking yaml, but our first new command is adjusting the cloud.cfg file. We are adding our new hostname and setting preserve_hostname to be false, this will allow hostname changes to go through without it reverting back to the previously set hostname. This is done via blockinfile, which adds to the bottom of the document, instead of replacing specific lines. Our next change comes to the push of the networking script, our source is now the files/ubuntu/ifcfg-script.j2 and our destination now lies within the /etc/netplan/00-installer-config.yaml. This is needed as Ubuntu uses netplan for its networking changes. Our last change, besides our jinja file, is we reset networking with netplanapply && reboot now, instead of just a sleep 5 && reboot as used previously. With this, our playbook is done:

```Yaml
#Connfigures blueteaam ubuntu networking
- name: ubuntu_networking
  hosts: ubuntu_server
  tasks:
    - name: ubuntu_server
      hostname:
        name: "{{hostname}}"
      become: yes
    
    - name: add host to hosts file
      lineinfile:
        path: /etc/hosts
        line: '127.0.1.1   {{hostname}}'
      become: yes 

    - name: add host to cloud file 2
      blockinfile:
        path: /etc/cloud/cloud.cfg
        block: | 
          preserve_hostname: false
          hostname: {{hostname}}
      become: yes

    - name: push over the networking scripts
      template:
        src: files/ubuntu/ifcfg-script.j2
        dest: '/etc/netplan/00-installer-config.yaml'
        mode: 0644
        owner: root
        group: root
        force: yes
      become: yes
    
    - name: restart networking
      shell: "netplan apply && reboot"
      become: yes
      async: 1
      poll: 0
```

Our jinja file has the same name, ifcfg-script.j2, but is located within the ubuntu file path, this one is very different as net plans are very different in general. We first start by stating network, followed by the version we want to use, which will be 2. We then set our rendere to be networkd. We then specify our device, or in this case ens160:. Underneath here, we list dhcp4 to be no, to stop any dhcp ip being assigned. We then list our addresses, gateway4, and namerver search/addresses to refer to the provision txt data fields. We set up earlier:

```Jinja
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: no
      addresses: [{{ lan_ip }}/{{ prefix }}]
      gateway4: {{ gateway }}
      nameservers:
        search: [{{ domain }}]
        addresses: [{{ name_server }}]
```

With that, we can now run our playbook:

```Bash
anisble-playbook -i ansible_provision_6.txt ubuntu_networking.yml
```

This ran fine, mostly. The main issue I ran in here was with the jinja file, to apply our netplan changes. Not for any good reason sadly, I simply just kept messing up small details within the netplan, whether it be improper indentation of the netplann or me forgetting the ens160:, this took me a bit. However, once I found it out, it worked like a charm, and with that, the lab was complete.

# Link to files:

[Provision 3/ Centos SSH push](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/ansible_provision_3.txt)

[Centos-SSH playbook](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/centos-ssh.yml)

[Provision 4/ Centos Networking](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/ansible_provision_4.txt)

[Centos-Networking playbook](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/centos-networking.yml)

[Centos-Networking Jinja](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/files/centos/ifcfg-script.j2)

[Provision 5/ Ubuntu SSH](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/ansible_provision_5.txt)

[Ubuntu-ssh playbook](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/ubuntu-ssh.yml)

[Provision 6/ Ubuntu Networking](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/ansible_provision_6.txt)

[Ubuntu-Networking playbook](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/ubuntu-networking.yml)

[Ubuntu-Networking Jinja](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%207/ansible/files/ubuntu/ifcfg-script.j2)