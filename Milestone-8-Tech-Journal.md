# Milestone 8: BLUE15.LOCAL

This is gonna be a big one, so lets get right into it

## 8.1

The first thing I needed to do was create a Baseline image for the Microsoft Server 2019 core. To do this, I took the ISO from the foster-synology share folder, and from there followed the usual steps to get a VM up and running. I didn’t know exactly what to give for this, so I ended up giving it the same amount of specs as the Server 2019 GUI had. 2 40GB HDD and 4gb of memory. I also at this time set my CD drive to the core ISO and had the network adapter set up to VM Network. Once done, I boot up the server and began to sysprep it.

I went through the installation smoothly, and when I was able to assign the Administrator password, I did. Once logged in, I began to repeat steps from the Server 2019 sysprep. Firstly, I **sconfig** in order to turn off manual updates, run through all the updates manually, which took about an hour, and set my date and time to be EST. Not a hard process but a long one.

After that I began to make a Deployer account, once again using code from the Server 2019 sysprep.

```Powershell
$Password = Read-Host -AsSecureString
New-LocalUser "Deployer" -Password $password -FullName "Deployer" -Description "Deployer"
Add-LocalGroupMember -Group "Administators" -Member "Deployer"
```

Once done with that, I needed to install OpenSSH in order to ensure SSH connection between my xUbuntu-WAN and this box. I did it this way.


```Powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowershell\v1.0\powershell.exe" -PropertyType String -Force
```

At this point, I reset my box, knowing that I would have to in order to run sysprep correctly. Once that was done, I needed to run sysprep, but as the core doesnt have a GUI, I needed to navigate to the correct directory to run that. Not only that, but within my root directory, I made an unattend.xml file, this was done as when you get done with the sysprep and go to log into the box, you would need to go through an OOBE which takes some time. The unattend.xml file was given to me and looks like this:

```XML
<?xml version="1.0" encoding="utf-8"?>
<unattend xmlns="urn:schemas-microsoft-com:unattend">
    <settings pass="oobeSystem">
        <component name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS" xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
            <OOBE>
                <HideEULAPage>true</HideEULAPage>
                <HideLocalAccountScreen>true</HideLocalAccountScreen>
                <HideOEMRegistrationScreen>true</HideOEMRegistrationScreen>
                <HideOnlineAccountScreens>true</HideOnlineAccountScreens>
                <HideWirelessSetupInOOBE>true</HideWirelessSetupInOOBE>
                <NetworkLocation>Home</NetworkLocation>
                <ProtectYourPC>3</ProtectYourPC>
                <SkipMachineOOBE>true</SkipMachineOOBE>
                <SkipUserOOBE>true</SkipUserOOBE>
                <UnattendEnableRetailDemo>false</UnattendEnableRetailDemo>
            </OOBE>
        </component>
    </settings>
</unattend>
```
Once that was made, I navigated to Sysprep and ran this command:


```Powershell
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\Users\deployer\unattend.xml
```

With that, server 2019 core is just about done. I made sure to delete the VM Network interface as my sysprep script creates one automatically, and it will overwrite the first slot this was, removed the ISO from the disk drive and then took a Base snapshot.

Now on my xUbuntu box, I need to create a linked clone, using my powershell script that utilizes my json for datafields. This was quite simple as I am used to running it at this point, input my credentials, choose the server Core, snapshot and name it, in this case dc-blue15, and with that it should be done. However, I encountered an issue, my credentials weren’t working! I knew exactly what the issue was though, they expired! On my Windows Server GUI I logged into that user where I was prompted to reset the password which I did. I would have made sure it would not expire but I am unsure how much longer we will have these boxes for so I decided against it. Anyways, I run through the script again and this time it works! Now with that, we need to statically assign an IP to this machine.

We need to get the MAC address first to accomplish this, I decided to make a quick function that would do this for me, and whenever I would need to again. It looked like this, but alongside all my code you can find it at the bottom as well.

```Powershell
function getMAC{
    Param ([string]$vmname,[string] $InterfaceChoice)
    $vm = Get-VM -Name $vmname
    $vm | Get-NetworkAdapter| Select-Object NETWORKNAME, MacAddress
    }
```
This means, when I run **getMAC -vmname dc-blue15** I will get my MAC address which I do! I should mention but don’t turn the box on yet! It would get DHCP to assign it a new address which we do not want just yet. Now that I have the MAC address though, we can go ahead and begin to statically assign the IP. 

