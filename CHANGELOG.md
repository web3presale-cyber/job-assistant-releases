# Job Assistant: what changed

Every published version, newest first, with the notes from its release page. Windows and Android share version
numbers; a release without an Android file was for Windows only.

## 1.16.1 (5 Dec 2026)

## Job Assistant 1.16.1 (Windows and Android)

- **Updates finish by themselves.** If the connection drops while an update downloads, Job Assistant goes on from where it stopped, tries again by itself, and switches to another way of downloading when one keeps failing. You can minimize or close the window, or restart the computer: it carries on and installs when the download is done. If it has to wait, the red bar says why and when it goes on. The phone does the same, and goes on by itself when you open the app again.
- **Your Claude search task is always up to date, with nothing to paste.** Every search Job Assistant starts now carries the task's current instructions. With your run-now key there is nothing to update in Claude any more, and no banner asks for it.
- **ChatGPT keeps itself up to date (Windows).** When a version of Job Assistant needs a newer ChatGPT program, it is downloaded and installed by itself in the background, and your proposals keep working meanwhile.

Files: Job-Assistant-1.16.1.apk (Android), Job-Assistant-Setup-1.16.1.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.16.1)

## 1.16.0 (4 Dec 2026)

## Job Assistant 1.16.0 (Windows and Android)

- **Notices show once and close themselves.** A notice (a search problem, Checks are paused, jobs moved to Submitted proposals) has an X in its corner and goes 30 seconds after you saw it; it doesn't come back. Setup banners stay until the setup is done.
- **The update of your search task in Claude is checked.** After Update in Claude, Job Assistant waits for the task itself to confirm it has the new instructions (Claude's note, or your next search) and asks again if the update didn't take. Update your task once now: it brings the client details with every job.
- **Client details come with the search.** Spend (also $0), payment verification, rating, proposals and interviews show as soon as a job appears, with no extra Upwork requests.
- **No more jobs that aren't development work.** Customer support, social media, business development and similar jobs aren't added at all, and the Hidden list is gone. Jobs that might be development work are still added, so no good project is skipped.
- **Integration and backend jobs get proposals without links**, with a clear plan of the work and an offer to walk the client through it on a call.
- **Windows:** dropdowns in the app's own style, and the job page header lined up like on Upwork. Both apps write each country one way ("United States", not "USA").

Files: Job-Assistant-1.16.0.apk (Android), Job-Assistant-Setup-1.16.0.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.16.0)

## 1.15.3 (4 Dec 2026)

## Job Assistant 1.15.3 (Windows and Android)

- **A failed search no longer makes you wait.** If a search ends with an error, you can search again after 15 seconds, with either ChatGPT or Claude.
- **Windows switches to Claude by itself when ChatGPT can't start** (for example when ChatGPT's usage limit is reached), as the phone already does. You can turn this off in Settings.
- **Searches are 2 minutes apart instead of 15.** Upwork's limits stay respected: a search starts only while it fits in Upwork's hourly and daily limits, and a search still running in Claude isn't started twice.

Files: Job-Assistant-1.15.3.apk (Android), Job-Assistant-Setup-1.15.3.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.15.3)

## 1.15.2 (3 Dec 2026)

## Job Assistant 1.15.2 (Windows and Android)

- **Proposals no longer fail because of short ChatGPT hiccups.** When ChatGPT can't start or loses its connection for a moment, Job Assistant tries again by itself.
- **Proposals no longer fail because of links.** If fewer than four matching links are found, Job Assistant searches once more, then writes the proposals with the links it found.
- **Searches no longer stop when ChatGPT skips a request.** ChatGPT is asked again, so the search finishes.
- **Phone:** the Filters button next to the search is now just the icon.

Files: Job-Assistant-1.15.2.apk (Android), Job-Assistant-Setup-1.15.2.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.15.2)

## 1.15.1 (3 Dec 2026)

## Job Assistant 1.15.1 (Windows and Android)

- **ChatGPT is now the default search provider.** Search now uses ChatGPT first. If ChatGPT can't start (for example, it isn't connected to Upwork yet), Claude takes over by itself.
- **You can change it any time.** On Windows: Settings, Search providers. On the phone: Settings, Search provider. Your choice stays after updates.
- **Fixed on Windows:** quitting the app (for example right after opening it, or during an update) could show an error box and keep the app from closing.

Files: Job-Assistant-1.15.1.apk (Android), Job-Assistant-Setup-1.15.1.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.15.1)

## 1.15.0 (3 Dec 2026)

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

Files: Job-Assistant-1.15.0.apk (Android), Job-Assistant-Setup-1.15.0.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.15.0)

## 1.14.2 (2 Dec 2026)

## Job Assistant 1.14.2 (Windows)

