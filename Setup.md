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
Then run the command `{p}welcome set <channelID> [Image]`. Replace `<channelID>` with the copied id.  
You can optionally add an image-type at the end to change the visible image.  
A list of all available images can be found [[here|Welcome Images]].

After you set the channel, you can also change the font-colour with `{p}welcome color <color>`  
`<color>` can be either `hex:#rrggbb` or `rgb:r,g,b`. The default color is `hex:#ffffff` (Note that the # is optional. The bot would auto-add it if it doesn't exist)

Notes:  
In case of when the bot has write message permission, but not attach files-permission, does \*Purr* only send the message without any image attached.  
\*Purr* also ignores any joining bot.