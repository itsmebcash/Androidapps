# Imprintfy Creative Lab — Android apps

Free Android apps by **Imprintfy Tech Hub**, Lalitpur, Nepal — https://imprintfytechhub.com.np
Concept by Bikash Sharma, Imprintfy Tech.

Each link below always downloads the **newest version** of the app.

| App | What it does | Download |
|---|---|---|
| **Walkie Talkie** | Push-to-talk with channel codes and groups. Hold a volume button to talk, also with the screen off. | [WalkieTalkie.apk](https://github.com/itsmebcash/Androidapps/releases/download/walkie-talkie/WalkieTalkie.apk) |
| **Yaad** | Voice reminders and to-dos: speak a reminder, it rings until you mark it done. | [Yaad.apk](https://github.com/itsmebcash/Androidapps/releases/download/yaad/Yaad.apk) |
| **Sampark** | Calls and voice messages without mobile network, phone to phone. | [Sampark.apk](https://github.com/itsmebcash/Androidapps/releases/download/sampark/Sampark.apk) |
| **Mantra Player & Radio** | Music player for devotional songs and mantras, with radio. | [MantraPlayer.apk](https://github.com/itsmebcash/Androidapps/releases/download/mantra-player/MantraPlayer.apk) |
| **Ghar TV** | Live TV channels for Android TV. | [GharTV.apk](https://github.com/itsmebcash/Androidapps/releases/download/ghar-tv/GharTV.apk) |
| **Ghar TV Mobile** | Live TV on the phone, swipe for the next channel. | [GharTVMobile.apk](https://github.com/itsmebcash/Androidapps/releases/download/ghar-tv-mobile/GharTVMobile.apk) |
| **Ghar Radio** | Radio for the TV, no screen needed, voice announced. | [GharRadio.apk](https://github.com/itsmebcash/Androidapps/releases/download/ghar-radio/GharRadio.apk) |
| **Ghar Launcher** | Simple home screen for Android TV. | [GharLauncher.apk](https://github.com/itsmebcash/Androidapps/releases/download/ghar-launcher/GharLauncher.apk) |

Version numbers and what changed: see [Releases](https://github.com/itsmebcash/Androidapps/releases) or each app's page on
https://imprintfytechhub.com.np

## How to install

1. Download the APK on your phone or TV.
2. Open it. If Android asks, allow **Install unknown apps** for your browser or file manager.
3. Updating: download the newest APK and install it over the old one — your data stays.

## For maintainers

The apps are built in their own (private) repositories. To publish a new version here, upload the APK to the
app's release in this repo, replacing the old file and updating the release title with the version, e.g.:

```
gh release upload walkie-talkie WalkieTalkie.apk --clobber -R itsmebcash/Androidapps
gh release edit walkie-talkie --title "Walkie Talkie 1.0.2" -R itsmebcash/Androidapps
```

Keep one release per app with a fixed tag (the app's name), so the download links above never change.
