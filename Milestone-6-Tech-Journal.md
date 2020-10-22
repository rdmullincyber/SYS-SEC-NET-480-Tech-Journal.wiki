# Milestone 6 - Blue Network and VYOS Provisioning with Ansible

## 10/20/20

### Milestone 6.1

For this part of the demo, I need to begin the deployment of my fw-blue15 firewall, however in order to do that, I need to first make a couple of things first. The first one being the BLUE15-LAN network for it to connect to. We could do this within a GUI, but we are needed to make a Powershell function to do this. While I have created Powershell functions before, it has been a while so I need to make sure I remember exactly how to.

After reading up a bit, I feel confident enough to begin to make my function. I first start off by calling a function, followed by the name of my function, which in this case would be createSwitch. Once done with that, I need to begin to set up my parameters, or Params, which for this I added two strings, being $h and $n. $h represent the name which would be used for the VMhost, while $n represents the name of the new network switch you will be creating. Once I have done this, we can begin getting into the function. I start off by creating a variable named $esx_Hostname, within this variable I use the command Get-VMhost -Name $h. I needed to do this in order to store the data of the VMhost to be used for later. Once done with that, I created a new variable called $virtualSwitch. Within this variable the New-VirtualSwitch command is run, where we need to define the VMhost, which is stored within $esx_Hostname, and then the name of our new switch, which for me is BLUE15-LAN. I also added the line -ErrorAction Ignore, in case someone tries to create a switch that is already made. To end off this function, I run the New-VirtualPortGroup command, which takes the $virtualSwitch and the name from $n once more, to create our new port group. With this, the function is finished, in order to use it properly interactive, I need to run the script first in order for it to be loaded within the functions memory, or I could add it to a new separate script, but for this case I thought this was what we needed to do. In the end it looked something like this:

```Powershell
function createSwitch{
Param ([string]$h,[string]$n)
$esx_Hostname = Get-VMhost -Name $h
$virtualSwitch = New-VirtualSwitch -VMHost $esx_Hostname -Name $n -ErrorAction Ignore
New-VirtualPortGroup -VirtualSwitch $virtualSwitch -Name $n
}
```
With me done creating this function, I ran it, and it was able to successfully make the new switch! I did face a little bit of difficulty off of a pretty dumb mistake. Instead of putting string I put int and was confused as to why none of my inputs were working, not realizing that it was because integers cant process the commands I was trying to use. Essentially, an integer would not know what to do with “super15.cyber.local” but a string would. Anyway it ended up looking like this when I ran it interactively:
```Powershell
createSwitch -h “super15.cyber.local” -n “BLUE15-LAN”
```
The lab mentions a utility.ps1 script to add this too, but I will add this alongside any other functions I need to make for this lbab and show it running after the fact. However, now that we have made this function we need to move onto the next part.

We need to create our fw-blue15 box now, however instead of just using our cloner script from the previous week, we are going to be using data fields for our variables. I have never done anything like this before so this is going to take me a little bit I believe. First thing first, I need to create a json file where all of my data fields will be held. This part ended up being pretty simply, as all I need to do is essentially create variables that my clone script will use. For example, the “vcenter_server” contains the name of my server, “vcenter.ryan.local” separated by a semi colon. Each line needs a comma at the end of it to seperate each other, while being completely within two curly brackets. It ended up looking something like this:

```JSON
{
    "vcenter_server" : "vcenter.ryan.local",
    "esxi_server" : "super15.cyber.local",
    "base_folder" : "BASE-VMS",
    "preferred_network" : "480-WAN",
    "preferred_datastore" : "datastore1-super15"
}
```
Now that our JSON file is done, we need to edit the cloning script. I ended up making a copy of my original just in case I really messed something up. From what I understand, I essentially need to make sure that the script has access to my cloner.json file, and if it does, it will use the data fields that I provided, but if it can not, it will default to being interactive mode. To start off, I made the variable $configuration_path = “cloner.json”, as a way to point to where my json file was. After that, I did $interactive = $true, this was done in order to make it so the script would go to its default method of working incase it can not use the interactive mode. Finally I added an empty $conf = “” variable to be populated if the script is able to recognize my cloner.json file.

Moving on, I created an if statement, and within it, it would use Test-Path $configuration_path to see if it can reach my json file. If it does, $interactive would switch to $false, turning off the option to use it, while storing the $conf file with a Get-Content command to get and convert the data fields from my JSON file. If the script can not complete the if statement, it goes to an else command, which writes out that the command will be using interactive mode.

From here on out, the command has two options for most commands, if $interactive still equaled $true, you would be inputting the command like normal, however, if $interactive was turned off by the script being able to Test-Path to my json file, it would use the data fields I provided. While confusing, I will show off a small snippet of what this looks like:

