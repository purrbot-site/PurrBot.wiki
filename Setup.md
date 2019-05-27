# Welcome channel
The welcome channel allows you to greet people with a message and image when they join your Discord.

## Notes
Before you set up the channel, make sure you have made the following checks first:
- You have `manage server` permission or are the Owner of the Discord.
- The Bot has `read messages`, `send messages` and `attach files` permission in the channel where welcome messages should be posted.

Also for simplicity reasons will we use the default prefix (`.`) here.  
If you have changed your prefix, use the one that you set instead.

## Step 1: Set a channel
> **Required step?** Yes  
> **Default**: `None`

You first have to set a channel, before you can greet people.  
To do that, run `.welcome channel set #channel` where `#channel` is the channel you want to use for greeting people.

You can reset this any time by using `.welcome channel reset`

## Step 2: Set an image
> **Required step?** No  
> **Default**: [[Purr|Welcome Images#purr]]

You can change the image that is shown with one of the images in [[this list|Welcome images]].  
Just use `.welcome image set <image>` (replace `<image>` with the name of the image.)

You can reset it with `.welcome image reset`

## Step 3: Set a text colour
> **Required step?** No  
> **Default**: `hex:000000`

Perhaps you want to use an image where the text isn't really visible or you just want to have your own colour.  
To change the text colour run `.welcome color set <color>`. `<color>` has to either be `rgb:r,g,b` or `hex:rrggbb`

You can reset the colour back to `hex:000000` with `.welcome color reset`

## Step 4: Set a message
> **Required step?** No  
> **Default**: `Welcome {mention}!`

You can set your very own welcome message that is shown next to the image.  
To do that run `.welcome msg set <message>` where `<message>` can be anything you want.  
You can also use placeholders:
- `{count}` The member count of the Discord
- `{guild}` The name of the Discord
- `{mention}` The joined user as a mention
- `{name}` The name of the joined user

## Final Step: Testing
> **Required step?** No  
> **Default**: `Uses saved values`

You can test combinations of text colour and images at any time with the test argument.  
Just running `.welcome test` generates an image with the saved values and no message.  
The entire syntax is `.welcome test [image] [color] [text]` and each argument is optional. However, if you want to use a later argument (for example `[color]`) then you have to provide the previous argument(s) (`[image]`).