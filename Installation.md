PawPrints uses Docker and Docker Compose to run the application and its dependencies inside containers. Therefore, you must have Docker and Docker Compose installed on your machine in order to run the app. 

# Install Docker/Docker Compose
## Linux
You should install Docker using your distro's package manager. 

Ubuntu: https://docs.docker.com/install/linux/docker-ce/ubuntu/

Fedora: https://docs.docker.com/install/linux/docker-ce/fedora/

You can install Docker Compose using your distro's package manager, but it is usually a few versions behind, the following is the recommended way to install Docker Compose.

Grab the current release from [Github](https://github.com/docker/compose/releases):

```sudo curl -L https://github.com/docker/compose/releases/download/1.19.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose```  

Set Permissions:

```sudo chmod +x /usr/local/bin/docker-compose```

Verify that it was installed successfully:

```docker-compose --version```

Should output something like the following (Your output may vary depending on the version installed):

```docker-compose version 1.19.0, build 9e633ef```