```Powershell
$configuration_path = "cloner.json"
$interactive = $true
$conf=""
if(Test-Path $configuration_path){
    Write-Host "Using Saved config"
    $interactive = $false
    $conf = (Get-Content -Raw -path $configuration_path | ConvertFrom-Json)
}else{
    Write-Host "Interactive Mode"
}
if($interactive){
    $connection = Read-Host -Prompt 'Input your VI server'
    Connect-VIServer -Server $connection
    if (-not $?) {
        throw "Failed, make sure you are inputting the correct server or credentials"
    }
}else{
    Connect-VIServer -Server $conf.vcenter_server
}
```
This type of structure was applied to the rest of the original cloning script, with the exception of the default network that the vm will connect to. To do this, I needed to use a new command, this one being New-NetworkAdapter. The command needs the field of the VM name that the user would provide, alongside the default network, which in this case according to the json file, would be 480-WAN. It will also always start connected, using a specific flag, it looked something like this, however if you want to see the whole script, I will have a link to it at the bottom:


```Powershell
if ($interactive){
    $networkq = Read-Host -Prompt 'What network would you like to connect to?'
    $network = New-NetworkAdapter -VM $newvm -NetworkName $networkq -StartConnected -ErrorAction Ignore
    if (-not $?) {
        throw "Failed, make sure you are inputting the correct Datastore Name"
    }
} else {
    $network = New-NetworkAdapter -VM $newvm -NetworkName $conf.preferred_network -StartConnected -ErrorAction Ignore
}
```
With this done, I ran the script to see if it would use my data fields, and to my surprise, it worked! The only real issues I had here were simple spelling mistakes, due to this it would be able to read the data within the data-fields correctly, but it was an easy enough error to catch, and once I did I was able to create the new fw-blue15 box!

Once this was done, I needed to adjust my fw-blue15 box a bit. While it was cloned properly, due to the default-network adding another 480-WAN, that combined with there being some other networks that were not needed, I need to remove them. I decided to remove the two additional interfaces manually, leaving the creation of a new function to switch the other 2. I ended up creating a function known as setNetwork, and within this function there are three Params. $vmname, to signify the name of the vm, $preferredNetwork, to list the network to switch too and then $numInterface, to signify which network in the array we are switching. The function starts off by creating a new variable, $vm that contains the command Get-VM with the name flag, which is filled by the $vmname. After that we have another new variable, $interfaces, which contains the variable $vm followed by a | that contains the command Get-NetworkAdapter to list the array of networks. The function ends with $interfaces taking the $numInterface listed earlier, followed by a | with the Set-NetworkAdapter command that takes $preferredNetwork for the Network Name flag. This took a bit for me to piece together, as I am unfamiliar with most of these commands. However, after a bit of research, I was able to piece it together. The function ended up looking like this:

```Powershell
function setNetwork{
    Param ([string]$vmname,[string]$preferredNetwork, [int] $numInterface)
    $vm = Get-VM -Name $vmname
    $interfaces = $vm | Get-NetworkAdapter
    $interfaces[$numInterface] | Set-NetworkAdapter -NetworkName $preferredNetwork
    }
```

I ran the function two times in order to fix my network interfaces, they looked like this:

```Powershell
setNetwork -vmname “fw-blue15” -preferredNetwork “480-WAN” -numinterface 0
setNetwork -vmname “fw-blue15” -preferredNetwork “BLUE15-LAN” -numinterface 1
```

Our first interface, listed as array 0, was the interface we needed to set as 480-WAN, while the second interface, array 1, needed to be BLUE15-LAN. Both of these VM interfaces were already on, so no further commands were needed. I also assume to be adding this to a utility script at some point.

At this point, I turn on my fw-blue15 Vm using powershell CLI and testing to see if DHCP automatically signs an IP, which it does! However, a function needs to be made in order for an ansible book to recognize the IP.

Much like every other function, I start by listing functions, followed by my new function name, being getIP in this case. Only one Param in this case, being $vmname, which will be used for the Get-VM command, which is listed under a variable $vm. Once we have signified the $vm variable, we can then use it to list out the IP address, by adding some extra characters at the end of the command. I did this twice, once with just the characters and once again with write-host. It ended up looking something like this:

```Powershell
function getIP{
    Param ([string]$vmname)
    $vm = Get-VM -Name $vmname
    $vm.Guest.IPAddress[0]
    write-host $vm.Guest.IPAddress[0] hostname=$vm.Name
    }
```
In this case, the command I ran looked like:


```Powershell
getIP -vmname fw-blue15
```

I was able to get the IP right away! Once again, with the other functions, I will be adding this to a utility script at the end.

