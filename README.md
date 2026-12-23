# Shorts Blocker

An Android app that stops YouTube Shorts from being watched. It is meant for parents to set up on a
child's phone.

[**Download the latest APK**](https://github.com/abulhasanatabdullah/shorts-blocker-releases/releases/latest)

Not affiliated with YouTube or Google.

## What it does

- Closes a Short or the Shorts tab in the YouTube app by going back.
- Can refuse `youtube.com/shorts` links, after two settings changes that the app walks you through.
- Includes "Safe YouTube", a YouTube browser with Shorts removed.
- Optionally blocks Shorts in browsers. Tested in Chrome only.

## Install

1. Download the APK on the phone and open it. Android will ask you to allow installing from that
   source.
2. Open the app, tap **Open Accessibility settings**, and turn **Shorts Blocker** on.
3. On Android 13 or newer the switch may be refused with "Restricted setting". If so, open
   **Settings → Apps → Shorts Blocker → ⋮ → Allow restricted settings**, then try again. The menu
   differs between phones.
4. Set a **parent PIN** that the child does not know, and allow notifications so the app can warn
   you if blocking stops.

## ইনস্টল করার নিয়ম

১. ফোনে APK নামিয়ে খুলুন, আর ওই উৎস থেকে ইনস্টল করার অনুমতি দিন।
২. অ্যাপ খুলে **Open Accessibility settings** চেপে **Shorts Blocker** চালু করুন।
৩. "Restricted setting" দেখালে **Settings → Apps → Shorts Blocker → ⋮ → Allow restricted settings**
   চেপে আবার চেষ্টা করুন।
৪. বাচ্চা জানে না এমন একটা **PIN** দিন, আর notification-এর অনুমতি দিন।

## Before you rely on it

- A Short may be visible for a moment before it closes.
- Only the official YouTube app is watched, not modified YouTube apps.
- Anyone who can open Android settings can turn the app off or uninstall it.
- A YouTube update can stop blocking from working.
- Tested on one Android 14 phone.

## Privacy

The accessibility service reads the screen only to recognise Shorts. Settings and block counts stay
on the phone. The app sends nothing anywhere; only Safe YouTube uses the internet, to load YouTube.
