Proxy support has been introduced in [Skoice 3.2.4](https://www.spigotmc.org/resources/skoice-proximity-voice-chat.82861/). From this version onward, you can use a single Skoice proximity voice chat across all Minecraft servers in your proxy.
[Velocity](https://papermc.io/software/velocity) is the only proxy we currently support. Only single proxy setups are supported at this time. Multiple proxy setups will be supported in the future.

# Instructions

> Note: We highly encourage you to follow these few steps very thoroughly in order to get Skoice working properly.

- If you're already using Skoice without proxy mode, copy and set aside your `Skoice` folder from your `plugins` folder. We'll use it again later to preserve your configuration. 
- Remove Skoice from your Minecraft servers if installed on any of them. You'll need to delete the Skoice .jar file, as well as the `Skoice` folder.

## On the proxy server

- Check that the `bungee-plugin-message-channel` option is set to `true` (default) in the Velocity configuration `velocity.toml`.
- Download the [latest version of Skoice](https://www.spigotmc.org/resources/skoice-proximity-voice-chat.82861/) and drop the file into your Velocity `plugins` folder.
- If you've set aside your previous Skoice folder, drop it in the same place too.
- If you don't already have a Velocity permissions plugin, such as [LuckPerms](https://luckperms.net/), install one. The Skoice configuration permission is `skoice.manage`.
- Use the in-game command `/skoice configure` to configure Skoice. This also allows you to check that everything is OK if you've reused your `Skoice` folder.

## On the backend servers

- Copy the file for the [latest version of Skoice](https://www.spigotmc.org/resources/skoice-proximity-voice-chat.82861/), previously downloaded, into the `plugins` folder of all the backend servers on your proxy where you want Skoice to be available.
- Start all your selected backend servers to generate the configuration files.
- For each of your selected backend servers, set the `enabled` option to `true` in `plugins/Skoice/proxy.yml`. Then, restart them.
- No additional configuration is required on these servers. You're done!