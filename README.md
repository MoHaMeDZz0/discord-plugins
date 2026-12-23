# Discord Plugins

A small Windows app that adds plugins to **Discord Phoenix**. Every plugin has its own switch and starts off.

Made by **MoHaMeDZz**.

> **Warning:** changing the Discord app breaks Discord's Terms of Service, and your account could be banned. Try it on a spare account first. This project is not made or approved by Discord.

## [⬇ Download for Windows](https://github.com/MoHaMeDZz0/discord-plugins/releases/latest/download/Discord-Plugins-made-by-MoHaMeDZz.exe)

## Plugins

### Privacy

| Plugin | What it does |
|---|---|
| No Track | Stops Discord's analytics events from being sent. |
| Silent Typing | Other people don't see that you are typing. |
| Anonymous File Names | Gives files you upload a random name. |
| Clear URLs | Removes tracking codes from links you send. |
| Hide Blocked Messages | Messages from people you blocked don't show at all. |
| Cover Adult Images | Images in age-restricted channels are covered until you click them. |
| Mute New Servers | Mutes a server when you join it, with its pings for everyone and for roles. This changes your account's settings by itself, so it is riskier than the others. |

### Chat

| Plugin | What it does |
|---|---|
| Keep Deleted Messages | Deleted messages stay in the chat, in red, until you close this app. Kept in memory only. |
| Keep Edits | Shows what a message said before it was edited. Kept in memory only. |
| Show Spoilers | Spoilers are open from the start. |
| Show Suspected Spam | Messages from people Discord marked as spammers aren't collapsed. |
| Message Link Previews | Shows the text behind a link to a Discord message, if this app has seen that message. |
| Voice Message Download | Adds a download link under voice messages. |
| File Download | Adds a download link under files. |
| Image Names | Shows the file name under images. |
| One Ping Per DM | Only the first new message in a direct message makes a sound, until you read it. |

### Writing

| Plugin | What it does |
|---|---|
| No Reply Ping | Your replies don't ping the person you reply to. |
| Silent Messages | Sends every message without a notification, like @silent. |
| Fix Embeds | Changes X and Reddit links you send to fxtwitter.com and rxddit.com, so they preview properly. |
| Text Replace | Swaps words you type for other text. Add your rules under Settings. |
| Send Times | Write a time like `18:30` between backticks, and everyone sees it in their own time zone. |
| Unindent Code | Removes the extra spaces in front of code blocks you send. |
| Custom Commands | Send ;name to send a text you saved under Settings. |

### People

| Plugin | What it does |
|---|---|
| Hidden Channels | Shows channels you can't open, with a lock. Discord removes their names, so they get a number and the month they were made. Their messages can't be shown. |
| Friend and Server Notices | Tells you here when a friend removes you or you are removed from a server, while Discord is open. |
| Device Marks | Shows 📱, 💻 or 🌐 after names in servers. |
| Owner Crown | Shows 👑 after the server owner's name. |
| Timeout Length | Shows ⏳ and how long someone's timeout lasts after their name. |
| Show Usernames | Adds the username after names in servers. |
| Plain Profiles | Profiles with Nitro colours get a plain dark card. |
| My Names | Shows people under names you choose under Settings. Only you see them. |
| Hide Friend Requests | Friend requests you get don't show in Discord, so they have no red number. The Info page still lists them. |

### Status

| Plugin | What it does |
|---|---|
| Spotify Player | A small player right above your name in Discord: album cover, song, a bar you can drag, shuffle, previous, pause, next and repeat. It controls the Spotify app on this PC through Windows, so it needs no Spotify login or Premium. The arrow in its corner makes it one line high. |
| Voice Narrator | Windows' voice says who joins or leaves your voice channel. |
| Hide Chosen Games | Keeps the games you choose under Settings out of your status. |
| Hide All Games | Keeps every game out of your status. |
| Busy in Games | Sets you to Do Not Disturb while Discord sees a game. |
| No Auto Idle | You stay online when you are away from the PC. |
| Custom Idle | Sets you to idle after the minutes you choose under Settings. |
| Show Spotify Song | Shows the song Spotify plays on this PC in your status. |
| Custom Activity | Shows a game name you choose. Set it under Settings. |

The Plugins chat also has:

- **Info:** details about a server, the group chats you share with people, and your friends and requests. You can also pin chats there, and mark everything as read (it asks first).

Names, marks and extra lines are added only on your PC. Nobody else sees them.

## Install

You need Windows and Discord Phoenix. To get Phoenix, open Discord's Settings, search for "Phoenix" and press **Switch to Phoenix**.

1. **[Download Discord-Plugins-made-by-MoHaMeDZz.exe](https://github.com/MoHaMeDZz0/discord-plugins/releases/latest/download/Discord-Plugins-made-by-MoHaMeDZz.exe)**
2. Open it. Windows may warn about an unknown publisher, because the app has no paid certificate. If you downloaded it from this page, press **More info**, then **Run anyway**.
3. Read the warning, press **I understand, install**, and press **Yes** when Windows asks about the certificate. That is the whole setup: from now on just open Discord as usual.
4. In Discord, open the **Plugins** chat at the top of your direct messages and turn on what you want.

New versions download by themselves while the app is running. The Plugins chat then sends you a message with an **Update and restart** button, so you can update when it suits you. If you don't, the new version is used the next time you open the app.

## Good to know

After setup the app runs hidden and starts with Windows. It keeps its own copy in `%LOCALAPPDATA%\DiscordPlugins`, so you can delete the file you downloaded. When you open Discord, the app closes it right away and opens it again with plugins, so you may see it start twice. The app's window has only **Update** and **Uninstall**. Open the app again to see it.

Phoenix counts a Discord that closes in its first 30 seconds as a crash, and after three in a row it switches back to classic Discord. So the app reopens Discord early only when no start was lost just before, and otherwise waits until Discord has finished starting.

With the app running, Discord shows a **Plugins** chat in your direct messages, with pages of plugins and an On/Off button for each one. Most changes work at once. When one needs a restart, a button for it appears. The chat exists only on your PC: the app answers everything about it, and nothing about it is sent to Discord. For this the app reads Phoenix's connection to Discord even when every plugin is off. All settings are there too: updates, Text Replace rules, commands, your names for people, hidden games, your Custom Activity and the optional window below.

There is also an optional Plugins window that sits on top of Discord's settings page (off by default, Discord must be set to English). While its window is open, the app needs about 100 MB more memory.

To uninstall: open the app, press **Uninstall** and accept when Windows asks about the certificate. This removes everything the app added to your PC. Then delete the file you downloaded.

## How it works, and what it can see

The app starts Phoenix with a proxy that runs only on your PC. No Discord file is changed.

- When a plugin or the Plugins chat needs it, the app reads Phoenix's connection to `discord.com` or `gateway*.discord.gg`. **That includes your login token and messages.** They stay in memory, are never saved or logged, and are sent only to Discord.
- Images, videos and files go straight to Discord, not through the app. Any other connection passes through still encrypted.
- The Spotify Player is a window of this app, placed in front of Discord. To know where, the app asks Windows' accessibility system, like a screen reader, only for the position of the box with your name and of open menus. It also looks at the colour of one dot of Discord's background, to match your theme.
- The certificate is made on your PC and limited to Discord's domains. The key that could make more certificates is thrown away immediately.
- Updates come from this project's GitHub releases and are installed only with a valid publisher signature.

## License

Copyright (c) 2026 MoHaMeDZz. Free for personal use. Publishing copies or presenting it as your own work is not allowed without permission. See [LICENSE](LICENSE).
