# Make your old project an MMO

So you already have a game and you just want to see other people break it? Fine! No worries, MMOMV can do that too.

Note: This tutorial assume you have already read the [SETUP YOUR PROJECT](https://github.com/samuelcardillo/MMORPGMaker-MV/wiki/%5BMakers%5D-Setup-your-project) tutorial and are now familiar with how to start and restart the server.

## Move the things

It is all about copy and pasting things but it should not be very fastidious. 

1. Move `server` and its entire content to your project root folder
2. Move every `MMO_` files from `js/plugins/` to your project `js/plugins`
3. Move `OrangeCustomEventCreator` and `OrangeCustomEvents` from `js/plugins` to your project `js/plugins`
4. Move `jquery.js` and `socket.io.js` from `js/libs` to your project `js/libs`
5. Move `register.html`and `register.css` to your project root folder

Then, open `index.html` which should be in your project root folder and add those two lines :

```html
<script type="text/javascript" src="js/libs/socket.io.js"></script>
<script type="text/javascript" src="js/libs/jquery.js"></script>
```

Just before 

```html
<script type="text/javascript" src="js/plugins.js"></script>
```

![](https://i.ibb.co/sVN3yKS/additiontohtml.png)

Once it's done, open the `register.html` and replace the domain address at this line (103) : 

```html
const domain = 'http://localhost:8097'; 
```

Note: If you have never touched your `index.html` file before, you can just replace yours by the MMOMV one.

## Plug the things

Now that you have done your copy pasta work, lets make sure your project loads MMOMV correctly! Open it and then go to the plugin manager and load each MMOMV plugins in the correct order AT THE END of your project. The final order should be like the picture below.

![](https://i.ibb.co/C67zMVW/plugthethings.png)

## Start the things

Now, you can simply start the database as well as the server and you are ready to go! Enjoy using MMOMV!