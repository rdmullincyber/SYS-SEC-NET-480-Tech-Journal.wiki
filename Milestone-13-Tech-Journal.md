# Milestone 13 - Swarm on AWS

Time for the last milestone! This week we are covering Overlay Networking. It gives us the ability to scale out our Docker Network across multiple servers. To start this, we need to mess around with AWS first. We need to clean it up first in order to add new hosts.

We are going to be creating a new security group, three ubuntu systems, verify they exist via ansible ping and get Docker on each of them, once done enabling Swarm. I am going to be doing this mainly via AWS-CLI. To do this I need to check my AWS credentials, to do this I ran the command **aws sts get-caller-identity**. It should be able to see that I am still running, if not I need to reconnect, which I had to. I needed to go back to my Workbench for AWS Educate and grab a new access key/session token, but once I did I configured the .aws/credentials directory and I am up and running. After that, I am going to be creating a new security-group called 480swarm, to do so I ran the command **aws ec2 create-security-group --group-name 480Swarm --description “AWS-CLI”**. Once done, I went back to my EC2 to see if it was there, which it was!

Now that we have a security group, we need to actually add some rules to it, mainly locking it down via port 80. To do so we are going to be running another command, but first we need to make sure we can only access it via our IP/network. To do so, on my physical desktop, I checked what my IP was so I could use it for my command. Also at this point, I am going to allow SSH for everyone, but this is because you can only access it via SSH keys, which I am the only who has them. The command then looked like this:

```Bash
aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 80 --cidr IPADDRESS
aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 22 --cidr 0.0.0.0/0
```

With this done, our security group is complete, now we just need to go on and create our 3 Ubuntu instances via aws-cli. Make sure to grab the subnet-id when doing this, to check it run the **aws ec2 describe-subnets** to find it. You will need to make sure to grab your security-group-id as well, which I just grabbed using the EC2 GUI. Once you have it, the command should look something like this:

```Bash
aws ec2 run-instances --image-id ami-0885b1f6bd170450c --instance-type t2.micro --count 3 --subnet-id subnet-e05319ad --key-name aws-deployer-480 --security-group-ids sg-07526c215fee9cdda
```

I ran the command and then waited for a bit while all of the commands spun up. Once done, I need to grab the public DNS names for my ansible inventory. To grab them all at once, I ran the command **aws ec2 describe-instances --query ‘Reservations[].Instances[].PublicDnsName’** which gave me all of the information that I needed. I copied them and created a new inventory file, which looked like this:

```TXT
[swarm]
ec2-3-95-252-10.compute-1.amazonaws.com
ec2-50-19-56-52.compute-1.amazonaws.com
ec2-3-90-26-101.compute-1.amazonaws.com
[all:vars]
ansible_user=ubuntu
```

With this done, I tried to do a ping to test connectivity, which was **ansible swarm -m ping -i swarm-lab.txt** which worked! I now need to run an ansible script which will install both Docker and Docker compose onto all of my EC2 instances. To accomplish this, I first need to download the docker.sh script from https://get.docker.com/ and put it into my files directory. Next, I need to create a compose.sh script that will download docker compose as well, I will show you this one since I needed to make it from scratch.

```Bash
#!/bin/sh
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```
With this out of the way, we can get into the anisble playbook now!

```YML
#Installs Docker
- name: docker install
  hosts: all
  become: yes
  tasks:
    - name: Run the docker install script
      script: files/docker/docker.sh
    - name: Run the docker compose install script
      script: files/docker/compose.sh
    - name: add the user 'ubuntu' to docker group
      user:
        name: ubuntu
        groups: docker
        append: yes

```

This installs docker/compose to each instance and then adds the ubuntu user to each docker group. To run my playbook, I ran this command **ansible-playbook -i ./swarm-lab.txt docker.yml** and it looked like it worked for me! To check this I ran these commands: 

