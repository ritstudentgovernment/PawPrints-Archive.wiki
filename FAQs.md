## Running scripts or Django commands?
If you want to run a script to interact with the app you will have to run it inside the container. There are two options to do this. When running scripts, you always want to run them against the web container. The name of the container should always be ```pawprints_web_1```, but if it has changed you can always see the name by running ```docker ps``` to show all running containers. 
1. Run the single command in the container

This option is best if you're just doing a one off command. All you have to do is call the command against the container. When running a script, the command will look like the following:

```docker exec -it pawprints_web_1 <YOUR COMMAND>```

So if you wanted to call the mockdata command, it would look like:

```docker exec -it pawprints_web_1 python manage.py mockdata```