# Milestone 5 Clone.PS1

## 10/13/20

Starting off this project as usual. I head over to the assignment and I watch the videos required for each part, I usually watch them first and then go over them again as I go along, so without further ado.

Imagine my surprise when I found out the assignment this week was something that I pretty much already had in the bag, or so I think right now. What we need to do is make a cloner.ps1 script which will allow you to create a linked clone of a VM off of a Base snapshot. I already did this last week, but I am gonna take a bit deeper look into it to try to make it look as nice as possible. My Script functions well, its just a matter of making sure everything works and I have everything that is required for me to have.

Before getting into this though, I had some other housekeeping I need to take care of, the first part being re-Licensing my vCenter and ESXi client. I currently only have 19 days before my license expires, so I need to take care of this immediately, thankfully a video was provided to use that will go over what exactly I need to do to accomplish this.

Once I got my key, I needed to navigate to my WAN box, so that I can access my vcenter.ryan.local easily. Once in, and logged into vcenter, I scrolled to the top of my list of VMs, and proceeded to right click where it says vcenter.ryan.local, under the menu there should be a tab that reads Assign License, I go ahead and click on that. I am brought to a screen that allows me to look at my existing license as well as giving me the capability to put in a new license. I click on a new License and navigate to the email that was sent to me that lists my two licenses and copy the first one to input into here. Once done it was able to recognize the Product capacity and when it expired. I had a choice to name it but I decided not to. With Vcenter done, I need to re-license my ESXi client next. To do this, I click on the host and cluster tab within my vSphere client (the left most one) and once in, I right click on the super15.cyber.local, click on Assign License and refollow the steps listed above, this time using a different license.

With that done I can now move onto the next step before getting into my powershell script, making my AD an SSO provider.

This will allow us to log in to our vcenter server with the credentials used to log into our AD server. To do this we navigate to the top of our vcenter.ryan.local, click on the menu drop down menu and find Administration. Once in we search for where it says single sign on and click on configuration. Under configuration, there should be an edit button, click on it and we are changing our maxim lifetime to 0, this allows us so AD can be in control of password changing, not vcenter. Once we did this, we click on the active directory domain to join our AD server. Click on Join AD and here is where I put my domain, ryan.local and the username and password I use to log onto it, I just used my regular administrator account for this. Once I click Join, I need to reboot the node in order for the changes to apply.
In order to do this, I need to navigate to my vcenter.ryan.local box again in the search bar, but use the port number 5480, this brings me to the management port, where I can then log into. Once in, we get a new interface, but all we have to do is click on actions and then click on reboot. Now all we have to do now is wait for the reboot to complete.

Once rebooted, head over to Identity Sources and had the Identity Source type be Active Directory, domain name (ryan.local) and then click on the radio button to use the machine account. Now we are able to set this as the default. By clicking on the identity source and then set as default.

Navigate to users and groups, and then click on Groups. Once in navigate until you find Administrators, then click add members. Under this window, navigate to your domain name (ryan.local) and then type in the search bar underneath, Domain Admins. Once done, you can log off, and now should be able to log in as your administrator accounts under your domain!

I had a small issue here, I knew my Administrator account worked for my DC, but I thought my named admin, ryan.mullin-adm would work too, but it did not. I actually needed to run the command:

**net group “Domain Admins” ryan.mullin-adm /ADD /DOMAIN**

Once I did that, I was able to login as my named admin into vcenter! Now it is time for the script! I used the base of my script last time for most of my new script, but I added a few new things. The first thing I added was between almost every line of code, I added an if statement:

If (-not $?) {
	Throw “”
}

Essentially, what this does is if you were to input something incorrectly, it would instantly exit out of the script so you wouldn’t have to go through the rest of the script with wrong information. Next, I added a separate **Get-VM** instance before asking what VM you would want to use. This **Get-VM** instance uses **Select-Object -Property Name,Notes,VMHost,Guest**, this cleans up the listing a bit to make it easier to read to type out which VM you would like to use. Next, I added a new query:

**$question = Read-Host - Prompt “Would you like to create a Full or Linked Clone? (F or L)**

This is used so you can signify if you want to make a full or linked clone. The linked clone section is the same as it was last time. However, the full clone still creates a linked clone, but adds .tmp after whatever you decide to name it. This is used so when we create a full clone off of the linked clone, we can delete the .tmp linked clone. Once I did this, I test the script and everything worked! If you want more information in regards to the script, I covered it extensively last week, when I initially created this. Or check it out at the bottom of the page. Once I was done with that, I am done with this milestone.

[cloner.ps1](https://github.com/rdmullincyber/SYS-SEC-NET-480-Tech-Journal/blob/master/Sec480/Cloner%20Lab/connector1.ps1)
* Contains my powershell clone script