# Church Hymn Presentation Player

## Goal & Users
- Single-file web app (`index.html`) that plays a montage of 10 trimmed YouTube hymn clips back-to-back.
- **Primary presenter:** Mom (80+), presenting live at her church. Presentation mode needs huge, obvious, high-contrast buttons, keyboard/Spacebar support, optional title cards, and zero clutter.
- **Collaborator:** Dad, helping pick better live YouTube videos and dial in start/end timestamps from an **iPad (Safari)**.

## Technical Constraints & Architecture
- **Hosting:** Static GitHub Pages (`index.html` at repo root on `main`).
- **YouTube Error 153:** YouTube blocks embeds in sandboxed/null-origin viewers (like Gemini's in-app preview or `file://`). Always keep `referrerpolicy="strict-origin-when-cross-origin"` on the page/iframe and run over a real `https://` origin (or `http://localhost:8000` during local dev).
- **State & Sharing:** Edits persist in `localStorage`, share via URL hash (`#hymns=...`), auto-sync live across devices via Firebase Realtime Database (`https://hymn-stitcher-default-rtdb.firebaseio.com`), and store uploaded ad-free video/audio files in Firebase Storage (`gs://hymn-stitcher.firebasestorage.app`).
- **iPad UX:** Split-screen layout in landscape (sticky 16:9 player + timestamp capture on left, scrollable hymn list/editor on right), `touch-action: manipulation`, 48px+ touch targets, 16px+ inputs to prevent iOS auto-zoom, `playsinline: 1`.

## Local Dev & Deploy Commands
- **Auto-Deploy Rule:** Always commit and push any changes straight to GitHub (`main`) without asking first so GitHub Pages stays live automatically.
- Local preview (avoids YouTube `file://` block): `python3 -m http.server 8000` then open `http://localhost:8000`
- Publish update to GitHub Pages: `git add index.html GEMINI.md && git commit -m "Update hymn player" && git push`

## The 10 Hymns & Exact Verse Rules
1. **Mahalia Jackson** – *What a Friend We Have in Jesus* | 1st verse ONLY (chorus crossed out) | `KM2kbogwgBM`
2. **Reba McEntire** – *Jesus Loves Me* | 1st verse ONLY, not chorus | `cU-kvd6bHz4`
3. **Elvis Presley** – *Precious Lord, Take My Hand* | 1st verse | `d58bZ4kSPDs`
4. **Ella Fitzgerald** – *In the Garden* | 1st verse + chorus | `my4NTwwtBes`
5. **Carrie Underwood** – *Blessed Assurance* | 1st verse + chorus | `fr2xiJQHDJw` (live Ryman audio; studio alt: `BbN1kI8fkoI`)
6. **Barbara Mandrell** – *He Keeps Me Singing* | 1st verse + chorus | `8JaaSY1mW9o`
7. **Harry Connick, Jr.** – *Because He Lives* | 1st verse + chorus | `R16NzKKBZOE`
8. **Acapeldridge** – *He Lives* | 1st verse + chorus | `E2GGYGz93i4`
9. **Johnny Cash** – *Softly and Tenderly* | 1st verse + chorus | `CY7fMGtVyzQ`
10. **Dolly Parton** – *When the Roll Is Called Up Yonder* | 1st verse + chorus | `fnCFtaNrkhc`
