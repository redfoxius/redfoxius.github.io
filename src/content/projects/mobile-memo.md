---
title: Mobile Memo
summary: An Android app for notes, to-dos and secrets that keeps everything encrypted on the phone and opens only with a fingerprint, face or screen lock. No servers, no account, reproducible release builds.
group: open-source
status: Open source, MIT
stack: [Kotlin, Jetpack Compose, Room, SQLCipher, Android Keystore, GitHub Actions]
links:
  - { label: Code on GitHub, href: "https://github.com/redfoxius/mobile-memo" }
order: 8
---

## What it is

A small personal notebook for the things I don't want in a cloud: notes with Markdown and
checkboxes, to-dos, and secrets such as passwords, PINs and keys. It has tags, pinning, a trash,
encrypted photo attachments, "Share → Save as note" from other apps, and an English and Ukrainian
interface. Secrets move to and from KeePass and Bitwarden.

## How the data is protected

- The whole database is encrypted with SQLCipher (AES-256). Its passphrase is 32 random bytes,
  stored only encrypted by an AES-256-GCM key in the Android Keystore, inside secure hardware where
  the device has it.
- That key can be used only for 30 seconds after a strong biometric check or the device PIN, so the
  lock is not just a screen in front of the data: without authentication the database cannot be
  decrypted at all.
- Leaving the app ends the session: drafts are saved, sync and backup finish, the database closes,
  and the keys kept in memory are overwritten.
- No screenshots or previews in Recents, no Android cloud backup, and copied passwords are marked
  sensitive and wiped from the clipboard after 45 seconds.

The README also lists what this does **not** protect against, such as root malware on an unlocked
phone or someone who knows the phone's PIN, and recommends audited password managers for important
passwords.

## Decisions worth explaining

### Sync without a server

The app never connects to the internet. To sync between devices it keeps one encrypted file in a
folder that Syncthing or Nextcloud already syncs. Every item has a stable ID, the newest change
wins, deletions leave tombstones for 180 days, and the conflict copies those tools create are merged
in and removed. The file is rewritten only when the merge changed something.

### Backups that work with a locked database

Because the data can be read only while the app is unlocked, there is no background job. A backup
that is due is made when you unlock or leave the app, into a folder you choose. Backup files use a
small documented format: PBKDF2-HMAC-SHA256 with 600,000 iterations and AES-256-GCM, with the header
authenticated as associated data.

### Reproducible releases

The same tagged commit always produces the same APK bytes, so anyone can check that a release was
built from this source. CI rebuilds every build from scratch in a second job and fails if the two
APKs differ, which is the same check F-Droid runs.
