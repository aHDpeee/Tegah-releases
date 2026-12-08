# Tegah

<p align="center"><img src="media/icon.png" width="100" alt="Tegah app icon"></p>

**Turn selected Telegram conversations into portable, searchable archives.**

Tegah is an experimental local-first Telegram export tool. Choose the conversations that matter, organize them into blocks, and export text and metadata for offline reading, research or analysis.

[Download Android preview](https://github.com/aHDpeee/Tegah-releases/releases) · [User guide (RU)](guides/ANDROID.md) · [AI archive analysis guide (RU)](guides/CODEX_ARCHIVE_GUIDE.md) · [Report an issue](https://github.com/aHDpeee/Tegah-releases/issues)

## Explore Tegah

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
