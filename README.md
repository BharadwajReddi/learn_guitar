# Guitar 15: 15 minutes a day, beginner to advanced

## Files
| File | Purpose |
|---|---|
| `guitar-practice.html` | The app. Double-click to use on your Mac. |
| `guitar-plan.json` | The whole plan as data (52 weeks, chords, patterns, songs). Archive and source of truth. |
| `pwa/` | The same app packaged for the phone (installable, works offline). |

## How a day works
Each day is 15 minutes of practice (no warm-up block: do your own warm-up first): Skill 9, Play 6. The timer beeps at the change. You can change the daily length on the Progress tab (10 to 30 minutes, split about 60/40). The week has a theme and every day has a type: Learn, Switch (chord changes), Rhythm, Pick, Song, Record, Play (free play). Each day shows its chord diagrams (tap Hear), strumming or picking pattern, a metronome tempo, a self-check and a log for tempo, how clean it was, and notes.

## The plan (52 weeks)
1. Foundations (weeks 1 to 4): holding, tuning, Em, Am, E, A, D, first loop.
2. Open chords and first songs (5 to 12): C, G, progressions, first Hindi/Telugu song, dynamics, fingerpicking.
3. Beyond open chords (13 to 26): 7th chords, F barre, Bm, capo, backbeat strumming, pentatonic scale, slurs, song projects.
4. Intermediate (27 to 39): movable barre shapes, neck notes, major scale, minor keys, sus/maj7 chords, 6/8 and waltz, fingerstyle melody, arranging.
5. Toward advanced (40 to 52): CAGED, triads, improvising, advanced strumming, chord-melody, ear training, performance, an original piece.

Honest expectation: 15 minutes a day for a year takes most people to a confident intermediate player who can play many songs cleanly. Advanced playing takes years of continued practice; this plan sets you up for it. Marked "known" weeks skip ahead if you already play a bit.

## Songs and song sheets
28 Hindi and Telugu songs in three levels (levels are my estimate), plus "My songs" where you can add any song. Every song has a **Sheet** that opens already filled in:
- A chord arrangement matched to your skills: **Starter** (open chords, from week 8), **Fuller** (adds F, Dm, Bm, from week 16), **Colour** (sus and maj7 chords with a picking pattern, from week 32). The app recommends the version for your current week and you can switch any time.
- A strumming or picking pattern, a practice tempo and a capo suggestion.
- Chords above the words, tap-to-hear chords, diagrams for every chord in the song, capo and key shift, and autoscroll.

How reliable are the chords? Only **Tum Hi Ho** is partly based on published guitar charts (chord names only, simplified). The other 27 are my **level-matched estimates**, labelled as such in the app: they are practice loops, not confirmed chords of the song. Play along with the recording and adjust by ear. When you reach a song, tell Claude its name and it can look up published chord data and update the arrangement.

**Lyrics are not included** (copyright, and that does not change on request). Each chart has "(your words here)" lines under the chords: type or paste your own words there and they line up under the chords. Each song has a "Find lyrics" link. You can also paste a whole chart you trust over the arrangement (chords above words, or `[Am]inside words`). Section names like Verse, Chorus, Mukhda, Antara and Pallavi are recognised.

Charts and words you add stay on your devices, and in your private gist if sync is on (a secret gist is unlisted, not private).

## Phone setup (once)
Create a SEPARATE GitHub repo (for example `guitar-practice`) under your personal account, public, and upload the six files from `pwa/`. Settings, Pages, deploy from main, root. Then on the iPhone open the address in Safari, Share, Add to Home Screen, and open it from the icon. Do not put these files in your DevOps tracker repo: both apps have a service worker, and sharing one repo would make them overwrite each other's offline copy.

## Sync (optional)
Progress, Sync across devices. Use a fine-grained GitHub token with only the Gists permission (steps are also inside the app under Sync, One-time setup). You can reuse the token from your DevOps tracker. You can paste the SAME Gist ID: this app only reads and writes its own file, `guitar-progress.json`, and leaves the others alone. Without sync, use Export backup and Import backup.

## Coaching
Progress, Copy practice report. Paste it into Claude for feedback. Claude cannot hear you, so it works from your tempo, ratings and notes. If anything hurts (sharp pain, numbness), stop and rest.

