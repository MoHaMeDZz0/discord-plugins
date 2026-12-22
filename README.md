# Discord Plugins

A small Windows app that adds plugins to **Discord Phoenix**. Every plugin has its own switch and starts off.

Made by **MoHaMeDZz**.

> **Warning:** changing the Discord app breaks Discord's Terms of Service, and your account could be banned. Try it on a spare account first. This project is not made or approved by Discord.

## [⬇ Download for Windows](https://github.com/MoHaMeDZz0/discord-plugins/releases/latest/download/Discord-Plugins-made-by-MoHaMeDZz.exe)

## Plugins

| Plugin | What it does |
|---|---|
| No Track | Stops Discord's analytics events from being sent |
| Silent Typing | Other people don't see that you are typing |
| Anonymous File Names | Gives files you upload a random name |
| Clear URLs | Removes tracking codes from links you send |
| Hidden Channels | Shows channels you can't open in the server's channel list, in their real place, with a lock. Discord removes their names, so most are called "hidden" with a number and the month they were made. Never their messages |
| Keep Deleted Messages | Deleted messages stay in the chat, yours too, in red, until you close this app |
| No Reply Ping | Replies don't ping the person |
| Silent Messages | Sends messages without a notification |
| Fix Embeds | X and Reddit links preview properly (uses fxtwitter.com and rxddit.com) |
| Text Replace | Swaps words you type for other text |

## Install

You need Windows and Discord Phoenix. To get Phoenix, open Discord's Settings, search for "Phoenix" and press **Switch to Phoenix**.

1. **[Download Discord-Plugins-made-by-MoHaMeDZz.exe](https://github.com/MoHaMeDZz0/discord-plugins/releases/latest/download/Discord-Plugins-made-by-MoHaMeDZz.exe)**
2. Open it. Windows may warn about an unknown publisher, because the app has no paid certificate. If you downloaded it from this page, press **More info**, then **Run anyway**.
3. Read the warning, press **I understand, continue**, then **Add certificate**, and confirm in Windows.
4. Press **Turn on** under "Last step". That is the whole setup: from now on just open Discord as usual.
5. In Discord, open the **Plugins** chat at the top of your direct messages and turn on what you want.

New versions download by themselves while the app is running. Then press **Update and restart**, in the app or in the Plugins chat. If you don't, the new version is used the next time you open the app.

## Good to know

After setup the app runs hidden and starts with Windows. It keeps its own copy in `%LOCALAPPDATA%\DiscordPlugins`, so you can delete the file you downloaded. When you open Discord, the app closes it right away and opens it again with plugins, so you may see it start twice. To see the app's window, open the app again. **Quit completely** in Settings stops it.

If you pressed **Not now**, keep the app open while you use Discord and start Discord from it, or use the **Discord with plugins** desktop shortcut (add it in Settings).

Phoenix counts a Discord that closes in its first 30 seconds as a crash, and after three in a row it switches back to classic Discord. So the app reopens Discord early only when no start was lost just before, and otherwise waits until Discord has finished starting.

With the app running, Discord shows a **Plugins** chat in your direct messages, with an On/Off button for each plugin. The chat exists only on your PC: the app answers everything about it, and nothing about it is sent to Discord. For this the app reads Phoenix's connection to Discord even when every plugin is off. You can turn the chat off in Settings.

There is also an optional Plugins window that sits on top of Discord's settings page (off by default, Discord must be set to English).

To uninstall: open the app, go to Settings, press **Uninstall Discord Plugins** and accept when Windows asks about the certificate. This removes everything the app added to your PC. Then delete the file you downloaded.

## How it works, and what it can see

The app starts Phoenix with a proxy that runs only on your PC. No Discord file is changed.

- When a plugin or the Plugins chat needs it, the app reads Phoenix's connection to `discord.com` or `gateway*.discord.gg`. **That includes your login token and messages.** They stay in memory, are never saved or logged, and are sent only to Discord.
- Other connections, such as images and voice, pass through still encrypted.
- The certificate is made on your PC and limited to Discord's domains. The key that could make more certificates is thrown away immediately.
- Updates come from this project's GitHub releases and are installed only with a valid publisher signature.

## License

Copyright (c) 2026 MoHaMeDZz. Free for personal use. Publishing copies or presenting it as your own work is not allowed without permission. See [LICENSE](LICENSE).
