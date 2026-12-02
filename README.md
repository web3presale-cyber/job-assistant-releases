# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.14.0 (2 Dec 2026)

## Job Assistant 1.14.0

### Generations
- Every job you ask proposals for moves from Jobs to the new **Generations** page, so the Jobs page keeps only the jobs you have not looked at yet.
- Generations look like the job tiles and say where the proposals are: waiting, being written (on your PC or your phone), ready, or why they could not be written.
- The proposals finish on whichever of your devices is on: if the PC or the phone that started them goes off, the other one takes over after 15 minutes, and both show the result.
- A job stays in Generations for 10 hours. If you applied to it on Upwork it moves to Submitted proposals; otherwise it goes to the Trash, which is at the top of the page (a small bin on each tile moves one there by hand). Restore brings it back; the Trash empties itself after 24 hours.

### The phone looks like Upwork's app
- A bottom menu: Jobs, Proposals, Generations, Keywords and Settings, with Upwork's style of icons. The side menu still has every page.
- "Search for jobs" with Filters beside it, and job tiles laid out like Upwork's: the client's activity, "Posted … • Proposals: …", the title, the facts line, the skills, the payment badge with the stars, what the client spent and where they are.
- Job Details like Upwork's, with Apply now at the bottom.
- A new client (Upwork's search says nothing about the client) shows "$0 spent" and "Payment unverified", on Windows too.

### The job page
- "Skills that match your profile" from your own Upwork profile, and the client's industry, company size, "Member since" and "Last viewed by client" whenever Upwork's answer has them.
- Windows: the description and the right column (Connects, About the client, Activity on this job) scroll on their own, each under the mouse.

### Within Upwork's limits, faster
- Reads from Upwork follow Upwork's published limits for its MCP connection, with room to spare: a search at most every 5 seconds and a read every 4 seconds (it was one request every 13 seconds), with hourly and daily ceilings well under Upwork's.

### Team
- Luka replaces Marko in the team sign-in (same team password).

- Android: [Job-Assistant-1.14.0.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.14.0/Job-Assistant-1.14.0.apk) (33.2 MB)
- Windows: [Job-Assistant-Setup-1.14.0.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.14.0/Job-Assistant-Setup-1.14.0.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.14.0) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (2 Dec 2026)._
