# Milestone 11 - Super Ubuntu

This is a sad week, we need to blow away our ESXi server! After all of this hard work too... it shall be missed. Anyway we are replacing the ESXi server with an Ubuntu server. In theory, this part should not be difficult at all, all I need to do is to browse to my super-ipmi15, changed the mounted drive, turn on the ESXi server and put it into the boot menu, and then choose my Ubuntu server, however for some strange reason this was not working at all for about thirty minutes.

First, I went on over to the Virtual Media to of the Super micro GUI and then went into CD-ROM image. Once inside of there, I needed to simply change the path to my image, to be pointing to the Ubuntu 20.10 live server, once again stored within the foster-synology. After that, I would save my changes and mount the new drive. After that, I turn on my server and go into Remote Control to access the HTML option. I then grab  virtual keyboard so when the time comes I would hit the F11 button to go into the boot menu, where then I would choose the ATEN Virtual CDROM, and once done with that, Ubuntu would begin verification after I select it. For some reason, it was only showing ESXi for about half an hour while working on this part, despite following these specific steps multiple times. I don't even know how I got it to work ultimately, the only thing I can think of is one time I accidently clicked on the UEFI option and it was there, which cause me to reboot and choose the right option the second time, and once again, it was there. Whatever the reason for, I got this to work so I proceeded on with the lab, also known as waiting for verification for about 15 minutes.

Once verification was done, I just followed the installation steps, choose English, made sure my eno2 interface got a DHCP IP, choose my disk drive, made a Deployer account/choose a server name of super15 and installed OpenSSH while installing. Once done with that, we were back to waiting for the installation to complete, and once done with that, I rebooted the Ubuntu server so it could boot properly. Once again, more waiting but once done, I was all set to continue.

I made sure to take note of my DHCP IP address, as I will need it to use it so I can ansible into the server and get it prepared for the rest of the lab, which in my case was 192.168.3.122. Now that I have that, I went on over to my xubuntu-box located on cyber.local. As mentioned earlier, I am going to make all of my needed changes via ansible, so a playbook and a provision text file will be needed to operate. First, lets go over my text file.

```TXT
[ubuntu_server]
192.168.3.122 hostname=super15 lan_ip=192.168.3.25

[ubuntu_server:vars]
device=eno2
gateway=192.168.3.250
prefix=24
name_server=192.168.4.4
domain=cyber.local
ansible_user=deployer
```

All this provision TXT document does it list the Ubuntu server that I will be targeting with Ansible. I listed the IP it is currently found at, and then proceeded to list some data fields, such as the hostname, the new IP, device interface, and so on and so forth. Once I was done with that, I needed to create the playbook.

```YAML
#Ubuntu Network
- name: ubuntu-networking
  hosts: ubuntu_server
  tasks:
    - name: ubuntu_server
      hostname:
        name: "{{hostname}}"
      become: yes

    - name: add host to hosts file
      lineinfile:
        path: /etc/hosts
        line: '127.0.1.1  {{hostname}}'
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
      shell: "sleep 5 && reboot"
      become: yes
      async: 1
      poll: 0
```

If you have seen the other tech journals at this point, this should look very similar to you. It is almost the same playbook that I used in prior weeks to set up networking for Ubuntu boxes. I changed the hostname, add it to the hosts file, use a jinja script to create a seperate yaml that will be used to push the new netplan, and then I reset the box, pretty simple at this point due to the amount of work we have had with Ansible so far. The Jinja script I used is also very similar.

```Jinja
network:
  version: 2
  renderer: networkd
  ethernets:
    eno2:
      dhcp4: no
      addresses: [{{ lan_ip }}/{{ prefix }}]
      gateway4: {{ gateway }}
      nameservers:
        search: [{{ domain }}]
        addresses: [{{ name_server }}]
```

