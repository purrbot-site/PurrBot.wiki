Some of you may want to selfhost the bot on your own VPS/server.  
This page explains how you can selfhost the bot for yourself.

## Requirements
Before you can start hosting it, you have to make sure, that the following requirements are met.
- [RethinkDB](https://rethinkdb.com) setup and running.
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
- [PurrBot#main (L75-L79)](/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/core/PurrBot.java#L75-L79)
- [PurrBot#main (L87-L100)](/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/core/PurrBot.java#L87-L100)
- [MessageUtil#updateData (L284-L292)](/Andre601/PurrBot/blob/master/src/main/java/com/andre601/purrbot/util/messagehandling/MessageUtil.java#L284-L292)

This should pretty much prevent any kind of errors.

### Config.json
The config.json has a lot of different settings in it.  
By default does the config look like this:  
```json
{
  "token": "TOKEN",
  "id": "ID",
  "webhook": "webhookURL",
  "vote-webhook": "vote-Webhook URL",
  "dbl-token": "dbl-token",
  "dbgg-token": "dbgg-token",
  "lst-token": "lst-token",
  "beta": "false",

  "db-ip": "127.0.0.1",
  "db-name": "DatabaseName",
  "db-table": "DatabaseTable"
}
```
Not all settings are required to be filled out, in order to let the bot work properly.  
If you followed the steps from the [[changes to code|Selfhosting#changes-to-code]] section, you can ignore the following options:
- `vote-webhook`: Used for showing a vote-image through a webhook
- `dbl-token`: Used for the API-token of discordbots.org
- `dbgg-token`: Used for the API-token of discord.bots.gg
- `lst-token`: Used for the API-token of ls.terminal.ink

The other options should be filled out, to prevent any errors, that could happen.  
`id` requires the ID of the bot-account/application, `token` requires the bot-token (Don't share the bot-token with others), `webhook` needs a link for a discord-webhook, to log guild joins and leaves and `db-ip`, `db-name` and `db-table` require the IP (default is localhost/127.0.0.1), database name and table name of your RethinkDB.

## Final words and information
With this things done, you should be able to host and run the bot on your own.  
Please keep in mind, that when hosting the bot on your own, you agree, that:
- You follow the [MIT-license](/Andre601/PurrBot/blob/master/LICENSE)
- You **don't** ask for support of your self-hosted bot (I won't provide any support)
- You **don't** claim the bot, nor it's code as your very own (Basicly the same as following the MIT-license)