To do this, I needed to create a new Ansible Provision, which at first glance looks a lot like the older ones, but I changed around some things here, mainly uncommenting the last vyos section in order to get ansible commands to go through. This is what it looked like at the time:

```TXT
[vyos]
10.0.17.200

[centos_server]
10.0.5.11 hostname=centos-1.Name
10.0.5.12 hostname=centos-2.Name
10.0.5.13 hostname=centos-3.Name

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
ansible_user=vyos
ansible_python_interpreter="/usr/bin/python3"
ansible_connection=network_cli
ansible_network_os=vyos
shared_network_name="BLUE15"
dhcp_subnet="10.0.5.0/24"
static_map_name="dc-blue15"
```

However, this is only part of the story, I also need to create a new playbook to statically assign the IP address to the MAC. Running down what happens, essentially it targets the VYOS host and when you run it, it asks for two prompts, the IP you want to assign, and also the MAC address of the host. After that, a task is completed where it runs through a VYOS set service dhcp-server command, with variables taken from the Provision and the Playbook to create static mapping for the IP and the MAC. It looked like this:

```YAML
#Playbook configures a static map to your fw
- name: vyos
  hosts: vyos
  vars_prompt:
    - name: mapped_ip
      prompt: What IP do you want static mapped
      private: no
    - name: mapped_mac
      prompt: What is the host MAC
      private: no
  tasks:
    - name: Show configuration on ethernet devices eth0 and eth1
      vyos_config:
        lines:
        - "set service dhcp-server shared-network-name {{shared_network_name}} subnet {{dhcp_subnet}} static-mapping {{static_map_name}} ip-address  {{ mapped_ip }}"
        - "set service dhcp-server shared-network-name {{shared_network_name}} subnet {{dhcp_subnet}} static-mapping {{static_map_name}} mac-address  {{ mapped_mac }}"

```

A pretty simple playbook, but it didn't work for me the first couple of times. I eventually came to realize that it was taking the wrong information, the Ansible_Provision, so I needed to change some fields around, primarily the static_map_name and shared_network_name, but after a bit of tinkering I got it to work! I SSH’d into my VYOS box and ran the show service dhcp-server command and there was my IP address! Not only that but I was able to SSH into the core using **ssh Deployer@10.0.5.5** and I was able to run IPConfig /all to see it be assigned alongside it being assigned via DHCP. Lastly, I went back into my VYOS box and I ran the command **tail -n 500 /var/log/messages | grep 10.0.5.5** to see the DORA process of the IP being assigned! With that done, I need to being to create another new playbook. This time to statically assign the IP address to the box, not just have it via DHCP.

I added to my newly created provision, this time adding some new sections for my windows domain controller and servers. This was done so I could utilize this information as data fields later, as well as to signify what boxes will be affected here. You will be seeing some other information here that I will not go over just yet, as this was the most up to date version of it, but it will be explained later.

```YAML
[vyos]
10.0.17.200

[centos_server]
10.0.5.11 hostname=centos-1
10.0.5.12 hostname=centos-2
10.0.5.13 hostname=centos-3

[centos_server:vars]
device=ens192

[windows:children]
windows_server
windows_workstation
[windows:vars]
ansible_shell_type=powershell
device=Ethernet0
base_dc=blue15

[server:children]
centos_server
windows_server

[windows_workstation]
10.0.5.90 hostname=Workstation-1
10.0.5.91 hostname=Workstation-2

[windows_server:children]
domain_controller
file_server

[domain_controller]
10.0.5.5 hostname=dc-blue15
[file_server]
10.0.5.6 hostname=vanhalen-blue15

[all:vars]
gateway=10.0.5.2
prefix=24
netmask=255.255.255.0
name_server=10.0.5.2
domain=blue15.local
ansible_user=Deployer

[vyos:vars]
ansible_user=vyos
ansible_python_interpreter="/usr/bin/python3"
ansible_connection=network_cli
ansible_network_os=vyos
shared_network_name="BLUE15"
dhcp_subnet="10.0.5.0/24"
static_map_name="dc-blue15"
```

