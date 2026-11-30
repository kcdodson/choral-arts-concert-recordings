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

All 12 mixes are uploaded in Muse (Nov 30, 2026) — total about 149 MB, 0.7–22.5 MB each. The MP3 files themselves are not in this repo yet, because Muse's GitHub connection only pushes text files. Add them here from your Mac, where the originals live:

1. On GitHub, open this repo → `audio/` → Add file → Upload files.
2. Drop in the 12 MP3s, renamed to these names (all under 25 MB, so web upload works):
   - `audio/01.mp3` (5.3 MB, choral-arts-chattanooga-001.mp3)
   - `audio/02.mp3` (6.3 MB, spoken, choral-arts-chattanooga-002.mp3)
   - `audio/03.mp3` (18.1 MB, choral-arts-chattanooga-003.mp3)
   - `audio/04-introit-kyrie.mp3` (22.2 MB)
   - `audio/05-vanitas-vanitatum.mp3` (15.6 MB)
   - `audio/06-agnus-dei.mp3` (15.5 MB — original file is named “Angus Dei”, title is Agnus Dei)
   - `audio/07-sanctus.mp3` (18.6 MB)
   - `audio/08-lux-aeterna.mp3` (22.5 MB)
   - `audio/09.mp3` (3.9 MB, spoken)
   - `audio/10.mp3` (9.0 MB)
   - `audio/11.mp3` (0.7 MB, spoken)
   - `audio/12.mp3` (17.8 MB)
   - Or, from your Mac terminal in a clone of this repo: `cp` the 12 files into `audio/` with the names above, then `git add audio && git commit -m "Add 12 concert mixes" && git push`.
3. Edit the title in `index.html` (and in `tracks.json`) for any track you name.
4. The page picks up any file present in `audio/` — missing files show as “Mix coming soon.”

## View it

Open `index.html` directly, or enable GitHub Pages: Settings → Pages → Deploy from branch → `main` / `/ (root)`.

This repo holds the public listening page. Kacey’s private upload/management copy lives separately in Muse — upload there first, then drop the finished mixes in `audio/` here to share them.
