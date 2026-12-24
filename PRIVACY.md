# Privacy Policy

Juice for HomeKit reads accessory information from homes you authorize through Apple's HomeKit framework. It uses battery percentage, low-battery status, charging status, reachability, names, rooms, and device metadata to display your accessories and generate local battery alerts.

The app does not operate an analytics service, show advertisements, or send HomeKit information to the developer. HomeKit communication is handled by Apple's framework and your home accessories.

The app stores preferences, the selected home's identifier, last successful battery readings and timestamps, the time each unreachable accessory was first seen offline, and notification cooldown timestamps in its local app storage. These records let the app distinguish unavailable readings from measured battery levels and avoid repeated alerts. Replacement dates you log are stored locally by home and accessory. You can delete individual dates in the accessory details. Removing the app removes its local storage, subject to Apple's device backup and restore behavior.

The app stores hourly battery percentage samples locally in SwiftData and prunes samples older than 366 days on refresh. Battery types, quantities, spare battery counts, icons, favorites, thresholds, snooze settings, any battery prices you enter and any trip dates you set are saved locally. The app shares the selected home name, accessory names, identifiers, status, levels and check time with its widget through an Apple App Group and with the paired Apple Watch through WatchConnectivity. These displays may retain a previous snapshot until the next update. Widget content may appear on the Lock Screen. Sharing a shopping list or returning it to Shortcuts makes the selected battery quantities and types available to the destination you choose. Exporting history creates a file of accessory names, rooms, home names, readings and replacement dates, and sends it only to the destination you choose.

Notifications are optional and delivered through Apple's notification system. They cover low and critical batteries, accessories that have been offline, batteries expected to run out soon, an optional weekly summary, an optional routine battery check and an optional check before a trip. Notification text can include accessory names, home names, battery readings and battery types to buy. You can control delivery and lock-screen previews in iOS Settings.

Juice uses the Reminders app only if you turn on **Add to Reminders** in Settings or tap **Add to Reminders** under the shopping list. The Settings switch adds one reminder for each accessory that has a replace reminder, containing the accessory name, home name, battery type and due date. The shopping list button adds one reminder for each battery type to buy. iOS only offers apps full access to Reminders; Juice does not read, store or send your other reminders, and it changes only the ones it created. Reminders follows your own iCloud settings, so these entries sync to your other devices if you use iCloud for Reminders. Turning the switch off removes the reminders Juice added.

The optional Juice Pro purchase is processed through Apple's App Store. The developer does not receive your payment card details. Opening the app's website, privacy-policy link, or email support uses the corresponding external service and its privacy practices. Information you choose to send to support is provided voluntarily.

**Back Up Settings** writes a file to the place you choose in Files, such as iCloud Drive. The file contains accessory, room and home names with the battery types, alert levels, replace reminders, logged replacement dates, spare battery counts, battery prices and alert switches you set. It is not sent to the developer; where it is stored and who can open it is up to you.

You can revoke HomeKit access, notification permission and Reminders access in iOS Settings.

For privacy questions, contact support@juiceforhomekit.app.
