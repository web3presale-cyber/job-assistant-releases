# Job Assistant: updates

Job Assistant (Upwork jobs and proposal drafts, for Windows and Android) publishes its updates here: every version is
a release of this repository. The apps read the newest release (`latest.json` for Windows, `latest-android.json` for
Android). When a newer version is here, Windows shows a red update bar as soon as its window opens (otherwise within
30 minutes) and phones within 30 minutes; one click or tap installs it, and the app checks the download's size and
SHA-256 first.

## Current version: 1.15.0 (3 Dec 2026)

## Job Assistant 1.15.0 (Windows and Android)

- **ChatGPT makes your Upwork requests.** Searches, job pages and your proposal list are now read by ChatGPT itself (OpenAI's fast model, through Codex on your PC or phone). Job Assistant tells it the exact request and approves only that request, so nothing else ever reaches Upwork. Everything stays read-only and within Upwork's limits.
- **Only development work in Jobs, and no good project skipped.** Jobs that are clearly something else (ads managers, customer support, video editors, writers, virtual assistants…) move to a new **Hidden** tab with the reason. Software for those fields ("video editing plugin", "customer support chatbot") stays in Jobs. When it is unclear, the job stays in Jobs and ChatGPT decides. **Show in Jobs** brings any hidden job back, on both your PC and your phone.
- **Invite-only jobs are hidden.** When Upwork says a job can't be applied to (invite only, or closed), it moves to Hidden. Nothing is ever applied to just to find out.
- **Searches finish even when you close the app**, on Windows and Android.
- **"Job Assistant is updating."** If you open the app while it is updating, it says so instead of seeming broken.
- **A loader while ChatGPT installs**, on both apps, with its progress.
- **Phone: Install ChatGPT in the setup works** when you choose ChatGPT for searching.
- **Windows: Refresh**, like on the phone (the button, F5 or Ctrl+R) on Jobs, Generations, Submitted proposals and Keywords. It also syncs with your phone right away; the PC now syncs every 30 seconds.
- **Phone: a cleaner job page and Jobs list.** The top buttons on the job page (Open on Upwork, Not interested) and the Generations line on Jobs are gone. The red circle on Generations shows what is new.

- Android: [Job-Assistant-1.15.0.apk](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.15.0/Job-Assistant-1.15.0.apk) (33.2 MB)
- Windows: [Job-Assistant-Setup-1.15.0.exe](https://github.com/web3presale-cyber/job-assistant-releases/releases/download/v1.15.0/Job-Assistant-Setup-1.15.0.exe) (116.3 MB)

[This release](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.15.0) · [All releases](https://github.com/web3presale-cyber/job-assistant-releases/releases) · [What changed in every version](CHANGELOG.md)

_This page and CHANGELOG.md are written by the release script after each release (3 Dec 2026)._
