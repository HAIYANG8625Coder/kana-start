# Kana Start

**Live site:** https://haiyang8625coder.github.io/kana-start/

A Japanese website for complete beginners. One codebase works on desktop web and on phones (H5): it has a top nav on wide screens and a bottom tab bar on phones, respects safe areas, and can be added to the home screen.

## What's inside

- **Guide**: a 3-minute brief on Japanese, with an architecture chart (sounds → scripts → words → sentences, plus one colour-coded sentence) and a sequence chart of the learning path from hiragana to JLPT N5.
- **Home**: a "next step" card that teaches hiragana five sounds at a time, then katakana, then voiced sounds and combos, then words. Shows a streak and a progress path.
- **Kana**: hiragana and katakana charts (basic, voiced 濁音, combos 拗音). Tap a character to hear it and see a memory hint. ▶ practices a row.
- **Quiz**: 10-question multiple choice, either direction (あ → a or a → あ). Items you miss come back more often (Leitner boxes 0–5; 3+ counts as learned).
- **Words**: 55 everyday words by topic, flashcards (Again / Got it) and a quiz.
- **Phrases**: 24 survival phrases with normal and slow 🐢 audio.
- **ローマ字 switch**: hides romaji once kana feel familiar.

Audio uses the browser's built-in Japanese voice (Web Speech API), so there are no audio files. Progress is saved in `localStorage` on the device.

## Files

| File | Holds |
| --- | --- |
| `index.html` | Page shell |
| `styles.css` | All styles, mobile first |
| `data.js` | Kana, memory hints, words, phrases (edit here to add content) |
| `app.js` | Views, quiz, flashcards, progress |
| `build_single.py` | Bundles everything into one HTML file (for a Claude artifact) |
| `manifest.json`, `icon.svg` | Add-to-home-screen name and icon |

## Run it

No build step. Serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

When you change `styles.css`, `data.js` or `app.js`, bump the `?v=` number on their links in `index.html`. Browsers cache files from GitHub Pages for up to 10 minutes, and the new number makes them fetch the new files.

## Host it

It's a static site, so any static host works. On GitHub Pages: Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`. Netlify, Vercel and Cloudflare Pages work the same way, with no build command.

## Claude artifact

The site is also published as a private Claude artifact: https://claude.ai/artifact/5c2heUTn61uTGoCVbVRgmQ. After a change, rebuild the single file and republish it to that URL:

```bash
python3 build_single.py /tmp/kana-start.html
```

The artifact viewer only passes plain `#name` links and blocks `confirm()` pop-ups, so keep routes like `#kana` and do confirmations inside the page.
