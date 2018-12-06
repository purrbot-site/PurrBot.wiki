# Notes
This page provides info on how to setup certain things.  
Please replace `{p}` in the commands with the actually used command-prefixes of your guild.  
You can find out what command-prefix your guild has, by simply mentioning the bot.

# changing prefix
Changing a prefix is pretty easy.  
You first need to make sure, that you're actually the guild-owner, or at least have the `MANAGE_SERVER` permission.

To change the prefix, just type `{p}prefix set <new prefix>`, where `<new prefix>` is any string, that you provide.  
I personally recommend to change it to a symbol, that can be easily used on mobile.  
If you want to reset the prefix back to the default one, just run `{p}prefix reset`.

If you for some reason aren't able to reset the prefix, you can do a *hard reset* by kicking the bot and re-inviting it to your guild. Note that this action will also reset the other data, like the welcome channel.

# setup a welcome-channel
The welcome-channel is an easy way to have a channel, where \*Purr* greets the joining users with a message and an image.

Setting up the channel is fairly easy. First you have to make sure, that the following requirements are met:

**For you**:
* You have the `MANAGE_SERVER` permission in discord or are the Owner of it.
* You have developer-mode enabled in your settings.

**For the bot**:
* The bot has send message and attach files permission in the channel, where she should welcome the users.

**Other note**: The bot won't trigger on joins of other bots. It will only send a message when a user joins.  
To setup the channel, copy the id of the channel, by rightlicking it (holding on it on mobile) and choose "Copy ID".  
Then run the command `{p}welcome channel set <channelID>`. Replace `<channelID>` with the copied id.

You can change the image, that is shown with `{p}welcome image set <image>`  
`<image>` can be any of the images, that you can find [[here|Welcome Images]].

It's also possible to change the font-color.  
The command is `{p}welcome color set <color>` where `<color>` can be either be a rgb or a hex-value.  
You have to prefix the color with either `rgb:` or `hex:`.  
Example: For the text color red can I either use `rgb:255,0,0` or `hex:#ff0000`.

And finally is it also possible, to change the greeting message which by default is `Welcome {mention}!`.  
You can do that by using `{p}welcome msg set <your message>`

Multiple placeholders are supported in the message:
* `{mention}` will be replaced with a mention of the user
* `{name}` will show the username
* `{guild}` shows the name of the guild 
* `{count}` shows the member count of the guild

Notes:  
In case of when the bot does have write message permission, but not attach files-permission, will \*Purr* only send the message without any image attached to it.