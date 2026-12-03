# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.15.2 (3 Dec 2026)

## Job Assistant 1.15.2 (Windows and Android)

- **Proposals no longer fail because of short ChatGPT hiccups.** When ChatGPT can't start or loses its connection for a moment, Job Assistant tries again by itself.
- **Proposals no longer fail because of links.** If fewer than four matching links are found, Job Assistant searches once more, then writes the proposals with the links it found.
- **Searches no longer stop when ChatGPT skips a request.** ChatGPT is asked again, so the search finishes.
- **Phone:** the Filters button next to the search is now just the icon.

- Android: [Job-Assistant-1.15.2.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.15.2/Job-Assistant-1.15.2.apk) (33.2 MB)
- Windows: [Job-Assistant-Setup-1.15.2.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.15.2/Job-Assistant-Setup-1.15.2.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.15.2) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (3 Dec 2026)._
