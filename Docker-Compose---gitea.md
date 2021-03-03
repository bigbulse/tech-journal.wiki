## Installing Gitea
Start by creating a new container named "gitea"

`sudo mkdir gitea`

`cd gitea`

Now create a new "docker-compose.yml" file with your favorite text editor and fill it with the following:

**Note: Spacing is VERY important or it will not work

![](https://raw.githubusercontent.com/bigbulse/tech-journal/master/png1.PNG)

There are multiple ways to set up gitea but here we will install it using PostgreSQL

## Launching Gitea

Assuming the yml file is written correct, we can now execute the process:

`docker-compose up -d`

REMINDER - Spacing/formatting has to be perfect in order for compose to run

You can verify that gitea is running with this command:

`docker-compose ps`

![](https://raw.githubusercontent.com/bigbulse/tech-journal/master/png2.PNG)


**If you need to shutdown gitea, run this command: `docker-compose down`

## Configuring Gitea

Now open your browser and navigate to _your_ gitea page!

`http://ip_of_machine:3000/`

You should also be able to use your machine's hostname :)

![](https://raw.githubusercontent.com/bigbulse/tech-journal/master/png3.PNG)

Now click "register" in the top right, next to log in

For me, the registration credentials were preloaded. They should be the following:

**Type** - PostgreSQL 

**Host** - db:5432

**Username** - gitea

**Password** - gitea

**Database Name** - gitea

> You may have noticed these are the same as what we put in the yml file ealier

Then scroll down and edit the name of the site to what ever you want. Then make sure to change the url from local host to the IP address of your machine. When you're ready click "install"

## Using Gitea
Add a user on the Gitea webpage by clicking "register" again. Then add a username and password. Then create a new repository.

Next, download the [git terminal for windows  ](https://gitforwindows.org)
![](https://raw.githubusercontent.com/bigbulse/tech-journal/master/png4.PNG)

Open the git terminal and Log into the gitea account you just registered:

`git config --global user.email YOUR_EMAIL`

`git config --global user.name YOUR_USERNAME`

Now we will create and commit a file to the github

`git clone http://your_machine_ip:3000/your_gitea_username/your_repository`

`cd your_repository`

`echo Hello World > example.txt`

`git add example.txt`

`git commit -m "Commit Example"`

`git push`

This should then prompt you to log in to your gitea account

![](https://raw.githubusercontent.com/bigbulse/tech-journal/master/png5.PNG)

Refresh your gitea repository and see your new file :)

![](https://raw.githubusercontent.com/bigbulse/tech-journal/master/png6.PNG)

# Official Documentation
https://docs.gitea.io/en-us/install-with-docker/