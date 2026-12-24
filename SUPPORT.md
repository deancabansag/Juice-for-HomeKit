# Help

## An accessory is missing

Juice lists accessories that report a battery level or a low-battery status to Apple Home. Mains-powered devices, and battery devices that do not share their battery state with Apple Home, are not shown. Check that the accessory appears in the Home app and that Juice has Home access in Settings → Privacy & Security → HomeKit.

## An accessory shows "Offline" or "Last known"

Juice could not reach the accessory on the last check. It keeps showing the last successful reading and labels it, and it never treats an offline accessory as 0%. Accessories often show as offline when your iPhone is away from home and no home hub (Apple TV or HomePod) is set up.

## I am not getting alerts

1. Open Juice → Settings and check that the alert you want is turned on.
2. Check that System Permission says "Allowed". If it says "Disabled in Settings", tap **Open Notification Settings**.
3. Keep Background App Refresh on for Juice in iOS Settings.

iOS decides when apps may refresh in the background, so alerts can arrive late. Juice is not continuous monitoring and cannot guarantee a warning before a device stops working. Opening the app always refreshes the readings.

## When do offline alerts arrive?

After an accessory has been unreachable for a day, once per outage. If more than half of a home is unreachable, the cause is likely your network or home hub, so Juice stays quiet for that home.

## There is no time left estimate

Estimates need about a week of readings from the accessory, with a measurable drop in that time. They start again after a recharge, a logged replacement or a long gap in readings. Treat them as a rough guide.

## The shopping list is empty

The list counts only low accessories whose battery type is set. Open Insights → **Battery Types** and choose a type for each model; accessories of the same model are set together. If the list says your spares cover everything, the batteries you recorded under Spare batteries are enough.

When there is something to buy, **Add to Reminders** puts the list in Apple's Reminders app, one reminder per battery type. Tap it again after the list changes and Juice updates those reminders instead of adding more.

## Choosing what a widget shows

Touch and hold the widget, tap **Edit Widget**, then choose All Accessories, Needs Attention or Favorites, and optionally one room. Widgets show the home selected in Juice.

## Reminders for accessories with no percentage

Some accessories only report "low". Open the accessory in Juice, set **Replace Reminder** to a number of months, and log a replacement. Juice reminds you that long after the last logged replacement.

To see these in Apple's Reminders app too, turn on **Add to Reminders** in Juice's Settings. iOS asks for full access to Reminders because it has no narrower option; Juice only adds and updates its own entries, and removes them when you turn the switch off.

## Checking batteries before a trip

In Juice's Settings, open **Trip Check**, turn on **Planning a Trip** and pick the days you leave and come back. Juice lists the accessories whose batteries are low now, are estimated to run out, or are due by their replace reminder before you return. It also sends a notification 3 days before you leave, at 9 in the morning. Estimated run-out days need Juice Pro.

**Routine Check**, in the same place, sends a notification every 1, 3 or 6 months to look over all your batteries.

## What batteries cost you

With Juice Pro, **Monthly Summary** in Insights shows how many replacements you logged each month and how many batteries they used. Enter what one battery of each type costs and it shows a cost for each month. Batteries are counted from the type and quantity each accessory has now, so changing an accessory's battery type changes past months too.

## Asking Siri

With Juice Pro you can ask Siri about one accessory, for example "What's the battery on Front Door Lock in Juice for HomeKit" or "When did I last replace the batteries in Front Door Lock in Juice for HomeKit". The second answer comes from the replacements you logged in Juice.

## Moving to a new iPhone, or reinstalling Juice

Your battery types, alert levels, replace reminders, logged replacements and spare batteries are stored on the iPhone, so save them first: in Juice's Settings tap **Back Up Settings** and keep the file in iCloud Drive. On the new iPhone, once Juice shows your accessories, tap **Restore from Backup** and choose the file.

Juice finds each accessory by its name, room and home. If it reports that some were not found, check that they are in Apple Home with the same names and restore again. Battery history is not part of the backup, and Juice Pro comes back with **Restore Purchases**.

## The widget or Watch app looks out of date

Widgets and the Watch app show the latest snapshot from the iPhone app, and iOS controls how often they update. Open Juice on your iPhone to refresh them, and check the timestamp.

## Juice Pro

- Juice Pro is a one-time purchase tied to your Apple Account. There is no subscription.
- To restore it on a new device, open Juice → Settings → **Restore Purchases**.
- Refunds are handled by Apple at [reportaproblem.apple.com](https://reportaproblem.apple.com).

## Reporting a bug

[Open an issue](../../issues/new/choose) and include your iOS version, the app version from Settings → About, and the accessory brand and model if the problem is with one device. Please do not post screenshots that show your home's name or address.

## Contact

support@juiceforhomekit.app
