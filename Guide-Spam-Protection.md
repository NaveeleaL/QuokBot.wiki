# Spam protection guide

Spam protection catches typical spam without you writing a term list. **The account must be a moderator in that channel.**

## Set it up

1. Open the **Spam protection** tab, enter the **Channel** and click **Apply**.
2. Go through the **Rules**: each can be turned on or off and has its own penalty.
3. Try messages in the **Test** field (flood and emote spam can't be tested there).
4. Turn spam protection on with the switch at the top.

## The rules

| Rule | Catches | Default |
|---|---|---|
| **Links** | Links to sites that aren't on the allowed list | on, delete; `clips.twitch.tv` allowed |
| **Spam texts** | Typical bot texts like "buy followers" | on, ban |
| **Capital letters** | Messages mostly in caps (emotes don't count) | on, delete |
| **Repetition** | The same character or word over and over | on, delete |
| **Emote spam** | Many Twitch emotes in one message | off |
| **Flood** | Many or identical messages in a short time | on, timeout 1 min. |

The thresholds (how many percent caps, how many repetitions, how many messages in how many seconds) can be changed per rule.

## First-time chatters

Spam bots almost always write in a channel for the first time. Two options help with that:

- **Spam texts: only for first-time chatters**. Regular viewers who happen to write "buy followers" in a joke aren't affected.
- **Strict mode for links**: removes **every** link from first-time chatters, even allowed ones. Exceptions for VIPs, subs and allowed users then don't apply to first-time chatters.

## Exceptions

- Mods and the streamer are never punished.
- **Exempt VIPs** (on by default) and **Exempt subscribers** (off by default).
- **Allowed users** aren't checked at all, e.g. a friendly bot that posts links.

## Notice in chat

Optional, e.g. `@{name}, that's not allowed here ({reason}).` Placeholders: `{name}`, `{reason}`, `{penalty}`, `{channel}`. QuokBot writes it at most every 15 seconds.

## Tips

- Start with **delete** instead of timeouts and look at **Recent hits** for a few streams before making it stricter.
- Add your own spam texts when new bot waves show up. Upper and lower case don't matter.