Now that we are done with the functions, we need to get the ansible set up. First then I needed to do was install some applications that anisble needs, such as ansible its self, sshpass to send over the ansible playbooks, and python3-paramiko for an interpreter. Once that has been installed, I ended up making a few directories and files within my /home/ryan/Desktop directory. First thing was I made a new directory ansible, by using the command **mkdir anisble**, within the ansible directory, I made another directory, files, and within files, I made a directory vyos. This was done in order to better keep my files in check. Once done with that, I needed to make an ansible.cfg file. Within the config file, I needed to turn off host key checking, to allow the playbook to run without needing an SSH key. Now that I am done with that, I made a file in my ansible directory called ansible_provision.txt. Ansible needs to use this in order to run the playbook correctly. It ended up looking something like this:

```TXT
[vyos]
10.0.17.102 hostname=fw-blue15 wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.0/24 name_server=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter="/usr/bin/python3"
#ansible_connection=network_cli
#ansible_network_os=vyos
```

Under the vyos section, is the IP address of my fw-blue15 box at the time, so it knows what box to apply the playbook too. Followed by a bunch of variables that will be used within my playbook and my jinja file. This was done so I didn't need to repeat specific IP addresses over again and just use variables. Within the vars section, is the interpreter that ansible will use. With this done, I can go ahead and make the playbook.

The playbook ended up being pretty simple:

```YAML
#Playbook configures a blue team vyos router
- name: vyos
  hosts: vyos
  tasks:
    - name: load from jinja template
      template:
        src: files/vyos/config.sh.j2
        dest: /tmp/config.sh
        mode: u+rwx
    - name: run the script
      shell: nohup /tmp/config.sh &>/tmp/out.txt &
```


The name and hosts signify that my VM I am configuring is a vyos box with a vyos hostname. Next are the tasks that will be run, the first one is loading a jinja template. This is very useful as we do not need to put all of our changes within the playbook, rather in the jinja file where we would just have regular vyos commands. It lists the source of the jinja file, which will be in my files/vyos directory, where the script will be placed in vyos, /tmp/ and renamed to be config.sh, while it will have read, write and execute access. It ends off with the script being ran, however the way the script will be ran, is that it will not disconnect upon the IP Address being change,, as if it was, we would lose connection. Now that that playbook is done, we can go ahead with the jinja file, which looks like this:

```Jiinja
#!/bin/vbash
source /opt/vyatta/etc/functions/script-template
configure
set interfaces ethernet eth1 address "{{ lan_ip }}/24"
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address "{{ lan }}"
set nat source rule 10 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop " {{ gateway }}"
set service dns forwarding allow-from "{{ lan }}"
set service dns forwarding listen-address "{{ lan_ip }}"
set service dns forwarding name-server "{{ name_server }}"
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name "{{ hostname }}"
set system name-server "{{ name_server }}"
delete interfaces ethernet eth0 address 'dhcp'
set interfaces ethernet eth0 address "{{ wan_ip }}/24"
commit
save
run reboot now
```
The jinja files start off with a shebang to use vbash, a vyos specific bash shell, followed by a source path for scripts to be run I believe. Afterwards, these are all basic vyos commands to get our box up and running, such as changing interface addresses, setting source rules, dns forwarding, and once done, the box will commit, save and reboot.

Now that we are done with the all we need, I went over to my vyos box and turned on ssh with the listen address of 0.0.0.0, in order for ansible to be able to ssh over and apply the changes. With that donne, I opened up a terminal in the ansible directory, and ran this command:

```bash
anisble-playbook -i ansible_provision.txt -u vyos --ask-pass vyos-config.yml
```

This command allows my ansible playbook to be run, using the provision txt to be used as a reference for variables. The command needs to have a username defined and have the ask pass flag in order for sensible changes to go through. I was able to run this command and have it run! I go and check over to my firewall vm and it begins to reset, knowing this confirms to me that the changes are going through!

However, I did have an issue, for some reason my hostname was not changing! I ended up spelling it wrong within my provision txt, however when I changed it, I didn't save changes to all of my files, which caused the changes not to go through at all. Once I did this, the firewall hostname was able to change!

Finally, I need to make a new ansible playbook for a DHCP server to be ran on my firewall server. The provision and the playbook looked very similar, I will list the provision, followed by the playbook:

``` TXT
[vyos]
10.0.17.200

[vyos:vars]
ansible_python_interpreter="/usr/bin/python3"
#ansible_connection=network_cli
#ansible_network_os=vyos
```

```YAML
#Playbook configures dhcp on vyos
- name: vyos
  hosts: vyos
  tasks:
    - name: load from jinja template
      template:
        src: files/vyos/config2.sh.j2
        dest: /tmp/config.sh
        mode: u+rwx
    - name: run the script
      shell: nohup /tmp/config.sh &>/tmp/out.txt &
```

