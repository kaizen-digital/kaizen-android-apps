# Kaizen Android Apps

**Free Android apps for phones, tablets and TVs. No ads, no tracking, no accounts.**

Made by [Kaizen Digital Media](https://kaizendigitalmedia.co.in), a design and software studio in New Delhi.

[Website](https://kaizendigitalmedia.co.in) · [Download apps](../../releases) · [Privacy](PRIVACY.md) · [Report a bug](../../issues/new/choose)

---

## Why these apps

Most free apps pay for themselves with your attention and your data. These don't. We build them for our own phones and TVs first, then share them.

- **No ads.** No banners, no pop-ups, no "watch a video to continue".
- **No tracking.** No analytics, no crash reporters, no ad networks, no Firebase. There are no third-party SDKs that phone home.
- **No accounts.** Open the app and use it. Nothing to sign up for.
- **Your data stays on your device.** Settings, saved places, scores and files are stored on the device and nowhere else.
- **Only the permissions an app needs.** A game that doesn't need the internet doesn't ask for it. Every release lists the permissions the app uses and why.
- **Small and fast.** Built lean, without heavy frameworks, so the APKs stay small and run well on older phones and budget TVs.
- **Free.** No trials, no paid tiers, no locked features.

Some go further. Kaizen Browser blocks ads and trackers on every site and shows you what it stopped. Kaizen Calendar and Kaizen Vault don't even ask for internet access, so they can't send anything anywhere.

Read the full [privacy policy](PRIVACY.md).

## Apps

### Phone and tablet

| | App | What it is | Works on | Download |
|---|---|---|---|---|
| <img src="apps/kaizen-os/icon.png" width="48" alt=""> | **Kaizen OS** | A home screen with big type, live tiles, your plans with photos, and built-in Calendar, Notes, Tasks and Toolkit | Phones, foldables, tablets · Android 11+ | [**v1.3**](../../releases/tag/kaizen-os-v1.3) |
| <img src="apps/inference/icon.png" width="48" alt=""> | **Inference** | A black or white home screen drawn in threads of light: they leave one square, "now", and draw the time, your apps and the weather. 9 clocks, 13 colours, 18 widgets, 245 KB. | Phones, tablets · Android 11+ | [**v1.1**](../../releases/tag/inference-v1.1) |
| <img src="apps/kaizen-browser/icon.png" width="48" alt=""> | **Kaizen Browser** | A private browser with an ad and tracker blocker, private window, Spaces, and video and image saving | Phones, tablets · Android 11+ | [**v1.0**](../../releases/tag/kaizen-browser-v1.0) |
| <img src="apps/kaizen-calendar/icon.png" width="48" alt=""> | **Kaizen Calendar** | Your phone's calendars as bold photo cards. No internet access at all. | Phones · Android 7+ | [**v1.0**](../../releases/tag/kaizen-calendar-v1.0) |
| <img src="apps/kaizen-hifi/icon.png" width="48" alt=""> | **Kaizen Hi-Fi** | A music player that shows exactly what you're hearing, with bit-perfect output to USB DACs | Phones · Android 7+ | [**v1.1**](../../releases/tag/kaizen-hifi-v1.1) |
| <img src="apps/kaizen-vault/icon.png" width="48" alt=""> | **Kaizen Vault** | A safe-cracking game you play by feel: the phone is the dial, the vibration is the click | Phones, tablets · Android 11+ | [**v1.0.2**](../../releases/tag/kaizen-vault-v1.0.2) |

### TV

| | App | What it is | Works on | Download |
|---|---|---|---|---|
| <img src="apps/kaizen-os-tv/icon.png" width="48" alt=""> | **Kaizen OS TV** | An ad-free TV home screen: big type, live tiles, your favourite apps on number keys, sleep timer. Install it from your phone with TV Push. | Android TV, Google TV · 6.0+ | [**v1.3**](../../releases/tag/kaizen-os-tv-v1.3) |
| <img src="apps/haven/icon.png" width="48" alt=""> | **Haven** | A calm, ad-free TV home screen: your apps as big cards or a 3D Cover Flow strip, a sleep timer, app locks, and a photo with the time when idle | Android TV, Google TV · 6.0+ | [**v3.0**](../../releases/tag/haven-v3.0) |

### Phone to TV

| | App | What it is | Works on | Download |
|---|---|---|---|---|
| <img src="apps/tv-push/icon.png" width="48" alt=""> | **TV Push** | Install any Android app on your TV straight from your phone, over Wi-Fi. No computer, no USB stick, no app store. Kaizen OS TV is built in as a one-tap new home screen, and Haven or any other launcher works too. | Phone: Android 8+ · TV: Android TV, Google TV | [**v2.0**](../../releases/tag/tv-push-v2.0) |

<p>
  <img src="apps/kaizen-os/phone-today.png" width="200" alt="Kaizen OS">
  <img src="apps/inference/home.png" width="200" alt="Inference">
  <img src="apps/kaizen-calendar/up-next.png" width="200" alt="Kaizen Calendar">
  <img src="apps/kaizen-hifi/now-playing.png" width="200" alt="Kaizen Hi-Fi">
  <img src="apps/kaizen-vault/safe-01.png" width="200" alt="Kaizen Vault">
</p>
<p>
  <img src="apps/kaizen-os-tv/tv-today.png" width="600" alt="Kaizen OS TV">
  <img src="apps/tv-push/phone-home.png" width="200" alt="TV Push">
</p>
<p>
  <img src="apps/haven/classic.png" width="400" alt="Haven">
  <img src="apps/haven/cover-flow.png" width="400" alt="Haven, Cover Flow">
</p>

More apps are coming. To get a notification when they land, click **Watch → Custom → Releases** at the top of this page.

Every release on the [Releases](../../releases) page has:

- the APK to download
- what the app does and which devices it's made for
- the permissions it uses, and why
- a SHA-256 checksum so you can check the file

## How to install

### On a phone or tablet

1. Open the [Releases](../../releases) page on your device and tap the `.apk` file to download it.
2. Open the downloaded file.
3. If Android asks, allow your browser or file manager to install unknown apps (**Settings → Apps → Special access → Install unknown apps**).
4. Tap **Install**.

### On an Android TV or Google TV

- **Easiest, with [TV Push](../../releases/tag/tv-push-v2.0):** install TV Push on your phone, turn on network or wireless debugging on the TV once (TV Push shows you how), then pick the app in TV Push. It sends it to the TV over Wi-Fi. Kaizen OS TV is built in.
- **With a computer:** turn on Developer options and USB or network debugging on the TV, then run:

  ```bash
  adb install App.apk
  ```

### Updating

Download the newer APK and install it over the old one. Your settings and saved data stay.

### Check a download (optional)

Each release lists a SHA-256 checksum for each APK. To check that your file matches:

```bash
shasum -a 256 App.apk          # macOS / Linux
certutil -hashfile App.apk SHA256   # Windows
```

## FAQ

**Why aren't these apps on the Play Store?**
Some of them can't be. Home screen launchers, TV tools and some system features aren't allowed there or need a lot of paperwork. Shipping APKs here also means no Play Services and no store tracking.

**Is it safe to install apps from outside the Play Store?**
Only install APKs from sources you trust. Download our apps from this page only, because copies on other sites could have been changed. If you want to be sure your file is ours, compare its checksum with the one in the release.

**Android warns me the app is from an unknown source. Is something wrong?**
No. Android shows that warning for every app that doesn't come from the Play Store.

**Do I need a Google account?**
No.

**Which Android version do I need?**
It depends on the app. Each release says which Android version it needs.

**Do you make Mac apps too?**
Yes. Free Mac apps and games, with the same rules, are in [kaizen-mac-apps](https://github.com/kaizen-digital/kaizen-mac-apps).

## About Kaizen

Kaizen Digital Media is a one-founder studio in New Delhi. We design and build websites, Shopify stores and software for brands, and we've shipped for more than fifty of them.

*Kaizen* is Japanese for continuous improvement. We take that literally: small improvements every week, to client work and to our own apps.

These Android apps come from the same place as our free web apps, games and tools on [kaizendigitalmedia.co.in](https://kaizendigitalmedia.co.in).

**More from Kaizen**

- [Kaizen Mac Apps](https://github.com/kaizen-digital/kaizen-mac-apps): free Mac apps and games.
- [Kaizen Studio](https://kaizendigitalmedia.co.in/studio/): a website builder where every template is made for one kind of business.
- [Mev](https://kaizendigitalmedia.co.in/mev/): an assistant that works across your Mac by voice.
- [Our work](https://kaizendigitalmedia.co.in/work/): websites we've built for brands.

Need a website, store or app for your business? [Get in touch](https://kaizendigitalmedia.co.in/contact/).

## Feedback

- **Bug or idea:** [open an issue](../../issues/new/choose).
- **Security problem:** don't post it publicly. See [SECURITY.md](SECURITY.md).

---

© 2026 Kaizen Digital Media. The apps are free to download, install and use. Please don't re-upload them elsewhere. Link to this page instead, so people always get the real, latest version.
