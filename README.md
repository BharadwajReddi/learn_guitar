# Guitar 15: 15 minutes a day, beginner to advanced

## Files
| File | Purpose |
|---|---|
| `guitar-practice.html` | The app. Double-click to use on your Mac. |
| `guitar-plan.json` | The whole plan as data (52 weeks, chords, patterns, songs). Archive and source of truth. |
| `pwa/` | The same app packaged for the phone (installable, works offline). |

## How a day works
Each day is 15 minutes: Warm-up 3, Skill 7, Play 5. The timer beeps at each change. The week has a theme and every day has a type: Learn, Switch (chord changes), Rhythm, Pick, Song, Record, Play (free play). Each day shows its chord diagrams (tap Hear), strumming or picking pattern, a metronome tempo, a self-check and a log for tempo, how clean it was, and notes.

## The plan (52 weeks)
1. Foundations (weeks 1 to 4): holding, tuning, Em, Am, E, A, D, first loop.
2. Open chords and first songs (5 to 12): C, G, progressions, first Hindi/Telugu song, dynamics, fingerpicking.
3. Beyond open chords (13 to 26): 7th chords, F barre, Bm, capo, backbeat strumming, pentatonic scale, slurs, song projects.
4. Intermediate (27 to 39): movable barre shapes, neck notes, major scale, minor keys, sus/maj7 chords, 6/8 and waltz, fingerstyle melody, arranging.
5. Toward advanced (40 to 52): CAGED, triads, improvising, advanced strumming, chord-melody, ear training, performance, an original piece.

Honest expectation: 15 minutes a day for a year takes most people to a confident intermediate player who can play many songs cleanly. Advanced playing takes years of continued practice; this plan sets you up for it. Marked "known" weeks skip ahead if you already play a bit.

## Songs
28 Hindi and Telugu songs in three levels, with YouTube search links. Levels are my estimate. Chord charts differ between versions, so check a licensed chart or an easy-chords lesson. No lyrics or tabs are included.

## Phone setup (once)
Create a SEPARATE GitHub repo (for example `guitar-practice`) under your personal account, public, and upload the six files from `pwa/`. Settings, Pages, deploy from main, root. Then on the iPhone open the address in Safari, Share, Add to Home Screen, and open it from the icon. Do not put these files in your DevOps tracker repo: both apps have a service worker, and sharing one repo would make them overwrite each other's offline copy.

## Sync (optional)
Progress, Sync across devices. Use the same GitHub token as your DevOps tracker (Gists permission only). You can paste the SAME Gist ID: this app only reads and writes its own file, `guitar-progress.json`, and leaves the others alone. Without sync, use Export backup and Import backup.

## Coaching
Progress, Copy practice report. Paste it into Claude for feedback. Claude cannot hear you, so it works from your tempo, ratings and notes. If anything hurts (sharp pain, numbness), stop and rest.
