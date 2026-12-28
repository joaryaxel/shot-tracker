# Shot Tracker — v3 (Safari web app)

This app uses your iPhone camera to count makes and misses, colors your shot chart hot or cold by zone, runs drills with a score out of 100, and gives you coaching tips after each session.

Everything is in **one file: `index.html`**. There's nothing to install. Your data stays on the phone in Safari's storage.

---

## What's new in v3 (after your sunset test, Dec 27)

Your screen recording showed **13 shots counted while nobody was shooting** (4 in the 5-spot drill, 9 in Free shooting). Your rim setup was fine: in the recording the orange marker sits right on the ring.

| What happened | Cause found in your recording | What v3 does |
|---|---|---|
| Shots counted on an empty court | At sunset the sky behind the rim is bright orange and the camera picture gets noisy. The rim edge, the net and the wires **flicker**, so little spots kept lighting up in the same 2–3 places on the rim. v2 needed only 3 sightings to start a shot, so flicker hopping between those spots looked like a ball | **Flicker filter:** a spot that keeps lighting up in the same place is ignored (a real ball never stays still). A shot now needs **4+ sightings in a row, moving on every step**, mostly at fresh spots |
| More fake shots while you adjusted the rim | Every time you touched the phone the picture slid 10–20 pixels and wobbled for a few seconds | **Touch pause:** after any touch on the screen the app stops counting for 1.5 s and then starts fresh. The status line says *Letting the phone settle…* |
| Hard to know if conditions are bad | – | **Flicker warning:** the status line turns yellow and says *lots of flicker near the rim* when the light (or wind, or a shaky phone) makes tracking unreliable |
| Hard to know which version is on the phone | Safari can keep an old copy | The **version shows top-left (v3)**. From now on, the app checks GitHub when you open it and shows **Update now** if a newer version is online |

**Test results**

| Test | v2 | v3 |
|---|---|---|
| Your sunset recording, drill part (nobody shooting) | 3 fake shots | **0** |
| Your sunset recording, Free shooting part (nobody shooting) | 3 fake shots | **0** |
| Your Dec 24 video (16 real shots) | 16 of 16 | **16 of 16** |
| Dec 24 video with a shaky phone (±1 px), bumps, rim tapped a bit off | 16 of 16 | **16 of 16** |

