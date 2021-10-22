# TUTORIAL
***

## Download
You can download the latest jar from [Here](https://plimbocraft.com/skoice-two/php/latest.php)
Or if available from [releases](https://github.com/carlodrift/skoice/releases)

## Install
After you upload the plugin into your `plugins` folder, restart the server

If no fatal errors accrue except

`No bot token, edit the data.yml to add token`

`No bot mainVoiceChannelID, edit the data.yml to add mainVoiceChannelID`


then the folder `plugins/Skoice` should have been created

## Pre-Setup
Make sure you have a discord bot with bot intents enabled

To create a bot, head to the [Discord API page](https://discord.com/developers/applications)
![New Application](https://rowisabeast.com/image/mm10wids.png)

Click `New Application`
Name it `Skoice`
![Name it Skoice](https://rowisabeast.com/image/nllktffs.png)
Press `Create`

On the left side, it might be under the menu icon, click `Bot`
![Click bot](https://rowisabeast.com/image/3i1glo9x.png)
then `Add Bot`
then `Yes, do it!`

### Privileged Gateway Intents
Scroll down until you see `Privileged Gateway Intents`
Enable both `PRESENCE INTENT` and `SERVER MEMBERS INTENT`
![Privileged Gateway Intents](https://rowisabeast.com/image/c25b01y2.png)

then press `Save Changes`
![Save changes](https://rowisabeast.com/image/1bfqlpxr.png)

Now copy and save the `TOKEN` into the `token: "TokenHere"` in the config
![Copy token](https://rowisabeast.com/image/nj8u1k03.png)

Now we are going to invite our bot to our server!
Head to `OAuth2` in the menu on the left
![Head to OAuth2](https://rowisabeast.com/image/hf4tkynd.png)

Under `SCOPES` press `bot`
![Click bot](https://rowisabeast.com/image/1d5sn58f.png)
Then under `BOT PERMISSIONS` press `Administrator`
![bot perms](https://rowisabeast.com/image/lkch7zpm.png)

then copy the url
![copy url](https://rowisabeast.com/image/fzxq7but.png)

Make a new tab and paste the URL
![paste url](https://rowisabeast.com/image/eh8eksch.png)

In `ADD TO SERVER` select the server you are going to add this bot too
![inb](https://rowisabeast.com/image/0485yox2.png)
press `Authorize`
press `I am human` (even if your not :trollface:)
you should see `Authorized`, you can close this tab

If you haven't yet enable Developer Mode in the Discord Client

Click the ⚙️ next to your name in the bottom left,
Under `APP SETTINGS` click `Advanced`
Then Press the slider next to `Developer Mode`
![DevMode](https://rowisabeast.com/image/t5sc2yyx.png)

## Setup

Now lets get the `mainVoiceChannelID`
right click the Voice Channel you want to use as the Main VC, and press `Copy ID`
![copyID](https://rowisabeast.com/image/vy8we9wy.png)
put that ID you copied into `mainVoiceChannelID: "voiceChannelIDhere"`

Finally lets get the `categoryID`
Almost every Voice Channel or Text Channel is under a category, it usually has a arrow pointing down infront of the name, 
right click that category and press `Copy ID`
![CatID](https://rowisabeast.com/image/39ywikro.png)
then paste that ID into `categoryID: "categoryIDhere"`

the `distance` doesn't need to be messed with, but if you want to you can edit it

Now restart the server

## Linking

Make sure the Minecraft server is up and running with no Skoice errors
To link you Minecraft and Discord account, head to the Discord Server you invited the Skoice bot too and type 
`*link MinecraftUsername` replacing MinecraftUsername with your MC username

You should receive a private DM from the bot that should have a message that looks like `/link 601711SK`
copy from `/link` to `SK`

then paste that into the Minecraft chat, then press enter

you should receive another private DM that looks like

✅| Verification successfully, you have linked your account with Mc account: MinecraftUsername

and a in games message that looks like

You have been linked correctly! You linked your account with member: Discord#Account


## Issues

If you have any issues please contact us at [our discord](https://discord.gg/h3Tgccc)