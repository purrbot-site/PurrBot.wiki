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
* [](#)
* [](#)
* [](#)
* [](#)
* [](#)
* [](#)
* [](#)
* [](#)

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
> **Arguments**: `None`

Creates a webhook (if bot has `Manage webhook` permission) or a embed, that looks like one from GitHub, when commiting changes.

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
> **Bot requires**: `None`  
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
> * `[test [image] [image]]`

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
* `[test [image] [image]]`: Creates an test-image with a optional image and text color.

**Placeholders** (Usable in the `set msg <message>` argument):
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
### 
> **Permission**: `None`  
> **Bot requires**: `None`  
> 
> **Aliases**: ``
> 
> **Arguments**: ``



----