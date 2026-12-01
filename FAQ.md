# Frequently asked questions

## General

### Is QuokBot allowed on Twitch?

QuokBot is a tool that writes with your own account. Twitch allows chat bots in general, but you're responsible for what is sent: follow the [Terms of Service](https://www.twitch.tv/p/legal/terms-of-service/), the [Community Guidelines](https://safety.twitch.tv/s/article/Community-Guidelines) and each channel's rules. Many streamers don't like automated messages, so ask first if you're unsure, and keep timers and reactions moderate.

### Does QuokBot run when my PC is off?

No. QuokBot runs on your PC and only works while it's running. Use **Settings → Start with Windows** and **Start in tray** so it starts quietly in the background.

### Is QuokBot made for streamers?

No, it's made for **viewers and moderators**. It works in your own channel too, but features like giveaways, polls or `!discord` commands for your own stream aren't planned. A streamer bot like Nightbot or Streamer.bot fits that better.

### Does it work on Mac or Linux?

Not officially. The tray icon, notifications, autostart and shortcuts are Windows features. The rest might run, but it isn't tested.

### Why was it called "Chime" before?

That was its name during testing. If you used Chime, QuokBot took over your settings automatically on the first start and moved the old program files into the `old_chime_files` folder. You can delete that folder once everything works.

## Privacy

### Does QuokBot send my data anywhere?

No. It only talks to Twitch and 7TV, and to GitHub for the update check if you agreed to it. Your settings and logins stay in the QuokBot folder. Details are in the [README](https://github.com/NaveeleaL/QuokBot#your-data-stays-on-your-pc).

### Can the developer see my account or token?

No. You log in on twitch.tv, and Twitch sends the token directly to your PC. If you prefer not to use the built-in Twitch app at all, you can [use your own client ID](https://github.com/NaveeleaL/QuokBot#using-your-own-client-id).

### Does QuokBot read my whispers?

No. It only reads the public chat of the channels you entered in its features.

## Accounts and login

### "Login expired" or "Needs new login"

Open **Accounts**, click the **⋯** menu of the account and choose **Renew login**. Your settings stay. "Needs new login" appears when a new QuokBot version needs another Twitch permission.

### Can I use several accounts?

Yes, as many as you like. Each one has its own settings in every feature. Switch between them with the account picker at the top.

### How do I remove QuokBot's access to my Twitch account?

Log the account out in QuokBot (**Accounts → ⋯ → Log out**). You can also remove it under [Twitch → Settings → Connections](https://www.twitch.tv/settings/connections).

## Features

### Auto-Mod or spam protection does nothing

- The account must be a **moderator** in that channel. The tab shows a hint if it isn't.
- The feature switch and the account must be on (not paused).
- Mods, the streamer and, depending on your settings, VIPs and subs are exempt. Test with an ordinary account.
- Use the **test field** to see what a message would trigger.

### Why don't I see follows in Events?

Twitch only shows new follows to moderators of that channel. Subs, gifted subs, bits and raids work without mod rights.

### The timer doesn't write anything

The timer only writes while the stream is **live**. The Overview shows whether QuokBot sees the stream as live and when the next message is due.

### Can QuokBot answer hashtag giveaways for me?

No, on purpose. QuokBot never answers hashtags by itself, it only tells you about them. Joining bot giveaways that name a command is possible, but off by default.

## Problems

### The window doesn't open

Open `http://127.0.0.1:8765` in your browser. If another program uses port 8765, change `PORT` at the top of `quokbot.py`.

### Notifications come from "Python" instead of "QuokBot"

Restart QuokBot once. It registers itself with Windows on every start. If it stays, check whether Windows blocks notifications for QuokBot under **Windows Settings → System → Notifications**.

### Where do I find error messages?

Start QuokBot with `quokbot_with_console.bat` and watch the console, or open `quokbot.log` in the QuokBot folder. Please attach the relevant lines when you [report a bug](https://github.com/NaveeleaL/QuokBot/issues/new/choose), without any private data.
