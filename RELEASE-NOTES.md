# Sillpa Simple release notes

[Español](RELEASE-NOTES.es.md)

## Sillpa Simple 1.1.0 · Public preview

- Optional in-use protection with explicit consent and Android Accessibility. A discreet warning appears when one minute remains, and Sillpa returns to Home when a blocking limit is reached.
- Apps with exhausted budgets are prevented from opening again while the rule is active. Essential apps remain available.
- Suggested families for social media, video, gaming and shopping, with selection of installed apps and shared time limits.
- Gradual screen time reduction suggestions based on complete days of recorded use.
- Adjustable text size across Home and menus, monospaced text and a plain appearance.
- Default Camera and Phone gestures (swipe left and right respectively), customizable in Settings.

**Updating.** Install over the previous signed Simple edition to keep your preferences. Grant Usage Access and, under Settings → Permissions and home, consent to and enable Accessibility protection if you want limits enforced while using another app. Permissions can be revoked from Settings. Requires Android 10 or later.

**Build 8 verification.** All 51 unit tests passed. Lint reported no errors, and APK signing and alignment were verified. On an Android 15 emulator, a test app returned to Home in 60.36 seconds with a one-minute limit. Reopening was blocked and a shared time budget across two test apps was verified. The signing certificate SHA-256 retains the identity of the previous version (`67388dee8a3a73d83b678f4c3a4fa4d62b04db57efbbde8bd59227e32e12b93b`). See `SHA256SUMS` in the release assets.

The app works without an account, ads or an Internet connection. App identifiers, rules and usage statistics are processed locally. Version 1.1.0 remains a public preview with emulator testing completed and physical device testing pending.

[Official website](https://piskoreai.tech/sillpa/) · [Privacy policy (Spanish)](https://sillpa-privacidad.piskore-labs.workers.dev/sillpa/privacidad/) · [License](https://github.com/PiskoreLabs/sillpa/blob/main/LICENSE) · [English license translation](https://github.com/PiskoreLabs/sillpa/blob/main/LICENSE.en.md)

## Sillpa Simple 1.0.5 · Public preview

Sillpa joins the free distribution channel of Piskore Labs, an initiative of PiskoreAI.

- New product identity in the welcome screen and Help, with a link to the official product page.
- Favorites, search, customizable gestures and an interactive guide.
- Individual, shared and overall daily app limits, focus modes and local usage statistics.
- No ads, accounts or Internet connection within the app. Optional Usage Access.

**Installation.** Download the signed APK, verify its SHA-256 checksum and open it on Android 10 or later. The Simple edition applies its rules when apps are opened from Sillpa.

Signing certificate SHA-256: `67388dee8a3a73d83b678f4c3a4fa4d62b04db57efbbde8bd59227e32e12b93b`. See `SHA256SUMS` in the release assets.

**Build 7.** All 45 unit tests passed, lint reported no errors, and the APK was signed and compatible with 16 KB memory pages. The update was installed and opened on an Android 16 emulator with 16 KB pages.

This edition is a public preview. Physical device testing and Google Play publication are pending.

[Official website](https://piskoreai.tech/sillpa/) · [Privacy policy (Spanish)](https://sillpa-privacidad.piskore-labs.workers.dev/sillpa/privacidad/) · [License](https://github.com/PiskoreLabs/sillpa/blob/main/LICENSE) · [English license translation](https://github.com/PiskoreLabs/sillpa/blob/main/LICENSE.en.md)

### Official introduction

[Watch the Sillpa introduction](https://piskoreai.tech/sillpa/#video), recorded in an Android emulator with Sillpa Simple 1.0.5. The English MP4 is available among this release's assets. English and Spanish captions are available on the official product page.