- **The job page shows the client's full history again when Claude is your search provider.** On Windows a job page could say "The client's full history loads here when Upwork is connected for ChatGPT in Settings" and show details from hours earlier, even though Upwork was connected for ChatGPT. The app now checks that connection when it starts (when Upwork was connected for ChatGPT on this PC), and a job page you open before the check finishes says "Checking the Upwork connection…" and loads as soon as the check is done.
- Phones stay on 1.14.1 (nothing changed for them).

Files: Job-Assistant-Setup-1.14.2.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.14.2)

## 1.14.1 (2 Dec 2026)

## Job Assistant 1.14.1

### Full job details right away, everywhere
- **A job you open during a search** is read by that search next, between its own requests (a few seconds), instead of "Wait for the current search to finish". On the phone, Refresh on a job page works during a search too.
- **Jobs from Claude's searches** (Search now with Claude) get their full job page read as soon as they arrive: the newest 6 of each search, one at a time, within Upwork's limits. Your PC reads them when Upwork is connected for ChatGPT on it; your phone reads them only when no such PC is around. Jobs from Upwork's alert emails are not read this way, and nothing is read on a timer.
- **A job page read on your PC shows on your phone, and the other way round**, so the other device has the client's details at once and does not read them again.
- A ChatGPT search you start while those pages are being read goes first.
- If Upwork pauses job pages for a minute, the remaining ones load when you open them.

Files: Job-Assistant-1.14.1.apk (Android), Job-Assistant-Setup-1.14.1.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.14.1)

## 1.14.0 (2 Dec 2026)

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

Files: Job-Assistant-1.14.0.apk (Android), Job-Assistant-Setup-1.14.0.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.14.0)

## 1.13.0 (2 Dec 2026)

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

Files: Job-Assistant-1.13.0.apk (Android), Job-Assistant-Setup-1.13.0.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.13.0)

## 1.12.2 (30 Nov 2026)

The Claude row in Settings, Connected accounts now shows an email: the Gmail connected in your Claude account, where your search task leaves its reports (Claude does not tell other apps its own login). Includes 1.12.1: keywords can be Upwork skills (iOS Development and Android App Development replace landing page and wordpress), and up to 30 keywords can be active.

Files: Job-Assistant-1.12.2.apk (Android), Job-Assistant-Setup-1.12.2.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.12.2)

## 1.12.1 (30 Nov 2026)

Keywords can now be Upwork skills: a skill keyword finds the jobs that carry that Upwork skill, whatever their title says. The Upwork skills iOS Development and Android App Development replace landing page and wordpress, also in the list you have now. Up to 30 keywords can be active (was 20).

Files: Job-Assistant-1.12.1.apk (Android), Job-Assistant-Setup-1.12.1.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.12.1)

## 1.12.0 (30 Nov 2026)

Send on Upwork now copies the option you picked and opens the job on Upwork: paste it as the cover letter, set your price and submit (the separate Open on Upwork button is gone). Settings has two tabs on both apps, General and Connections. Connections lists each connected account (Gmail, Claude, ChatGPT) with its address and a Disconnect button; Reset, in General, deletes all of Job Assistant's data on that device and starts the setup again.

Files: Job-Assistant-1.12.0.apk (Android), Job-Assistant-Setup-1.12.0.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.12.0)

## 1.11.1 (30 Nov 2026)

On the phone, updates keep downloading with the screen locked or another app open, go on where they stopped, and Android's install screen opens when you come back. Update your search task in Claude is asked once for your PC and phone, with It's already updated for a task you already updated. Hourly jobs shorter than a month are sent. Sign in with Google on the phone works when Google leaves the address out, and the ChatGPT step explains why Job Assistant ChatGPT is needed next to OpenAI's ChatGPT app.

Files: Job-Assistant-1.11.1.apk (Android), Job-Assistant-Setup-1.11.1.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.11.1)

## 1.11.0 (29 Nov 2026)

Search now shows jobs while the search runs, every search covers the last 2 hours (no more missed jobs), and a failed search can be started again after 15 seconds. Pairing a phone with the QR code works, and the phone's setup offers Sign in with Google. Jobs are listed newest posted first. A ChatGPT usage limit is now shown as such. On Windows, Send on Upwork opens the job on Upwork in Chrome for Claude in Chrome to fill in, and you submit it yourself.

Files: Job-Assistant-1.11.0.apk (Android), Job-Assistant-Setup-1.11.0.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.11.0)

## 1.10.0 (29 Nov 2026)

ChatGPT now writes every proposal on the PC and the phone (the phone gets the Job Assistant ChatGPT helper app). Telegram is removed. The PC and the phone each work on their own and stay in step through Gmail.

Files: Job-Assistant-1.10.0.apk (Android), Job-Assistant-Setup-1.10.0.exe (Windows), JobAssistant-ChatGPT-0.172.0.apk (ChatGPT helper for Android) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.10.0)

