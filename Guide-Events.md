# Events guide

QuokBot can thank people in chat for follows, subs, resubs, gifted subs, bits, raids and watch streaks.

## Set it up

1. Open the **Events** tab, enter the **Channel** and click **Apply**.
2. Click **+ Reaction** and choose the event, e.g. *Raid*.
3. Choose the amount:
   - **any amount**: every raid
   - **from**: e.g. raids from 20 viewers on
   - **exactly**: e.g. exactly 100 bits
4. Write the message. Click a placeholder chip to insert it.
5. Turn Events on with the switch at the top.

## Placeholders

| Event | Placeholders |
|---|---|
| Follow | `{name}` |
| New sub | `{name}`, `{tier}` |
| Resub | `{name}`, `{months}`, `{tier}` |
| Gifted subs | `{gifter}`, `{count}`, `{recipients}` |
| Bits | `{name}`, `{bits}` |
| Raid | `{name}`, `{viewers}` |
| Watch streak | `{name}`, `{streak}` |

`{channel}` works everywhere. German placeholder names (`{kanal}`, `{monate}` …) work too.

## Example: different thanks for small and big raids

| Reaction | Amount | Message |
|---|---|---|
| Raid | any amount | `Welcome raiders! Thanks {name}!` |
| Raid | from 50 | `WOW, {viewers} raiders! Thank you so much {name}! <3` |

A raid with 80 viewers gets the second message, because the most precise reaction wins: **exactly** before **from** (highest value first) before **any amount**. On a tie, chance decides.

## Tips

- **Follows** are only visible to moderators of that channel. Everything else works without mod rights.
- **Watch streaks** only show up when a viewer clicks "Share" on their streak in chat. Example: *from 10* → `{name} has watched {streak} streams in a row, you're amazing! <3`
- QuokBot waits 1–3 seconds before replying, and keeps the minimum gap you set under **Timing**, so a wave of gifted subs doesn't flood the chat.
- Use the emote button next to the message to insert Twitch and 7TV emotes of the channel.
