# Setup your project

So you are ready to create your MMORPG and you chose MMOMV to do it? Great choice! Now, it is time to set things up! MMOMV is built with the need of being an easy to use technology and therefore, it should not be difficult for you to set things up properly but if you run into problems, **DO NOT PANIC** and [join the Discord](https://discord.gg/GVqyAwp) where the community will gladly help you out! 

And don't stress out: MMOMV can be used on both Windows, Linux and Mac! 

## Download all the things

First and foremost, you will have to download MMOMV and its sample project. You have two possibilities to do so : either download the archived version of it by clicking the `green button` that says `Clone or download` OR, if you are a bit more experienced, by cloning it, allowing a better version control. 

Once you have the project on your computer, it is time to install the technologies that runs along MMOMV : NodeJS and RethinkDB. 

1. Install [NodeJS](https://nodejs.org/en/)
2. Install [RethinkDB](https://rethinkdb.com/docs/install/) ([Use this link](https://download.rethinkdb.com/repository/raw/windows/rethinkdb-2.3.6.zip) for Windows)

**Note (Windows):** Install RethinkDB in the `server` folder of MMOMV to avoid running into possible troubles.

## Lets run stuff

Once everything is installed, you are already ready to go! To get MMOMV fully operational, you will need to open two command terminals: one for the database and one for the server itself! 

Open the first command terminal and head to the `server` folder then write `rethinkdb`. As easy as that! The terminal should give you a quick answer and tells you that YAY, its alive! 

**Note:** To head to the `server` folder with the command terminal, write `cd pathtotheserverfolder` then press enter. Of course, replace the sentence by the path to the `server` folder.

![](https://i.ibb.co/C7nHz83/rethinkdb2.png)

Then open the second command terminal and head again to the `server` folder then write `npm i`, it will start some download and populate the folder with some additional files. At the end, just write `node mmo.js`, at that moment the server will detect that it is your first time launching it and will create every tables and data necessary, with love <3.

![](https://i.ibb.co/QPdqQmR/rethinkdb.png)

At that point, you are GOLD (not really, you are still human, unless your name is Mark Zuckerberg) and you can start building your MMORPG by opening the sample project with everything already set up for you : just double click on `Game.rpgproject`

## Restart things

Next time you want to start the server, don't bother reinstalled things (but I'll take the bet that you already knew that!) : reopen two terminals and head, with both, to the `server` folder then with the first terminal write `rethinkdb`. Once the database is started you can write `node mmo.js` directly without the other command and the server should start itself without troubles! 



