# Push Box – Privacy Policy

> This page has moved: https://meshy-sc.github.io/PushBox/privacy/

**Last updated: December 30, 2026**

## Overview

Push Box ("the App") is a family-friendly box-pushing puzzle game for players of all ages, available on **iPhone (iOS)**, **iPad (iPadOS)**, **Mac (macOS)** and **Apple Vision Pro (visionOS)**.

Push Box is designed to respect your privacy: **we do not collect, track, store, or sell any personal data.** We have no servers. What the App keeps stays on your devices and in your own iCloud account, and the services it uses (iCloud, Game Center, the App Store) are Apple's.

This Privacy Policy explains what data the App handles, how it is used, and how you can delete it.

---

## Information We Collect and Process

### 1. Game Progress & State
The App saves your game in Apple's `SwiftData` framework on your device. This includes:
- Levels completed across all worlds
- Your best push count and the star rating earned per level
- Remaining solution credits and unlocked solutions
- Records of solution-credit purchases already added (transaction ID, product, number of credits, date), so that a pack is never added twice
- Worlds you keep without a purchase because you played Push Box before they were sold

**iCloud Sync (CloudKit):** If you are signed in to iCloud, this data is synced across your iPhone, iPad, Mac and Apple Vision Pro through Apple's **CloudKit**, in your own private iCloud database linked to your Apple Account. We have no access to it.

### 2. Game Center
If you are signed in to Game Center:
- Each time you complete a level, the App sends your total score and that world's score to Push Box's Game Center leaderboards (one for all worlds and one per world). A level is worth 10 points with three stars, 7 with two and 5 with one. The App also reports your progress toward Push Box's achievements.
- Other Game Center players can see your Game Center name, scores and achievements, according to your Game Center settings. You can also challenge friends from the App's Game Center screen.
- Game Center is run by Apple under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). Apple stores your scores and achievements. We do not receive or store your Game Center ID or friends list.

### 3. Local Preferences & Audio Settings
Your audio settings (background music and each sound effect, on or off), your appearance choice (iPhone, iPad and Mac), your board size (Apple Vision Pro) and a few markers the App needs, such as when to ask for an App Store rating, are stored on your device in `UserDefaults` (API reason `CA92.1` in our Privacy Manifest). They are not synced and never leave your device.

### 4. In-App Purchases (StoreKit)
If you buy add-ons (a world, or a pack of solution credits), Apple processes the payment through **StoreKit**:
- The App receives from StoreKit the products you own and your purchase transactions, to unlock what you bought.
- To recognise players who downloaded Push Box before worlds were sold, the App also reads from the App Store the date your Apple Account first downloaded the App.
- **We never receive your payment details, billing address or card information.**

### 5. Apple Vision Pro: your surroundings and head position
On Apple Vision Pro, the App asks visionOS for world sensing (the surfaces it detects around you) to stand the puzzle on your floor. While you play, it also uses your device's position to place the puzzle where you look and to match the direction controls to the side of the puzzle you stand on. visionOS asks for your permission first. This is used on the device only, while you play, and is never stored or sent. The App never receives camera images.

---

## Information We Do NOT Collect

- We do **not** collect your name, physical address, email address, phone number, or contact list.
- We do **not** collect precise or coarse location data.
- We do **not** use third-party analytics, diagnostic tracking tools, or advertising SDKs.
- We do **not** track you across other companies' apps or websites.
- We do **not** access your camera, microphone, photo library, or biometric data.
- We do **not** display advertisements.
- We do **not** require account registration or login (other than your Apple Account for iCloud, Game Center and purchases).

The App's Privacy Manifest (`PrivacyInfo.xcprivacy`) declares no tracking (`NSPrivacyTracking = false`), no collected data types and no tracking domains.

---

## Your Age Range (iPhone and iPad)

Some places have a law that makes app stores tell apps a user's age range (California, from January 1, 2027). When it starts on iPhone or iPad, the App asks iOS whether such a law applies to you. Where none does, the App asks nothing more.