I created a new playbook as well. This time only targeting my Domain Controller/Server Core. It starts for the adminpassword which will be applied to the admin user as we see in the first task. After that it makes sure that we are on EST, and have the correct hostname which gets taken from the provision. It then cerates a new directory, for the sole purpose of having a place to store and run my jinja script which would do most of the heavy lifting in terms of mapping the IP address.

```YAML
#Playbook configures a static map to your fw
- name: windows-networking
  hosts: domain_controller
  gather_facts: no
  vars_prompt:
    - name: adminpassword
      prompt: What will be the password for local and domain administrator
      private: yes

  tasks:
    - name: set the local Administrator
      win_user:
        name: Administrator
        password: "{{ adminpassword }}"
        state: present
        password_nerver_expires: yes

    - name: Change Time Zone
      win_timezone:
          timezone: Eastern Standard Time
      register: timezone
  
    - name: Set the hostname
      win_hostname:
        name: "{{ hostname }}"
    
    - name: create a deploy directory
      win_file:
        path: C:\480
        state: directory
    - name: load from j inja
      win_template:
        src: files/windows/dhcp-to-static.ps1.j2
        dest: C:\480\dhcp-to-static.ps1
    - name: run the script
      async: 10
      poll: 0
      win_shell:
        C:\480\dhcp-to-static.ps1



        
```

The jinja file, is nothing to shocking, just the powershell commands you would need to use in order to apply the IP address, with the data fields being taken from the provision. Finally ending on a restart for the changes to apply.

```Jinja
netsh interface ip set address "{{ device }}" static "{{ inventory_hostname }}" "{{ netmask }}" "{{ gateway }}"
netsh interface ip set dns name="{{ device }}" static "{{ gateway }}"
Restart-Computer -Force -Confirm:$false
```

This playbook was weird. For some  odd reason it took FOREVER for this to completely run through, oftentimes it timed out at the last section. I have no clue what exactly I did to fix this, I reset all my boxes and even retyped the code, and for some reason it just worked. A sad way to explain a fix but I have never seen it before or since. Anyways once it did work, I needed to verify if it did. I SSHd back into my box and ran the ipconfig /all command once more. Not only did it still show the same IP but it did not have DHCP enabled anymore either, which is a success!

Last part of this section, I needed to use ansible to make my core into an actual Domain Controller, and to do this, another playbook was needed. This playbook once again only targeted my Domain Controller box and asked for a safe mode password, this is just done for safety reasons. After that, the first task was to create a new forest using the domain name I assigned into my provision and used the safe mode password. After that it would reboot and then wait 7 minutes to see if the system was reachable, and once it was, it added a DNS server forwarder.

```YAML
# Blue DC
- name: Create a Blue Team DC
  hosts: domain_controller
  gather_facts: no
  vars_prompt:
    - name: adminpassword
      prompt: What will be the safe mode pass
      private: yes

  tasks:
    - name: Create new forest
      win_domain:
          dns_domain_name: "{{ domain }}"
          safe_mode_password: "{{ adminpassword }}"
      register: domain_install

    - name: Reboot after creation
      when: domain_install.reboot_required
      win_reboot:
        connect_timeout: 15
        post_reboot_delay: 15
        reboot_timeout: 300
        msg: "Server config in process"
    
    - name: Wait for system to become reachable
      wait_for_connection:
        timeout: 900
    - name: pause for 7 minutes
      pause:
        minutes: 7
    - name: DNS config
      win_shell: |
        Add-DnsServerForwarder -IPAddress "{{ gateway }}" -PassThru
  ```

This just took a while due to the waiting involved in this, I didn't really encounter any error here either, just tested my patience. Anyway when it was done, I SSHd into the box, but using domain credentials this time (**ssh Deployer@blue15@10.0.5.5**)  and then ran the whoami and hostname commands to see if it would list me under my domain which it did! With that 8.1 is complete!

## 8.2

For this section I needed to create OU’s which is not that hard of a task at all. Still using the same provision, I needed to create a new Playbook again. This one being very straightforward and to the point though, as I couldn't find any information on how to do this strictly within the playbook, I just point to a new Jinja file that would create the OU’s for me. 

