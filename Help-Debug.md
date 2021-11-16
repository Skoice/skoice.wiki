# Errors
When a Error pops up while running Skoice v2+, looks like:
![Internal Error](https://rowisabeast.com/image/es07i8vx.png)

## Where to find the Error
In your Minecraft Server files, go to `logs/latest.log`

## Quick Fix
Make sure your config is filled out, and correct.
Most people place the category ID in the `mainVoiceChannelID` value and vice versa.

Restart your Minecraft Server.

Newer versions of Skoice might not work with older Skoice version's config.
You can always get the latest versions config outline from [Here](https://github.com/carlodrift/skoice/blob/main/src/main/resources/data.yml)!

Everything in your `data.yml` has to have a value

# What isn't a Error
The plugin is meant to `Server Mute` you, this isn't a error.

# Common Questions

## Where to find the config
In files `plugins/Skoice/data.yml`

## Commands
`*link [MinecraftUsername]` Use in the discord server. | Run this first

`/link [Code]` use in Minecraft | Put the code you got from the first command

`/unlink` use in Minecraft | Unlinks your MC and Discord accounts.

## Config
The `mainVoiceChannelID` is the ID of the voice channel you want as the lobby/hub

The `categoryID` is the ID of the category you want the voice channels to be created in

The `verticalStrength` is the vertical distance between 2 player before they get connect in Discord

The `horizontalStrength` is the horizontal distance between 2 player before they get connect in Discord

The `falloff` is the [verticalStrength or horizontalStrength] + falloff before getting disconnected

### Explanation: 

green: first communication start radius

red: max distance before communication lost

![Pic](https://media.discordapp.net/attachments/770390193567432714/904760590902378496/ex.png)

Thank you `Epochal#9033`


# Thanks!
Thanks to:

[Epochal#9033](https://discord.com/channels/@me/904766551775928350) | For [Explanation](https://github.com/carlodrift/skoice/wiki/Help-Debug#explanation)

[destiny#0002](https://discord.com/channels/@me/904766225370980362) | For Picture in [Errors](https://github.com/carlodrift/skoice/wiki/Help-Debug#errors)