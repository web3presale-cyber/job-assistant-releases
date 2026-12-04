# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.16.0 (4 Dec 2026)

## Job Assistant 1.16.0 (Windows and Android)

- **Notices show once and close themselves.** A notice (a search problem, Checks are paused, jobs moved to Submitted proposals) has an X in its corner and goes 30 seconds after you saw it; it doesn't come back. Setup banners stay until the setup is done.
- **The update of your search task in Claude is checked.** After Update in Claude, Job Assistant waits for the task itself to confirm it has the new instructions (Claude's note, or your next search) and asks again if the update didn't take. Update your task once now: it brings the client details with every job.
- **Client details come with the search.** Spend (also $0), payment verification, rating, proposals and interviews show as soon as a job appears, with no extra Upwork requests.
- **No more jobs that aren't development work.** Customer support, social media, business development and similar jobs aren't added at all, and the Hidden list is gone. Jobs that might be development work are still added, so no good project is skipped.
- **Integration and backend jobs get proposals without links**, with a clear plan of the work and an offer to walk the client through it on a call.
- **Windows:** dropdowns in the app's own style, and the job page header lined up like on Upwork. Both apps write each country one way ("United States", not "USA").

- Android: [Job-Assistant-1.16.0.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.16.0/Job-Assistant-1.16.0.apk) (33.2 MB)
- Windows: [Job-Assistant-Setup-1.16.0.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.16.0/Job-Assistant-Setup-1.16.0.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.16.0) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (4 Dec 2026)._
