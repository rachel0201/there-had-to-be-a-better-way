<sub>[**There Had to Be a Better Way**](../) · a series on turning manual routines into AI workflows</sub>

# Vitals: from a manual training loop to a cloud AI coach

**Role:** sole designer and developer · **Status:** daily loop live since 22 December 2026; first regular weekly run on 27 December · **Stack:** Swift (SwiftUI, HealthKit, WorkoutKit), TypeScript / Node.js, GitHub REST API, Claude Code cloud routines

I train for marathons on a structured plan with an AI coach (Claude). This is the story of how I turned a loop that ran entirely through my hands into one where the phone, a script and the model do the busywork, and I keep only the decisions.

> The repository is private because it holds personal health data. This page covers the workflow and decisions only.

## 1. How I used to do it

<img src="vitals-before.svg" alt="Before: build workouts by hand in the Workout app, run with Apple Watch, screenshot the results, have AI in VS Code read the screenshots and write the log, and after the long run ask AI for a weekly review and next week's sessions, then rebuild them by hand. Pain points: unsaved edits and wrong setups found mid-run, near-identical screenshots that are easy to misread, 30+ minutes every time." width="100%">

- **Building workouts:** every interval session was created by hand as a custom workout in Apple's Workout app: the pace for each segment, how many repeats, how they repeat.
- **After each run:** I took screenshots of the run data, then had an AI in VS Code read them, write the training log and give feedback.
- **Each week:** after the long run I asked the AI for an overall analysis and next week's sessions, then built those sessions by hand again.

## 2. Where it hurt

- **Building workouts by hand was the worst part, and the most error-prone.** Sometimes an edit didn't save and I had to start again. More than once I was already running when I found the workout was set up wrong.
- **Screenshots were tedious and risky.** Every screen looked almost the same except for a few numbers, so it was easy to get one wrong. The data was also less accurate and less detailed than what the watch actually records.
- **It took time.** Each round took at least 30 minutes, depending on how many questions I had.

## 3. How I changed it

I built Vitals around two loops. The first version (November 2026) replaced screenshots with a native iOS app that exports full HealthKit data, plus sync scripts on a home computer. The current version (December 2026) moves everything to GitHub and a Claude Code cloud routine, so it all starts from the phone.

**After every run: one tap, then a written analysis.**

<img src="vitals-daily.svg" alt="Daily loop: HealthKit to the VitalsSync app, which uploads JSON to a private GitHub repo and triggers a Claude Code cloud routine; a deterministic sync script processes the data, Claude writes the analysis, both are committed, and the app polls and shows the analysis." width="100%">

1. The VitalsSync app reads HealthKit directly, including what screenshots never showed: GPS route, per-second heart rate and running dynamics. Before uploading I note effort, how my body felt and which shoes I wore.
2. It uploads the data to a private repo through the GitHub API and fires a Claude Code cloud routine. The trigger carries only the mode and file names, never health data.
3. A deterministic TypeScript script computes per-km splits and slices each session into its planned steps. Only then does the model write the analysis, from computed numbers rather than images.
4. The app polls the repo and shows the analysis when it lands.

**Every week: the coach proposes, I decide.**

<img src="vitals-weekly.svg" alt="Weekly loop: the app asks Claude for a weekly review and next week's plan, pushed to a weekly-plan branch; I review it in the app and either send changes back (revise mode) or confirm, which merges it into main and schedules workouts on the Apple Watch via WorkoutKit." width="100%">

The routine writes the weekly review and next week's plan, in Markdown for me and in JSON for the watch, and checks the schedule before pushing it to a separate `weekly-plan` branch. In the app I either ask for changes, which runs the routine again in "revise" mode, or confirm. Confirming merges the plan into `main` and schedules the workouts on the watch through WorkoutKit, so no session is typed in by hand any more.

### Key decisions and trade-offs

| Decision | Why | Cost I accepted |
| --- | --- | --- |
| **Native iOS app** instead of an export app | Only the HealthKit API exposes route, per-second HR and running dynamics, and the same app can write workouts to the watch with WorkoutKit | Swift work; free Apple ID signing expires every 7 days |
| **Scripts own the data, the model writes on top** | Splits and step slicing must be repeatable and checkable. The model reads computed numbers and writes the analysis and plan; it never produces the data | Two layers to maintain |
| **Plan changes need my confirmation** | The model proposes on a branch; only my tap in the app merges it and schedules the watch | A plan can wait on me |
| **Minimal trigger, strict input rules** | The routine accepts only `mode` and file names (letters, digits, `-`, `_`, `.`) and ignores any other text, so a crafted payload can't steer it | Less flexible triggers |
| **Tokens in the iOS Keychain, scoped to one repo** | A fine-grained GitHub token limited to this repository, contents only; nothing in code or the repo | Set up once by hand in the app |
| **Merge a branch instead of opening PRs** | The token needs only contents permission, not pull-request permission | The proposal branch is rebuilt each week |
| **Missing data is marked, never filled in** | The template says "no data" when a number can't be computed; my own notes outrank the model's inferences | Some analyses show gaps |
| **Use the Claude subscription's cloud routines** instead of an API key | No extra cost and no server to run | The feature is a research preview |

## 4. Results

- **No more hand-built workouts:** sessions reach the watch through WorkoutKit from the same plan file the coach writes.
- **No more screenshots:** the analysis is built from full HealthKit data, and numbers come from a script, not from reading images.
- **The daily loop** has run on real sessions since 22 December 2026.
- **The weekly loop** has run in testing; its first regular weekly run is on 27 December 2026.
- **Failures are visible:** the routine's error log caught a race in testing (a change request sent 9 seconds after I had already confirmed the plan) and recorded it instead of dropping it silently.
- **Real-device testing** of the first version found two bugs that simulated data missed (missing fields arriving as `undefined`, not `null`; one export archived 22 times, 1.6 GB). Both were fixed.

## What I'd do next

- Unit tests and CI for the parsing and step-slicing scripts.
- Move the smart-scale import, which still uses the v1 path, onto the GitHub route, and retire the home-computer job.
- Notify me automatically when a run is saved, if background delivery works with free signing.