Pretty similar right? The provision now lists the new IP for my firewall, and got rid of the variables as they are largely not needed for this. The playbook is almost exactly the same, only change the source file to list a new jinja file I made to perform the changes.Speaking of:

```JINJA
#!/bin/vbash
source /opt/vyatta/etc/functions/script-template
configure
set service dhcp-server
set service dhcp-server global-parameters "local-address 10.0.5.2;"
set service dhcp-server shared-network-name BLUE15 authoritative
set service dhcp-server shared-network-name BLUE15 subnet "10.0.5.0/24" default-router "10.0.5.2"
set service dhcp-server shared-network-name BLUE15 subnet "10.0.5.0/24" dns-server "10.0.5.5"
set service dhcp-server shared-network-name BLUE15 subnet "10.0.5.0/24" domain-name "blue15.local"
set service dhcp-server shared-network-name BLUE15 subnet "10.0.5.0/24" lease "86400"
set service dhcp-server shared-network-name BLUE15 subnet "10.0.5.0/24" range "BLUE15-POOL" start "10.0.5.75"
set service dhcp-server shared-network-name BLUE15 subnet "10.0.5.0/24" range "BLUE15-POOL" stop "10.0.5.125"
commit
save
```

These commands, based off of what the video suggested, is what my dhcp-server should be configured to look like. The only difficult part when it came to this, was making sure everything was in quotations that needed to be, such as IP’s and names of the ranges/network name, and a small mistake that ended up costing me about two hours. You see, with the dhcp server pool ranges, you need a start IP and a stop IP, which I listed two separate IP’s to be the start and stop, however I listed both of them as start instead of being start and the other being stop. Because of this, the changes would not be able to run at all. I found this out by trying to run the script locally, and seeing what was causing the issue to why it wouldn't run, since ansible does not list those problems. Once I did that, I reverted to pre script, and ran the ansible playbook by doing this in order for my changes to go through:

```bash
anisble-playbook -i ansible_provision_2.txt -u vyos --ask-pass vyos-config-2.yml
```
Once done with this, I am all complete with this lab, however, I made a utility script quickly, since the functions I made were wanted to be put into one. As I explained all of these commands already, I will just list out what it looks like as well as providing links below:

```Powershell
$connection = Read-Host -Prompt 'Input your VI server'
Connect-VIServer -Server $connection
if (-not $?) {
    throw "Failed, make sure you are inputting the correct server or credentials"
}
function createSwitch{
    Param ([string]$h,[string]$n)
    $esx_Hostname = Get-VMhost -Name $h
    $virtualSwitch = New-VirtualSwitch -VMHost $esx_Hostname -Name $n -ErrorAction Ignore
    New-VirtualPortGroup -VirtualSwitch $virtualSwitch -Name $n
    }
function setNetwork{
        Param ([string]$vmname,[string]$preferredNetwork, [int] $numInterface)
        $vm = Get-VM -Name $vmname
        $interfaces = $vm | Get-NetworkAdapter
        $interfaces[$numInterface] | Set-NetworkAdapter -NetworkName $preferredNetwork
        }
function getIP{
            Param ([string]$vmname2)
            $vm = Get-VM -Name $vmname2
            $vm.Guest.IPAddress[0]
            write-host $vm.Guest.IPAddress[0] hostname=$vm.Name
            }
createSwitch -h "super15.cyber.local" -n "BLUE15-LAN" 
setNetwork -vmname "fw-blue15" -preferredNetwork "BLUE15-LAN" -numInterface 1
getIP -vmname2 fw-blue15
```

Past the connection part, all of my functions have been listed! And with that, the lab is done!

Link to scripts:
[virtual switch function](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/function%20createSwitch.ps1)
* Contains my function used to create virtual switch

[New Cloner](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/connector1a.ps1)
* Contains my remade cloner script which uses json data fields

[JSON](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/cloner.json)
* Contains the JSON data fields

[Utility Script](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/utility.ps1)
* Contains the new utility script

[ansible config](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/anisble.cfg)
* Contains ansible config

[Ansible Provision 1](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/ansible_provision.txt)
* Provision to configure my VYOS

[Ansible Provision 2](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/ansible_provision_2.txt)
* Provision to add DHCP to my vyos box

[Ansible Provision 1](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/vyos-config.yml)
* Playbook for VYOS

[Ansible Provision 2](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/vyos-config-2.yml)
* Playbook for VYOS DHCP

[Jinja 1](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/config.sh.j2)
* Jinja script for VYOS

[Jinja 2](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/config2.sh.j2)
* Jinja script for VYOS DHCP

[IP Function](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/function%20getIP.ps1)
* Function for grabbing a VM IP

[Network Set function](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%206/function%20setNetwork.ps1)
* Function for setting a network










