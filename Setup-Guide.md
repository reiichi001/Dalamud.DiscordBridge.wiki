Welcome to the 2022 guide for the Dalamud Discord Bridge.

Follow these simple and easy-to-understand steps to set up the bridge between Discord and Dalamud.

Thank You!


***

### 1. Create Discord application

Please head over to the [Discord developers interface](https://discord.com/developers/applications) and log in with your discord account.
<br>
Then, click on "New Application".
<br>
Enter a name for your new bot. This can be anything.

Click "Create".

### 2. Create Discord bot

On the page of your new Discord application, click on "Bot" in the left sidebar.
<br>
On the upcoming page, click on "Add Bot". Then, click on "Yes, do it!".
<br>
<br>
Discord might complain that too many users already have the same username. In this case, you have to get more creative choosing the name for your application.

### 3. Note your TOKEN

On the same page, click on the blue "Click to reveal token" link.
<br>
Then, click on "Copy".
<br>
Paste the token you just copied into notepad keep track of it.

![Token location](https://i.imgur.com/6DSuKiJ.png)

**Please take special care: You should never share this secret information with anybody you don't fully trust.**

### 4. Grant the bot Message Intents

Starting September 2022, Discord no longer allows bots to read messages by default. **You must explicitly grant the bot permission to see messages on your server.**

![image](https://user-images.githubusercontent.com/10376708/188067165-c2ce7c97-30b7-4cb2-ba0d-f727e2d5a6ae.png)


### 5. Install the software

In your FFXIV game, please enter the ``/xlplugins`` command into the chat window.
<br>
A window should appear, showing many plugins for you to choose from.
<br>
Please click on the "Dalamud Discord Bridge" plugin and then click "Install".

If you receive an error message or cannot install the plugin, please refer to our support staff in our Discord server.

### 6. Set-Up the plugin

In in-game chat, please enter ``/pdiscord``.
<br>
Paste the previously acquired TOKEN into the respective field.
<br>
Please enter your Discord username into the respective field, in the format ``username#1234``.
<br>
<br>
Click "Save". After a few seconds, the "Status" message should turn green, indicating that everything connected properly.
<br>
Click the newly appeared "Join my server" button. A browser window should appear, allowing you to choose a Discord server to use the plugin with.
<br>
We recommend creating a new Discord server for this purpose.
<br>
<br>
Good job! The plugin is now ready to receive messages to and from Discord.

### 7. Set-Up chat channels

In your discord server, type ``xl!help`` to see a list of available commands.
<br>
<br>
Using the ``xl!setchannel`` command will indicate to the plugin that this channel should be used to receive chat messages.
<br>
You can use the ``xl!setchannel any`` command which will turn all regular chat kinds on for this channel.
<br>
Immediately, you will see a list of kinds you just enabled. With ``xl!unsetchannel``, you can then selectively turn off kinds that you do not wish to receive, like shout chat.
<br>
<br>
You can set up as many channels as you wish on as many servers as you wish. **Only you will be able to change these settings.**
<br><br>
You can find a list of available chat channels [here](https://github.com/reiichi001/Dalamud.DiscordBridge/wiki/Chat-kinds)

### 8. Set up Duty Finder notifications

The plugin can notify you about Duty Finder finishing its search for a duty.
<br>
To enable this feature in a given channel, type ``xl!toggledf`` command. To turn it off, run the command again.

### 9. Set up prefixes

To personalize your experience, you can set prefixes for specific chat kinds.
<br>
<br>
For example, running the command ``xl!setprefix e 🥁`` will cause all Echo messages to show up with the ``🥁`` emoji.
<br>
You can use this to increase the visibility of incoming messages.



### Great job!

You have successfully completed our tour of the Dalamud Discord Bridge. Have fun!