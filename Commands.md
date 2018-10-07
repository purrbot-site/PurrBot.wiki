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

# Info
* [[Emote|Commands#emote]]
* [[Help|Commands#help]]
* [[Info|Commands#info-1]]
* [[Invite|Commands#invite]]
* [[Quote|Commands#quote]]
* [[Server|Commands#server]]
* [[Stats|Commands#stats]]
* [[User|Commands#user]]

# NSFW
* [[Fuck|Commands#fuck]]
* [[Lesbian|Commands#lesbian]]
* [[Lewd|Commands#lewd]]

# Server
* [[Debug|Commands#debug]]
* [[Prefix|Commands#prefix]]
* [[Welcome|Commands#welcome]]

----
### `Cuddle`
**Permission**: `none`  
**Arguments**:
* `<@mention> ...`

Cuddles the mentioned user(s) with a mention and a gif.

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
* `[-here]`

Sends you general info about the bot in a DM.  
Use `-here` to send the info to the channel, where the command is used.

----
### `Invite`
**Permission**: `none`  
**Arguments**:
* `[-here]`

Get the invite-link in a DM.  
Use `-here` to send the invite to the channel, where the command is used.

----
### `Quote`
**Permission**: `none`  
**Arguments**:
* `<MessageID>`
* `<#Channel>`

Quote a message from a user.

----
### `Server`
**Permission**: `none`  

Get general info about the guild/server you're online.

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

**Note**: The bot won't create a welcome-image if:
* It doesn't have perms to attach files or
* The joined user is a bot.

Now arguments will show the current settings for the welcome-channel.  
`channel set <#channel>` sets the welcome channel to `<#channel>` while `channel reset` removes it.  
`color set <color>` changes the font-color. It can be either `rgb:r,g,b` or `hex:#rrggbb`. `color reset` resets it to `hex:#ffffff` (white).  
`image set <image>` changes the image to `<image>`. `image reset` resets it to [[purr|Welcome-images#purr]].