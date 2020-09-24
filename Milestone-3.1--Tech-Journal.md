# Milestone 3.1 Reflections:

## Week 3

### 09/21/20

Started later in this week just due to an overwhelming amount of work starting to build up, but I am confident I can do it on time.

I followed the same set up I did as in previous weeks when it came to setting up the VM, as I went into this in great detail last week, I would find it simply redundant to say over again how I added a new VM. I should however point out though that this is the Windows Server 2019, so the GuestOS should be Sever 2016 or later and have the Gust OS be Windows. I also gave two 40 GB thinned provision drives on this box, as well as giving the Network Adapter to be VM network. This should also go without saying, but I choose the Datastore ISO file to load in the Windows Server 2019 VM.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/1.PNG]]

After that, I booted up the VM, and went through the Windows Installation process. When it got to the point where I needed to put in an Administrator password, I used a virtual keyboard to do Control + Shift + F3 to reboot the system, by doing this, I wouldn't need to put in a password.

Once good, I opened up command prompt and did the sconfig command to configure the server. I changed the Date and Time by pressing 9, and changed it to be EST. I pressed 5 to change windows update settings to be manual, and once done with that I sat through the proccess of doing every single update, manually, this took probably about an hour to go through, but overall wasn't bad.

When the updates were done, I decided to go ahead and make a new local user account in powershell. To do this I used this command. 

** $Password = Read-Host -AsSecureString **

** New-LocalUser "Deployer" -Password $password -FullName "Deployer" -Description "Deployer" **

** Add-LocalGroupMember -Group "Administators" -Member "Deployer" **

This command will be useful later for when I need to add new members to the local admin group for my Windows Server.

Now I need to add SSH capabilities to my Windows Server, once again using the PowerShell CLI.

** Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0 **

** Start-Service sshd **

** Set-Service -Name sshd -StartupType Automatic **

** Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true **

** New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowershell\v1.0\powershell.exe" -PropertyType String -Force **

Once these commands have been ran, I should be able to SSH into my Server now, we will test that later. However, I did a Disk Cleanup after this was complete, and try to accomplish the System Prep tool, however it mentioned that it would not work. This was able to be fixed though by just rebooting the box normally, and then once that was completed, I attempted to do SysPrep by reboot again and it went through just as planned.

Once done rebooting, the system was all set up! I turned off the box for a moment, to change my network card to be the WAN, remove the ISO selection, and create a snapshot for me to use later.

After this, I logged back onto my box where I need to set my server to get its time from an NTP server. To accomplish this, I needed to head into Powershell once more, when in here, I did these commands:

** net stop w32time **

** w32tm /config /syncfromflags:manual /manualpeerlist:"0.us.pool.ntp.org,1.us.pool.ntp.org,2.us.pool.ntp.org,3.us.pool.ntp.org" **

** w32tm /config /reliable:yes **

** net start w32time **

** w32tm /query /status **

Once done, everything worked! So far this lab has not taken me the longest, the worst part so far has been waiting for all of these install and download timers, but hopefully I should be able to finish this within a couple of more hours.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/4.PNG]]

I need to set up my IP configration next, but not after realizing I took a snapshot at the wrong time, so I took another one at this point. I just used the GUI to set up the IP here, I used 10.0.17.4 as my server IP, 10.0.17.2 for my Gateway and my DNS. I also used the GUI to change the computer name to dc. With that done, I need to use Powershell/SSH from my xubuntu box now for the rest of the lab.

Logging into my xubuntu box, I opened up terminal and then proceeded to ssh into my windows server, by doing:

** ssh administator@10.0.17.4 **

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/5.PNG]]

Its time to go into a lot of commands now in order to get AD-Domain-Service running, I will interject if I have any difficulty:

** Add-WindowsFeature AD-Domain-Services **

** Install-ADDSForest -DomainName ryan.local **

Future Ryan here! I said yes here to making the target server a Domain Controller, I think I wasn't supposed to do this, but I ended up not having too many difficulties here besides creating a named user, I am going to be redoing this part of the lab once I am done with the documentation.

** Get-ADDomain **

** Install-WindowsFeature DHCP -IncludeManagementTools **

