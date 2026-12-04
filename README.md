# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.15.3 (4 Dec 2026)

## Job Assistant 1.15.3 (Windows and Android)

- **A failed search no longer makes you wait.** If a search ends with an error, you can search again after 15 seconds, with either ChatGPT or Claude.
- **Windows switches to Claude by itself when ChatGPT can't start** (for example when ChatGPT's usage limit is reached), as the phone already does. You can turn this off in Settings.
- **Searches are 2 minutes apart instead of 15.** Upwork's limits stay respected: a search starts only while it fits in Upwork's hourly and daily limits, and a search still running in Claude isn't started twice.

- Android: [Job-Assistant-1.15.3.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.15.3/Job-Assistant-1.15.3.apk) (33.2 MB)
- Windows: [Job-Assistant-Setup-1.15.3.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.15.3/Job-Assistant-Setup-1.15.3.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.15.3) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (4 Dec 2026)._
