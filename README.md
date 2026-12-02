# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.13.0 (2 Dec 2026)

**Job Assistant 1.13.0 looks and works like Upwork, on every screen.** Windows updates itself from the red bar; on Android, tap the red bar.

### Jobs look like Upwork
- Job tiles as on Upwork's search page: when the job was posted, the proposals, the title, the rate or budget, experience level and duration, the description, the skills, and the client's payment verification, rating, spend and country.
- Click or tap anywhere on a job (the tile, its title, Read more or Apply) to open the full job page, laid out as Upwork's: the description, the facts, skills and expertise, preferred qualifications, activity on the job, about the client (hire rate, open jobs, total spent, hours), the client's recent history and reviews, the client's other open jobs, and the Connects it takes to apply. Open on Upwork is on the job page.
- **Apply on the job page** starts writing your 3 proposals and takes you back to the job list, so you can keep looking at jobs while they are written.
- **Interviewing 2** on a job means the client is interviewing 2 freelancers for that job (Upwork's own count), shown next to Invites sent and Hiring.

### Current counts, within Upwork's rules
- Every search refreshes the proposals and activity counts of the jobs it finds again, at no extra cost.
- Opening a job page reads it again from Upwork when what is shown is more than 10 minutes old; Refresh reads it at once.
- Nothing checks Upwork on a timer: Upwork's API terms do not allow monitoring or polling job postings.

### Your Upwork profile in the corner
- Your Upwork name and Connects at the bottom of the menu, read with your searches, with a refresh button ("Connects: soon" until the first read). Upwork's API gives no profile photo, so your initials show.

### Search with ChatGPT or Claude
- Choose the default search provider, and whether the other one takes over when it cannot search (in the setup, and in Settings, Connections). ChatGPT searches on your own PC or phone: Install ChatGPT (if needed), then Connect Upwork on Upwork's own page.

### More jobs from your keywords
- "ios" and "android" are added as keywords (words in the job title), next to the iOS Development and Android App Development skills.

### Fits every screen
- Windows: from a small laptop window (640 x 480) to a 4K screen or TV, where the whole app is drawn larger so the text stays readable.
- Android: from the smallest phones to tablets, where the menu stays open beside the page as on the PC.

### Cleaner
- One Job Assistant at a time: opening it again brings the open window forward.
- Updates leave nothing old behind: Windows already removed the old version's files; the phone now also deletes the downloaded update once it is installed.

Full job postings are kept for 24 hours.

- Android: [Job-Assistant-1.13.0.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.13.0/Job-Assistant-1.13.0.apk) (33.1 MB)
- Windows: [Job-Assistant-Setup-1.13.0.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.13.0/Job-Assistant-Setup-1.13.0.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.13.0) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (2 Dec 2026)._
