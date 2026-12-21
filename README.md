# Foundational Strength Protocol — Daily Practice

One page per day (Monday–Sunday) for **Phase 1 of a zero-hardware strength protocol**:
each exercise shows its prescription, one or two form cues and several reference
animations (different angles and sources), with a done-tick and hold timers.
Works on phone, tablet and TV browsers.

**Live:** https://stefanocendron.github.io/foundational-strength-protocol/

## What is here

- `index.html` — the week launcher (one card per day, the daily rules, the movement-pattern library).
- `monday.html` … `sunday.html` — one page per day. Static HTML/CSS/JS, no build step.
- No cookies, no analytics, no tracking. The done-ticks are stored only in your own browser (local storage) and reset every day.

## Animations and credits

The animations are **hotlinked** from their publishers — nothing is hosted in this repository:

- ExerciseGIF — exercisegif.com
- FitnessProgramer — fitnessprogramer.com
- TrainAI — trainaiapp.com
- Movekit — movekit.com
- LoadMuscle — loadmuscle.com

All rights stay with their publishers. Every animation is credited on its card.
A few cards show a close cousin of the exercise or equipment you may not have —
those carry an **≈** badge and say so in the caption.

## About the content

The pages are generated from the author's training notes (exercise order, sets/reps,
cues, progression ladders). The protocol document itself is not published.
This is a personal training aid, not medical advice.

## Updating

Rebuild from the source notes with `build_daily_pages.py --site`, copy the resulting
HTML files over the ones here and push; GitHub Pages rebuilds within about a minute.
