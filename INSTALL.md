# JokeVault Universal Alpha 0.1
Static PWA, no build step or external dependencies. Host the contents of this directory on an HTTPS static host (GitHub Pages or Cloudflare Pages). Do not upload your personal backup files. The hosted site contains application code only.

## Local test
Run `python -m http.server 8000` in this folder and open http://localhost:8000 on the same computer. For phone testing use HTTPS hosting. Open once online, then test airplane mode. On iPhone open the hosted URL in Safari, tap Share, Add to Home Screen, enable Open as Web App if offered, then Add. No Apple developer account is needed.

## Features
Jokes, ordered set lists, stage view, searchable performance log with YouTube links, audio memo import/playback, microphone recording, Word DOCX and TXT text extraction, JSON backup/restore including audio. Speech recognition depends on browser support and may use a remote service; keyboard dictation is an alternative. No video downloads or automatic transcription of audio files. DOCX imports body text, not full formatting or original file.

## Alpha testing checklist
- Create and edit a joke, build and reorder a set, open stage view.
- Add a show with venue, date, time, rating, notes and YouTube URL; confirm the link opens externally.
- Import a DOCX, a TXT and an M4A; save and reopen each. Record a short memo and play it.
- Export a backup, restore it and confirm audio plays. Keep a separate backup before restore.
- Close and reopen the installed app offline; confirm all data persists. YouTube needs internet.
- Verify on Carla's iPhone before relying on the app for actual material.

## Limitations
JavaScript syntax checked, not tested on physical iPhone. Modern Safari required for raw-deflate DOCX decoding and recording. Browser storage can be evicted; export frequent backups. No encryption, synchronization or account login. Backup contains private material. Native Android SQLite/export mapping not included because the prior source/schema was not available. Search is text-based; performance rating is per show, with joke-level notes entered manually. For updates increment CACHE in sw.js before deployment.
