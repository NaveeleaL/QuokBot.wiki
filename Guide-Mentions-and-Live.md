# Mentions and live notifications guide

Both features send Windows notifications. Make sure **Settings → Show Windows notifications** is on; the **Test notification** button there shows what they look like.

## Mentions

Get notified when someone mentions you in a chat you're not watching.

1. Open the **Mentions** tab and add the **Channels** to watch.
2. Under **What to react to**, leave **My name** on and add **keywords** if you like, e.g. your nickname or "giveaway".
3. Under **Ignore**, add bots like `nightbot` or `streamelements`, so their messages don't trigger anything.
4. Set a minimum gap under **Notification**. Anything that comes in during the pause is summed up in one notification afterwards.
5. Turn Mentions on with the switch at the top.

Keywords match as whole words; upper and lower case don't matter. The tab keeps a list of recent mentions, and clicking a notification opens it.

## Live notifications

Get notified when your favorite channels go live. Clicking the notification opens the stream.

1. Open the **Live** tab. QuokBot lists the channels you follow.
2. Click the **bell** next to a channel to turn its notification on. **All on** / **All off** work for all channels currently shown.
3. Add channels you don't follow in the field at the top.
4. Turn live notifications on with the switch at the top.

QuokBot checks every minute and only notifies when a channel goes from offline to live, so restarts of QuokBot don't trigger old notifications.

If the list of followed channels stays empty, the account needs to log in again once (**Accounts → ⋯ → Renew login**), because this needs an extra Twitch permission. Manually added channels work without it.
