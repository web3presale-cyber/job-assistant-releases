# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.14.2 (2 Dec 2026)

## Job Assistant 1.14.2 (Windows)

- **The job page shows the client's full history again when Claude is your search provider.** On Windows a job page could say "The client's full history loads here when Upwork is connected for ChatGPT in Settings" and show details from hours earlier, even though Upwork was connected for ChatGPT. The app now checks that connection when it starts (when Upwork was connected for ChatGPT on this PC), and a job page you open before the check finishes says "Checking the Upwork connection…" and loads as soon as the check is done.
- Phones stay on 1.14.1 (nothing changed for them).

- Windows: [Job-Assistant-Setup-1.14.2.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.14.2/Job-Assistant-Setup-1.14.2.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.14.2) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (2 Dec 2026)._
