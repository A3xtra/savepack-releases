---
title: Savepack privacy policy
---

# Savepack privacy policy

Last updated: 17 December 2026

Savepack runs on your PC. It has no account of its own, no analytics and no tracking. We don't collect or receive any of your data.

## What stays on your PC

- Your games, saves and save history, and the backups Savepack makes of them.
- Savepack's settings and logs. They stay on your PC unless you send them to us yourself (see Feedback).

## What Savepack sends over the internet, and when

Savepack only connects to these services, and only for the reasons below.

**Steam store (cover art).** To show game covers, Savepack looks the game's name up in Steam's public store search and downloads the cover image from Steam's servers. Steam sees your internet address and the game name searched.

**Steam (finding friends).** Savepack uses your Steam friends list and Steam's status notes so two copies of Savepack can find each other. Saves never go through Steam.

**Sharing saves with friends, only if you choose to.** When you share a game with friends, your saves go to them in two ways:
- Directly from your PC to theirs while both of you have Savepack open. To do this, Savepack asks a public address service run by Google or Cloudflare what your internet address looks like from outside. That service sees only your internet address. Savepack then puts that address in a Steam status note that is encrypted so only that friend can read it.
- Through your Google Drive, if you linked it. Savepack puts an encrypted copy of the save in a "Friend saves" folder in its own Drive folder, shared by private link so your friend's Savepack can download it. Without the key that only you and that friend have, the file can't be read.

Everything sent between friends is encrypted. Nothing is stored on our servers; we don't have any.

**Google Drive, Dropbox or OneDrive (sync), only if you turn them on.** When you link one, you sign in on the service's own page in your browser; Savepack never sees your password. Savepack then uploads copies of your save backups to it and downloads backups made on your other PCs.
- Google Drive: Savepack keeps backups in a "Savepack" folder in your Drive. It can only see and change files it created itself, not anything else in your Drive.
- Dropbox and OneDrive: Savepack uses its own app folder there and can't see your other files.
- The sign-in is stored on your PC, protected by Windows for your user account. You can unlink at any time in Settings > Backups & sync, and remove Savepack's access in your account's security settings on the service's website.

**Update check.** Savepack downloads a small file from this GitHub repository to see whether a newer version exists (once a day if you turn that on, or when you press "Check now"). GitHub sees your internet address, as for any web page. Nothing is downloaded or installed unless you press the button to update.

**Trial version.** The trial version reads the same small file each time it starts, to learn when the trial ends. It keeps the date you first ran it on your PC (in the Windows registry and in a file in your user folder) so the trial can't simply be restarted. That date never leaves your PC.

## Feedback

"Save feedback file" makes a zip on your desktop with your message, Savepack's logs and settings. It has no saves, passwords or account names. Nothing is sent unless you send that file to us yourself, for example on Discord or by e-mail. We only use it to fix problems and reply to you, and delete it when we no longer need it.

## Children

Savepack doesn't collect personal information from anyone, including children.

## Changes

If this policy changes, the new version will be here with a new date.

## Contact

Contact us through the Savepack Discord server (https://discord.gg/qaY92D6vct) or by opening an issue in this repository.