** netsh dhcp add securitygroups **

** Restart-Service dhcpserver **

** Add-DhcpServerv4Scope -Name "Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active **

** set-DhcpServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain ryan.local -DnsServer 10.0.17.4 -Router 10.0.17.2 **

** Add-DhcpServerInDC -DnsName ryan.local -IpAddress 10.0.17.4

** Get-DhcpServerv4Scope **

** Get-DhcpServerinDC**

** Restart-Service dhcpserver **

Everything with DHCP has been smooth so far, I feel like I am going to have some issues with the DNS Forward and Reverse Lookups though, as I am unfamiliar with doing those commands within PowerShell.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/7-1.PNG]]

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/7-2.PNG]]

Nabbed these photographs once I was done, the next set of Photos show my difficulties with the process, instead of hiding them I will show them, however I will list the right commands here. Anyway I started to do the A records now:

** Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "ryan.local" -AllowUpdateAny -IPv4Address "10.0.17.3" -TimeToLive 01:00:00 **

** Add-DnsServerResourceRecordA -Name "vyos" -ZoneName "ryan.local" -AllowUpdateAny -IPv4Address "10.0.17.2" -TimeToLive 01:00:00 **

** Add-DnsServerResourceRecordA -Name "dc" -ZoneName "ryan.local" -AllowUpdateAny -IPv4Address "10.0.17.4" -TimeToLive 01:00:00 **

** Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "ryan.local" -AllowUpdateAny -IPv4Address "10.0.17.100" -TimeToLive 01:00:00 **

I need to do this next command for the reverse DNS now:

** Add-DnsServerPrimaryZone -ComputerName dc -NetworkId "10.0.17.0/24 -ReplicationScope Forest" **

** Get-DnsServerZone -ComputerName dc **

** Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -TimeToLive 01:00:00 -AgeRecord -PtrDomainName "vcenter.ryan.local" **

** Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -TimeToLive 01:00:00 -AgeRecord -PtrDomainName "vyos.ryan.local" **

** Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -TimeToLive 01:00:00 -AgeRecord -PtrDomainName "xubuntu.ryan.local" **

** Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -TimeToLive 01:00:00 -AgeRecord -PtrDomainName "dc.ryan.local" **

I at this point believe I am done.

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/7-3.PNG]]

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/7-4.PNG]]

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/7-5.PNG]]

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/7-6.PNG]]

[[https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/3/7-7.PNG]]

At this point I believe I am done with all of my DNS stuff, I began to work on RDP stuff now:

** gpupdate **

** gpupdate /force **

** Set-ItemProperty -path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0 **

** Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

With this part done, I now need to change all mentions of DNS on my webserver, xubuntu and my firewall to point to 10.0.17.4. With xubuntu as well, I need to list ryan.local as the search domain. My vyos firewall simply just gained another listener to get it to work, and I used the IP GUI on windows server to fix the DNS.

I am now done with everything needed for this lab, or at least I thought.

I realized I needed to add a new local user under the admin group, so I repeated the command I used earlier, not realizing that I couldn't do that once I changed the server to a DC. I needed to do something different to get the new user. I could still use this to get a new user:

** new-localuser -Name "ryan.local-adm" **

But for this next part, I needed to do something different using the server box. If I did the set up correctly all I needed to do was this:

** Add-LocalGroupMember -Group "ryan.mullin-adm" -Member "Deployer" **

However, I needed to do this, change over to the server 2019 box, and search for Group Policy Management in Administrative Tools. Once I got that open I needed to navigate from Forest, to Domain, to ryan.local, and then click Group Policy Objects. In the right hand window I needed to double click on Default Domain Controller Policy and edit. Once in the edit menu, I needed to go from Computer Configuration, Policies, Windows Settings, Security Settings, Local Policies, User Rights Assignments and then change the Deny log on Locally from Not Defined, to allow everyone locally to sign in.

If I didnt do this, ryan.mullin-adm would not be able to log in, but now that I can, I proceed to do so, and open up an Admin Command Prompt to run the command:

** net localgroup Administrators /add ryan.local\ryan.mullin-adm **

With that done, I was able to SSH as ryan.mullin-adm and complete the required parts of the demo.




