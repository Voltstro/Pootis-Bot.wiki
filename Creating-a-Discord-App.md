# Creating a Discord App

## Setup
### Pre-Setup
To create a Discord bot you need to agree to [Discord's Developer Terms of Service](https://discordapp.com/developers/docs/legal)

You will also need a Discord account.

**Note:**

This guide was written `27/12/18`. Discord may of changed the way you create bots by the time your reading this. Though it should be similar. 

### Setup

To create a Discord app you first need to go to [discordapp.com](https://discordapp.com).

Sign in if you haven't already. After you have signed in navigate to the top and click on 'Developers' -> 'Developer Portal'
![Discord Bot Home](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordhomescreen.png)

You should see this screen:
![Discord Bot App](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordapplication.png)
Click on 'Create an application'

Give your app a name, as well as an image and description if you want to. Renember to click save!
![Discord Bot General Info](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordgeneralinfo.png)

Here I gave it the name 'Cool App' for this example.
![Discord Bot Name](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordappname.png)

Click on 'Bot' then click on 'Add Bot'.

![Discord Bot Tabs](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordbottabs.png)

If it asks to 'Add bot to this app' Click 'Yes, Do it!'. In the username give it a name. Typically giving it the same name as your apps.  
![Discord Bot Build Bot](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordbuildabot.png)
If you want to make it a private bot then uncheck 'Public Bot' (Recommended if your using Pootis-Bot)

Click on 'Click to Reveal Token'. It will give you a long string of numbers letter called a token, it might look like this.
![Discord Bot Token](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordbottoken.png)

Copy it and use it for your bot on client side.

## Adding your bot to your server 

To add your bot to your server you need to first scroll down on the 'Bot' Page. You should see something like this:

Select the options you want. 
I just chose 'Send Messages' for this example:

![Discord App Permissions](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordaddbotpermissions.png)

At the bottom you should see 'PERMISSIONS INTEGER'. Depending on the options you choose this number will change. Keep this number for latter. 

After that go back to the 'General Information' tab. When you are on that tab look for the 'CLIENT ID'. Copy that.

![Discord General Info](https://github.com/CreepysinProjects/Pootis-Bot/blob/master/Images/Wiki/DiscordAppSetup/discordgeneralinfo.png)

```
https://discordapp.com/oauth2/authorize?client_id=[Your bot's client ID]&scope=bot&permissions=[Permission integer]
```

Copy this code and put in a new tab in your browser BUT don't 'go' straight away. Replace the `[Your bot's client ID]` with you bot's client. And the `[Permission integer]` with your bots Permission integer from earlier.

For example mine would be:

```
https://discordapp.com/oauth2/authorize?client_id=527494407625113600&scope=bot&permissions=2048
``` 
**NOTE: THIS EXACT CODE WILL NOT WORK. THIS ONE IS ONLY FOR THIS EXACT BOT**

Also if you disabled public bot earlier no else will be able to add this bot, only you! Other wise you can give it to anyone to allow them to add your bot. 

Now you can visit the link, it will be like adding any other Discord bot.

Also, yes I would of had deleted this bot now, so if you tried using my token it won't work.


