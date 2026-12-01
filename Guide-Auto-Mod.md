# Auto-Mod guide

Auto-Mod moderates a channel based on your own list of terms. **The account must be a moderator in that channel.**

## Set it up

1. Open the **Auto-Mod** tab, enter the **Channel** and click **Apply**.
2. Under **Add terms**, type one or more terms, separated by commas.
3. Choose how they should match and what should happen, then click **Add**.
4. Try a few messages in the **Test** field. Nothing happens in chat while testing.
5. Turn Auto-Mod on with the switch at the top.

## How terms match

| Mode | Matches | Example with `idiot` |
|---|---|---|
| **as whole word** | Exactly this word | "you idiot" ✅, "bigidiot" ❌ |
| **also inside words** | Also inside longer words | "you idiot" ✅, "bigidiot" ✅ |
| **in context** | The words of a phrase in this order, with a few words in between | `you jerk` matches "you are such a stupid jerk" |

Upper and lower case don't matter. "In context" doesn't understand what a sentence means, so always check your terms in the test field.

## Penalties

- **Delete**: only the message is removed.
- **Timeout**: the person is timed out for the duration you choose.
- **Ban**: permanent ban.
- **Stages**: the penalty gets stricter with every violation.

## Stages

Stages are set up once under **Stages** and apply to every term with the penalty "Stages". The default:

| Violation | Penalty |
|---|---|
| 1st | Warning |
| 2nd | Timeout 10 min. |
| 3rd | Timeout 1 day |
| 4th and more | Ban |

- **Warning** is the official Twitch warning: the viewer has to acknowledge it before they can keep chatting, and their message is deleted.
- The last stage applies to every further violation.
- **Violations expire** after the number of days you set without a new violation (`0` = never).
- You can see and change who is on which stage in the **Users** tab, see the [Moderating guide](Guide-Moderating).

## Example setup

| Term | Mode | Penalty |
|---|---|---|
| `idiot, jerk, stupid` | as whole word | Stages |
| `kill yourself` | in context | Ban |
| `discord.gg` | also inside words | Delete |

## Exceptions, reason and notice

- Mods and the streamer are never punished. **Exempt VIPs for all terms** is on by default; turn it off to exempt VIPs only for individual terms.
- **Reason** appears in Twitch's mod log for timeouts and bans. Empty = "Forbidden word" in your language.
- **Notice in chat** is optional, e.g. `@{name}, please mind your language.` Placeholders: `{name}`, `{term}`, `{penalty}`, `{violation}`, `{channel}`. QuokBot writes it at most every 15 seconds.
