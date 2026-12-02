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

Some of our apps go further and protect you on the web as well. Our TV home screens block ad and tracker domains, and Kaizen Browser shows which trackers a site loads.

Read the full [privacy policy](PRIVACY.md).

## Apps

| | App | What it is | Works on | Download |
|---|---|---|---|---|
| <img src="apps/kaizen-os/icon.png" width="48" alt=""> | **Kaizen OS** | A home screen with big type, live tiles, your plans with photos, and built-in Calendar, Notes, Tasks and Toolkit | Phones, foldables, tablets · Android 11+ | [**v1.3**](../../releases/tag/kaizen-os-v1.3) |
| <img src="apps/kaizen-browser/icon.png" width="48" alt=""> | **Kaizen Browser** | A private browser with an ad and tracker blocker, private window, Spaces, and video and image saving | Phones, tablets · Android 11+ | [**v1.0**](../../releases/tag/kaizen-browser-v1.0) |

<p>
  <img src="apps/kaizen-os/phone-today.png" width="220" alt="Kaizen OS, Today page">
  <img src="apps/kaizen-os/phone-widgets-dark.png" width="220" alt="Kaizen OS, widgets in dark mode">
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

- **Easiest:** download the APK on your phone, then send it to the TV with a file-sending app (for example *Send Files to TV*) and open it there.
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

## About Kaizen

Kaizen Digital Media is a one-founder studio in New Delhi. We design and build websites, Shopify stores and software for brands, and we've shipped for more than fifty of them.

*Kaizen* is Japanese for continuous improvement. We take that literally: small improvements every week, to client work and to our own apps.

These Android apps come from the same place as our free web apps, games and tools on [kaizendigitalmedia.co.in](https://kaizendigitalmedia.co.in).

**More from Kaizen**

- [Kaizen Studio](https://kaizendigitalmedia.co.in/studio/): a website builder where every template is made for one kind of business.
- [Mev](https://kaizendigitalmedia.co.in/mev/): an assistant that works across your Mac by voice.
- [Our work](https://kaizendigitalmedia.co.in/work/): websites we've built for brands.

Need a website, store or app for your business? [Get in touch](https://kaizendigitalmedia.co.in/contact/).

## Feedback

- **Bug or idea:** [open an issue](../../issues/new/choose).
- **Security problem:** don't post it publicly. See [SECURITY.md](SECURITY.md).

---

© 2026 Kaizen Digital Media. The apps are free to download, install and use. Please don't re-upload them elsewhere. Link to this page instead, so people always get the real, latest version.
