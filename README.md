# My English Coach

A personal, offline-first web app for daily English practice — built for one specific goal: going from below-intermediate to advanced sentence structure, developing a US accent, and getting comfortable presenting data and analysis out loud. No account, no subscription, no ads, no tracking.

**Live app:** `https://<your-username>.github.io/<your-repo-name>/` — replace with your actual GitHub Pages URL once it's enabled, then open it on your phone and "Add to Home screen" for an app-like experience.

## What it does

- **Vocabulary flashcards** — one new word a day (adjustable), drawn at random from the words not yet studied and always shown first, followed by every word due for revision. Each card carries a definition, pronunciation guide, two example sentences, synonyms, US-accent audio playback, and a box to write your own example sentence. Words you rate "still learning" come back sooner; words you know well come back at longer and longer intervals (1 → 3 → 7 → 16 → 35 days), following a standard Leitner-style spaced-repetition schedule. There's no cap on vocabulary size — new words can be added any time.
- **Grammar practice** — sentence-structure rewriting exercises across four levels, from foundational fixes to advanced restructuring, each with a model answer and explanation.
- **US-accent speaking drills** — ten focused pronunciation drills (TH sounds, R sound, word stress, intonation, and more), with minimal-pair listening and recorded practice you can play back.
- **Presentation practice** — 37 realistic data/BI presentation scenarios (explaining a metric, presenting test results, handling pushback in a meeting, and so on), each with a timer, record-and-playback, and a self-review checklist. Practice history and self-scores are saved so progress is visible over time.
- **Automatic speech scoring** — an optional "say it back" check on words and sentences that listens to you and shows how closely it matched, using the browser's built-in speech recognition.
- **Streaks and a daily dashboard** — a simple daily checklist (words, grammar, speaking, presentation) and a running streak counter.

## How it's built

- A single self-contained web app — plain HTML, CSS, and JavaScript, no frameworks and no build step.
- **Listening** uses the Web Speech API's speech synthesis, picking a US English voice already installed on the device; works fully offline.
- **Speech scoring** uses the Web Speech API's speech recognition, which needs an internet connection (true of any app using this browser technology).
- Presentation and drill recordings are stored locally in IndexedDB purely for playback — never uploaded anywhere.
- Packaged as a PWA (`manifest.json` + a service worker) so it can be installed to a home screen and opens without a browser address bar.

## Privacy and data

Everything is stored only on the device you're using, in the browser's local storage — nothing is sent anywhere by default. There's an optional, self-hosted cross-device sync feature: you connect your own free Firebase project and a private "sync code" (like a password) so progress can follow you across devices. That sync code — not any value in this repository — is what keeps that data private, since Firebase's client API key isn't a secret by design; access is restricted by Firestore security rules scoped to a single collection keyed by the sync code. No credentials or personal data are stored in this codebase; sync settings are entered by hand into the app's Settings screen and live only in the browser using it.

## Running it yourself

This repo is set up to be served as-is via GitHub Pages (`index.html` at the root). If you'd rather run it locally, any static file server works, e.g.:

```
python3 -m http.server 8000
```

then open `http://localhost:8000`. There's no build step, no dependencies to install, and no server-side code.

## Status

This was built as a personal learning tool tailored to one person's goals (advanced sentence structure, US accent, data-presentation skills, daily vocabulary). Feel free to fork it and adapt it to your own goals.