## 1.9.15 (28 Nov 2026)

Settings shows which account Codex is signed in with for your proposal profile (email and ChatGPT plan). Windows only; phones stay on 1.9.14.

Files: Job-Assistant-Setup-1.9.15.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.15)

## 1.9.14 (28 Nov 2026)

A job you apply to (Upwork lists the proposal as submitted) leaves Jobs and shows in Submitted proposals; drafts that were never submitted stay. Links inside the proposal options are clickable and open in the browser.

Files: Job-Assistant-1.9.14.apk (Android), Job-Assistant-Setup-1.9.14.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.14)

## 1.9.13 (28 Nov 2026)

Send on Upwork is back under every proposal option (job links rebuilt from the job id when a search left them empty). New Proposals ready notification on PC and phone: click it to open the job with its options. New draft is now Regenerate.

Files: Job-Assistant-1.9.13.apk (Android), Job-Assistant-Setup-1.9.13.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.13)

## 1.9.12 (27 Nov 2026)

Create the task in Claude: one click copies the search task's instructions and opens the claude.ai website; create it there with an API trigger and copy the Fire URL and the token, and Job Assistant takes both from the clipboard (only a task made on the website gets a run-now key).

Update in Claude: Claude lets only the website change a task made there, so with a run-now key the button copies the new instructions and opens your task's page: Edit, paste over the instructions, Save. Same task, same key. Without a key the chat update stays.

The search task finds your Upwork account itself on its first run.

Windows: Job-Assistant-Setup-1.9.12.exe · Android: Job-Assistant-1.9.12.apk

Files: Job-Assistant-1.9.12.apk (Android), Job-Assistant-Setup-1.9.12.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.12)

## 1.9.11 (27 Nov 2026)

Only jobs from the last 2 hours: a job Upwork features again comes back with a Featured badge, like on Upwork.

Update in Claude is one click: it changes your search task in place (its run-now key keeps working) and asks nothing; no task but the old unused ones is ever deleted.

Stop on the Engine page stops everything on every device (PC, phone and the cloud task) until you press Start.

Gmail: Sign in with Google (no app password needed). The run-now key is taken from the clipboard after Make the key in Claude.

Windows: Job-Assistant-Setup-1.9.11.exe · Android: Job-Assistant-1.9.11.apk

Files: Job-Assistant-1.9.11.apk (Android), Job-Assistant-Setup-1.9.11.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.11)

## 1.9.10 (26 Nov 2026)

Setup, Update in Claude and Repair in Claude now always run on Claude Opus 5.5 (whatever your default model is), and your search task is set to Opus 5.5. Send on Upwork and Open Claude also start on Opus 5.5. Everyone sees Update in Claude once.

Windows: Job-Assistant-Setup-1.9.10.exe. Android: Job-Assistant-1.9.10.apk.

Files: Job-Assistant-1.9.10.apk (Android), Job-Assistant-Setup-1.9.10.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.10)

## 1.9.9 (26 Nov 2026)

No more hourly check: Upwork is searched only when you tap Search now, and with a run-now key it starts at once (without one, the task opens in Claude for Run now). Old timer tasks are removed by Set up Claude. The app also checks for updates as soon as its window opens.

Windows: Job-Assistant-Setup-1.9.9.exe. Android: Job-Assistant-1.9.9.apk.

Files: Job-Assistant-1.9.9.apk (Android), Job-Assistant-Setup-1.9.9.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.9)

## 1.9.8 (26 Nov 2026)

Jobs that need another language than English (for example "native Swiss German speaker") and jobs meant for one freelancer the client already talked to ("Hi, as discussed...") are no longer shown; a project in or for another language, or a language that is only a plus, still is. Setup and Update in Claude open the Claude desktop app (or the Claude app on the phone); without it, its download page. Even spacing in the job facts row.

Files: Job-Assistant-1.9.8.apk (Android), Job-Assistant-Setup-1.9.8.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.8)

## 1.9.7 (26 Nov 2026)

Writing is back on Claude Opus 5.5 (one model for everything, as before). "Update in Claude" for the hourly check is now one click: it no longer asks Claude for folder access, which Claude could refuse; it only updates the task, which already has its folder.

Files: Job-Assistant-1.9.7.apk (Android), Job-Assistant-Setup-1.9.7.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.7)

## 1.9.6 (26 Nov 2026)

Proposals and answers are now written with Claude Opus 4.8; link research and link checks keep Claude Opus 5.5. Settings shows both. Same API key, nothing to set up again.

Files: Job-Assistant-1.9.6.apk (Android), Job-Assistant-Setup-1.9.6.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.6)

## 1.9.5 (26 Nov 2026)

"Update in Claude" and "Repair in Claude" now do the work for you: they open the Claude desktop app (or the browser if it is not installed), paste the setup there and send it, the same as Finish in Claude. The hourly check update opens the Claude desktop app on this PC.