```Bash
ansible all -a “docker version” -i swarm-lab.txt -u ubuntu
ansible all -a “docker-compose version” -i swarm-lab.txt -u ubuntu
```

With this done, we are all set to get Swarm started. We first need to get the public IP addresses of our boxes, we are going to use ansible for this again, **ansible swarm -i swarm-lab.txt -u ubuntu -m command -a “curl -s http://169.254.169.254/latest/meta-data/local-hostname”**. This strange command actually allows us to get the hostname of the EC2 instances, which just so happen to be the IP addresses that we need! With this information gained, we can change our inventory around to include this!

Now that we have this, I am going to be SSH’ing into the my first box that I named Swarm1, which will be my manager. Once I get in, I need to initialize swarm, to do that I ran the command **docker swarm init**. Doing this gave me a command I can put into the other boxes in order for them to join the swarm, but in order to do so, I need to open up some more ports first. An important note here, is the sources addresses need to be those within the security group, which is a weird concept but it works as long as you have inbound rules. The ports I am adding are 2377 which allows communication between nodes, TCP/UDP 7946 allows nodes to discover one another. 4789 UDP to enable overlay network traffic and 3306 tcp for mysql. Command wise, it should look like this:

```Bash
aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 2377 --source-group 480Swarm
aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 7946 --source-group 480Swarm
aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol udp --port 7946 --source-group 480Swarm
aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol udp --port 4789 --source-group 480Swarm
aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 3306 --source-group 480Swarm
```

Now that this is complete, we can SSH into our other swarm boxes, and copy that swarm join command into each box. Once you do this, back on the manager instance, you can run **docker node ls** to list out all of your swarm instances! However, we want to make sure that the other nodes are also managers as well in order to pick up slack, to do so **docker node update HOSTNAME --role manager** completes the task!

With this completed, we can now make the overlay network. This command is much like the ones where we made a bridged network, so it looks like this **docker network create --driver overlay 480-Overlay** and once you finished the command, you can do **docker network ls** to see if your network is up and running. Ingress should be noted here, it was made when we initialized swarm I believe!

Now to create our wordpress\mysql docker service, we could use compose or manually here, but I will do manual, **docker service create --name wordpress_db --network 480-Overlay -e MYSQL_ROOT_PASSWORD=somewordpress -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wordpress -e MYSQL_PASSWORD=somewordpress msyql:5.7** to create the mysql service. Running **docker service ls** will show you that we have a 1/1 replica up and running, the only issue we would need to be mindful of is of storage, but we will not get into that here.

Next, for the wordpress service **docker service create --name wordpress --network 480-Overlay -e WORDPRESS_DB_HOST=wordpress_db:3306 -e WORDPRESS_DB_USER=wordpress -e WORDPRESS_DB_PASSWORD=somewordpress -e WORDPRESS_DB_NAME=wordpress -p 80:80 wordpress:latest** is the command.and once it is done running, you can check it with **docker service ps wordpress**! All of this has worked great for me so far and I have encountered little to no issues besides spelling here and there.

From running the docker service for wordpress and for wordpress_db, I found out that my ec2-50-19-56-52.compute-1.amazonaws.com is running wordpress while ec2-3-95-252-10.compute-1.amazonaws.com is running the database, my swarm 2 and 1 respectively, leaving swarm 3, ec2-3-90-26-101.compute-1.amazonaws.com with nothing right now. Nevertheless, I will browse to my wordpress server via swarm2 and go through the initialization.Since I set it up to work via my Desktop, I browsed to ec2-50-19-56-52.compute-1.amazonaws.com and it worked! I created a name, password and then made a new test post. Once done with that, I am testing the capabilities of swarm, I am going to use swarm 3’s DNS to try and view the wordpress page, and what a surprise, it did! This is largely due to a routing mesh between the swarm, meaning I can use any of the swarm instances to browse to my page. With this,I recorded my deliverables and I am done with this milestone and class. 

# Link to Milestone 13 Demo:
[[Milestone 13 Demo]]
