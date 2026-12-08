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

## Open questions (ask David, do not guess)
- Visual style: five candidates for scene 1 are in the repo for a team vote (see below). Do not build the other scenes until one is picked.
- Time limit: the assignment sheet says a 4-minute skit; a teammate's plan assumes about 6 minutes. Confirm before timing cues.
- The assignment requires four categories (case studies, entrepreneurs, selective readings, market surveys). Market surveys has no clear beat in the script yet.
- Cast list: roles are not assigned.

## What is in the repo now
- `index.html`: style picker. Each card opens one version of scene 1 in an iframe.
- `real.html` (A, real NASA footage + meme captions), `retro.html` (B, 1960s airline poster), `pixel.html` (C, arcade game), `hud.html` (D, cockpit display), `toon.html` (E, cartoon). Each is a self-contained page: inline CSS and JS, synthesized sound effects via Web Audio, the same cue order.
- `assets/video/`: `descent.mp4`, `hold.mp4`, `cheer.mp4`, cut from NASA's public-domain "Perseverance Rover's Descent and Touchdown on Mars" video. Used by `real.html`.
- `thumbs/`: picker thumbnails.
- `docs/script.md`: the full script. Source of truth for content and order.

## Scene 1 cue order (same in every style)
click to start → standby → approach (Mission Control voice, altitude runs down, holds at 300 ft until cued) → touchdown (or X for rough landing) → Rule #1 → TV smash → blackout → lights back.

Keys: `→` / space / click next, `←` back, `X` rough landing, `B` blackout, `H` operator panel with a 4:00 timer, `T` start or pause timer, `R` reset, `F` fullscreen.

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
- Split by scene so two people never edit the same file. When the style is picked, each scene becomes its own file.
- Check a change by opening the page in a browser and stepping through every cue. A headless Playwright run with screenshots is fine; sound has to be checked by a person on the show laptop.
- Reply to David in Chinese. Page text, code and commit messages are in English.
