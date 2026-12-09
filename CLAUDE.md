# CLAUDE.md

This repo is the projected **show screen** for a live class skit, "The Universe of Len Green" (Babson, Len Green's final exam, in class on 2026-12-09). Two people work here, each with their own Claude Code. Read `docs/script.md` before changing anything.

## What the screen is
A web page shown full screen behind the performers. One operator advances it with the keyboard, in time with the actors. The actors carry the comedy; the screen sets the scene, reacts, or lands a punchline.

## Rules that are already decided
- The screen follows the actors. Every state change is a manual cue (one key press). No timers the actors have to chase.
- Never print spoken dialogue word for word, and never print profanity or the live-only lines marked in the script. For "Law #2" the screen goes fully black (the room lights are off and a flashlight does the work).
- Must run offline by double-clicking the HTML file: no CDN, no YouTube, no network at showtime. Google Fonts links are allowed only with a system-font fallback that still looks right.
- A missing asset shows a labeled placeholder, never a broken element or an error.
- Room is bright, projector is mediocre, back row is about 12 m away: big type, high contrast, few words per screen.
- Scene 1 has a real toy helicopter flying in the room. The screen is its environment; touchdown is a cue pressed when the helicopter actually lands, with an alternate "rough landing" cue (key X).
- Faces (Len, the team, CEOs) are left blank until photos are supplied in `assets/img/`.
- No full-screen flashes faster than 3 per second.

## Decided
- Style A (real NASA footage, live-TV graphics, phone notifications, meme captions). No drawn illustrations: they read as AI.
- Time limit is 4:00 (`LIMIT` at the top of the script in `index.html`). The timer starts on the approach cue and stops on "Thank you, Len".
- Market surveys beat: the "In-Flight Survey" notification in scene 2.

## Open questions (ask David, do not guess)
- Cast list: roles are not assigned.
- Number of balloons on the pre-show board (`ASTEROIDS` in `index.html`, currently 6).

## What is in the repo now
- `index.html`: **the whole show**, one self-contained page (inline CSS and JS, Web Audio sound effects). The `CUES` array is the cue sheet: each cue describes the complete screen (background, board, notifications, captions), so going back or jumping always lands cleanly. `docs/cues.md` is the same sheet as a table for humans; regenerate it when cues change.
- `assets/video/`: NASA public-domain clips. `descent`, `hold`, `cheer` (Perseverance landing video), `asteroid` (DART recap), `cruise` (Orion first imagery of Earth), `titan-approach`, `titan-surface` (Goddard "A Titan Discovery"), `earth` (Goddard "Earth from Orbit 2019").
- `styles/`: the five scene-1 style demos from the team vote, kept for reference. Not used in the show.
- `docs/script.md`: the full script. Source of truth for content and order.

## How the page is built
- Screen pieces: split-flap board (`board`), phone notifications (`notes`, defined once in `N`), meme caption (`meme`/`sub`), lower third (`l3`), top-right readout (`tel`), breaking-news bar (`news`), boarding pass (`pass`), colour bars (`bars`), full black (`black`).
- Team media plays from the `SLOT` table. If a file is missing the screen shows a labelled placeholder with the filename.
- Mission Control lines use `assets/voice/*.mp3` if present, otherwise the browser voice.

Keys: `→` / space / click next, `←` / right-click back, `[` `]` jump a scene, `L` laser (pre-show), `X` rough landing, `B` blackout, `V` replay voice, `H` operator panel with timer, `T` start or pause timer, `R` reset, `F` fullscreen.

## Assets the team still has to supply
Exact filenames, so pages can load them by name:
- `assets/video/schlesinger-remix.mp4`: the 10 s Schlesinger clip chopped over a beat, dropping into Old Town Road
- `assets/video/lgrac-montage.mp4`: 12 s
- `assets/video/cabletron.mp4`: YouTube AAqNePIChlQ, pre-clipped from 3:38 for 7 s
- `assets/img/boyfriend.jpg`, `assets/img/len.jpg` (front-facing)
- optional: `assets/audio/soft.mp3` (Earth scene), `assets/voice/asteroid.mp3`, `landing.mp3`, `home.mp3` (real Mission Control voice; pages fall back to browser speech synthesis)
Keep each file under 50 MB.

## Working together
- Work on a branch, open a pull request into `main`, the other person merges. Do not push straight to `main` once both people are active.
- `index.html` is one file: say which scene you are changing before you start, keep each pull request to one scene, and merge quickly so the other person can pull.
- Check a change by opening the page in a browser and stepping through every cue. A headless Playwright run with screenshots is fine; sound has to be checked by a person on the show laptop.
- Reply to David in Chinese. Page text, code and commit messages are in English.
