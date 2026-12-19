---
title: Privacy
permalink: /privacy/
lead: Patterns is built so that your journal stays yours. Here's how, in plain language.
---

## The short version

- There's **no account and no Patterns server**. We don't collect, store or see your journal.
- Everything you log is **encrypted on your iPhone**.
- Anything that reaches outside the app, including iCloud sync, is **off by default**, and you decide what to turn on.

## How your journal is protected

Every tracker, entry and attachment is encrypted with AES-256-GCM using a random key created on your device. If you set a password, that key is protected by it (PBKDF2 with 600,000 rounds). You can also use Face ID or Touch ID, auto-lock when you leave the app, and a privacy cover in the app switcher.

If you set a password and forget it, the journal can't be decrypted, by you or by us. There's no recovery, because we never have a copy.

## Connections

Settings › Privacy & connections is the only place where anything that reaches outside the journal can be turned on. Every connection starts off.

| Connection | Where it goes | What it does |
|---|---|---|
| Location | Stays on device | Lets a location detail use your current position, only when you tap "Use current". |
| Place names | Apple | Sends the coordinates of that one location to Apple to get a place name. |
| Maps | Apple | Shows an Apple Maps preview, which loads map tiles for that area. |
| Apple Health | Stays on device | Read-only import of the Health data you approve, such as sleep, steps, heart rate, HRV, workouts, time in daylight and period days. Patterns never writes to Health. |
| Weather | Apple (WeatherKit) | Daily weather for one location, rounded to about 1 km. |
| Siri & Shortcuts | Apple (Siri speech) | Lets you say "Log Headache in Patterns". Entries are sealed and only readable once you unlock. So Siri can offer them, the names, colours and icons of trackers you created are kept unencrypted on your iPhone. |
| Widgets | Stays on device | Log with one tap from the Home Screen, Lock Screen and Control Center. Entries are sealed until you unlock. So widgets can show them, the names, colours and icons of trackers you created are kept unencrypted on your iPhone. |
| iCloud sync | Your private iCloud (Apple) | Keeps your journal on all your devices. It's encrypted on your iPhone first, so Apple stores only data it can't read. Your other devices get the key wrapped by your password, or through iCloud Keychain (end-to-end encrypted) if you don't use one. Apple can see how many records there are, their sizes and when they change. |

An activity log, stored inside your encrypted journal, records every time a connection is used. Turning a connection off also turns off anything that depends on it, and **Erase all data** resets every connection to off.

## Purchases

Patterns is free. Tips are optional and don't unlock anything, and we never receive your card details.

- **In the app,** tips are in-app purchases handled by Apple through the App Store.
- **From this website,** tips are made on [Ko-fi]({{ site.ko_fi_url }}) and paid through PayPal or Stripe, under their own privacy policies. We see the amount and any name or message you leave, and may also receive your email address. None of this is linked to your journal.

## Not medical advice

Patterns is a personal journal, not a medical device. It doesn't diagnose, treat or give medical advice, and its patterns are correlations in what you log, not conclusions about your health. If you have any concerns about your health, talk to a doctor or another qualified health professional.

## Questions

If anything here is unclear, please [write to us](mailto:{{ site.contact_email }}). We're happy to explain.
