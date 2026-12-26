# Shorts Blocker

An Android app that stops YouTube Shorts from being watched. It is meant for parents to set up on a
child's phone.

## 👉 [ডাউনলোড করুন / Download the APK](https://github.com/abulhasanatabdullah/shorts-blocker-releases/releases/latest/download/ShortsBlocker.apk)

Not affiliated with YouTube or Google.

## What it does

- Closes a Short or the Shorts tab in the YouTube app by going back.
- Can refuse `youtube.com/shorts` links, after two settings changes that the app walks you through.
- Includes "Safe YouTube", a YouTube browser with Shorts removed.
- Covers the rows of Shorts in the YouTube Home and Subscriptions feeds.
- Optionally blocks Shorts in browsers. Tested in Chrome only.
- Tells you by notification when a newer version is out.
- Trial: optionally closes Reels in Instagram, Facebook and Facebook Lite. Off by default, and not
  yet tested on a live Reel.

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
- For YouTube, only the official app is watched, not modified ones.
- Anyone who can open Android settings can turn the app off or uninstall it.
- A YouTube update can stop blocking from working.
- YouTube blocking was tested on one Android 14 phone.

## Checking the APK

Every release is signed with the same key. SHA-256 of its certificate:

```
1A:36:58:8C:FF:3F:79:79:AB:CE:1A:53:29:B7:9B:25:81:02:DD:C0:C3:47:E9:AF:CF:F0:45:B8:C2:F9:ED:04
```

`apksigner verify --print-certs ShortsBlocker.apk` should report this value. If it does not, do not
install the file.

## Privacy

The accessibility service reads the screen only to recognise Shorts. It watches the
YouTube app, and your browsers, Instagram or Facebook only if you turn them on. Settings and block counts stay
on the phone. The app asks GitHub for the latest version number at most once a day on its
own, and when you tap **Check for updates**. It sends nothing it has seen; GitHub sees what any web
request shows, such as the IP address. A newer version is announced by a notification. Safe YouTube uses the internet to load YouTube.
