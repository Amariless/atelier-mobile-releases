<p align="center">
  <img src="docs/banner.png" alt="Atelier Mobile" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/atelier-mobile-releases/releases/latest/download/atelier-arm64.apk"><img src="https://img.shields.io/badge/Android-Download_APK-17161c?style=for-the-badge&labelColor=d9822b&logo=android&logoColor=white" alt="Download for Android"></a>
  <a href="https://github.com/Amariless/Atelier-Mobile-source"><img src="https://img.shields.io/badge/Source_code-d9822b?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/atelier-mobile-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/atelier-mobile-releases?label=version&color=d9822b" alt="Latest version"></a>
  <a href="https://github.com/Amariless/atelier-mobile-releases/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/atelier-mobile-releases.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-MIT-3d444d" alt="MIT license">
  <img src="https://img.shields.io/badge/Android-7.0+-3d444d" alt="Android 7.0 or newer">
</p>

<p align="center">
  <img src="docs/hero.jpg" alt="Atelier Mobile: the home screen with favorites, the Expenses tool and the Pomodoro timer" width="100%">
</p>

## What it is

Instead of one app for every small job, Atelier Mobile brings the tools you reach for every day into one place: expenses, quick notes, a document reader and scanner, a Pomodoro timer, a music downloader and a few creative tools. No account, no ads, no analytics, and what you save stays on your phone. On your home screen it is simply called *Atelier*.

The interface is in English and Spanish. It follows your phone's language, and you can change it in *Settings → Language*.

## The tools

<table>
<tr>
<td width="25%"><img src="docs/03-quick-ideas.png" alt="Quick ideas"></td>
<td width="25%"><img src="docs/04-scene-generator.png" alt="Scene generator"></td>
<td width="25%"><img src="docs/05-color-palette.png" alt="Color palette"></td>
<td width="25%"><img src="docs/06-texture-maker.png" alt="Texture maker"></td>
</tr>
<tr>
<td align="center"><sub><b>Quick ideas</b></sub></td>
<td align="center"><sub><b>Scene generator</b></sub></td>
<td align="center"><sub><b>Color palette</b></sub></td>
<td align="center"><sub><b>Texture maker</b></sub></td>
</tr>
</table>

| | Tool | What it does |
|---|---|---|
| **Everyday** | Expenses | Track what you spend and earn each month, by category, with a chart. |
| | Quick ideas | Jot down a thought before it slips away, sorted by category. |
| | Clock | Pomodoro timer with an alert at the end of each phase, a world clock and the weather. |
| | Read later | Share a link from any app and it waits in a queue, grouped by app or site. |
| **Documents** | Document reader | PDFs and EPUB books in one reader. It can be your default PDF app. |
| | Document scanner | Scan several pages, straighten them and export a PDF. Uses the scanner in Google Play services. |
| **Connect** | Sync | See how Syncthing is doing on your phone and find conflicts and duplicate files. |
| | Send to PC | Send text, links and pictures to your computer through a Syncthing folder. |
| | Music downloader | Save songs from YouTube, SoundCloud and other sites as MP3, with cover and artist filled in. |
| **Creative** | Color palette | Take a photo or pick one and get its colors, ready to copy. |
| | Texture maker | Turn a photo of a surface into a set of 3D textures, normal map included. Works best with a macro camera. |
| | Scene generator | Ideas for 3D scenes that mix a setting, a state and an atmosphere. |

<details>
<summary><b>What's new in 1.0</b></summary>

**1.0.1**

- Nothing is left half written with a full phone or if Android closes the app while it saves.
- Quick ideas recovers what you were writing if Android closes the app.
- Updates finish on slow connections.
- Sharing to Atelier tells you when something could not be saved, and renaming a song no longer replaces another one.

**1.0.0**

- The app is now in English too, including the Pomodoro alert and the scene generator.
- If Android closes the app while you scan a document, the pages you already captured are recovered.
- Buttons, fields and switches have names for screen readers (TalkBack).
- The search on the home screen finds tools by their name in either language.
- Text that comes from outside the app is always shown as plain text, never run as code.

</details>

## Download

Atelier Mobile is not on the Play Store: you install the APK from this page. It needs **Android 7.0 or newer**.

<div align="center">

| File | Size | For |
|:---|:---|:---|
| [**`atelier-arm64.apk`**](https://github.com/Amariless/atelier-mobile-releases/releases/latest/download/atelier-arm64.apk) | 68 MB | Almost every phone from the last years (64-bit ARM). **Start with this one.** |
| [`atelier.apk`](https://github.com/Amariless/atelier-mobile-releases/releases/latest/download/atelier.apk) | 118 MB | Every device, including older 32-bit phones, x86 tablets and emulators. Use it if the first one does not install. |

</div>

1. Download the APK on your phone and open it.
2. Android asks you to let your browser or file manager install apps. You can allow it just for this time.
3. If Google Play Protect says it does not know the app, that is because it does not come from the Play Store. Choose *Install anyway*.

**Updates** install from inside the app, in *Settings → Check for update*. The app checks the file's SHA-256 before Android installs it, and every version is signed with the same key, so it installs over the previous one and keeps your data. All versions and their notes are on the [Releases](https://github.com/Amariless/atelier-mobile-releases/releases) page.

## Permissions

Each permission belongs to one tool. Deny the ones you do not need and the rest keeps working.

| Permission | What it is for | If you deny it |
|---|---|---|
| **Internet** | Updates, the music downloader, the weather ([Open-Meteo](https://open-meteo.com)), covers, and talking to Syncthing on your own phone. | Expenses, Quick ideas, Document reader and Texture maker still work. |
| **Notifications** and **alarms** | The Pomodoro alert when a phase ends. | The timer still runs, without the alert. |
| **Install apps** | Installing the app's own updates. It installs nothing else, and Android always asks you first. | Update by downloading the APK yourself. |
| **All files access** | Checking the folders Syncthing syncs and saving MP3s where you choose. Only asked when you open one of those tools. | Sync cannot check folders, and music is saved in the app's own folder. |
| **Camera** | The macro camera in Texture maker, and photos for Color palette. | Pick photos from your gallery instead. |

All files access is a sensitive permission, so you turn it on yourself in Android's settings, and you can remove it any time in *Settings → Apps → Atelier → Permissions*. Only download the APK from this repository.

Use the music downloader only with content you have the right to download.

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/atelier-mobile-releases/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-d9822b?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/atelier-mobile-releases/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-d9822b?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/atelier-mobile-releases/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-d9822b?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Atelier-Mobile-source](https://github.com/Amariless/Atelier-Mobile-source)**, under the MIT license: you can use it, change it and share it, as long as you keep the credit. One exception: the animation library GSAP, included in the app, is free to use under the [GreenSock standard license](https://gsap.com/standard-license), which is not an open source license. All bundled libraries are listed in [`src/vendor/VERSIONS.md`](https://github.com/Amariless/Atelier-Mobile-source/blob/main/src/vendor/VERSIONS.md).

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
