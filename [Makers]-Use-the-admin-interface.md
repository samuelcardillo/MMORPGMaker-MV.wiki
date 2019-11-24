# Administration/Server management interface

In order to ease the work of managing your game and the players that run across it, MMOMV comes with a cool interface that allows you to not only change the server configurations easily but also stalk what is up in the word you've been building! 

## Connect to the interface

Once the server is running, you can start your web browser and head to `http://localhost:8097/` which will open the login area of the interface or the dashboard if you already logged in. The very first time you start the server, a default administrator user is created, we will use that one to connect to the interface. Any user with permission below `100` can not use the interface.

![](https://i.ibb.co/nDvMN7f/login.png)

## What is what ? 

Once connected, you will be greeted by the news dashboard which will keep you in the loop of MMOMV improvements and changes. Also, under the beautiful project logo, there is 5 buttons : 

1. Home : Basically the news dashboard. Once you have seen its content, you're good to go!
2. Players : See and manage existing users.
3. Banks : See and manage existing banks.
4. Server : Manage existing server configurations.
5. Help : A quick access to this documentation!

All of them will give you access to a different management interface.  

### Players

The players interface is divided in two parts : the existing players list and the specific player management. In the first interface, the list, you will see all existing accounts with username, level of permission and current level. You can access a user specific details by clicking on the button "View" on the same line than its username. 

![](https://i.ibb.co/yynSgrm/screencapture-localhost-8097-players-2019-11-19-19-09-26.png)

The player management interface allow you to see its current inventory, skills as well a character stats, switches status and variables values - giving you an easy access to understanding who is where in the game lore. By clicking the little pen icon next to the username, a popup will open allowing to modify certain information including the permission and the username.

**Note:** If you change anything about a specific account, make sure this person is disconnected else the changes will not be taken by MMOMV engine. 

### Banks

The banks management parts makes you see the existing banks along their type (global or local). It allows you to create and delete banks as well.

![](https://i.ibb.co/C9Rz1fV/Untitled.png)

### Server

The server interface gives a quick access to setting up things such as global and party switches, offline maps and global variables. It gives you access as well to the information of newly spawned players such as the spawn map and coordinates.

![](https://i.ibb.co/t4TLbqd/screencapture-localhost-8097-server-2019-11-19-19-09-14.png)

The switches list give you the possibility to change the values of switches and see the category of each of them easily. You can therefore deactivate or activate a global switch. Switches, variables and maps can easily be deleted or added by clicking on the appropriate buttons.

**Note:** Party switches are not affected by their state meaning that if you set them to true, they will not be activated by default for the players.

**Note 2:** You do **NOT** need to restart the server for the changes to take effect.

## I have a warning about game data not loaded properly

If the dashboard gives you a warning about your game data files not being loaded correctly, makes sure that the servers says that they have been initialized correctly. 

![](https://i.ibb.co/LzP8tNB/gamedatainitialized.png)

If it is already the case then don't worry, ignore this warning which only occurs because MMOMV is still under a development phase. BUT, if the server gives you an error instead, follow the `setup your project` steps again!
