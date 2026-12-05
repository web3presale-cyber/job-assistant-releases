# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.16.1 (5 Dec 2026)

## Job Assistant 1.16.1 (Windows and Android)

- **Updates finish by themselves.** If the connection drops while an update downloads, Job Assistant goes on from where it stopped, tries again by itself, and switches to another way of downloading when one keeps failing. You can minimize or close the window, or restart the computer: it carries on and installs when the download is done. If it has to wait, the red bar says why and when it goes on. The phone does the same, and goes on by itself when you open the app again.
- **Your Claude search task is always up to date, with nothing to paste.** Every search Job Assistant starts now carries the task's current instructions. With your run-now key there is nothing to update in Claude any more, and no banner asks for it.
- **ChatGPT keeps itself up to date (Windows).** When a version of Job Assistant needs a newer ChatGPT program, it is downloaded and installed by itself in the background, and your proposals keep working meanwhile.

- Android: [Job-Assistant-1.16.1.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.16.1/Job-Assistant-1.16.1.apk) (33.2 MB)
- Windows: [Job-Assistant-Setup-1.16.1.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.16.1/Job-Assistant-Setup-1.16.1.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.16.1) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (5 Dec 2026)._