Using the data fields that I specified in the Provision text file, this jinja script will create a YAML for the netplan, specifying the address to be used, prefix, gateway, domain and name server. The only thing I could have changed, is sense I specified the device in the Provision, I could have used the data field, instead of hard coding in the eno2 interface, but I did not catch that until just now. With this completed though, I went ahead and tried to run the code, as usual there were some fixes that I needed to complete, mainly with the spelling and spacing of text within the YAML. However, there was another issue, for some reason I was getting an SSH connection error when I was attempting to use my ansible file that I never noticed before, nonetheless I found the issue, I needed to install an application called sshpass by running **apt-get install sshpass** and once completed, I was able to complete the ansible just fine. Another issue popped up here though, as you can see in my code I have posted, I have the correct lan_ip set, the ESXi one, however when I first ran this, I set it to be the same IP as my Super-IPMI server. This took a very long time for me to trouble shoot as I didn't realize my mistake until much later. I needed to SSH into the address I set and then change it back to what it was supposed to be, which thankfully worked. Not only that but I had to wait around for about 30 minutes to see if my Super-IPMI got its correct IP back, which thankfully it did.

We are not exactly done yet though, the requirement here is to SSH into this ubuntu server without a password, a task I have done previously, so it should not pose that much of a threat to me. I needed to do about three steps essentially, create a new SSH key, copy the SSH id over to the ubuntu box, and then attempt an SSH. These were the commands I ran in order to get this to work/

```Bash
ssh-add /home/champuser/Desktop/key/ubuntu-key
ssh-copy-id /home/champuser/Desktop/key/ubuntu-key deployer@super15.cyber.local
ssh deployer@super15.local
```

Thankfully, running all of these commands worked for me on my first try, allowing me to SSH into my Ubuntu box without a passwords.=

Our next step is to install Docker onto our Ubuntu box, a process made very easy as the steps for our installation are very well documented, the only fix we will have to do is when it comes to installing the correct version, we will need to change it to the focal version, 20.04, instead of our current version, 20.10. Anyways, these are the steps to follow in order to install docker properly.

```Bash
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   focal \
   stable"
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

In simple terms, we made sure our Ubuntu was fully up to date first, and once it was, we downloaded the packeges to use a repository over HTTPS. We then needed to grab Docker's GPG key over curl and then to make sure it was the correct key by using apt-key. Now that this is done, we can set up the repository to the focal version. I then proceeded to finally install the docker engine. This took no time at all and I encountered no issues, and once that was done I ran the **sudo docker run hello-world** command in order to ensure that I installed it right, which I did and allowed me to continue on to the next part.

Now, I needed to create a new named user, and not only that, but put it within the sudo, adm, and the docker group, a task that is quite simple.

```Bash
sudo adduser ryan
sudo usermod -a -G sudo,adm,docker ryan
```

No issues encountered here, and once I was done, I SSH'd into my new named user and ran the id command to see if my changes worked, which they did!

Under this account now though, we need to install docker compose. all this is a long one lined command which once again, the docker website contains. Once it is installed though, we need to make sure it is an executable, so we will need to chmod it, and when complete, we will run the docker-compose -v command to make sure it installed correctly, allowing us to move onto the final part.

```Bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo shmod +x /usr/local/bin/docker-compose
docker-compose -v
```

Another very easy part, and now onto the final part of this milestone. Using sshfs, which allows us to use visual studio code to interact with and change specific files on a server without a GUI. To start this, I needed to clone my git page onto my Ubuntu box, a very quick process overall. Once done with that, I switched into the folder and created a new one named docker, which will be used momentarily. Over onto my xubuntu box, I installed the packge of SSHFS, and then created a new folder within my Desktop folder called super15-mount. With this new folder, I ran a SSHFS command which will link this folder to the Docker folder created on my Ubuntu server.

```Bash
sshfs ryan@super15:TECHJORUNALPAGE/docker super15-mount
```

The command completed with no error, which to test to see if this worked, I created a file named sshfs-test within the super15-mount folder with just hte words sshfs-test within. I went over to my Ubuntu box now and ran a ls command, and there it was! For a final test, back on my xubuntu box, I opened up this new file in Visual Studio and proceeded to make more edits to it, which whenever I did I went over to the ubuntu box to make sure it did, which was true! With this, I have completed this milestone.

# Link to this weeks Demo:

* [[Milestone 11 Demo]]

