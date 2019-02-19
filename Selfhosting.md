[PurrBot#main (L76-L80)]: https://github.com/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/core/PurrBot.java#L76-L80
[PurrBot#main (L88-L113)]: https://github.com/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/core/PurrBot.java#L88-L113
[MessageUtil#updateData (L296-L325)]: https://github.com/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/util/messagehandling/MessageUtil.java#L296-L325
[MIT-License]: https://github.com/Andre601/PurrBot/blob/master/LICENSE

[RethinkDB]: https://rethinkdb.com

[IDs.java]: https://github.com/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/util/constants/IDs.java
[Emotes.java]: https://github.com/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/util/constants/Emotes.java
[Roles.java]: https://github.com/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/util/constants/Roles.java

[discordbots.org]: https://discordbots.org
[discord.bots.gg]: https://discord.bots.gg
[lbots.org]: https://lbots.org

Some of you may want to selfhost the bot on your own VPS/server.  
This page explains how you can selfhost the bot for yourself.

## Requirements
Before you can start hosting it, you have to make sure, that the following requirements are met.
- [RethinkDB] setup and running.
- Java 8 installed (The bot may work on later versions, but it's not guaranteed).

## Settings
After you made sure you have setup everything in the [[Requirements|Selfhosting#requirements]], you can start making settings.

### RethinkDB
In RethinkDB, you have to create a database and a table, where the info for guilds are stored.  
You then take the names of the database and the table and add them to the corresponding option in the [[config.json|Selfhosting#configjson]]

### Changes to code
You can't just fork the repo, compile the code and run the bot. This will most likely cause errors on start.  
In order to use the bot, you have to remove (or comment out) certain section of the bot, to prevent errors to happen.
Those parts can be found at those locations:

- [PurrBot#main (L76-L80)]
- [PurrBot#main (L88-L113)]
- [MessageUtil#updateData (L296-L325)]

This should pretty much prevent any kind of errors.

Next do you have to update [IDs.java], [Emotes.java] and [Roles.java] with the values of your choice.

### Config.json
The config.json has a lot of different settings in it.  
By default does the config look like this:  
> ```json
> {
>   "token": "TOKEN",
>   "id": "ID",
>   "webhook": "webhookURL",
>   "vote-webhook": "vote-Webhook URL",
> 
>   "dbl-token": "dbl-token",
>   "dbgg-token": "dbgg-token",
>   "lbots-token": "lbots-token",
> 
>   "beta": "false",
> 
>   "db-ip": "127.0.0.1",
>   "db-name": "DatabaseName",
>   "db-guildTable": "GuildTable",
>   "db-memberTable": "MemberTable"
> }
> ```
Not all settings are required to be filled out, in order to let the bot work properly.  
If you followed the steps from the [[changes to code|Selfhosting#changes-to-code]] section, you can ignore the following options:
- `vote-webhook`: Used for showing a vote-image through a webhook
- `dbl-token`: Used for the API-token of [discordbots.org]
- `dbgg-token`: Used for the API-token of [discord.bots.gg]
- `lbots-token`: Used for the API-token of [lbots.org]

The other options should be filled out, to prevent any errors, that could happen.  
`token` requires the token of your Bot. **Do not share and/or show your bots token in public!**  
`id` needs the ID of your bot.  
`webhook` requires a Discord webhook-url. The webhook is used to log guild joins and leaves of the bot.  
`db-ip` needs to be the IP of your RethinkDB database (should be localhost/127.0.0.1 by default).  
`db-name` is the name of your database, that contains the tables.  
`db-guildTable` will be the name of the table that saves guild settings.  
`db-memberTable` is for saving XP and level of members (This is used for the main guild defined in the [IDs.java])

## Final words and information
With this things done, you should be able to host and run the bot on your own.  
Please keep in mind, that when hosting the bot on your own, you agree, that:
- You follow the [MIT-License]
- You **don't** ask for support of your self-hosted bot (I won't provide any support)
- You **don't** claim the bot, nor it's code as your very own (Basicly the same as following the MIT-license)