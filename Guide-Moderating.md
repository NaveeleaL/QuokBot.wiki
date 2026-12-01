# Moderating guide

Two tabs help you moderate by hand: the **Mod view** for the live chat and **Users** for everything that happened to a viewer. **The account must be a moderator in that channel.**

## Mod view

1. Open the **Mod** tab, enter the **Channel** and turn it on.
2. The chat of that channel appears live.
3. Hover over a message to **Delete** it, **time out** the person or **Ban** them (ban asks once more to be sure).

Settings on the right:

- **Timeout**: the duration for the timeout button.
- **Reason**: shown in Twitch's mod log and in Users. Empty = "Mod view".
- **First-time chatters**: people writing in the channel for the first time get a **New** tag. With the filter, you only see them. Optionally, QuokBot sends a Windows notification when someone writes for the first time (at most every 10 seconds).

## Users

The **Users** tab collects everything per viewer and channel:

- Violations and current **stage** from Auto-Mod and spam protection.
- The **history** of penalties, including those from the mod view.
- Current **Twitch bans and timeouts**, also those by other mods.
- Your **notes**.

Click a viewer to see the details. Available actions:

| Action | What it does |
|---|---|
| **Lift** | Ends a timeout or lifts a ban on Twitch |
| **−1 stage** | Removes one violation |
| **Reset** | Sets violations to 0; the history stays |
| **Delete** | Deletes violations, history and notes of this viewer |

Use the filters (**With violations**, **Banned**, **With notes**) and the search to find someone quickly.

## Notes

Add a note to any viewer, e.g. *"Asked about giveaways a lot, keep an eye on them"*. With **Notify when a viewer with a note writes in chat**, QuokBot tells you when they write again (at most once in the number of hours you set per viewer).
