Proxy support has been introduced in [Skoice 3.2.4](https://www.spigotmc.org/resources/skoice-proximity-voice-chat.82861/). From this version onward, you can use a single Skoice proximity voice chat across all Minecraft servers in your proxy.
[Velocity](https://papermc.io/software/velocity) is the only proxy we currently support. Only single proxy setups are supported at this time.

# Instructions

> Note: We highly encourage you to follow these few steps very thoroughly in order to get Skoice working properly.

- If you're already using Skoice without proxy mode, copy and set aside your `Skoice` folder from your `plugins` folder. We'll use it again later to preserve your configuration. 
- Remove Skoice from your Minecraft servers if installed on any of them. You'll need to delete the Skoice .jar file, as well as the `Skoice` folder.

## On the proxy server

- Download the [latest version of PacketEvents](https://modrinth.com/plugin/packetevents/versions?l=velocity) and drop the file into your Velocity `plugins` folder.
- Download the [latest version of Skoice](https://www.spigotmc.org/resources/skoice-proximity-voice-chat.82861/) and drop the file into your Velocity `plugins` folder.
- If you've set aside your previous Skoice folder, drop it in the same place too.
- If you don't already have a Velocity permissions plugin, such as [LuckPerms](https://luckperms.net/), install one. The Skoice configuration permission is `skoice.manage`.
- Use the in-game command `/skoice configure` to configure Skoice. This also allows you to check that everything is OK if you've reused your `Skoice` folder.

## On the backend servers

- Ensure that you have removed Skoice from all your backend servers.
- No additional configuration is required on these servers. You're done!