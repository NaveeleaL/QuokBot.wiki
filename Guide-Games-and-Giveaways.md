# Games and giveaways guide

QuokBot can join chat games for you and tell you about giveaways, so you don't have to watch every chat all the time.

## Set it up

1. Open the **Games** tab and add one or more **Channels**.
2. Leave **Detect calls automatically** on.
3. Turn the feature on with the switch at the top.

## Automatic detection

When a **bot, the streamer or a mod** writes something like:

- "Type **!join** to play"
- "A wild Pokémon appeared! Type **!pokecatch** to catch it"
- "**!enter** to participate"

…QuokBot replies with exactly that command after a random 3–8 seconds. It never reacts to ordinary viewers, and keeps a minimum pause per channel (default 60 seconds).

## Custom rules

For games that aren't detected automatically, add a rule: **when this text appears → reply with that command**, or **report it as a giveaway**. Custom rules take priority over automatic detection.

## Giveaways

- **Report giveaways**: you get a notification when a bot, the streamer or a mod writes one of your giveaway terms (e.g. "giveaway").
- **Join bot giveaways automatically** (off by default): only when the bot names a command, e.g. "Giveaway! Type !join".
- QuokBot **never answers hashtags** like `#giveaway` by itself. That's on purpose, because hashtag giveaways are usually meant for real people.

## Chat waves

Some streamers only announce a giveaway hashtag verbally. **Report waves** notices when several people suddenly write the same `#…` or `!…` (default: 5 people within 30 seconds; for your giveaway terms 2 are enough) and tells you, so you can decide yourself. QuokBot never joins waves.

## Bots and "never send"

- **Bots**: messages from these accounts count as bot messages. Common bots like Nightbot, StreamElements and the Pokémon Community Game are included.
- **Never send automatically**: commands QuokBot must never write by itself, e.g. `!discord` or `!followage`. They also don't count as a wave.
