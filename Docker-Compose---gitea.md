### Installing gitea
Start by creating a new container named "gitea"

`sudo mkdir gitea`

`cd gitea`

Now create a new "docker-compose.yml" file with your favorite text editor and fill it with the following:

**Note: Spacing is VERY important or it will not work

![](https://raw.githubusercontent.com/bigbulse/tech-journal/master/png1.PNG)

There are multiple ways to set up gitea but here we will install it using PostgreSQL

Assuming the yml file is written correct, we can now execute the process:

`docker-compose up -d`

REMINDER - Spacing/formatting has to be perfect in order for compose to run

You can verify that gitea is running with this command:

`docker-compose ps`

