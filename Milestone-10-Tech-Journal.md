# Milestone 10

The first thing that I needed to do when booting up my new xubunutu box on cyber.local was to begin to install VI for my YAML scripts. To do so I ran these commands as sudo.

```Bash
sudo snap install powershell --classic
sudo snap install code --classic
code --install0extension ms-vscode.Powershell
```

With that done, I needed to create  keypair to eventually transfer over to my AWS instance. I ran the **ssh-keygen** command, named my keys aws-key and then I made a new directory in my Desktop called aws-keys and placed them in there by using **cp** to copy them over. Once I was done with that I could begin the lab.

I need to install a couple of commands in order to get started.

```Bash
sudo apt install python3-pip
sudo pip3 install boto boto3 awscli
```

After waiting for them to fully install, I logged onto my AWS educate account and navigated to the SEC-480 section. Once inside, I could click on a button called account details, doing this gave me my aws access key, secret access key and my session token, all which is needed to use the CLI correctly. To utilize these keys I need to run the **aws configure** command. While going through this, it prompts me to input these keys which I do so, and then asks me for my default region name, us-east-1 and the output format, which I choose to be json. At this time, since I was having difficulties getting the **aws sts get-caller-identity** command to work, I opened up my .aws/config folder and I added the session token into my credentials file. Doing so finally allowed me to use the get-caller-identity command and move on.

The next part, I needed to import my already made ssh keys. To do so I needed to run a specific aws command.

```aws
aws ec2 import-key-pair --key-name aws-deployer-480 --public-key-material fileb://~/Desktop/aws-keys/aws-key.pub
```
Running this command was easy and all I had to do to verify so is going onto my aws GUI to see if it transfered over, which it did!

The next part was also quite easy, this was creating a security group via aws cli. The command looked like this

```aws
aws ec2 creating-security-group --group-name 480SecurityGroup --description "From AWS-CLI"
```

It worked again for me on my first try and upon so, I went ahead and checked on the GUI which confirmed it working.

I had to add two ingress rules to my security group next, allowing HTTPS and SSH connections through. I had to look up this command and it took a bit, but once I found the answer, it was no sweat, it looked like this for both.

```aws
aws ec2 authorize-security-group-ingress --group-name 480securitygroup --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-name 480securitygroup --protocol tcp --port 443 --cidr 0.0.0.0/0
```

After running both command much like every other time, I head over to the GUI and lo and behold both of the commands worked great.

For our next part, we needed to create a running instance and to do so, we needed some additional information. First of all, I needed to get my subnet id, which to do so I ran the **aws ec2 describe-subnets** command, doing so printed out a huge list of subnets, which all the way the top had my subnet, which was subnet-e05319ad. Next I needed to go ahead and check to see what type of instance I wanted to run. I decided on Ubuntu 20.04 so I needed the image-id, which I was able to grab pretty quickly by using the GUI to see the selections of instances I can run and finding the id there. After that, I went back to my security group I just created and grabbed the id of that, and with all of this I could go ahead and create my instance.

```aws
aws ec2 run-instances --image-id ami-0885b1f6bd170450c --instance-type t2.micro --count 1 --subnet-id subnet-e05319ad --key-name aws-deployer-480 --security-group-ids sg-07526c215fee9cdda
```

Running this and giving it some time, I went back to the GUI to see my instance fully created! Hardest part here was spelling for such a long command.

Now to try and SSH into my instance, to do so I needed to get the public DNS from it, which to do so, I ran the **aws ec2 describe-instances** command and looked through a lot of printed out lines to find my dns, which I wont be giving out here. To SSH into it I ran this command.

```bash
ssh -i /home/champuser/Desktop/aws-keys/aws-key ubuntu@publicdns
```

This command took some time mainly due to me messing up where my ssh key was, but after a little bit of trial and error, I was able to login to my instance just fine!

At this point, I went ahead, registered an account at Freenom, took the public IP of my instance and signed it up for a hostname of rdmullincyber.gq, this took a bit due to waiting for the DNS name to be assigned as well as some hiccups with registration, but I was able to get it just fine! Next, I needed to work on doing a passwordless and keyless SSH into my instance, to do so I SSH'd into my istance using the previous command and went into my SSH config settings to turn on PasswordAuthentication. This required me to create a password for my instance as well which I did so. After that, I reset the SSH instance, exited out and on my regular terminal used this command.

```bash
ssh-copy-id -i /home/champuser/Desktop/aws-keys/aws-key ubuntu@rdmullincyber.gq
```

Doing so made me input my password and then allowed me to SSH into my instance just fine! At this point I turned off the PasswordAuthentication too and reset SSH again. This ended up taking me a very long time to crack as I encountered a lot of strange issues, but at the end of the day it was done. I exited out and then installed ansible back on my xubuntu box. After it was done I booted up VI and created a inventory list to use for ansible.

```TXT
[aws]
rdmullincyber.gq

[all:vars]
ansible_python_interpreter="/usr/bin/python3"
ansible_connection=ssh
ansible_user=ubuntu
ansible_port=22
```

This took me a bit to make as in the previous ansible labs, I was going off of a template roughly but with this, I made it all from scratch, it is simple but it got the job done. To test if it worked and connectivity to my instance I ran the **ansible aws -m ping -i ansible-aws.txt** command, using my inventory and it worked! Now onto the playbook.

This playbook is quite simple, all it needs to do is install nginx.
```YAML
#nginx install
- hosts: all
  tasks:
  - name: "apt-get update"
    apt:
      update_cache: yes
      cache_valid_time: 3600
    become: yes
  
  - name: install nginx
    apt:
      name: nginx
      state: present
    become: yes
  

  - name: start nginx
    service:
      name: nginx
      state: started
    become: yes

  - name: open http
    ufw:
      rule: allow
      port: 80
      proto: tcp
    become: yes
```

This playbook targets all the hosts in the inventory, I did this as there was only one host. It starts off with an apt-get update and validates it for 3600 seconds. After that I was able to install nginx with sudo by using become: yes. I also installed the most up to date version. I then started nginx using service and then opened up HTTP. All of these commands were run as SUDO which actually took me the longest to remember to do. I was hitting my head against the wall forgetting this crucial part, but when I did I was able to run it first try!

Also, speaking of port 80, remember the security group commands earlier? I ran it again, this time for **port 80**. I then installed curl on my xubuntu box and ran it against my domain name to test for nginx and it worked! With that, the lab was complete.

# Link to this weeks Tech Journal:

* [[Milestone 10 Tech Journal]]
