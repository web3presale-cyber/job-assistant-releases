# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.14.0 (2 Dec 2026)

## Job Assistant 1.14.0

### Generations
- Every job you ask proposals for moves from Jobs to the new **Generations** page, so Jobs keeps only the jobs you have not looked at yet. A line on Jobs says how many are in Generations, with Open.
- A **red circle with the number** of new generations sits on Generations until you open it (the phone's bottom menu, the Windows sidebar).
- Generations look like the job tiles and say where the proposals are: waiting, being written (on your PC or your phone), ready, or why they could not be written.
- The proposals finish on whichever of your devices is on: if the PC or the phone that started them goes off, the other one takes over after 15 minutes, and both show the result.
- A job stays in Generations for 10 hours. If you applied to it on Upwork it moves to Submitted proposals; otherwise it goes to the Trash, at the top of the page (a small bin on each tile moves one there by hand). Restore brings it back; the Trash empties itself after 24 hours.

### The phone looks like Upwork's app
- A bottom menu: Jobs, Proposals, Generations, Keywords and Settings, with icons drawn in Upwork's style (the same family in the side menu and on Windows).
- "Search for jobs" with **Filters** beside it, and job tiles laid out like Upwork's: the client's activity, "Posted … • Proposals: …", the title, the facts line, the skills, Upwork's blue verified seal with the stars, what the client spent and where they are.
- **Pull down to refresh** on Jobs, Submitted proposals, Generations and Keywords.
- Job Details like Upwork's, with Apply now at the bottom.
- Saved jobs and the keyword chips above the list are gone.
- A new client (Upwork's search says nothing about the client) shows "$0 spent" and "Payment unverified", on Windows too.

### The job page
- All the details right away: during a search the full page of the newest new jobs is read straight after they are found.
- "Skills that match your profile" from your own Upwork profile, and the client's industry, company size, "Member since" and "Last viewed by client" whenever Upwork gives them.
- Windows: the description and the right column (Connects, About the client, Activity on this job) scroll on their own, each under the mouse.

### Settings
- "Upwork in Claude" (Connected, or Connect Upwork) above "Upwork in ChatGPT". Proposals are always written with ChatGPT, whichever app searches Upwork.

### Within Upwork's limits, faster
- Requests to Upwork follow Upwork's published limits for its MCP connection, with room to spare: a search at most every 5 seconds and a read every 4 seconds (it was one request every 13 seconds), with hourly and daily ceilings well under Upwork's.

### Team
- Luka replaces Marko in the team sign-in (same team password).

- Android: [Job-Assistant-1.14.0.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.14.0/Job-Assistant-1.14.0.apk) (33.2 MB)
- Windows: [Job-Assistant-Setup-1.14.0.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.14.0/Job-Assistant-Setup-1.14.0.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.14.0) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (2 Dec 2026)._
