# Third-Party Notices

MESH is proprietary software (see [LICENSE](LICENSE)). It incorporates the
following third-party open-source components, each governed by its own license. These notices are
provided in good-faith compliance with those licenses. All trademarks are the property of their
respective owners.

| Component | Purpose | License |
|---|---|---|
| Android Jetpack / AndroidX (core-ktx, activity, lifecycle, security-crypto, CameraX) | App framework | Apache License 2.0 |
| Jetpack Compose (ui, graphics, material3, material-icons) | User interface | Apache License 2.0 |
| Kotlin Standard Library & kotlinx.coroutines | Language runtime / concurrency | Apache License 2.0 |
| NanoHTTPD / NanoWSD (`org.nanohttpd:nanohttpd-websocket`) | Local HTTP/WebSocket server | BSD 3-Clause License |
| ZXing Core (`com.google.zxing:core`) | QR-code generation | Apache License 2.0 |
| Google ML Kit — Barcode Scanning (`com.google.mlkit:barcode-scanning`) | QR/barcode scanning | Apache License 2.0 (client library); use also subject to Google's ML Kit terms |
| Google Tink (via `androidx.security:security-crypto`) | Cryptographic primitives | Apache License 2.0 |

### Note on Google ML Kit (Barcode Scanning)

ML Kit is not open-source; its use is governed by the
[ML Kit Terms](https://developers.google.com/ml-kit/terms) and the Google APIs Terms of
Service. Barcode/QR scanning runs **on-device**, but the ML Kit library transmits
performance and diagnostic metrics to Google when the device has connectivity. This notice
serves as the user disclosure of Google's processing of ML Kit metrics data.

## Bundled media

The music tracks and all other artwork, sounds, and text bundled with the app are original
works created for MESH (in part AI-generated) and are owned by the author. They contain no
third-party material and are covered by the MESH EULA, not by any third-party license.

## License texts

- **Apache License 2.0** — https://www.apache.org/licenses/LICENSE-2.0
- **BSD 3-Clause License** — https://opensource.org/license/bsd-3-clause

Copies of the applicable license texts are available at the URLs above and from each project's
repository. The inclusion of these components does not imply any endorsement by their authors.

---

### Apache License 2.0 — required notice

```
Copyright (c) the respective authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use these files except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

### BSD 3-Clause (NanoHTTPD) — required notice

```
Copyright (c) 2012-2013 by Paul S. Hawke, 2001,2005-2013 by Jarno Elonen,
2010 by Konstantinos Togias. All rights reserved.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met: redistributions of
source code must retain the above copyright notice, this list of conditions and
the following disclaimer; redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution; and neither
the name of the author nor the names of its contributors may be used to endorse or
promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY
EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES
OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT
SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT,
INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR
BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN
ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH
DAMAGE.
```
