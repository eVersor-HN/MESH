# MESH

Mesh messenger for Android. End-to-end-encrypted messages, files and positions over Wi-Fi, hotspot or Bluetooth, without server. Offline, no account, no telemetry. Proprietary.

Version 1.9.603 · Android · Proprietary · active

## Download

https://github.com/eVersor-HN/MESH/releases/download/v1.9.603/MESH-1.9.603.apk

1. Download the APK.
2. Verify the hash and the signing certificate (see Verify).
3. Allow installation from the browser or file manager if Android asks.
4. Grant the permissions the app requests on first use.

Updating: install the new APK over the old one. The signing key is unchanged; data is kept. The app does not update itself.

## Verify

```
MESH-1.9.603.apk
fed34c8a68c35c3bcc7a59ebcbde1cf38993bc1ec82e405b3969e9ce98c06e60
```

```
Windows: Get-FileHash .\MESH-1.9.603.apk -Algorithm SHA256
Linux:   sha256sum MESH-1.9.603.apk
macOS:   shasum -a 256 MESH-1.9.603.apk
```

The hash must match. Reference: release notes and SHA256SUMS.txt.

Signing certificate (SHA-256), identical for all releases:

```
9A:A1:8D:62:93:C7:89:50:A3:D1:25:53:F5:0C:5F:CE:9A:68:69:60:EC:4C:4F:56:6E:9F:8C:1A:93:13:DF:8D
```

- Check the file: `apksigner verify --print-certs MESH-1.9.603.apk`, compare the SHA-256 certificate digest.
- Check the installed app: Settings → System → About & Authenticity shows the same fingerprint.

## Features

### Connect
- Devices find each other automatically over Wi-Fi, a shared hotspot or Bluetooth mesh.
- Messages are relayed device to device and reach devices outside direct range.
- Messages for absent devices are stored and delivered when they return.
- Several groups link into one network without a server.

### Communicate
- Open sector chat and private one-to-one messages with text, images and files.
- Private messages are end-to-end encrypted.
- Device pairing with a comparison code that exposes a device in the middle.
- Forum, marketplace and polls shared across the mesh.
- 16 languages, profanity filter in each.

### Orient
- Offline radar with distance and bearing to people and pins; no map tiles, no internet.
- SOS and rally points, reachable from the header on every screen.
- Light signals over the camera flash for line-of-sight contact.

### Field tools
- Survival and first-aid guide, offline, multilingual.
- Diary, documents, expiry deadlines, unit converter, alarm timer, signal ticker, QR pairing.
- Noise guard: triggers the alarm when the microphone level exceeds a threshold.

### Control
- Five sections: Map, Chat, Community, Tools, More.
- Global search for every feature, tool and setting.
- Background operation until stopped by the user.

## Requirements

- Android 8.0 (API 26) or newer.
- Bluetooth and Wi-Fi for mesh operation; GPS and compass for radar and SOS.
- About 50 MB free storage plus stored content.

## Privacy

- Network: local network and Bluetooth only, between devices of the mesh. No server, no internet connection.
- Exception: the barcode scanner uses Google ML Kit on the device. ML Kit sends performance and diagnostic metrics to Google when the device is online. Scanned content, messages and files are not included.
- Permissions:
  - Location (fine, coarse) — radar, SOS, rally points, Bluetooth and Wi-Fi discovery.
  - Bluetooth, nearby Wi-Fi devices, Wi-Fi state, multicast — mesh discovery and transport.
  - Internet, network state — local network sockets between devices.
  - Camera — QR pairing, barcode scanning, light signal reception.
  - Microphone — noise guard, only while active.
  - Foreground service (connected device, location, media playback, microphone), wake lock — mesh, alarm and guard keep running in the background.
  - Ignore battery optimisation — prevents the system from stopping the mesh.
  - Notifications, full-screen intent, exact alarms, vibration — alarm timer and SOS.
- Storage: messages, keys, files and positions on the device; keys and sensitive data encrypted.
- No account, no telemetry, no analytics.

## Limitations

- Not a certified emergency or safety system. Delivery can fail or be delayed. See DISCLAIMER.md.
- Bluetooth reaches tens of metres per hop; each relay adds delay.
- Content in the open sector (chat, forum, market, pins) is visible to everyone in the mesh. Only direct messages are end-to-end encrypted.
- Traffic on the local network is not encrypted except direct messages: open chat, positions, nicknames and public keys can be read by anyone on the same network.
- Continuous discovery and relaying raise battery drain noticeably.
- Some manufacturers stop background apps; allow autostart in the system settings if the mesh goes quiet with the screen off.
- Anyone in radio range can see that a mesh exists. Content of private messages is protected, not the fact of communication.
- All devices need version 1.9.603 or newer to communicate with each other.

## License

Proprietary, closed source. Free to use under the terms in LICENSE. Source code is not published.
Third-party components: THIRD_PARTY_NOTICES.md.

The unmodified APK may be passed on free of charge. Selling, modifying and reverse engineering are not permitted.

Author and copyright holder: © 2026 Marco Aurelio Fattizzo (eVersor-HN)

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
