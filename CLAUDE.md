# Feel Good Inc. FM: read this first

Rim's radio, built from Pale Blue Dot Radio.

- **`docs/SPEC.md` is what this radio must be.** Read it first. Where it disagrees with `docs/BLUEPRINT.md`, SPEC wins.
- `docs/BLUEPRINT.md` describes the architecture, features and rules inherited from Pale Blue Dot.
- This repo, `Yisyphus/feel-good-inc-fm`, is the only source of truth. Work on `main`.
- The website is Firebase Hosting, `https://rim-fm.web.app/` (Firebase project `rim-fm`), deployed from `main`.
- The Windows app is Microsoft Edge in app mode (launcher `tools/release/Feel Good Inc FM.vbs`) plus the helper
  (`server.js`, Node renamed FeelGoodHelper.exe), like Pale Blue Dot. Voices are Edge's natural ones (Luna = Ava Multilingual,
  Joe = Andrew Multilingual). The helper's watcher keeps it playing when minimized (minimize = hide). It updates itself
  from that address (`cloud.json` `appUrl`); a new launcher or installer needs a new release (`tools/release/VERSION`,
  then run the `Release` workflow). The installer checks the PC first (`tools/release/check-pc.ps1`).

## Rules that matter
- Never mention an uncle or the giver; nothing existential; clean versions only; advice offered, never ordered.
  One exception, the owner's choice (16 November 2026): the playlists "Uncle's Favorites" and "Father's Favorites"
  (`R.giftLists` in content.js) may be named, and Luna says a short line when one starts (`R.giftListLines`). The owner
  sends their songs here; add them as 'Artist|Title|YouTube id'.
- Library and playlist edits from different devices are **merged**, never replaced (`mergeLib`).
- Everything Luna and Joe say lives in the `content*.js` files, not in `app.js`.
- Run `python3 tools/publish.py` before every commit.
- Never reuse the Pale Blue Dot Firebase project or its data.

## Cloud saving without an account
- Every device signs in to Firebase by itself, anonymously, and saves into `radios/<radio code>/radio/...` (cloud.js).
  The code (four words and three digits) lives in the browser, in the helper's `data/radio-code.txt`, and on the
  report page (one link per code: open it on a new device to bring that radio back). Settings > Saved in the cloud >
  Radio code shows it and takes another one. A Google sign-in still uses `users/<uid>/radio/...`.
- A fresh start (R.freshStart) also gives a new code. Anonymous sign-in is switched on by the deploy (deploy.yml).

## Usage report and fresh start
- The radio logs one small line per listening session in Firestore `usage/` (day, start, minutes, website/app, device id,
  radio code) and, since 25 November 2026 at the owner's request, the songs of that session (`played`: time, name, kind,
  seconds listened). Only the owner's Google account can read it (`firestore.rules`); report.html shows the songs.
- The owner reads it at `rim-fm.web.app/report.html`. When the owner asks for a report here, run the
  `Usage report` workflow (`usage-report.yml`, it only runs while the repo is private) and read its job log. While the
  repo is public, send the owner to report.html instead.
- "Refresh it" / "fresh start" (after the owner's testing, before Rim gets it): bump `R.freshStart` in `content.js`
  (fresh-1 → fresh-2…), publish, push. Every device then forgets its local state once (tour, mission, local library).
  Never bump it once Rim is using the radio.
- The installer (inside a zip: the free Firebase plan refuses .exe files) downloads from `rim-fm.web.app/download/` (the deploy copies the latest release there), so it works
  for everyone while the repo is private.