```YAML
#Create OU
- name: Create a Blue Team DC
  hosts: domain_controller
  gather_facts: no
  tasks:
    - name: load from jinja
      win_template:
        src: files/windows/create-ou.ps1.j2
        dest: C:\480\create-ou.ps1
    - name: run the script
      async: 10
      poll: 0
      win_shell:
        C:\480\create-ou.ps1

        
```

The jinja isn’t even that intense either. All it is is the New-ADOrganizationalUnit run a bunch of time in order to create my OU’s. This took a bit of research for sure as I never did this in powershell, but once I figured it out it was very easy. The hardest part is realizing how to create an OU inside of an OU, but even that isnt that hard. Anyway, once I finished running the Jinja, I SSHd back into my Domain Controller and ran the command **Get-ADObject -Filter { ObjectClass -eq ‘organizationalunit’ }** to show off my OU’s, with that 8.2 is complete!

```Jinja
New-ADOrganizationalUnit -Name "blue15"
New-ADOrganizationalUnit -Name "Accounts" -Path "OU=blue15,DC=blue15,DC=local"
New-ADOrganizationalUnit -Name "Groups" -Path "OU=Accounts,OU=blue15,DC=blue15,DC=local"
New-ADOrganizationalUnit -Name "Computers" -Path "OU=blue15,DC=blue15,DC=local"
New-ADOrganizationalUnit -Name "Servers" -Path "OU=Computers,OU=blue15,DC=blue15,DC=local"
New-ADOrganizationalUnit -Name "Workstations" -Path "OU=Computers,OU=blue15,DC=blue15,DC=local"
```

## Milestone 8.3

For this milestone, I needed to deploy the File Server vanhalen. This server is a Linked Clone off the Windows Server 2019 GUI that I have had a Base snapshot for while now. I run through the clone script much like all the other times to get this set up correctly to be on the Blue15 network.

Once that was done, I needed to retrieve the MAC address once again using my function I created. Once I did that, I needed to statically map the IP address once more. To do this I took my first Provision I showed you earlier and adjusted it to fit vanhalen:

```TXT
[vyos]
10.0.17.200

[centos_server]
10.0.5.11 hostname=centos-1.Name
10.0.5.12 hostname=centos-2.Name
10.0.5.13 hostname=centos-3.Name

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
ansible_user=vyos
ansible_python_interpreter="/usr/bin/python3"
ansible_connection=network_cli
ansible_network_os=vyos
shared_network_name="BLUE15"
dhcp_subnet="10.0.5.0/24"
static_map_name="vanhalen"
```
This was the only change needed, as the staticmap playbook I ran through earlier can be utilized perfectly again here! The only issue was that I forgot to change the host the playbook was to be used against! This ended up not really doing much besides changing the VYOS static map of an IP that currently isn't being used anymore via DHCP? If that makes any sense. So all I did was I SSH’d into the box, cleaned that up and ran the playbook once more making sure to target van halen.

Once that was done, I did my usual verification checks that I have mentioned previously and everything was in the clear! I need to change this from DHCP to a static IP much like the last time, so once again I ended up running the same playbook for this section again, but making sure that it targeted vanhalen instead of the domain controller, but actually this time, I didn’t want to go through the mistakes I did last time again. It looked like this just to show you that its the same almost:

```YAML
#Playbook configures a static map to your fw
- name: windows-networking
  hosts: file_server
  gather_facts: no
  vars_prompt:
    - name: adminpassword
      prompt: What will be the password for local and domain administrator
      private: yes

  tasks:
    - name: set the local Administrator
      win_user:
        name: Administrator
        password: "{{ adminpassword }}"
        state: present
        password_nerver_expires: yes

    - name: Change Time Zone
      win_timezone:
          timezone: Eastern Standard Time
      register: timezone
  
    - name: Set the hostname
      win_hostname:
        name: "{{ hostname }}"
    
    - name: create a deploy directory
      win_file:
        path: C:\480
        state: directory
    - name: load from j inja
      win_template:
        src: files/windows/dhcp-to-static.ps1.j2
        dest: C:\480\dhcp-to-static.ps1
    - name: run the script
      async: 10
      poll: 0
      win_shell:
        C:\480\dhcp-to-static.ps1
```