(Live, the app counted 13 fake shots; my replay of v2 counted 6. Your recording is a screen recording, so I can only replay a smaller copy of the camera picture. v3 gives 0 both on that copy and on a cleaned copy with the app's own drawings removed. On the Dec 24 video the flicker warning stays off, and on the sunset recording it comes on.)

## What changed in v2 (after your first court test, Dec 24)

| Problem you saw | Cause found in your video | What v2 does |
|---|---|---|
| Makes that went in weren't counted | Against the bright cloudy sky your ball looks **dark brown/gray**, not orange. v1 only looked for orange, so it saw the ball in just 16% of frames | New default **Ball color → Auto**: anything ball-sized that moves on a smooth flight path. Now the ball is tracked about 2x more often |
| A tiny camera movement = an automatic miss | v1 treated the shaking edges of the red rim, backboard square and posts as "the ball" | Each frame is lined up with the background before comparing, and small shakes are ignored. A shot only starts when a ball-sized object flies a smooth path above the rim for 3+ frames |
| Rim not recognized / wrong after a while | A small bump moved the rim out of place | The app **follows the rim by itself** after small bumps. After a big move it tells you to set the rim again |
| Shot spot was completely wrong | v1 used the spot you picked on the map (default: Top 3) | New **Set court**: tap the 4 corners of the paint once, and the app finds **your feet** when you shoot and puts a dot on the shot chart |

**Test results on your 3.5-minute video** (16 shots that reached the rim: 11 makes, 5 misses, checked frame by frame):

| Test | v1 | v2 |
|---|---|---|
| Normal | 9 of 16 called right (3 shots not counted at all) | **16 of 16** |
| Phone shaking ±1 px every frame | – | **16 of 16** |
| Phone shaking ±2.5 px every frame (worse than a tripod in wind) | – | 15 of 16 |
| Phone bumped 3 times during the session | – | **16 of 16** |
| Rim tapped a bit off (too big / too small) | – | 16 of 16 |
| Sensitivity slider at 25 or at 60 | – | **16 of 16** |
| Shot spot | always "Top 3" | 14 of 16 in the right zone (the other 2 were right on the 2/3-pt line at the far side of the court) |

## 1. Put it online with GitHub Pages (about 5 minutes, one time only)

The camera only works when the page opens from an **https** link. GitHub Pages gives you one for free.

1. On github.com, click **+ → New repository**.
   - Name: `shot-tracker`
   - Visibility: **Public** (free GitHub Pages needs a public repository)
   - Click **Create repository**.
2. On the new repository page, click **uploading an existing file**. Drag in `index.html` and `README.md`, then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source = Deploy from a branch**, **Branch = main**, folder **/ (root)**, then click **Save**.
4. Wait 1–2 minutes and refresh the page. GitHub shows your link: `https://YOUR-USERNAME.github.io/shot-tracker/`
5. On your iPhone, open that link in **Safari** and tap **Allow** when it asks for the camera. Then tap **Share → Add to Home Screen** so it opens full screen like a real app.

**To update the app later:** upload the new `index.html` (and `README.md`) to the same repository. Same file name = it replaces the old one, so there's nothing to delete. Wait 1–2 minutes, then open the app and check the **version top-left**. If it still shows the old number, add `?v=3` to the end of your link once (for example `https://YOUR-USERNAME.github.io/shot-tracker/?v=3`). From v3 on, the app also shows an **Update now** bar by itself when a newer version is online.

> On your Mac you can open the same link in Safari or Chrome. Use **Test with a video** to try your recorded clips there.

---

## 2. How to set up at the court

| Step | What to do |
|---|---|
| 1 | Phone on a tripod **sideways (landscape)**, on the **side of the court** around the free-throw line extended. Your Dec 24 spot (about 10 m away, seeing the whole half court) worked well. |
| 2 | Keep the **whole rim, the net and about 2 m of air above the rim** in view, and the whole **paint**. Don't zoom in. Use the 1x camera, not 0.5x. |
| 3 | Tap **Set rim** → tap near the rim → in the zoomed view tap the **outside left edge** and then the **outside right edge** of the metal ring (tap the two ends of the ring, not two points close together). If the orange ring already sits on the rim, just tap **Done**: the arrows are only for small fixes. |
| 4 | Tap **Set court** → tap the 2 paint corners on the **baseline**, then the 2 on the **free-throw line**. Blue court lines appear: drag the dots until they sit on the real lines → **Done**. (Saved, so next time at the same spot you only check it.) |
| 5 | **Hands off the phone.** Walk away and wait until the status line says **Watching the rim** (not *Letting the phone settle…*) before your first shot. |
| 6 | Shoot. You'll see MAKE / MISS plus the zone, and a dot on the map. Fix any mistake with **+ Make / + Miss / Flip last / Undo** (best done between sets, since every touch pauses counting for 1.5 s). |

**Light:** daylight or bright court lights work best. At sunset (or when it gets dark) the camera picture gets noisy and the rim flickers against the sky. If the status line turns yellow (*lots of flicker near the rim*), expect mistakes: steady the phone, move a bit closer, or keep score with + Make / + Miss.

Tips: be the only person moving on the court if you can (the app takes the biggest moving person as you), and turn on **Settings → Show what the tracker sees** to check it: green circle = ball, blue mark = your feet, blue lines = court.

---

## 3. What's in the app

- **Live make/miss counting** from the camera, with a voice coach (English or Spanish) and a big MAKE / MISS flash on screen
- **Shot chart with 11 zones** (corner 3s, wing 3s, top 3, baseline mids, elbows, top mid / free throw, paint), colored Hot / OK / Cold
- **9 drills:** Free shooting, 5-spot 3s, Mid-range pull-ups, Speed stop → pull-up, Hang dribble → step-back 3, Finish over the big (chair drill), Mikan 60 s, Beat the clock 3s, Free throws × 20
- **Score out of 100 + coach's notes** after every session (cold and hot zones, fatigue, streaks, next steps)
- **History** with an all-time shot chart, plus a **CSV export**
- **Test with a video** so you can check accuracy with your recorded clips

### Starter hot/cold targets (easy to change in the code, PART 2)

| Zone type | Cold below | Hot from |
|---|---|---|
| 3-pointers | 30% | 40% |
| Mid-range | 35% | 45% |
| Paint | 50% | 65% |

A zone needs at least 3 shots before it gets a color.

---

## 4. How the code works (read in this order)

`index.html` has **4 parts**, each one inside its own `<script>` block with a big comment header at the top.

### PART 1 — The tracker (`ShotTrackerCore`)
The brain. It works in 4 steps:
1. **Crop:** every frame, it cuts a window around the rim and resizes it so the rim is always **40 pixels wide**. That way the same rules work whether the phone is close or far.
2. **BallFinder:** it compares the window with a slowly learned picture of the empty scene (the *background*).
   - First it checks whether the camera moved: about 700 sharp points (rim, backboard edges) are compared, and the frame is lined up with the background (`_register`). If the same shift lasts 8 frames, the window moves with the rim (`followRim`).
   - A pixel counts as "changed" only if it differs from **all** its background neighbors (`lo`/`hi`), so tiny shakes don't create fake balls. Brightness changes (auto-exposure) are subtracted first.
   - Changed pixels are grouped into *blobs*; ball-sized, round blobs become **candidates**. Color is optional (`colorMode`: `any` by default).
3. **Rim units:** positions are converted to `u` (left/right) and `v` (up/down). `1` = one rim width, `(0,0)` = rim center, `v < 0` = above the rim.
4. **Flicker filter (v3, `ShotTracker._unstick`):** remembers where candidates showed up in the last 1–1.5 s. A candidate in a spot that keeps lighting up (in 25%+ of recent frames) is dropped. Each candidate is also marked *fresh* if nothing was at that spot a moment ago. The same history drives the flicker meter (`busy`) that the app shows as a warning.
5. **ShotJudge:** `idle → attempt → make / miss / cancel`.
   - While idle it follows every candidate. A **shot starts** only when one flies a smooth path (4+ sightings in frames close together, moving on every step, same size, 3+ fresh) with 2+ sightings above the rim.
   - Line between the last point above the rim and the first point below it: crossing **inside the rim** (`|u| ≤ 0.5`) → pending make. Seen deep in the net (`v ≥ 0.7`) → **make** right away.
   - Back above the rim twice → it rattled out. Seen twice below the rim and outside it (`|u| > 0.75`) → **miss**. Lost for 1 s → miss (or a make if the net moved right where the ball went in).
   - Something that flew by but never came near the rim → `cancel` (not counted).

All the numbers it uses are in `DEFAULTS` at the top of PART 1, each with a comment.

### PART 2 — The court (`Court`)
- FIBA half court in meters. `zoneAt(x, y)` tells you which of the 11 zones a point is in.
- `zoneStatus()` decides Hot / OK / Cold using the targets above.
- `CourtMap` draws the shot chart and lets you tap a zone.

### PART 2b — Shot spot (`Spot`)
`spot.js`: `calibrate()` turns your 4 paint-corner taps into a homography (screen ↔ court meters). `PlayerFinder` keeps a tiny 256-px copy of the picture, finds the biggest moving blob (you) and remembers where your feet were; `spotFor()` takes your position in the 0.4 s before the ball shows up above the rim.

### PART 3 — Drills, score and advice (`Drills`)
- Each drill is plain data, so it's easy to add your own. Copy one, change the spots, shots and target.
- **Score:** spot drills = 80 points for accuracy vs. the target + 20 points for being steady across spots. Timed drills = 90 points for makes vs. the target + 10 for accuracy.
- **Advice:** simple `if` rules (cold zone, hot zone, second-half drop, streaks, too easy / too hard).

### PART 4 — The app
Screens, camera/video, rim setup (with the zoomed view), drawing on top of the video, buttons, timer, voice, saving, history and CSV. Each section is numbered 1–9 in its header comment. v3 adds three small pieces at the end: `APP_VERSION` (top of PART 4), the **touch pause** (`touchUntil` / `settling`, used in `onFrame`) and the **update check** (`checkForUpdate`).

### Tests (kept outside the app)
- Simulated shots (swishes, bank shots, rattle-ins, front/back-rim misses, airballs, off the glass) at 30 and 60 fps, with blur, noise, dropped frames, a lighting change and a person walking by: 44/44 checks pass.
- The whole app in a fake browser (every button, rim and court setup, drills, summary, version/update check, touch pause): 111/111 checks pass.
- **Your real court videos:** Dec 24 = 16/16 shots called right (also with simulated shake, bumps and a rim tapped slightly off). Dec 27 sunset recording = 0 fake shots. The answers are in `tools/truth/` in the dev kit, so every future change is re-checked against your court.

---

## 5. Known limits in v3

- **Low light.** At sunset and at night without court lights the camera picture gets noisy. v3 ignores the flicker it found in your recording, but it's still the hardest condition. Test in daylight first.
- **Not tested yet with real shots at sunset.** Your Dec 27 recording had no shots in it, so I could check the fake shots are gone, but not how well real shots are counted in that light.
- **Far side of the court is less precise.** From the side, the far half of the court is squeezed into few pixels, so a shot right on the 3-point line over there can land in the wrong zone (2 vs 3). Near and middle spots are accurate.
- **One player, one ball.** Other people moving on the court can be mistaken for you; a second ball near the rim can confuse the make/miss call.
- **Drills keep their spot.** In spot drills the zone comes from the drill; the dot shows where you really were.
- **Results on my side come from replays.** I run the exact app code on your videos; the live camera can behave a bit differently, so your next session is the real test.
- **Ball-handling drills** (front camera, dribble counting) come in Phase 4.

---

## 6. Your clips for tuning

- Phone on a tripod, **landscape, 1080p at 60 fps** (Settings → Camera → Record Video)
- **Side view** (free-throw line extended, 4–7 m away): about 50 shots, with makes, misses, rim-outs, a few bank shots and layups
- **Baseline-corner view** (about 45°): about 30 shots
- If you play at night, one clip **under the lights**
- Keep each clip **2–3 minutes** so it uploads easily. Write down your real makes/attempts for each clip so we can compare.
- **Screen recordings of the app** (like your Dec 27 one) are very useful too: they show exactly what the app saw and decided. Start the recording, then don't touch the phone until you stop.