Files: Job-Assistant-Setup-1.9.5.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.5)

## 1.9.4 (26 Nov 2026)

Makes sure everyone has the right scheduled tasks in Claude. The setup now creates or repairs each task one at a time (asking you to click Schedule), turns paused ones on, deletes only copies, and checks both are there. Everyone sees "Update your search tasks in Claude" once. The health banners now have Open my tasks and Repair in Claude.

Files: Job-Assistant-1.9.4.apk (Android), Job-Assistant-Setup-1.9.4.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.4)

## 1.9.3 (26 Nov 2026)

Fixes updating on PCs where Windows refused to start the downloaded installer ("spawn UNKNOWN"): the app now tries again from another folder and through Windows itself, keeps the checked download for Try again, and if Windows Security still blocks it, says so and offers Show the installer and Open download page.

Files: Job-Assistant-Setup-1.9.3.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.3)

## 1.9.2 (25 Nov 2026)

Fixes the Claude setup on new computers and phones. Finish in Claude now sends the setup into a new Claude chat by itself (Windows) or opens the Claude app with it ready (Android); Claude removes duplicate tasks from earlier setups; the app takes Claude's JA-SETUP line or its Gmail draft, even before Telegram is set up; a setup done on the phone reaches the PC too.

Files: Job-Assistant-1.9.2.apk (Android), Job-Assistant-Setup-1.9.2.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.2)

## 1.9.1 (24 Nov 2026)

Already set-up users are never asked to set up again; Update in Claude refreshes your existing Claude tasks in place after updates. Connect Upwork button in setup. Jobs look like Upwork tiles with Read more, Open on Upwork and Apply at the bottom right. No team member list: your profile is your sign-in name.

Files: Job-Assistant-1.9.1.apk (Android), Job-Assistant-Setup-1.9.1.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.1)

## 1.9.0 (24 Nov 2026)

3-step setup on Windows and Android (Gmail, Telegram, Claude and Upwork) that stays done after updates. Jobs leave the apps after 2 days. Android Generate pop-up has tabs with + and x and keeps writing in the notifications; Windows shows a Proposals ready pop-up.

Files: Job-Assistant-1.9.0.apk (Android), Job-Assistant-Setup-1.9.0.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.9.0)

## 1.8.5 (24 Nov 2026)

Send on Upwork now sits only under the draft options, and a finished draft shows under the job by itself. The matching-links list shows only the links the options use.

Files: Job-Assistant-1.8.5.apk (Android), Job-Assistant-Setup-1.8.5.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.8.5)

## 1.8.4 (24 Nov 2026)

Job Assistant 1.8.4 for Windows and Android.

- The number next to Jobs now shows only new jobs you have not seen yet, like a notification badge. It disappears once you open Jobs.
- Send on Upwork: finished drafts have a Send on Upwork button (job card, open draft, F1 window on Windows, job page and Generate pop-up on Android). Claude opens with the option you picked, the bid and the screening answers, prepares the proposal with the Upwork connector and shows Upwork's preview. You confirm there to submit.
- Includes everything from 1.8.3 (updates close the app by themselves, Quit button, Claude API drafts, spinner, volume-down F1, catch-up searches).

Windows: run Job-Assistant-Setup-1.8.4.exe. Android: open Job-Assistant-1.8.4.apk.

Files: Job-Assistant-1.8.4.apk (Android), Job-Assistant-Setup-1.8.4.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.8.4)

## 1.8.3 (24 Nov 2026)

Job Assistant 1.8.3 for Windows and Android.

- Updates never get stuck on "Job Assistant cannot be closed": Setup closes the app by itself and replaces the program directly.
- Quit Job Assistant button in Settings, Account. The listener never outlives the app.
- Drafts use the Claude API by default (Codex optional).
- Draft proposal shows a spinner while it writes, on Windows and the phone.
- Start manual search replaces the F1 window button. F1 still opens the pop-up for selected text.
- Laptops whose F1 is volume-down: Settings, General, "My F1 key is the volume-down key".
- Searches send everything posted since the last search (1 hour to 1 day), so gaps no longer lose jobs. The cloud search returns up to 180 jobs.
- Phone: design fixes on every page.

Windows: run Job-Assistant-Setup-1.8.3.exe. Android: open Job-Assistant-1.8.3.apk.

Files: Job-Assistant-1.8.3.apk (Android), Job-Assistant-Setup-1.8.3.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.8.3)

## 1.8.1 (23 Nov 2026)

Sign in by typing your name. Updates now come from the team's GitHub releases on Windows and Android.

Files: Job-Assistant-1.8.1.apk (Android), Job-Assistant-Setup-1.8.1.exe (Windows) · [release page](https://github.com/web3presale-cyber/job-assistant-releases/releases/tag/v1.8.1)