- **What the App receives:** where a law applies, the App asks for your age range through Apple's Declared Age Range service. Depending on your Apple Account, iOS may first ask you, or a parent in your Family Sharing group, whether to share it. The App receives a range (such as under 13, 13 to 15, 16 to 17, or 18 and over), never your date of birth or your exact age.
- **How it is used:** the law makes the App ask. The App does nothing with the answer: the game is the same for every player.
- **How long it is kept:** only in the App's memory, until it closes. It is never saved, never sent to us or to anyone else, and never used for advertising or statistics.

Apple handles your age information under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

---

## Children's Privacy

Push Box is rated 4+ on the App Store. It asks no one, child or adult, for personal information:
- There are no advertisements or third-party tracking scripts.
- In-app purchases are covered by Apple's parental controls and Screen Time restrictions.
- The App has no chat. Its only links out of the App are Support, Privacy Policy, Rate and Send Feedback in Settings, and the Privacy Policy link under the purchase screens.

---

## Data Storage, Security & Retention

- **Local Storage:** Local data stays on your device until you reset your progress or delete the App.
- **Cloud Storage:** Synced data is kept in your private Apple iCloud database.
- **No Servers of Our Own:** We do not operate backends, servers, or databases that store player information.

**Review prompt.** After several levels won in a row, the App may ask Apple to show its own review prompt. What you enter there goes to Apple and is shown publicly there, under its rules; the App never sees it. To choose the moment, the App keeps on your device only: the number of levels you have won in a row and the level you are playing, on how many days you have played and the last of them, and which version last asked for a review and when.

---

## Data Deletion & Player Controls

You have complete control over your data:
- **Reset In-Game Progress:** **Settings → Support & Data → Reset All Progress** (on Mac: **Push Box → Settings → About**) permanently clears level completions, push counts and star ratings. Your purchases, solution credits and unlocked solutions are kept, and scores already sent to Game Center stay there.
- **Delete Local Data:** Deleting Push Box from your device removes the data stored on it. Data synced to iCloud stays in your iCloud account until you delete it (below).
- **Delete iCloud Data:** You can delete synced iCloud data via **Settings → [your name] → iCloud → Manage Storage → Push Box** on iPhone or iPad, or in System Settings on a Mac.

---

## Feedback & Support Communication

If you email us (Settings → Send Feedback pre-fills your device type, system version and app version in a draft you can edit), we receive only what you send. We use this information solely to respond to your inquiry and resolve technical issues. We never sell, rent, or share support emails, and we delete them when you ask.

---

## Third-Party Services

Push Box uses only Apple platform frameworks and services:

| Service / Framework | Provider | Purpose |
| :--- | :--- | :--- |
| **iCloud / CloudKit** | Apple Inc. | Syncing your progress, solution credits and unlocked solutions |
| **Game Center** | Apple Inc. | Leaderboards, achievements and challenges |
| **StoreKit** | Apple Inc. | In-app purchases and purchase restoration |
| **ARKit / world sensing (visionOS)** | Apple Inc. | Placing the puzzle on your floor, on the device only |

No third-party advertising, analytics, or tracking SDKs are embedded in the App.

---

## Changes to This Privacy Policy

We may update this Privacy Policy to reflect app updates or regulatory changes. Any modifications will be posted here with an updated "Last updated" date.

---

## Contact Us

If you have any questions, feedback, or concerns regarding this Privacy Policy or Push Box, please contact us at:

- **Email:** [davinci.dalhi@gmail.com](mailto:davinci.dalhi@gmail.com)
- **Developer:** Meshy SC
- **Support:** [https://meshy-sc.github.io/PushBox/support/](https://meshy-sc.github.io/PushBox/support/)

---

*This privacy policy applies to Push Box on all supported Apple platforms: iOS, iPadOS, macOS and visionOS.*
