# Tessera Privacy Policy

_Last updated: 26 November 2026_

Tessera is a personal habit- and event-logging calendar app. This policy explains what data the app handles, where it lives, and your choices.

## Summary

- **Local-first.** All your logging data is stored on your device. You can use every feature of Tessera without creating an account.
- **Optional sync.** If you create an account, your data is synced to our backend (Supabase) so it can follow you across devices.
- **Usage analytics, never content.** From an upcoming update, the app records which features and settings are used, never what you log or write. It is always on.
- **No ads, no data sales.** We do not sell, rent, or share your data with advertisers or data brokers.

## Your data at a glance

Each kind of data, where it goes, and how long it is kept. The sections below give the detail.

| Data | Where it is stored | When | How long it is kept |
|---|---|---|---|
| Activities, daily logs, journal entries, images, voice recordings and captions, day marks, tasks, month titles, app preferences | Your device (on a computer: your browser, or the desktop app) | Always | Until you clear it, uninstall the app, or clear the website's data in your browser |
| Your email address, your synced data and Settings choices, and the sync records listed below | Supabase | Only if you sign in | Until you delete your account |
| Crash reports | Sentry | If the app crashes (release builds, the website and the desktop app) | Sentry's own retention schedule |
| Performance measurements | Expo (EAS Observe) | Android release builds only, never the website or the desktop app | Expo's own retention schedule |
| Bug reports | Supabase; emailed to the developer through Resend | Only if you send one | Until dealt with; the hashed IP address is cleared after 90 days |
| Usage analytics | Supabase | From the update that introduces it; always on | 13 months |
| Website visits, on tessera-web.com only: the page, the site you came from, browser and device type, country, page-load times. No cookies, never your content | Cloudflare Web Analytics | When you use the website version | Cloudflare's own retention schedule |
| Update checks, desktop app only: the request for the newest version's file list, with your IP address as any download carries | Cloudflare (dl.tessera-web.com) | When the desktop app checks for an update | Cloudflare's own retention schedule |
| Sync version check, website and desktop app: the request for a small file naming the oldest version that can still sync, with your IP address as any page request carries | Cloudflare (tessera-web.com) | Each time Tessera opens on a computer | Cloudflare's own retention schedule |
| Weekly summary to the developer: account emails, how each signed up, storage used, days the app was used, bug reports | Emailed to the developer through Resend | Weekly, if you have an account or send a bug report | 90 days |

## Data the app stores

**On your device (always):**
- Activities you define (names, icons, fields, targets)
- Daily logs and field values you enter
- Journal entries, including any images and voice recordings you attach and their captions
- Day marks, and the meaning you give each mark
- Tasks
- Month titles
- App preferences (theme, display settings)

This data is stored in the app's private storage and is not accessible to other apps.

**On a computer (the website and the desktop app):**
The same data is stored in your browser's storage for tessera-web.com, which other websites cannot read, or, in the desktop app, in that app's own storage. It stays on that computer and in that browser only: another browser on the same computer does not see it. Anyone who can use your computer account can read it. The optional PIN lock covers the screen; it does not encrypt the data, and only a salted hash of the PIN is stored, never the PIN. The daily reminder on a computer is a setting of that computer alone, never synced, and shows a browser notification only after you allow it. The website and the desktop app cannot add photos or record voice notes; they show the ones that reach them.

**On our servers (only if you sign in):**
- Your email address (used as your account identifier)
- The same activities, logs, journal text, journal images, voice recordings and captions, day marks and their meanings, tasks, and month titles as above, synced so they are available on your other devices
- Your choices in Settings (for example your theme, icon size and daily reminder), so they follow your account, and your answer to "How did you hear about the app?" if you gave one
- A record of each item you delete (which item and when, not what it contained), so the deletion reaches your other devices
- For each phone signed in to your account: a random ID the app creates, which sync features that version of the app supports, and when it last synced. No device model or other hardware detail is included
- The total size of your synced data, used to apply a storage limit to each account

