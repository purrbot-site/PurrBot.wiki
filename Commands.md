# General info
This page lists all available commands of the bot.  
The default prefix is `.` but can be changed with the [[prefix-command|Commands#prefix]]

Some important notes:  
* `Permission:` means normal discord-permissions the executor of the commands needs.  
* All commands require `Read channel`, `Send message` and `Embed link` for the bot to work.  
Additional permissions are mentioned under `Bot requires:`
* `<argument>` are required and `[argument]` are optional.  
* `...` in arguments means, that you can have multiple args there.

### [Fun](#category-fun)
* [Cuddle](#cuddle)
* [Fakegit](#fakegit)
* [Gecg](#gecg)
* [Hug](#hug)
* [Kiss](#kiss)
* [Kitsune](#kitsune)
* [Neko](#neko)
* [Pat](#pat)
* [Poke](#poke)
* [Ship](#ship)
* [Slap](#slap)
* [Tickle](#tickle)

### [Guild](#category-guild)
* [Debug](#debug)
* [Prefix](#prefix)
* [Welcome](#welcome)

### [Info](#category-info)
* [Emote](#emote)
* [Guild](#guild)
* [Help](#help)
* [Info](#info)
* [Invite](#invite)
* [Ping](#ping)
* [Quote](#quote)
* [Stats](#stats)
* [User](#user)

### [NSFW](#category-nsfw)
* [Fuck](#fuck)
* [Lesbian](#lesbian)
* [Lewd](#lewd)
* [Yurifuck](#yurifuck)

----
## Category: Fun

### Cuddle
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `cuddles`  
> 
> **Arguments**:
> * `<@user ...>`

Lets you cuddle one or multiple mentioned users.

----
### Fakegit
> **Permission**: `None`  
> **Bot requires**:
> * `Manage webhooks` (optional)  
> 
> **Aliases**:
> * `git`  
> 
> **Arguments**:
> * `[-clear]`

Creates a webhook (if bot has `Manage webhook` permission) or a embed, that looks like one from GitHub, when commiting changes.  
Use `-clear` to clear the webhook(s) that are used in the current channel. The Bot will delete any webhook with the name "PurrBot-Fakegit".

----
### Gecg
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**: `None`  
> 
> **Arguments**: `none`

Gives a image of from nekos.life about genetically engineered catgirls. ([Example](https://cdn.nekos.life/gecg/3.jpg))

----
### Hug
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Hugging`  
> 
> **Arguments**:
> * `<@user ...>`

Lets you hug one or multiple mentioned user.

----
### Kiss
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Kissu`
> * `Love`  
> 
> **Arguments**:
> * `<@user ...>`

Lets you kiss one or multiple mentioned user.

----
### Kitsune
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Foxgirl`  
> 
> **Arguments**: `none`

Gives a image of a kitsune (foxgirl). ([Example](https://cdn.nekos.life/fox_girl/kitsune_055.jpg))

----
### Neko
> **Permission**: `None`  
> **Bot requires**:
> * `Add reactions` (For the `-slide` argument)  
> 
> **Aliases**:
> * `Catgirl`
> 
> **Arguments**:
> * `[-gif]`
> * `[-slide]`

Gives an image of a neko (catgirl). ([Example](https://cdn.nekos.life/neko/neko235.jpg))  
`[-gif]` returns a gif of a neko and `[-slide]` creates a slideshow with 30 images (both arguments can be combined).

----
### Pat
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Patting`
> 
> **Arguments**:
> * `<@user ...>`

Lets you pat one or multiple mentioned user.

----
### Poke
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Poking`
> 
> **Arguments**:
> * `<@user ...>`

Lets you poke one or multiple mentioned user.

----
### Ship
> **Permission**: `None`  
> **Bot requires**:
> * `Attach files` (optional for showing a image)  
> 
> **Aliases**:
> * `Shipping`
> 
> **Arguments**:
> * `<@user>`
> * `[@user]`

Will make the bot show how likely you match with someone else.  
You can optionall mention a second user to instead ship those two with each other.

----
### Slap
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**: `None`
> 
> **Arguments**:
> * `<@user ...>`

Lets you slap one or multiple mentioned user.

----
### Tickle
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**: `None`
> 
> **Arguments**:
> * `<@user ...>`

Lets you tickle one or multiple user.

----
## Category: Guild

### Debug
> **Permission**: `Manage Server`  
> **Bot requires**: `None`  
> 
> **Aliases**: `None`
> 
> **Arguments**: `None`

Creates a debug, that contains useful information.

----
### Prefix
> **Permission**: `Manage server`  
> **Bot requires**: `None`  
> 
> **Aliases**: `None`
> 
> **Arguments**:
> * `<set <prefix>>`
> * `<reset>`

Lets you change or reset the bots prefix for your guild. (Default one is `.`)

----
### Welcome
> **Permission**: `Manage server`  
> **Bot requires**:
> * `Attach files` (Used for welcome-images. See [[Welcome images]] for examples)
> 
> **Aliases**: `None`
> 
> **Arguments**:
> * `[channel set <#channel>]`
> * `[channel reset]`
> * `[color set <color>]`
> * `[color reset]`
> * `[image set <image>]`
> * `[image reset]`
> * `[msg set <message>]`
> * `[msg reset]`
> * `[test [image] [color] [msg]]`

Lets you set different parts of Purr's welcome-feature.  
Providing no arguments will show what the current settings are.

**About the arguments**:
* `[channel set <#channel>]`: Sets the channel where welcome messages are posted to the mentioned one.
* `[channel reset]`: Resets the channel, effectively disabling the welcome feature.
* `[color set <color>]`: Sets the text color of the text in the image.  
Color can either be `rgb:` with rgb values (`rgb:255,0,0`) or `hex:` with hexadecimal values (`hex:ff0000`)
* `[color reset]`: Resets the color.
* `[image set <image>]`: Changes the image to the provided one. Go to [[Welcome images]] for a list.
* `[image reset]`: Resets the image back to the default one ([[Purr|Welcome-images#purr]])
* `[msg set <message>]`: Sets the message to the provided one. The message is shown with the image and you can use placeholders (See below).
* `[msg reset]`: Resets the message back to the normal `Welcome {mention}!`
* `[test [image] [color] [msg]]`: Creates an test-image with a optional image, text color and message.

**Placeholders** (Usable in the `msg set <message>` argument):
* `{count}`: The current member-count of the guild.
* `{guild}`: The name of the guild.
* `{mention}`: The joined user as mention.
* `{name}`: The name of the joined user.

----
## Category: Info

### Emote
> **Permission**: `None`  
> **Bot requires**:
> * `Read message history` (For the `-search` option)
> 
> **Aliases**:
> * `E`
> 
> **Arguments**:
> * `<:emote:>`
> * `[-search]`

Gives information about a provided emote.  
If the `-search` argument is used will the bot check the past 100 message for any emote and return the first one it can find.

----
### Guild
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Guildinfo`
> * `Server`
> * `Serverinfo`
> 
> **Arguments**: `None`

Provides basic information about the guild.

----
### Help
> **Permission**: `None`  
> **Bot requires**:
> * `Add reactions`  
> 
> **Aliases**:
> * `Command`
> * `Commands`
> 
> **Arguments**:
> * `[command]`

Lists all available commands, or gives information about one, when specified.

----
### Info
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Infos`
> * `Information`
> 
> **Arguments**:
> * `[-dm]`
> * `[-github]`

Provides basic information about the bot or about the latest commit made on GitHub if `-github` is used.  
You can use `-dm` to send this info into your DMs.

----
### Invite
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Links`
> 
> **Arguments**:
> * `[-dm]`

Sends you links to invite the bot, or join the support-Discord.  
Use `-dm` to send the links to your DMs.

----
### Ping
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**: `None`
> 
> **Arguments**:
> * `[-api]`

Returns the time in ms the bot needed to edit a message, or the ping to the API, when using `-api`.

----
### Quote
> **Permission**: `None`  
> **Bot requires**:
> * `See message history` (For your channel and/or the mentioned channel)  
> 
> **Aliases**: `None`
> 
> **Arguments**:
> * `<MessageID>`
> * `[#channel]`

Quotes a message from a user, using the [PurrBotAPI](https://purrbot.site/api/quote) to generate a image looking like a Discord-message.  
`<MessageID>` is the ID of the message that should be quoted.  
`[#channel]` is only needed, if the message is in a channel that isn't the same as the one you execute the command in.

The bot won't quote messages from NSFW-channels if your own isn't one.

----
### Stats
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Stat`
> * `Statistic`
> * `Statistics`
> 
> **Arguments**: `None`

Shows statistics of the bot.

----
### User
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Member`
> * `Userinfo`
> * `Userstats`
> 
> **Arguments**:
> * `[@user]`

Shows information about yourself or a mentioned user.

----
## Category: NSFW

### Fuck
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Sex`
> 
> **Arguments**:
> * `<@user>`

**This command can only be run in NSFW-labeled channels!**

Askes the mentioned user to have sex with you.  
The user has to accept it by typing `>accept` into the chat, or it times out after a minute.

----
### Lesbian
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Les`
> 
> **Arguments**: `None`

**This command can only be run in NSFW-labeled channels!**

Gives a image/gif of two girls having fun with each other, or with themself.

----
### Lewd
> **Permission**: `None`  
> **Bot requires**:
> * `Add reactions` (For the `-slide` argument)
> 
> **Aliases**: `None`
> 
> **Arguments**:
> * `[-gif]`
> * `[-slide]`

**This command can only be run in NSFW-labeled channels!**

Gives a image of a lewd Neko.  
Use `-gif` to get a gif and `-slide` to create a slideshow with 30 images (Both arguments can be combined).

----
### Yurifuck
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**:
> * `Yfuck`
> * `Ysex`
> * `Yurifuck`
> * `Yurisex`
> 
> **Arguments**:
> * `<@user>`

**This command can only be run in NSFW-labeled channels!**

Similar like [Fuck](#fuck), but with two females.  
The asked user has to accept by typing `>yus` or the request times out after a minute.