# FAM — Find A Mesh

Communication without infrastructure. Local. Encrypted. Under your control.

FAM turns Android phones into their own network. Devices find each other directly over Wi-Fi, a
phone hotspot or a Bluetooth mesh and exchange end-to-end-encrypted messages, images, files and
positions — no central server, no account, no cloud, no internet at any point. Every device is a
full node: it carries the network as much as it uses it, and messages travel on through the mesh
even when the sender and receiver are never in range of each other.

Built for festivals, remote areas, travel, blackouts, emergencies — and for anyone who would rather
their conversations never touch someone else's infrastructure.

## Product status

**Closed-source, proprietary software.** Free to use, free to pass on unmodified — not for sale,
not modifiable, no reverse-engineering. See [LICENSE](LICENSE.md) and [DISCLAIMER](DISCLAIMER.md).

## Support the project

> 💸 **You extracted joy and gave nothing back. History's worst people started exactly this small.**

- **Ko-fi:** https://ko-fi.com/eversorhn
- **PayPal:** https://paypal.me/FAMarco
- **Bitcoin:** `bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv`

## Local first / private by design

FAM has no backend. There is no account, no sign-up, no telemetry, no analytics and no cloud
component. Your messages, keys, files and positions live on your devices and travel only between
them — over the local network and the mesh. Direct messages are end-to-end encrypted, everything
sensitive is encrypted at rest, and the app works exactly the same with the internet switched off.

The one exception is disclosed rather than buried: the built-in barcode scanner uses Google's
on-device scanning component. Scanning itself happens on the phone, but that component reports
performance and diagnostic metrics to Google when the device is online. Nothing you scan, write or
send is included.

## Official distribution

Author: **eVersor-HN** — © 2026 Marco Aurelio Fattizzo
Official repository: **https://github.com/eVersor-HN/FindAMesh**

Official builds are published only on this repository's releases page. Builds offered anywhere else
are not ours, and their authenticity cannot be assumed.

## Download / Install

1. Download the signed APK from the [latest release](../../releases/latest).
2. Verify it against the SHA-256 hash published in that release.
3. Open the file on your phone and allow installation from this source if prompted. FAM is
   sideloaded — it is not on the Play Store.
4. Grant the permissions the app asks for on first use. Nothing else needs to be set up.

**Updating:** FAM does not auto-update — it has no internet component to do so. Download the newest
signed APK and install it over the old one; the signing key is unchanged, so it updates in place and
keeps your data.

## Verify authenticity // SHA-256

Every published release lists the SHA-256 hash of its APK. Check the file you downloaded against
that hash before installing it — a mismatch means the file is not the one we published.

**v1.9.603 — `FindAMesh-1.9.603-release.apk`**

```
fed34c8a68c35c3bcc7a59ebcbde1cf38993bc1ec82e405b3969e9ce98c06e60
```

```powershell
Get-FileHash .\FindAMesh-1.9.603-release.apk -Algorithm SHA256
```

```bash
sha256sum FindAMesh-1.9.603-release.apk
```

The printed value must match, case aside. A second, stronger check — the signing-certificate
fingerprint, which survives renaming and re-packaging — is documented in [VERIFY.md](VERIFY.md) and
is also shown inside the app under **Settings → System → About & Authenticity**.

## Features

**CONNECT**
- Devices find each other automatically over Wi-Fi, a shared hotspot or the Bluetooth mesh.
- Messages are relayed onward device to device, so people out of direct range still reach each other.
- Anything sent while a device is away is stored and delivered when it comes back.
- Several groups can link up into one larger network without anyone running a server.

**COMMUNICATE**
- Open sector chat plus private one-to-one messages, with text, images and files.
- Private messages are end-to-end encrypted; only the two devices involved can read them.
- Device pairing with a short comparison code, so an impostor in the middle is caught before trust
  is granted.
- Forum, marketplace and polls shared across the whole mesh.
- 16 languages, with a profanity filter in every one of them.

**ORIENT**
- Offline radar with distance and bearing to the people and pins around you — no map tiles, no
  internet.
- One-tap SOS and rally points, always reachable from the header.
- Light signalling over the camera flash for line-of-sight contact when nothing else is left.

**FIELD TOOLS**
- Survival and first-aid guide, multilingual and fully offline.
- Diary, documents, expiry deadlines, unit converter, alarm timer, signal ticker, QR pairing.

**CONTROL**
- No account, no cloud, no ads, no tracking.
- Five clear sections and a global search that finds any feature, tool or setting instantly.
- Runs in the background as long as you want it to, and stops when you say so.

## Limitations, security & privacy

- **FAM is an experimental communication tool, not a certified emergency or safety system.** Mesh
  and LAN delivery can fail or be delayed without notice. Never make it your only channel where
  failure could cost life, health or property.
- Range is physics, not software: Bluetooth mesh reaches tens of metres per hop, Wi-Fi as far as the
  network does. Distance is covered by relaying, and every relay adds delay.
- Radar, SOS and rally points need location permission; mesh discovery needs Bluetooth and network
  permissions. All of it is used on the device and shared only with the mesh you are in.
- Content posted to the open sector — chat, forum, market, pins — is visible to everyone on that
  mesh. Only direct messages are end-to-end encrypted.
- Battery: continuous discovery and relaying keep radios busy. Expect meaningfully higher drain than
  a messenger that just idles on a server connection.
- Some manufacturers restrict background apps beyond Android's own limits. If the mesh goes quiet
  while the screen is off, allow FAM to autostart in your system settings.
- Anyone in radio range can see that a mesh exists. FAM protects the content of private messages,
  not the fact that devices are talking.

## System requirements

- **Android 8.0 (API 26)** or newer.
- Bluetooth and Wi-Fi for mesh operation; GPS and compass for radar and SOS.
- Roughly 50 MB of free storage, plus whatever you keep in the app.
- No internet connection, no account and no additional software required.

## License

Proprietary software, © 2026 Marco Aurelio Fattizzo. You receive a limited right to use the
distributed application; ownership stays with the copyright holder. Use is free of charge, including
commercial use, and you may pass on the original, unmodified APK at no cost. Selling, modifying,
repackaging, reverse-engineering, decompiling and disassembling are not permitted, except where a
bundled third-party license or mandatory law provides otherwise. The full and binding terms are in
[LICENSE.md](LICENSE.md); liability and fitness-for-purpose are addressed in [DISCLAIMER.md](DISCLAIMER.md).

## Third-party notices

FAM bundles third-party components that remain governed by their own licenses. The required notices
and full license texts are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and must accompany
every copy you pass on.
