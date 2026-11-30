# Choral Arts Concert Recordings

Simple listening and download page for the Choral Arts of Chattanooga concert at Second Presbyterian Church of Chattanooga.

- **Work:** Dan Forrest, *Requiem for the Living*
- **Concert:** Thursday, October 29, 2026, 7:30 p.m. (October 27 was rehearsal)
- **Venue:** Second Presbyterian Church of Chattanooga
- **Prepared for:** Darrin Hassevoort
- **Mixes:** 12 tracks, in concert order

## Track order

Tracks 1–3 are the opening other numbers / spoken pieces. The Requiem starts at track 4:

1. Track 1 — To be named
2. Track 2 — To be named
3. Track 3 — To be named
4. Introit – Kyrie
5. Vanitas Vanitatum
6. Agnus Dei
7. Sanctus
8. Lux Aeterna
9. Track 9 — To be named
10. Track 10 — To be named
11. Track 11 — To be named
12. Track 12 — To be named

Some of tracks 1–3 and 9–12 are Darrin speaking. Mark those as “Spoken word” when naming them.

## How to add mixes

1. Export each mix as MP3 (or AAC / WAV) — MP3 is best for streaming.
2. Put the files in `audio/` using these names:
   - `audio/01.mp3`, `audio/02.mp3`, `audio/03.mp3`
   - `audio/04-introit-kyrie.mp3`
   - `audio/05-vanitas-vanitatum.mp3`
   - `audio/06-agnus-dei.mp3`
   - `audio/07-sanctus.mp3`
   - `audio/08-lux-aeterna.mp3`
   - `audio/09.mp3`, `audio/10.mp3`, `audio/11.mp3`, `audio/12.mp3`
3. Edit the title in `index.html` (and in `tracks.json`) for any track you name.
4. Commit and push. The page picks up any file present in `audio/` — missing files show as “Mix coming soon.”

## View it

Open `index.html` directly, or enable GitHub Pages: Settings → Pages → Deploy from branch → `main` / `/ (root)`.

This repo holds the public listening page. Kacey’s private upload/management copy lives separately in Muse — upload there first, then drop the finished mixes in `audio/` here to share them.
