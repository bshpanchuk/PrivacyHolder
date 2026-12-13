# Komora Privacy Policy

Effective date: December 13, 2026

Komora is an app for saving links, texts and files on your Android device. It is built so that your library stays with you: there are no accounts, no servers of ours, no ads, no analytics and no crash reporting of our own.

## What stays on your device

Everything you save — links, texts, notes, files, tags, reminders, rules and settings — is stored only in the app's private storage on your device. We (the developer) never receive it.

## When the app connects to the internet

- **Page previews.** When you save a link, the app downloads the beginning of that web page, and its picture and icon, directly from the site, to show a title, description and image. The site sees an ordinary request from your device (its IP address, the address of the page, and the user agent “Komora”), just as when you open the page in a browser.
- **AI tags on your device (Gemini Nano).** If your phone supports it, topic tags are suggested by Gemini Nano, which runs on the device through Google's ML Kit and Android AICore; the text of your saves does not leave the phone for this. Android may download the model from Google. ML Kit itself sends Google technical data for diagnostics and usage analytics: device model and Android version, app package name and version, a per-installation identifier, the configured language, performance metrics, error codes and the size of inputs and outputs — not the text itself. See [ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure) and the [Google Privacy Policy](https://policies.google.com/privacy). You can turn AI tags off in Settings → AI tags.
- **AI tags with your own key (optional, off by default).** If you choose to enter your own API key for an AI provider (for example Google Gemini, OpenAI, Anthropic, OpenRouter, or any address you type), then for each save the app sends that provider the save's title, description, web address and note, together with the names of your topic tags, and receives suggested tags. The request goes directly from your device to the provider under your own account; its handling is governed by that provider's privacy policy. Your key is stored on the device encrypted with the Android Keystore.

Web pages are always requested over HTTPS, and ML Kit uses HTTPS. Pictures and icons are loaded from the address the site gives, and AI requests go to the address you enter: if such an address starts with `http://`, Android 9 and newer block it, while Android 8 sends it unencrypted. Use an `https://` address for your AI provider.

## Backups and copies

- **Export and automatic copy.** A `.komora` file (and other exports) is created only when you ask for it, or on the schedule you set, and is saved only where you choose (a folder or another app). Its contents are your library, not encrypted by the app — keep it as safely as the data itself.
- **Android backup.** If Android backup is on, Android may back up the app's database and settings to your Google account and restore them on a new phone; saved files are excluded from the cloud backup. This is controlled by your Android settings and Google's policies.

## Permissions

- **Internet** — page previews and AI tags as described above.
- **Notifications** — reminders, the daily digest, “saved” confirmations and copy errors. Optional.
- **Clipboard** — read only when you tap “Paste”; the app never reads it in the background.

## Children

Komora is not directed at children under 13.

## Your choices and deleting data

You can delete any item in the app (deleted items stay in “Recently deleted” for 30 days and are then removed), turn AI tags off, or remove all data by clearing the app's storage or uninstalling it. Because we do not hold your data, there is nothing for us to delete on a server. For the diagnostics ML Kit sends to Google, see Google's policy linked above.

## Changes

If this policy changes, the new version will be published at this address with a new effective date.

## Contact

bohdan.shpanchuk@gmail.com