## Listen: let the app hear you play
The **Listen** tab uses your phone's microphone, analysed on the device (nothing is recorded or uploaded), to give feedback while you practise.
- **Which chord am I playing?** Strum and let it ring: it names the chord, shows how sure it is, the closest alternatives and the diagram. Choose from today's chords plus the basic open chords (most reliable), all 33 chords (less reliable), or the chords of the open song sheet.
- **Rhythm and chord check:** one bar of count-in, then you play 4 or 8 bars. You get your real tempo against the target (rushing or dragging), steadiness in milliseconds, a timeline of every strum, which counts you miss, a chord-by-bar check against your progression, and tips. You can add the result to today's notes.
- Tips for good results: use headphones for the metronome (the click is a higher pitch while listening so the mic is less likely to pick it up), put the phone 30 to 60 cm from the guitar, play in a quiet room, and let chords ring.

Honest limits: it was tuned on synthetic guitar audio, so a real guitar will be messier. Look-alike chords (Em and G, Am and C) are easy to confuse, soft up-strokes in fast patterns can be missed, steadiness reads about 10 to 15 ms higher than your true spread, and "average offset" includes your phone's audio delay (Bluetooth headphones add more). Treat it as a practice aid, not a judge. On iPhone, allow the microphone when asked (Settings, Safari, Microphone if you declined).

## Check my playing (inside each lesson)
Every day on the Today tab has an optional **Check my playing** card. It listens for seconds, not the whole session, because it knows what you were meant to play:
- **Learn days: chord shape check.** Strum each new chord once. It says if it sounds right, what it sounded like if not, and which string may be muted or weak (an estimate).
- **Switch days: chord-change test.** Change between two chords for 30 seconds. It counts your clean changes per minute against the weekly goal.
- **Rhythm, Pick, Song and Record days: rhythm check.** One bar of count-in, then you play. You get tempo, steadiness, a strum timeline, and a chord-by-bar check.
- **Play days:** nothing to check.

After a check you get **feedback**: what went well, what to work on, and a next-time suggestion (for rhythm, a tempo: +4 BPM if it was clean, -5 if it was shaky). The feedback is added to the day's notes when you complete the session (or with the button), and the Progress tab keeps a history of all listening checks. Only small summaries are stored, never audio, and they sync with the rest of your progress.

Your last check result (the timeline and tiles) is kept on the device, so it stays visible after a background sync, a tab switch or a reload, until you start a new check. A sync now only redraws the screen when it actually brought new data.

## Live feedback while you play
The **rhythm check** (on the Today tab and the Listen tab) now gives approximate feedback **as you play**, not only after the bars:
- A lane shows the current bar's pattern with the click's position highlighted. Each strum lights up the moment you play it: green (on time), orange (a bit off), red (far off), dashed red (missed), plus an orange diamond for an extra sound.
- A big message names the latest strum ("On time +8 ms", "Late +45 ms", "Early -38 ms", "Missed", "Extra sound").
- A rolling line summarises your last 16 strums: percent on time, strums found, average offset, and your real tempo (rushing or dragging).
- A chord check for each bar appears about halfway through that bar.
- After the last bar you still get the full, more accurate summary and feedback.
- Your first strum calibrates your phone's audio delay, so "on time" means "relative to your own average timing". Bars can be 4, 8 or 16.

On **Learn** days the live display confirms the chord you strum (for example "Am ✓"). On **Switch** days it counts your clean changes as you go and says which chord to play next. Feedback arrives roughly 60 ms after a strum; chord confirmations take a little longer because a chord has to ring first. Live feedback is approximate: it can wrongly flag a soft up-strum as missed. Treat the summary at the end as the accurate one.

## Tuner (Tune tab)
Pluck a string and let it ring. The tuner finds which string it is, shows the note, how many cents sharp or flat, a gauge, and which way to turn the peg. You can lock to one string, hear the reference pitch, and choose Standard, Drop D or Half step down. **Check all strings** walks you through the six strings and saves the result.

The saved tuning feeds the rest of the app: a status pill appears on your lesson checks and on the Listen tab, chord detection starts from your measured tuning offset, and the feedback tells you which strings were out of tune when it matters. Chord checks assume standard tuning. Tuner results are kept on this device only.

## If offline does not work on the phone
1. Open the app from the **home-screen icon** (Safari: Share, Add to Home Screen), not from a Safari tab or the Shortcuts app. It must be opened **online at least once** from that icon.
2. In the app go to Progress, then "App and offline status". It must say "RESULT: ready". If not: stay online, press Reset offline copy, wait 10 seconds, press Check again.
3. Check that all six files sit at the top level of your GitHub repo (index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, apple-touch-icon.png), not inside a folder.
4. Then turn on Airplane mode and open the icon again.
5. Updates arrive on the launch after the next online one. The status panel shows the build id so you can tell which version you are running.
