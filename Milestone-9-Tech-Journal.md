# Week 9 User Provisioning

Thankfully, compared to last week, this week does not have as many deliverables for it, so lets get right into it.

The first thing I needed to do was add my Deployer account to the Domain Admins group. This is needed because without it, I would not be able to run my playbook later which involves adding a bunch of new groups and users. This was also done on my DC for clarity sake.

```Powershell
Add-ADGroupMember -Identity "Domain Admins" -Members Deployer
```

Once done with that, I took a snapshot of DC and then went over to my AD, Vanhalen. I logged off as the current user and then logged in as Deployer@blue15 so I could add the DC to the server manager. This was all done through the GUI, as well as downloading RSAT tools on both the DC and the AD, so I can show later on that I have not made any of these users, groups or domain named admin ahead of time.

With all of this done, we can finally start to lay down the groundwork for what would become the playbook on my xubuntu box. First, I needed to copy over the list of users and their group assignments over to my machine. I did this simply by browsing to the link given to me and then copying the RAW data and pasting it into my VI studio. This was named test-users.csv. Once I did that, I referred back to some of the documentation given to me, this time to create a bash script which would use pwgen to give unique passwords to all 100 users. I needed to download pwgen first though so I used the command **apt install pwgen**. Once that was done, I proceeded to create the bash script file. It essentially will go through the CSV and create a password with a set amount of characters and without using some characters chosen such as a comma or a back slash. Here is what the script looked like.

```Bash
#!/bin/bash
INPUT=$1
OLDIFS=$IFS
IFS=','

[ ! -f $INPUT ] && { echo "$INPUT file not found"; exit 99; }

echo "password,username,group"

while read username group
do
    pw=$(pwgen -Bcny -r ",\"'|" 12 1)
    echo "$pw",$username,$group
    #skip that first line
done < $INPUT | awk 'NR>1'
IFS=$OLDIFS
```

With this created, I needed to make it executable by running **chmod +x pw.sh**. With that done, I can now run the script against my csv, as well as creating an entire new one with the passwords added to it.

```Bash
./pw.sh test-users.csv > test-users-with-PASSWORDS.csv
```

We are almost approaching the playbook section, but first I need to create a small csv, this time containing all of the new groups I will have, being hr, accounting, executive-staff, marketing and it. With that out of the way now can come the ansible playbook.

```YAML
# Create users
- name: Create users
  hosts: domain_controller
  gather_facts: no
  vars_prompt:
    - name: path
      prompt: What is your path to your user csv file
      private: no
    - name: grouppath
      prompt: What is your path to your group csv file
      private: no
    - name: domainuser
      prompt: enter your new named domain user
      private: no
    - name: domainpassword
      prompt: What will be the password for your named domain administrator
      private: yes

  tasks:
    - name: adding named domain admin
      win_domain_user:
        name: "{{ domainuser }}"
        state: present
        password: "{{ domainpassword }}"
        update_password: on_create
        path: OU=Accounts,OU=blue15,DC=blue15,DC=local
        groups: 
          - Domain Admins



    - name: Read csv file
      read_csv:
        path: "{{ grouppath }}"
      register: items
      delegate_to: localhost

    - name: Create groups
      win_domain_group:
        name: "{{ item.group }}"
        scope: global
        category: security
        path: OU=Groups,OU=Accounts,OU=blue15,DC=blue15,DC=local
      with_items: "{{items.list }}" 

    - name: Read csv file
      read_csv:
        path: "{{ path }}"
      register: items
      delegate_to: localhost

    - name: adding several users
      win_domain_user:
        name: "{{ item.username }}"
        state: present
        password: "{{ item.password }}"
        update_password: on_create
        path: OU=Accounts,OU=blue15,DC=blue15,DC=local
        groups: 
          - "{{ item.group }}"
      with_items: "{{items.list }}"
```

Starting at the top, this playbook will only be targeting my domain controller, this is needed so users don't accidently get created anywhere else. After that we are getting a couple of prompts. The first two simply ask where the group and where the user csv files are for the playbook to use to create both lists of information. The last two prompts are used to input the name of our new named admin user as well as its password. After the prompts, we go right into the tasks, first being creating the domain admin. It simply uses the prompts we utilized earlier for the name and password, while some parts are hard coded, mainly being the path where the user will be stored and the group it will be apart of. The next task is reading the group csv file, this is required so it can essentially store that information and use it when needed to create the new groups needed, which is the next task. The create group task uses the information from the CSV and uses the hardcoded global scope and security category, as well as where the groups will be made, it ends with a line saying to use all of the items within the csv file. This same implementation will be used for our last two tasks, which are creating the 100 users. The csv file we are using here is the password one we just created, and it will use the password, username and group information to be able to be created and placed into the correct location. With all of this out of the way, all we need to do is run the playbook and we are good.

The hardest part of this milestone was the research into each part, but even then it wasn't that bad. Once I found the command ansible essentially needed I knew how to implement the usage of a csv due to the videos given to us ahead of time. Besides that, I had to fix a lot of my playbook once I tried to run it, but this was because of various simple mistakes such as putting state twice in the group and user creation task, misspellings and non proper spacing of the ansible playbook. Besides that, this milestone was not the worst to work on!