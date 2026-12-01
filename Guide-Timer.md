# Timer guide

The timer writes messages into a channel at random intervals while the stream is live, for example `!points` or a short reminder.

## Set it up

1. Open the **Timer** tab.
2. Under **Channel**, enter the channel name and click **Apply**.
3. Under **Standard active**, set the interval (e.g. *every 8 to 12 minutes*) and add your messages.
4. Turn the timer on with the switch at the top.

The card on the left shows when the next message is due. **Send now** sends one right away, **Reset** starts the current waiting time over, and **Set timer** lets you choose the time yourself.

## Standard and fallback

Sometimes a message only makes sense while a certain user is in chat, for example a command for the streamer's bot.

- Under **Watched users**, add those users (e.g. `streamelements`). A green dot means they're in chat right now. Twitch reports this with a delay of a few minutes.
- **Standard active** is used while **at least one** watched user is in chat.
- **Fallback** is used while **none** of them is in chat. Turn it on with its own switch and give it its own messages and interval.

Without watched users, the standard messages are always used.

## Tips

- Keep the interval generous. Most channels don't want the same command every two minutes.
- With several messages in a list, QuokBot picks one at random and avoids sending the same one twice in a row.
- The timer only runs while the stream is **live**. The Overview shows whether QuokBot sees the stream as live.
- For commands that should only be sent once a day (like `!daily`), use the [Daily commands](Guide-Greeting-and-Daily) instead.