Sync data is stored with [Supabase](https://supabase.com/privacy). Every record is scoped to your account: row-level security ensures no other user can read or modify your data. Journal images and voice recordings are stored in a private bucket accessible only to your account via short-lived signed URLs.

**Voice recordings (only if you record one):**
When voice journalling arrives in an update, the app will use your phone’s microphone only while you are recording a voice note. The recording is kept on your device with its journal entry and, if you are signed in, synced like a journal image (above). Turning a recording into text happens on your phone, with Android’s on-device speech recognition: the audio is never sent anywhere to be transcribed. The text it produces, and any words you type for a recording yourself, are kept with the recording and synced with it.

**Crash reports (release builds, the website and the desktop app):**
If the app crashes, a technical crash report (stack trace, device model, OS version; from the website or the desktop app, the browser and operating system instead of a device model) may be sent to [Sentry](https://sentry.io/privacy/) to help us fix bugs. Crash reports are configured to exclude personally identifying information; your logging data is never included.

**Performance measurements (Android release builds only):**
To see how quickly the app starts and opens each screen on real phones, release builds send performance measurements to EAS Observe, a service run by [Expo](https://expo.dev/privacy). Each measurement names the screen and how long it took, along with the app version and build, your phone's model, its Android version and language setting, and a random ID that Expo's software creates for the installation. Anything a screen's address carries about you (the day you opened, a journal search, a photo, an activity) is removed before it is sent. Measurements never include what you log or write and are not linked to your account.

**Bug reports (only if you send one):**
If you send a report from Settings → Report a bug, it reaches us with the message you write, the app version and build, your phone's manufacturer and model, its Android version, whether you were signed in, and the state of sync at the time. A report sent from the website or the desktop app carries no device details, only the app version, which names that build. Nothing you have logged or written elsewhere in the app is included. You can send a report without an account; if you are signed in, it is linked to your account, and the weekly summary below shows your email address beside it. If you put your email address in the message, we may use it to reply.

To stop a faulty app or a script flooding us, each IP address can send ten reports a day. To count them, we store a hashed form of the address a report came from, not the address itself, and clear it after 90 days. Reports are stored with [Supabase](https://supabase.com/privacy) and emailed to the developer once a week through [Resend](https://resend.com/legal/privacy-policy).

**Usage analytics (always on):**
Starting with the update that introduces it, the app records which screens you open, which features you use (for example, opening the app, logging an activity, or writing in the journal) and which options you choose in Settings (for example, your theme or icon size), and on which day, along with the app version and build. These records never include what you log or write: no activity or field names, no values, no journal or task text and no photos. We use them only to see which features and options are used and whether people keep using Tessera, so we know what to improve and which defaults to offer.

Each record carries a random ID that the app creates the first time it runs. The ID identifies the installation, not you. While you are signed in, records are also linked to your account, and the weekly summary below shows your email address with how many days you used the app. Records are sent whether or not you have an account, for as long as the app is installed: they are part of how the app works, and there is no setting to turn them off. If you object to them, email **support.tessera@gmail.com** from the address on your account and we will delete the records linked to it; uninstalling the app stops them. They are stored with [Supabase](https://supabase.com/privacy), are never used for advertising, sold or shared, and are deleted 13 months after they are recorded.

**Weekly summary to the developer (if you have an account or send a bug report):**
Once a week the developer receives an email, sent through [Resend](https://resend.com/legal/privacy-policy), that summarises how Tessera is used. It names accounts by their email address: the accounts created that week and how each signed up (Google, or email and password), how much each account stores, how many days each signed-in account used the app that week and on which app version, and the week’s bug reports with the sender’s email if they were signed in. Installations without an account appear only as counts.

Each summary is deleted from the developer’s mailbox 90 days after it is sent. It is never forwarded, sold or shared.

## What happens when you sign in

Apart from crash reports, performance measurements, usage analytics, website visit counts (the website version only) and any bug report you choose to send (all above), nothing leaves your device until you sign in. At that point:

- If your account has no data yet, the data already on this device is uploaded to it.
- If your account already has data **and** this device has data of its own, Tessera asks you which to keep before uploading anything. Choosing "Keep both" uploads this device's data and combines it with your account's; choosing "Use my account's data" replaces the copy on this device and uploads nothing; choosing "Cancel" signs you back out, uploads nothing, and leaves this device's data unchanged.
- While you are signed out, or if you chose "Use without an account", none of your logging data is uploaded at all.

Signing out stops syncing. It does not delete anything, on the device or on our servers.

## Sign-in options

- **Email + password** — handled by Supabase Auth. Passwords are hashed; we never see them.
- **Google Sign-In** — we receive only your email address and basic profile from Google. We do not access your contacts, calendar, or other Google data.

## What we do NOT collect

- No tracking across other apps or websites
- No advertising identifiers
- No location data
- No contacts, photos or audio (other than images and voice recordings you add to journal entries yourself), or other device data beyond the model, Android version and language setting described above

## Data retention and deletion

- **Local data** stays on your device until you delete it in the app (Settings → Clear logging history clears logged days; a journal entry goes when you remove its text, photos and voice recordings) or uninstall the app. On a computer, clearing the website's data in your browser deletes it too, as does "Erase this computer's Tessera data" on the PIN lock's screen.
- **Account deletion** is available in-app: Settings → Delete account. This permanently deletes your account, all synced records, all uploaded images and voice recordings, any bug reports you sent while signed in, and the usage analytics recorded while you were signed in from our servers. It cannot be undone. Data on your device is kept unless you clear it separately.
- **Bug reports** are kept until they have been dealt with, and the hashed IP address on each is cleared after 90 days. A report sent while signed out is not linked to any account, so account deletion cannot find it: email us roughly when you sent it and what it said, and we will delete it.
- **Usage analytics** are deleted 13 months after they are recorded. Those recorded while you were signed out carry only the random ID, which does not identify you, so account deletion cannot find them; they are deleted on the same schedule.
- **Performance measurements** are not linked to your account, so account deletion does not affect them. They are kept under Expo's own retention schedule.
- **Weekly summaries** are deleted from the developer's mailbox 90 days after each is sent. Deleting your account does not recall a summary already sent; it is deleted on the same schedule.
- **Sign out** stops syncing but keeps both local and server data intact.

## Delete your Tessera account

To delete your account and all data associated with it (activities, logs, journal entries, uploaded images and voice recordings, bug reports sent while signed in, and usage analytics recorded while signed in):

1. Open Tessera and go to **Settings → Delete account**, then confirm. Deletion is immediate and permanent.
2. If you can no longer access the app, email **support.tessera@gmail.com** from the email address on your account with the subject "Delete my Tessera account". Requests are honoured within 30 days.

In both cases every synced record, image, voice recording, bug report and usage record tied to your account is permanently removed from our servers. Data stored locally on your device is unaffected until you clear it or uninstall the app.

## Children

Tessera is not directed at children under 13, and we do not knowingly collect data from them.

## Changes

If this policy changes, the updated version will be published at the same URL with a revised date.

## Contact

Questions or requests: **support.tessera@gmail.com**
