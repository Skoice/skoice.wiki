# Instructions

> Note: We highly encourage you to follow these few steps very thoroughly in order to get Skoice working properly.

## Bot Creation and Configuration

- First, [head to your Discord Applications](https://discord.com/developers/applications).
![discord_applications](https://github.com/Skoice/skoice/assets/30211659/84161adf-8aac-4271-9f6f-6c5e1f5aeec7)

- Click `New Application` and choose a name for your Discord bot. Then, press `Create`.
![new_application](https://github.com/Skoice/skoice/assets/30211659/0fde4ede-c378-4991-b51c-8f6282aeeb3d)
> Note: Skoice must have its own Discord bot. You cannot use an existing application.

- Head to `Installation`, select `None` for `Install Link` then click `Save Changes`.
![installation_link](https://github.com/Skoice/skoice/assets/30211659/8130a94d-8091-471b-a704-994e7cef96eb)

- Head to `Bot`, disable `Public Bot`, then click `Save Changes`.
![public_bot](https://github.com/Skoice/skoice/assets/30211659/1c56e18f-d04b-4769-a9e3-73ef48ca812f)

## Bot Invitation

- Head to `OAuth2`, in the `OAuth2 URL Generator` section at the bottom of the page. Under `Scopes`, select `bot`. Afterwards, under `Bot Permissions`, select `Administrator`.
![url_generator](https://github.com/Skoice/skoice/assets/30211659/edee4eb4-3286-4c3f-bad9-ac970f4030ec)

- Copy the link under `Generated URL` at the bottom of the page.
![generated_url](https://github.com/Skoice/skoice/assets/30211659/f3f4aa31-b272-41f6-a2fe-f36debdd939f)

- Paste the link in a new tab and select the Discord server where you want to use Skoice. Press `Continue` and `Authorize`.
![authorize](https://github.com/Skoice/skoice/assets/30211659/7f17237d-0921-4239-8ab2-497426a7caca)

You have now invited your whole new bot to your Discord server! You now have to retrieve its token to continue the configuration process.

## Token Retrieval

To do so, head to `Bot`, click `Reset Token`, then press `Yes, do it!`.
![reset_token](https://github.com/Skoice/skoice/assets/30211659/59d7fbf3-aba5-461c-8ce1-43a86596078f)

You now have access to a freshly generated token. Copy it and follow the instructions that were sent to you on Minecraft.

> Note: A token is **secret** and should **never** be shared with anyone. Please note that Skoice developers do not have access to it.