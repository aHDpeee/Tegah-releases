# Tegah

<p align="center"><img src="media/icon.png" width="100" alt="Tegah app icon"></p>

**Turn selected Telegram conversations into portable, searchable archives.**

Tegah is an experimental local-first Telegram export tool. Choose the conversations that matter, organize them into blocks, and export text and metadata for offline reading, research or analysis.

[![Download Android APK](https://img.shields.io/badge/Download-APK-248F7D?style=for-the-badge&logo=android&logoColor=white)](https://github.com/aHDpeee/Tegah-releases/releases/latest)
[![User guide](https://img.shields.io/badge/User-Guide-303D45?style=for-the-badge)](guides/ANDROID.md)
[![AI analysis guide](https://img.shields.io/badge/AI-Analysis-303D45?style=for-the-badge)](guides/CODEX_ARCHIVE_GUIDE.md)

[![Latest release](https://img.shields.io/github/v/release/aHDpeee/Tegah-releases?label=release)](https://github.com/aHDpeee/Tegah-releases/releases/latest)
![Android 8+](https://img.shields.io/badge/Android-8%2B-3DDC84)
![Architecture](https://img.shields.io/badge/architecture-arm64-555555)
[![APK downloads](https://img.shields.io/github/downloads/aHDpeee/Tegah-releases/android-v0.3.8/Tegah-Android-arm64-debug-0.3.8.apk?label=0.3.8%20APK%20downloads)](https://github.com/aHDpeee/Tegah-releases/releases/tag/android-v0.3.8)

## Support development

Voluntary donations help support Tegah development and testing. Donations do not unlock features or grant special access.

[![Donate via T-Bank (RUB)](https://img.shields.io/badge/DONATE-T--BANK-FFDD2D?style=for-the-badge&labelColor=242424&logoColor=black)](https://t.tb.ru/pm_short/3sNBANyqZbJ)
[![Donate via Crypto Bot (Telegram)](https://img.shields.io/badge/DONATE-CRYPTO%20BOT-229ED9?style=for-the-badge&labelColor=242424&logo=telegram&logoColor=white)](https://t.me/send?start=IVFDAIEiJCrW)

## Explore Tegah

Feature overview — these cards describe functionality, not actual screenshots.

<p align="center">
  <a href="guides/ANDROID.md"><img src="media/cards/catalog.svg" alt="Find the chats that matter" width="48%"></a>
  <a href="guides/ANDROID.md"><img src="media/cards/export.svg" alt="Keep conversations portable" width="48%"></a>
</p>

<p align="center">
  <a href="guides/ANDROID.md"><img src="media/cards/schedule.svg" alt="Build a regular archive" width="48%"></a>
  <a href="guides/ANDROID.md"><img src="media/cards/offline.svg" alt="Read and search locally" width="48%"></a>
</p>

<p align="center">
  <a href="guides/ANDROID.md"><img src="media/cards/members.svg" alt="Explore group membership" width="48%"></a>
  <a href="guides/ANDROID.md"><img src="media/cards/analysis.svg" alt="Give your archive a second life" width="48%"></a>
</p>

- **Chat catalog:** discover accessible personal chats, groups, channels and bots; search and organize them into blocks.
- **Selective export:** export messages into CSV files inside ZIP archives, with message links where available.
- **Group members:** export visible members; Telegram controls what information is available.
- **Scheduled export:** configure recurring Android exports; actual execution depends on system scheduling and network access.
- **Email delivery:** optionally configure SMTP delivery of exports, using your own mail service.
- **Local archive search:** import compatible unencrypted CSV/ZIP archives and search offline.
- **Interoperability:** exchange the chat catalog with the desktop application as CSV; use selected exports with external analysis tools only by choice.

## Platforms

| Platform | Status |
| --- | --- |
| Android | Experimental arm64 preview, Android 8.0+ |
| Linux / Windows | Desktop implementation exists; updated binary distribution is not yet available here |

## Privacy and limitations

Tegah connects to Telegram using your own account and API credentials. Keep login codes, sessions and export contents private. Exports contain text and metadata, not media. Scheduled delivery and external AI analysis can transfer data outside your device when you enable them. Tegah is not a full synchronization or backup service: incremental snapshots do not track later edits or deletions. Password-protected ZIP import is not supported on Android.

Preview builds are debug-signed; do not uninstall a previous installation just to update. Android requires matching signatures for an in-place update. Device-level workflows remain under testing.

## Feedback

Please include your device, OS version, app version and reproducible steps. Never attach credentials, session files or private chats. Contact the author at [@ahdpeee](https://t.me/ahdpeee).

This repository distributes releases and documentation, not the development source. See [distribution terms](LICENSE). Previously granted licenses and third-party rights are not revoked.
