# Google Calendar emulator evaluation

Date: 29 December 2026
Author: khushalkumar
App: Google Calendar for Android, package `com.google.android.calendar`
Skill evaluated: `skills-unverified/google-calendar/SKILL.md` as present on main at the time of this evaluation. This file adds evaluation proof only. It does not duplicate or replace the skill.

## Environment

- GitHub Actions ubuntu runner
- Android emulator, API 34, google_apis x86_64 image
- Pixel 6 device profile
- No Google account signed in on the emulator
- Lusor installed from npm as `lusor-ai` in CI
- Emulator only. No real phone verification is claimed.

## Proof

Successful CI run, 6m 26s:
https://github.com/khushalkumar/tasklane-demo/actions/runs/52558803938

Job:
https://github.com/khushalkumar/tasklane-demo/actions/runs/52558803938/job/162620234458

Evaluation script:
https://github.com/khushalkumar/tasklane-demo/blob/lusor-emulator-eval/tests/test_lusor_eval.py

An output surfacing rerun, 6m 13s, was also run with an intentional failure to surface logs:
https://github.com/khushalkumar/tasklane-demo/actions/runs/52560979116/job/162627827574

Detailed stdout lives in the linked Actions logs. It is not reproduced here, and no per task pass claim is made beyond successful completion of the CI harness in the proof run.

## Tasks run in CI

1. `lusor-ai devices`
2. `lusor-ai scrape app://settings --formats markdown`
3. `lusor-ai scrape app://com.google.android.calendar --formats markdown`
4. `lusor-ai interact app://com.google.android.calendar --direct state`
5. Open the event editor with an Android ACTION_INSERT fixture intent through adb, scrape the editor, press Back, then scrape again.

## What this does and does not establish

Established, within the emulator limits above:

- The Lusor CLI can discover the emulator device in CI.
- Settings and Google Calendar screens can be scraped to markdown in this environment.
- An interact state read against Google Calendar can be issued in this environment.
- The ACTION_INSERT fixture editor path can be opened, scraped, exited with Back, and scraped again, with no event saved.

Not established:

- Real phone behaviour. Maintainer real phone verification is still required before any promotion to the verified catalog.
- Signed in Google Calendar behaviour, sync coverage, or remote availability. No account was signed in, so availability conclusions from this run would be local only at best.
- Save, edit, delete, invite, or recurring occurrence behaviour. No event was saved, no guests were invited, and no credentials were entered.
- Per task latency or step counts beyond the total CI run durations linked above.

## Evidence checks that matter for this skill

The existing skill already encodes the right guardrails, and this evaluation was run to respect them:

- A tap is not an outcome. Editor opening, editor closing, and a saved event are three different states, and each needs a fresh screen read to prove.
- Month view counts do not prove busy intervals or complete coverage.
- A local or sync off view cannot establish remote availability.
- Save at most once, and only after rereading the covered scope and checking for duplicates. Never retry Save blindly.
- Stop at sign in. Do not enter credentials or bypass account controls.

## Before and after

Before: the unverified Google Calendar skill existed with no emulator proof attached.
After: the same skill, plus this reproducible CI emulator evaluation and linked logs. The skill text itself is unchanged in this change.

## Privacy

No account, no credentials, no personal calendar data, and no event saved. Fixture data only.
