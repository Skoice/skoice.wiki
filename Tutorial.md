## Download
You can download the latest version of Skoice [here](https://www.spigotmc.org/resources/skoice-proximity-voice-chat.82861/).

## Install
After you upload the plugin into your `plugins` folder, restart your Minecraft server.

If no fatal error occurs (except `No bot token, edit the data.yml to add token`), you should now be able to find this file: `plugins/Skoice/data.yml`. Open it and follow this tutorial to fill it out.

## Bot Creation
To create a bot, head to the [Discord API page](https://discord.com/developers/applications).
![New Application](https://media.discordapp.net/attachments/770390193567432714/935916722349834350/mm10wids.png?width=1920&height=1080)

Click `New Application`, give your bot a name and press `Create`.
![Press Create](https://media.discordapp.net/attachments/770390193567432714/935947480636481536/nllktffs.png?width=1920&height=1080)

On the left side, click `Bot`, then `Add Bot` and `Yes, do it!`.
![Click Bot](https://media.discordapp.net/attachments/770390193567432714/935947622311657512/3i1glo9x.png?width=1920&height=1080)

Now, under `TOKEN`, click `Copy` and paste the token into the `token: "TokenHere"` field of the configuration file.
![Copy token](https://media.discordapp.net/attachments/770390193567432714/935947771842793503/nj8u1k03.png?width=1920&height=1080)

Your bot is now ready! It's time to invite it to your Discord server. On the left side, head to `OAuth2 URL Generator`.
![Head to OAuth2](https://media.discordapp.net/attachments/770390193567432714/935947999216009258/hf4tkynd.png?width=1920&height=1080)

Under `SCOPES`, press `bot`.
![Press bot](https://media.discordapp.net/attachments/770390193567432714/935948115293405214/1d5sn58f.png?width=1920&height=1080)

Then, under `BOT PERMISSIONS`, press `Administrator`.
![Press Administration](https://media.discordapp.net/attachments/770390193567432714/935948319979614339/lkch7zpm.png?width=1920&height=1080)

Click `Copy` next to the generated URL.
![Copy URL](https://media.discordapp.net/attachments/770390193567432714/935948569066762320/fzxq7but.png?width=1920&height=1080)

Make a new tab and paste the URL.
![Paste URL](https://media.discordapp.net/attachments/770390193567432714/935948676600307712/eh8eksch.png?width=1920&height=1080)

Under `ADD TO SERVER`, select the Discord server you want to add this bot to. Then, press `Authorize` and `I am human`. Once you see `Authorized`, you can close this tab.
![Add to server](https://media.discordapp.net/attachments/770390193567432714/935949045803925534/0485yox2.png?width=1920&height=1080)

## Setup
Now, you need to enable Developer Mode in the Discord Client in order to fill out the remaining fields of the configuration file and make your bot online. If you haven't yet enabled it, click the ⚙️ next to your name in the bottom left. Under `APP SETTINGS`, click `Advanced` and press the slider next to `Developer Mode`.
![Developer Mode](https://media.discordapp.net/attachments/770390193567432714/935949148417585172/t5sc2yyx.png?width=1920&height=1080)

Right-click the voice channel you want to use as a lobby to use the proximity voice chat (**it must be in a category**) and press `Copy ID`. Then, paste it into the `mainVoiceChannelID: "voiceChannelIDhere"` field of the configuration file.
![mainVoiceChannelID](https://media.discordapp.net/attachments/770390193567432714/935949269368729681/vy8we9wy.png?width=1920&height=1080)

Finally, right-click the category your lobby is in and press `Copy ID`. Then, paste it into the `categoryID: "categoryIDhere"` field of the configuration file.
![categoryID](https://media.discordapp.net/attachments/770390193567432714/935949433152102410/39ywikro.png?width=1920&height=1080)

The `distance` field doesn't need to be modified since default values should be suited for your use of the proximity voice chat.

You're done! Now, restart your Minecraft server.

## Linking Process
Make sure your Minecraft server is up and running with no Skoice errors. To link your Discord account to Minecraft, head to the Discord Server you invited the Skoice bot to, **join the voice channel used by Skoice as a lobby** and type `*link` followed by your Minecraft username in a text channel.

You should receive a private message from your bot with a code. Copy the command and paste it into the Minecraft chat. Press enter.

You should receive another private message (`✅| Verification successfully, you have linked your account with Mc account: ...`) and an in-game message (`You have been linked correctly! You linked your account with member: ...`).

Well done! You have linked your account and are now able to use the proximity voice chat with anybody who has linked their account too.

## Issues
If you have any issues, you may want to join [our Discord server](https://discord.gg/h3Tgccc).