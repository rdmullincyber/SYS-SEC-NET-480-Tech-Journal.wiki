# Milestone 12 - Docker Networking

We are approaching the end game, this week I learned a lot about docker containers, so lets get into it.

Besides poking around my **ip addr** configurations on my xubuntu box to see where my docker gateway was located, the first big command I really did also had to do with checking my networking. That was **docker network inspect**, and wihtin here, it just continued to list out my docker subnet and gateway.

Now that we have confirmed that, I went ahead and created a docker container that ran nginx. I didn't create just one though, I ended up creating three seperate nginx containers. The command looked like this.

```Bash
docker container run --interactive -tty -detach --name nginx1 nginx:alpine
docker container run --interactive -tty -detach --name nginx2 nginx:alpine
docker container run --interactive -tty -detach --name nginx3 nginx:alpine
```

Running all of them seem to go well, however to check to see if everything was up and running, I ran the commands **docker container ls** to see all my avilable containers and then **docker ps** to see the ports that they are currently run, however they are not exposed, meaning we can not get to them yet.

However, we need to still get their IP's, in order to do so **docker container inspect nginx1** was my go to here. When I confirmed the IP I pinged nginx1 and went up by one each time to see if I can connect to them all. The only other major thing of not here, is I also learned how to access my container by running the **docker container exec -t nginx1 ash** command. Running this brought up a terminal cli where I could continue to check my IP's off my containers and ping the other containers to test connectivity. The problem with the commands we ran to create the containers earlier though, is that we can not ping by hostname, only IP. To fix this, we are creating a custom bridge network by running this command.

```Bash
docker network create --driver bridge 480-bridge
```

This not only create a new bridge network for us, but also gets assigned to a new interface/subnet. To check this I ran **ip addr** alongside **docker network inspect 480-bridge** to see that I am on the 172.18.0.0/16 network. Now we can go ahead and create a new container that uses our custom bridge. much like the commands earlier, this command is similar, but one explicit change, that being the network being defined. I should go ahead and clarify, that the -it makes it interactable I believe, while the -d detaches it and makes it run in the background rather than the foreground. Nevertheless, here is the command.

```Bash
docker container run -it -d --name nginx4 --network 480-bridge nginx:alpine
```

This worked right away for me, and I connected to it once again using the docker container exec command and I can ping my gateway, but not the other nginx containers since they are on two different bridged networks. To fix this, I disconnected nginx1,2 and 3 by running **docker network disconnect bridge nginx1** but replacing the number with whatever one needed to be disconnected. After that, I connected them to the new bridged network by running **docker network connect 480-bridge nginx1**, once again doing all of the containers I previously disconnected. With that completed, I connected back to nginx4 and I could now ping not only the hostnames but their new IP's as well!

With this part done, I no longer need these containers so I deleted all of them by running this command.

```Bash
docker container rm -f nginx1 nginx2 nginx3 nginx4
```

With this completed, I went ahead and created a new container, this time with the ports exposed, meaning I can connect to it. The ports I chose were 80, meaning I can browse to the container via a web browser. The command looked like this.

```Bash
docker container run -it -d --name nginx-exposed --publish 80:80 --network 480-bridge nginx:alpine
```

It appeared to run just fine, so to check if it was up and running, I opened up firefox on xubuntu and I browsed to my super15 server at http://super15 and I got it to work! However, what is actually listening on port 80? I ran **sudo netstat -tupan | grep :::80** to check this, and instead of it being the nginx container, it is the docker proxy. If we do not want to publish the port though, we can do something a bit different when creating the container. I went ahead and delted the container and re-ran the creating container command from above, however this time I removed the **--publish 80:80** section and changed the network to be **host**. By doing this, I am making port 80 be tied to the nginx instance rather than the docker proxy. I am still able to browse just fine, however if I turn off the container by running **docker contaiiner stop nginx-exposed** and check the ports once again, it is no longer there, compared to if it was still on 480-bridge.

Before moving on, I deleted all of the containers once more, and then ran docker system prune -a to get rid of all stopped containers and networks. Once completed I ran the command to create a bridged network, but named it 480-wordpress this time. It looked like this:

```Bash
**docker network create --driver bridge 480-wordpress** 
```

With this complete, I am going to be creating two new containers, the first one being a mysql5.7 container and the second being a wordpress container. I am running 5.7 as it is not bound by socket and goes by traditional authentication. Not only that but when creating these containers, I will be defining environment variables to be used for mysql and wordpress, so I would not need to define them manually, they are assigned upon creation. The commands looked like this:

```Bash
docker container run --detach --tty --interative --name mysql1 --network 480-wordpress --env MYSQL_ROOT_PASSWORD=somewordpress --env MYSQL_DATABASE=wordpress --env MYSQL_USER=wordpress --env MYSQL_PASSWORD=somewordpress mysql:5.7
docker container run --detach --tty --interative --name wp1 --network 480-wordpress --publish 80:80 --env WORDPRESS_DB_HOST=mysql1:3306 --env WORDPRESS_DB_NAME=wordpress --env WORDPRESS_DB_USER=wordpress --env WORDPRESS_DB_PASSWORD=somewordpress wordpress
```

Both commands ran just fine for me, and upon completion, I browsed to super15 once more and then I was able to go through my wordpress installation! With this done, I am going to be moving on from this once more, by deleting all my containers and pruning the docker system.

I am doing this because I am going to be creating a docker compose file, which will automate all of this for me.



# Link to this weeks Demo:

* [[Milestone 12 Demo]]

