# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.14.1 (2 Dec 2026)

## Job Assistant 1.14.1

### Full job details right away, everywhere
- **A job you open during a search** is read by that search next, between its own requests (a few seconds), instead of "Wait for the current search to finish". On the phone, Refresh on a job page works during a search too.
- **Jobs from Claude's searches** (Search now with Claude) get their full job page read as soon as they arrive: the newest 6 of each search, one at a time, within Upwork's limits. Your PC reads them when Upwork is connected for ChatGPT on it; your phone reads them only when no such PC is around. Jobs from Upwork's alert emails are not read this way, and nothing is read on a timer.
- **A job page read on your PC shows on your phone, and the other way round**, so the other device has the client's details at once and does not read them again.
- A ChatGPT search you start while those pages are being read goes first.
- If Upwork pauses job pages for a minute, the remaining ones load when you open them.

- Android: [Job-Assistant-1.14.1.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.14.1/Job-Assistant-1.14.1.apk) (33.2 MB)
- Windows: [Job-Assistant-Setup-1.14.1.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.14.1/Job-Assistant-Setup-1.14.1.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.14.1) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (2 Dec 2026)._
