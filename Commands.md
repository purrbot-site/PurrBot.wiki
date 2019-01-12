# General info
This page lists all available commands of the bot.  
The default prefix is `.` but can be changed with the [[prefix-command|Commands#prefix]]

Some important notes:  
`Permission:` means normal discord-permissions.  
arguments inside `<>` are required and arguments inside `[]` are optional.  
Any appearance of `...` in arguments means, that you can have multiple args there.

# Fun
* [[Cuddle|Commands#cuddle]]
* [[Fakegit|Commands#fakegit]]
* [[Hug|Commands#hug]]
* [[Kiss|Commands#kiss]]
* [[Kitsune|Commands#kitsune]]
* [[Neko|Commands#neko]]
* [[Pat|Commands#pat]]
* [[Slap|Commands#slap]]
* [[Tickle|Commands#tickle]]

# Guild
* [[Debug|Commands#debug]]
* [[Prefix|Commands#prefix]]
* [[Welcome|Commands#welcome]]

# Info
* [[Emote|Commands#emote]]
* [[Guild|Commands#guild]]
* [[Help|Commands#help]]
* [[Info|Commands#info-1]]
* [[Invite|Commands#invite]]
* [[Quote|Commands#quote]]
* [[Stats|Commands#stats]]
* [[User|Commands#user]]

# NSFW
* [[Fuck|Commands#fuck]]
* [[Lesbian|Commands#lesbian]]
* [[Lewd|Commands#lewd]]

----
### `Cuddle`
**Permission**: `none`  
**Arguments**:
* `<@mention> ...`

Cuddles the mentioned user(s) with a gif.

----
### `Fakegit`
**Permission**: `none`  
**Alias**: `git`

Creates a fake GitHub-message using https://whatthecommit.com

----
### `Hug`
**Permission**: `none`  
**Arguments**:
* `<@user> ...`

Hugs the mentioned user(s) with a gif.

----
### `Kiss`
**Permission**: `none`  
**Arguments**:
* `<@user> ...`

Kisses the mentioned user(s) with a gif.

----
### `Kitsune`
**Permission**: `none`  
**Alias**: `foxgirl`

Gives a random image of a kitsune (foxgirl).

----
### `Neko`
**Permission**: `none`  
**Alias**: `catgirl`  
**Arguments**:
* `[-gif]`
* `[-slide]`

Gives a random image of a neko (catgirl).  
Use `-gif` to get a gif-image and `-slide` to create a slideshow with 30 images (both args can be combined).

----
### `Pat`
**Permission**: `none`  
**Arguments**:
* `<@user> ...`

Pats the mentioned user(s) with a gif.

----
### `Slap`
**Permission**: `none`  
**Arguments**:
* `<@user> ...`

Slaps the mentioned user(s) with a gif.

----
### `Tickle`
**Permission**: `none`  
**Arguments**:
* `<@user> ...`

Tickles the mentioned user(s) with a gif.

----
### `Emote`
**Permission**: `none`  
**Arguments**:
* `<:emote:>`

Provides info about a emote (custom emoji).

----
### `Guild`
**Permission**: `none`  
**Alias**: `server`

Get general info about the guild/server you're online.

----
### `Help`
**Permission**: `none`  
**Arguments**:
* `[Command]`

Lists all available commands.  
Mention a command after the command, to get detailed info of the command.

----
### `Info`
**Permission**: `none`  
**Arguments**:
* `[-dm]`
* `[-github]`

Sends you general info about the bot in the channel.  
Use `-dm` to send the info to your DM.  
`-github` gives info about the latest commit.

----
### `Invite`
**Permission**: `none`  
**Arguments**:
* `[-dm]`

Gives you links in the channel.  
Use `-dm` to send the links to your DM.

----
### `Quote`
**Permission**: `none`  
**Arguments**:
* `<MessageID>`
* `[#Channel]`

Quote a message from a user.  
The channel is optional.  
The quote will be a generated image from the [Quote-API](https://purrbot.site/api/quote) that was made for it.

----
### `Stats`
**Permission**: `none`  
**Alias**: `stat`

Get statistics about the bot (guilds, uptime, etc.).

----
### `User`
**Permission**: `none`  
**Arguments**:
* `[@user]`

Get some information about yourself.  
Mention a user, to get info about him.

----
### `Fuck`
**Permission**: `none`  
**Alias**: `sex`  
**Arguments**:
* `<@user>`

**Note**: This command can only be used in NSFW-labeled channels!

Sends a request to the mentioned user, to have sex with him/her.  
The user can then accept it with `>accept` or just let it expire after a minute.

----
### `Lesbian`
**Permission**: `none`  
**Alias**: `les`  

**Note**: This command can only be used in NSFW-labeled channels!

Gives a random gif of lesbians.

----
### `Lewd`
**Permission**: `none`  
**Arguments**:
* `[-gif]`
* `[-slide]`  

**Note**: This command can only be used in NSFW-labeled channels!

Gives a random image of a lewd (nsfw) neko.  
Use `-gif` to get a gif-image and `-slide` to create a slideshow with 30 images (both args can be combined).

----
### `Debug`
**Permission**: `MANAGE_SERVER`  

Creates a debug-file on [debug.scarsz.me](https://debug.scarsz.me) with all required info.

----
### `Prefix`
**Permission**: `MANAGE_SERVER`  
**Arguments**:
* `[set <new prefix>]`
* `[reset]`

Gives the used command-prefix of the guild.  
`set <prefix>` changes the prefix to the provided one.  
`reset` resets it to the default one (`.`).

----
### `Welcome`
**Permission**: `MANAGE_SERVER`  
**Arguments**:
* `[channel set <#channel>]`
* `[channel reset]`
* `[color set <color>]`
* `[color reset]`
* `[image set <image>]`
* `[image reset]`
* `[msg set <message>`
* `[msg reset]`
* `[test [image] [color]]`

**Note**: The bot won't create a welcome-image if:
* It doesn't have perms to attach files (Will only send the message without the image) or
* The joined user is a bot.

No arguments will show the current settings for the welcome-channel.  
`channel set <#channel>` sets the welcome channel to `<#channel>` while `channel reset` removes it.  
`color set <color>` changes the font-color. It can be either `rgb:r,g,b` or `hex:#rrggbb`. `color reset` resets it to `hex:#ffffff` (white).  
`image set <image>` changes the image to `<image>`. `image reset` resets it to [[purr|Welcome-images#purr]].
`msg set <message>` sets the greeting-message that is send with the image. `msg reset` changes it back to `Welcome {mention}!`
`test [image] [color]` lets you test an image with an optional image type and text color.

The greeting message supports arguments:
* `{mention}` Mention of the joined user
* `{name}` Name of the joined user
* `{guild}` Guild name
* `{count}` Member count of guild