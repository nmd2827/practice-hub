# Practice Hub — instructions for AI coding agents

This repo is the KHS Practice Hub, a single-file web app used by band students
at John F. Kennedy High School (Waterbury, CT). It is served live to students
via GitHub Pages from the `main` branch:
https://nmd2827.github.io/practice-hub/ (student link: https://is.gd/khs_practice_hub)

## Hard rules

1. **Never push directly to `main`.** Always work on a branch and open a pull
   request. `main` is the live student site; a broken or oversized file goes
   live for students immediately. The owner (Nick Drabik) or his assistant
   Rocky reviews, minifies, verifies, and merges.
2. **25 MB ceiling.** The published `index.html` must stay under 25 MB
   (GitHub upload cap). It is currently close to that limit because it embeds
   MusicXML scores for 150+ pieces. Do not add large embedded assets, audio
   files, images as base64, or new libraries without checking the size impact.
   Prefer loading sounds/data on demand from a CDN over embedding.
3. **Do not hand-edit the embedded MusicXML piece data** (the large JSON/XML
   blobs). Pieces are added through a separate verified pipeline. If a task
   seems to require changing piece data, stop and say so in the PR instead.
4. **Teacher tab security:** the Teacher tab is behind a teacher-key login.
   The key is never stored in the browser, never in this repo, and recordings
   go to the teacher's Drive through an Apps Script web app. Do not weaken,
   bypass, or "simplify" this. Never commit any key, token, or password.
5. **Student recording flow must keep working:** record, submit, teacher
   playback and feedback. Any change touching audio, the transport, or the
   submit path must preserve these.
6. **No build step.** The app is one self-contained HTML file with inline
   CSS/JS. Keep it that way — no bundlers, no frameworks, no npm.

## What the app does

- Students pick their class/instrument and a piece; the score renders from
  embedded MusicXML with playback (per-part sounds, swing support, count-in
  at the starting measure's tempo, speed slider, loop).
- Tools: Note Trainer, Instrument Note Trainer, Rhythm Rockers, sight-reading
  generator (concert Bb/C/Eb/F only), Jazz Improv tab (chord changes
  transposed per instrument + real backing-track links).
- Students record themselves and submit; the teacher reviews in the
  Teacher tab and sends feedback.

## Working style

- Small, focused PRs. Describe what changed, why, and how you tested it.
- Match the existing code style; vanilla JS, no new dependencies.
- Mobile first: students mostly use phones. Touch targets at least 44px.
- If unsure whether a change is safe for the live site, say so in the PR
  description rather than guessing.
