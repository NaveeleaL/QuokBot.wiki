# Greeting and daily commands guide

## Greeting on going live

QuokBot writes a greeting in chat **once per stream** when a channel goes live.

1. Open the **Greeting** tab and add the **Channels**.
2. Under **Messages**, add one or more greetings. Placeholders: `{channel}` (channel name) and `{game}` (current category).
3. Under **When to greet**, set the delay (default 20–90 seconds after going live, so it feels natural).
4. Turn Greeting on with the switch at the top.

Examples:

- `Hey {channel}, have a great stream! <3`
- `Good luck with {game} today, {channel}!`

Good to know:

- QuokBot picks a message at random and avoids using the same one twice in a row.
- **Also greet if QuokBot starts later**: if you start QuokBot after the stream began, it still greets up to the number of minutes you set (default 30). `0` = only when QuokBot sees the channel go live itself.
- After a stream restart, it greets again only after 3 hours at the earliest.
- **Channels right now** shows which channels are live and whether QuokBot already greeted them.

## Daily commands

QuokBot sends commands like `!daily` or `!claim` **once a day** per entry.

1. Open the **Daily** tab.
2. Enter the **Channel** and the **command**, then add it.
3. Optional per entry:
   - **Only while live**: waits until the channel is live.
   - **From**: not before this time of day, e.g. `18:00`.
4. Set the random wait before sending (default 30–120 seconds).
5. Turn Daily on with the switch at the top.

Several commands in the same channel are sent one after another with a gap. Each entry shows whether it was sent today; you can reset an entry so it's sent once more on the same day.