Did the verification checks again via SSHing into the box and running ipconfig and it's all good! Now it is time for something a bit different! I need to create a new playbook inorder to have van halen join the Domain. This will also use my second provision I showed off earlier in the document, that is why you see vanhalen/file server listed there! The playbook will be targeting vanhalen, but it needs the credentials for my admin user on the Domain, which in this case is Deployer. Once it has those, it changes the DNS to be the Domain Controllers IP, which allows it to join the domain of blue15.local. I statically assigned vanhalen's hostname here as I forgot to just use a datafield, but made sure to use it for the prompts I asked for earlier. Lastly, vanhalen needed to be put into a specific OU, so I accomplished that by listing the path it needed to be put in. Once that was done, the box would reboot if required and then it should have joined the domain just fine!

```YAML
#Join a Domain
- name: windows-domain
  hosts: file_server
  gather_facts: no
  vars_prompt:
    - name: adminuser
      prompt: enter your admin user
      private: no
    - name: adminpassword
      prompt: What will be the password for local and domain administrator
      private: yes

  tasks:
    - name: change DNS
      win_dns_client:
        adapter_name: "{{ device }}"
        ipv4_addresses: 10.0.5.5

    - name: Join Domain
      win_domain_membership:
        dns_domain_name: blue15.local
        hostname: 'vanhalen-blue15'
        domain_admin_user: "{{ adminuser }}"
        domain_admin_password: "{{ adminpassword }}"
        domain_ou_path: "OU=Servers,OU=Computers,OU=blue15,DC=blue15,DC=local"
        state: domain
      register: domain_state
    
    - name: reboot
      win_reboot:
      when: domain_state.reboot_required
```

This took a while to get correctly as I am generally unfamiliar with ansible, but after some research it actually worked pretty quickly! Only real issues here come from spelling errors, but once I ironed that out everything seemed to have worked fine! To verify this was working, I SSHd into my Domain Controller and ran the command **Get-ADComputer** which shows off all of the computers joined to the domain, where you can see Vanhalen just fine! Not only that, but I was able to ssh into Vanhalen using a Domain Admin account, **SSH Deployer@blue15@10.0.5.6** and it worked! I ran a whoami and a hostname just to make sure, with that another section was down.

## 8.4

This one ultimately ended up not being the worst. I needed to sysprep another VM though this time, and one I have never done before, at least I thought. It ended up being Windows LTSC, which is just another windows box. Saving some time here, if you go back up to the sysprep information for the Server Core, I did the same exact setup here, with the exception of the sconfig section as you can not do it with these boxes. Everything else though was almost 1:1, so that was pretty awesome and saved a lot of time! This includes the base snapshot process as well.

Anyway, with that done, I used my cloning script to make two separate workstation boxes, however this time they did not need to be statically mapped! They just needed to be turned on like normal and to have the DHCP assign them a random IP address, which ended up being 10.0.5.90 and 10.0.5.91 for 1 and 2 respectively. With that part done, they both needed to join the domain. I ended up mostly resuming the previous playbook to join the domain, with this time however, changing the hostname to use the datafield instead of it being hardcoded, as well as there OU being in computers and not servers. Not to mention it targeting the windows_workstation as well.

```YAML
#Join a Domain
- name: windows-domain
  hosts: windows_workstation
  gather_facts: no
  vars_prompt:
    - name: adminuser
      prompt: enter your admin user
      private: no
    - name: adminpassword
      prompt: What will be the password for local and domain administrator
      private: yes

  tasks:
    - name: change DNS
      win_dns_client:
        adapter_name: "{{ device }}"
        ipv4_addresses: 10.0.5.5

    - name: Join Domain
      win_domain_membership:
        dns_domain_name: blue15.local
        hostname: '{{ hostname }}'
        domain_admin_user: "{{ adminuser }}"
        domain_admin_password: "{{ adminpassword }}"
        domain_ou_path: "OU=Workstations,OU=Computers,OU=blue15,DC=blue15,DC=local"
        state: domain
      register: domain_state
    
    - name: reboot
      win_reboot:
      when: domain_state.reboot_required
```

