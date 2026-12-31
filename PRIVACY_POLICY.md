# Privacy Policy — Kioskeo

**Last updated:** December 30, 2026

## Introduction

Kioskeo ("the App") is developed by EgeaINC. This Privacy Policy explains how we handle information when you use our App.

## Your Business Data Stays on Your Device

**EgeaINC does not collect, store, or receive your business data.** Products, sales, clients, cash closings and settings are stored only on your device.

The App stores the following data **locally on your device only**:
- **Products:** Product names, barcodes, prices, stock levels, and images (stored in local SQLite database)
- **Sales:** Sale records, payment methods, and amounts (stored in local SQLite database)
- **Clients:** Client names, phone numbers, and account balances, what each one owes (stored in local SQLite database)
- **Categories:** Product category assignments (stored in local SQLite database)
- **Employees, if you add any:** Names, what each one may do and what each one did. PINs are never stored as written: only a one-way hash of them is
- **Preferences:** App settings like theme and business name (stored in SharedPreferences)

This data never reaches EgeaINC. It leaves your device only when you export or share it yourself, when you use the App on a computer, when you choose to keep copies in your own Google Drive, or in your phone's own backup; the last three are explained below. It is deleted from the device when you uninstall the App.

## Using the App on a Computer

If you turn on More › “Use on the computer”, your phone shows the App's page to the computers on your Wi-Fi that you link with a code. What they show (products, sales, clients, register) travels straight between your phone and that computer, inside your network. It does not go over the internet or through any server.

That connection is not encrypted, so use it on your own Wi-Fi and not on a public one. It turns off by itself after 15 minutes without use, and you can unlink a computer whenever you want.

## Ideas and Problems You Send Me

If you use More › “Send an idea or a problem” (also in Settings › “Report issue or suggestion”), or the “What is Kioskeo missing?” card, the app sends to a server of mine at egeainc.com, over the internet and encrypted (HTTPS):
- what you write in the message;
- your WhatsApp or email, only if you add it (it is optional), so I can reply;
- the app, the version, the language, whether you are PRO and whether it is an idea or a problem;
- a random number the app creates the first time you send something, to count how many messages each phone sends and stop abuse. It is not your phone's identifier or your advertising ID.

Nothing from your shop is sent: no products, sales or clients. The server does not keep your IP address. It reaches me as a Telegram notification on my phone. The server deletes it after 30 days; a copy stays in my system while it helps me improve the app. I do not sell it or share it with anyone. If you want me to delete it, ask me the same way or in an issue.

If you choose to post it on GitHub, you post it on GitHub yourself: anyone can see it there and GitHub's rules apply.

## Advertising

The free version of the App shows ads provided by **Google AdMob**. Users with Kioskeo PRO do not see ads, and the App does not start the ads service for them.

To show and measure ads, Google AdMob may collect and process:
- The device's advertising ID
- Approximate location derived from the IP address
- Device and app information (model, operating system, language, app version)
- Ad interactions (impressions and taps)

This data is collected and processed by Google under its own policies, not by EgeaINC. Your business data (products, sales, clients) is never shared with AdMob.

- How Google uses information from apps that use its services: https://policies.google.com/technologies/partner-sites
- Google Privacy Policy: https://policies.google.com/privacy

**Your choices:**
- You can reset or delete your advertising ID, or opt out of personalized ads, in your device settings (Settings → Google → Ads, or Settings → Privacy → Ads, depending on the device).
- In the European Economic Area, the United Kingdom and Switzerland, the App asks for your consent before showing personalized ads, and you can change your choice at any time in Settings → Ad privacy.
- Subscribing to Kioskeo PRO removes all ads.

## Camera Usage

The App uses the device camera for barcode scanning to identify products. **Images are processed on-device only using Google ML Kit and are never recorded, stored, or transmitted to any server.**

If you take a photo of a product, or choose a logo for your shop, it is kept on your device.

## Internet Usage

The App connects to the internet for:

1. **In-app purchases:** Processed entirely through Google Play Billing. We do not have access to your payment information. Google's privacy policy applies to these transactions.
2. **Ads (free version only):** Loading ads from Google AdMob, as described above.
3. **Ideas and problems:** Sending me what you write from “Send an idea or a problem”, as described above.
4. **Copies in your Google Drive (only if you turn it on):** Leaving them there, and bringing one back, as described below.

## Permissions

The App requests the following Android permissions:
- **Camera:** Used for scanning product barcodes. Images are processed on-device only and are never recorded or transmitted.
- **Internet:** For in-app purchases through Google Play, to send me ideas or problems, to keep copies in your Google Drive if you turn it on and, in the free version, for loading ads.
- **Advertising ID:** Used by Google AdMob to show ads in the free version.
- **Storage (older Android versions only):** Used for importing product lists (PDF/Excel/CSV) and exporting/importing database backups. Files are processed locally only.
- **Wi-Fi, network state and notifications:** Used only while “Use on the computer” is on, to be reachable from your computer and to show that it is on.
- **Fingerprint:** If you choose to unlock with it, Android checks it. The App is only told whether it was you.

## Backup & Data Export

The App allows you to export your database as a backup file. This file is shared using Android's native share functionality — you choose where to save it (Google Drive, OneDrive, etc.). **EgeaINC does not have access to your backup files.**

Android has a backup of its own. If it is on in your phone's settings, Android may keep a copy of the App's data in your own Google account, to bring it back when you change or reset your phone. It is handled by Google under its own policy, EgeaINC cannot see it, and you can turn it off in Settings → Google → Backup.

### Copies in Your Google Drive (optional)

If you choose a Google account in Settings › Backups, the App keeps copies of its data in a folder called “Kioskeo” in **your own** Google Drive, by itself every night and whenever you ask for one.

- They go straight from your phone to your Google Drive, encrypted on the way (HTTPS). They do not go through any server of mine, and I cannot see them.
- Whoever can get into that Google account can open them: they are as safe as the account is.
- The permission the App asks Google for (`drive.file`) only lets it see the files the App itself put there, and nothing else in your Drive.
- What the App keeps on your phone about it is which account you chose, when the last copies were made and how large they are, and a random number that tells this phone's copies from another one's. It does not keep your password or Google's access keys.
- It keeps the last 10 copies of each phone and deletes the older ones.
- You can turn it off whenever you want in the same screen: the App forgets the account and the copies that are already there stay in your Drive until you delete them. You can also take the permission away in your Google Account.

The App uses this access only to save your copies and bring them back. It does not use what is in them for ads or for anything else, and does not share it with anyone. Its use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Children's Privacy

The App is a point-of-sale tool for businesses and is not directed at children under 13. It does not knowingly collect information from children.

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated revision date.

## Contact

If you have questions about this Privacy Policy, write to me from More › “Send an idea or a problem” or open an issue at:
https://github.com/gabriel600r/kioskeo-feedback/issues

---

*Kioskeo — App POS para kioscos by EgeaINC*