Running this playbook went well and took no time at all! To verify it worked, I ran the Get-ADComputer command on the DC once again, as well as SSHing into both boxes using the Deployer@blue15 account! However, we are not done just yet, this section requires us to use Chocolatey, a service that allows us to download application packages without needing to use a browser. We need a playbook for this, so I did research immediately, and found some pretty helpful results. Not only was this documented well, but Chocolatey’s website lists the name for all of the packages I needed to install as well. The playbook is pretty straightforward, only targeting the workstation and running the same chocolatey task over and over again, with the name being the only difference. State being present means it is the most up to date version as well. 

```YAML
#Join a Domain
- name: windows-domain
  hosts: windows_workstation
  gather_facts: no
  tasks:
    - name: manage 7zip
      win_chocolatey:
        name: 7zip
        state: present
    
    - name: manage Chrome
      win_chocolatey:
        name: googlechrome
        state: present

    - name: manage VI
      win_chocolatey:
        name: vscode
        state: present
    
    - name: manage PuTTY
      win_chocolatey:
        name: putty
        state: present

    - name: manage Python3
      win_chocolatey:
        name: python3
        state: present
        
    - name: manage GIT
      win_chocolatey:
        name: git
        state: present
    
    - name: manage notepad++
      win_chocolatey:
        name: notepadplusplus
        state: present
```

It ran perfectly the first time, just took a very long time as this was a lot to download between the two machines. To verify that this worked, I needed to reboot both of my boxes and then SSH back into them in order for me to run a command that will list out all of the packages downloaded by chocolatey, **choco list --localonly**. It showed everything and with that, another section was done.

## 8.5

Last section, gotta end off strong. Both workstations needed to get a change in their powerstate from balanced to be high performance. This was done so I believe within ESXi, it would always show off their IP addresses as they would never end up going to sleep. Anyway, the playbook for this was very short and to the point. Literally just changing the power plan to high performance, nothing else to it.

```YAML
#Power settings
- name: windows-power
  hosts: windows_workstation
  gather_facts: no
  tasks:
    - name: change power plan
      win_power_plan:
        name: high performance
```
Once that was done, I SSH’d into both of my boxes and ran **powercfg -list** to see if the power scheme changed, which it did!

Now we need to enable RDP, to do this, I ended up making another very short Playbook as I was a bit confused on how to do it through the playbook itself, so once again, a Jinja file is taking the brunt of the work here. The playbook just points to the jinja file pretty much.

```YAML
#Playbook configures RDP
- name: windows-RDP
  hosts: windows_workstation
  gather_facts: no
  tasks:
    - name: create a deploy directory
      win_file:
        path: C:\480
        state: directory
    - name: load from j inja
      win_template:
        src: files/windows/rdp.ps1.j2
        dest: C:\480\rdp.ps1
    - name: run the script
      async: 10
      poll: 0
      win_shell:
        C:\480\rdp.ps1
```

The jinja file, by listing out the file path to RDP, allows remote connections through by putting fDeny to 0. If it were 1, it would turn it back off. After that, I enabled the firewall to have RDP connection go through, and that is it.

```Jinja
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

To test this, on my Ubuntu box I booted up Remina once more, set up a connection to be at my workstation boxes, but this time using the Administrator@blue15 information, which worked! With that this lab was complete!

# Link to files:

[MAC Function](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/function%20getMAC%7B.ps1)

[Provision_8(Provision for Static Map)](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/ansible_provision_8.txt)

[Provision_9(Provision for everything else)](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/ansible_provision_9.txt)

[create-ou.yml](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/create-ou.yml)

[Creating windows domain](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/windows-domain.yml)

[Joining domain](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/windows-join-domain.yml)

[Changing Static Map to Static IP](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/windows-networking.yml)

[Changing Static Map to Static IP (VanHalen)](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/windows-networking-fs.yml)

[Workstation Chocolatey](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/workstation-choco.yml)

[Workstation Join Domain](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/workstation-join-domain.yml)

[Workstation Power](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/workstation-power.yml)

[Workstation RDP](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/workstation-rdp.yml)

[OU Jinja](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/files/windows/create-ou.ps1.j2)

[dhcp to static Jinja](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/files/windows/dhcp-to-static.ps1.j2)

[RDP Jinja](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Milestone%208/ansible/files/windows/rdp.ps1.j2)