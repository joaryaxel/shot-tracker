# Shot Tracker — v4 (Safari web app)

This app uses your iPhone camera to count makes and misses, colors your shot chart hot or cold by zone, runs drills with a score out of 100, and gives you coaching tips after each session.

Everything is in **one file: `index.html`**. There's nothing to install. Your data stays on the phone in Safari's storage.

---

## What's new in v4 (after your free-throw test, Dec 29–30)

### 1. The bug that stopped all tracking (fixed)

Your recordings show the app running v3 correctly (v3 top-left, *Set court* button), but it counted nothing: 0 of your free throws.

| What happened | Cause | What v4 does |
|---|---|---|
| Live tracking counted nothing (or 1 shot, then nothing) | Your iPhone screen refreshes up to 120 times a second, but Safari's camera gives about **30 pictures a second**. The app was handed the **same picture 2–4 times** (the status said *67–120 fps*). In v3 I added a rule against fake shots: "the ball must move on every step". A repeated picture looks like a ball that **stopped in mid-air**, so v3 threw away almost every real shot | **Repeated pictures are skipped** (a new camera picture always has a little noise, a moving ball changes hundreds of pixels). The flight check also ignores a sighting at exactly the same spot a split second later |
| The status showed a high fps number that meant nothing | It counted screen refreshes, not camera pictures | The status now shows **camera 30 fps** = new pictures the app really looked at |
| *The camera moved a lot* stayed on screen forever | The message never cleared | It's now a short message (at most once every 10 s) |

**Why my tests missed it:** my test tool replayed your videos one picture at a time, so it never saw a repeated picture. It now has a `--dup` option that repeats pictures like Safari does, and the app test feeds every camera picture 3 times.

**Test results**

| Test | v3 | v4 |
|---|---|---|
| Your free throws Dec 30 (5 shots in the recording: 2 makes, 3 misses) | **0 of 5** counted (same as live) | **5 of 5** called right |
| Your Dec 24 video with every picture handed over 2–3 times (what Safari does) | **0 of 16** counted | **16 of 16** (also 16 of 16 at 4 times) |
| Your Dec 24 video, normal | 16 of 16 | **16 of 16** |
| Your sunset recording, nobody shooting (drill part and Free part) | 0 fake shots | **0** fake shots |

### 2. A different approach: record, then analyze (most accurate)

You asked for a different approach, so the app now has two ways to work:

| | **Analyze a recording** (new, recommended) | **Live camera (beta)** |
|---|---|---|
| How | Film with the iPhone **Camera app** on a tripod. Then *Analyze a recording* → pick the video → Set rim → Analyze | Counts while you play |
| Picture quality | Full Camera-app quality (exposure lock, less noise) | Safari's camera feed (about 30 pictures a second, more noise) |
| Touching the phone | Doesn't matter: the video is already recorded | Every touch pauses counting for 1.5 s |
| Mistakes | **Review list:** ▶ replay any shot, → Make / → Miss, ✕ remove, + Make here / + Miss here, then Save session | + Make / + Miss / Flip last / Undo |
| When you see results | A few minutes after the session (it plays the video at up to **3× speed**) | Right away |
| If something goes wrong | **Send me the exact video**: I can replay it picture-for-picture and fix the cause | I only get a smaller screen recording |

It's the same counting engine that got **16 of 16** on your Dec 24 video, which was a normal recording. Drills work too: spot drills move to the next spot by shot count, and timed drills start the clock at your first shot.

**Real-time later:** reliable live tracking is what a **native iPhone app** does best (Apple's built-in ball-trajectory detection runs on the phone's AI chip, like HomeCourt). That's the next big step once the counting and drills feel right.

---

## Earlier versions

### v3 (after your sunset test, Dec 27)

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

### v2 (after your first court test, Dec 24)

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

---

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

**To update the app later:** upload the new `index.html` (and `README.md`) to the same repository. Before you upload, **check the file name**: if your Downloads folder renamed it to `index (2).html` or `README (1).md`, rename it back to exactly `index.html` / `README.md` first. Same file name = it replaces the old one, so there's nothing to delete. (If a renamed copy is already on GitHub, delete the old `index.html`, then open the new file → ✏️ Edit → change the name to `index.html` → Commit.) Wait 1–2 minutes, open the app and check the **version top-left**. If it still shows the old number, add `?v=4` to the end of your link once (for example `https://YOUR-USERNAME.github.io/shot-tracker/?v=4`). The app also shows an **Update now** bar by itself when a newer version is online.

> On your Mac you can open the same link in Safari or Chrome and use **Analyze a recording** there too.

---

## 2. How to set up at the court

**Camera spot (both ways):** phone on a tripod **sideways (landscape)**, on the **side of the court** around the free-throw line extended, **about 6–10 m from the rim**. Keep the whole rim, the net, about 2 m of air above the rim and the paint in view. Use the 1x camera, don't zoom. In your Dec 30 videos the phone was farther away (behind half court): the rim was tiny on screen. Closer = a bigger ball = better counting. Rule of thumb: on the phone screen the rim should look **at least as wide as your thumbnail**.

### Way 1: Analyze a recording (most accurate)

| Step | What to do |
|---|---|
| 1 | Open the **Camera app → Video**. 1080p at 30 or 60 fps (Settings → Camera → Record Video); 4K makes huge files. **Press and hold on the backboard** until it says *AE/AF LOCK*. |
| 2 | Start recording, walk to your spot and shoot. **One drill per video** (2–10 minutes) works best. Stop the recording at the end. |
| 3 | In Shot Tracker: pick the drill → **Analyze a recording** → choose the video. It waits on the first picture. |
| 4 | **Set rim**: tap near the rim → in the zoomed view tap the **left end** and then the **right end** of the metal ring → if the orange ring sits on the rim, tap **Done**. Optional: **Set court** (4 paint corners) for automatic shot spots. The rim and court are remembered for the next video from the same spot. |
| 5 | Tap **Analyze** and keep Safari open (screen on). The bar shows progress, speed (up to 3×) and time left. |
| 6 | **Check your shots** in the list: ▶ replays a shot (tick *Slow motion* for half speed), **→ Make / → Miss** fixes it, **✕** removes it. Missed one? Pause the video at that moment (you can scrub with the video controls) and tap **+ Make here / + Miss here**. Then **Save session**. |

### Way 2: Live camera (beta)

| Step | What to do |
|---|---|
| 1 | Same tripod spot. Tap **Live camera (beta)** → **Set rim** → **Set court** (same taps as above). |
| 2 | **Hands off the phone.** Wait until the status says **Watching the rim · camera 30 fps** (not *Letting the phone settle…*). |
| 3 | Shoot. You'll see MAKE / MISS plus the zone, and a dot on the map. Fix mistakes with **+ Make / + Miss / Flip last / Undo** between sets (every touch pauses counting for 1.5 s). |

**Light:** daylight or bright court lights work best. At sunset the camera picture gets noisy and the rim flickers against the sky. If the status line turns yellow (*lots of flicker near the rim*), expect mistakes and fix them in the review list.

Tips: be the only person moving on the court if you can (the app takes the biggest moving person as you), and turn on **Settings → Show what the tracker sees** to check it: green circle = ball, blue mark = your feet, blue lines = court.

---

## 3. What's in the app

- **Analyze a recording** (v4): counts every shot in a video from the Camera app, then a review list to replay and fix each shot
- **Live make/miss counting** from the camera (beta), with a voice coach (English or Spanish) and a big MAKE / MISS flash on screen
- **Shot chart with 11 zones** (corner 3s, wing 3s, top 3, baseline mids, elbows, top mid / free throw, paint), colored Hot / OK / Cold
- **9 drills:** Free shooting, 5-spot 3s, Mid-range pull-ups, Speed stop → pull-up, Hang dribble → step-back 3, Finish over the big (chair drill), Mikan 60 s, Beat the clock 3s, Free throws × 20
- **Score out of 100 + coach's notes** after every session (cold and hot zones, fatigue, streaks, next steps)
- **History** with an all-time shot chart, plus a **CSV export**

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
   - **v4 — repeated picture check:** if almost no pixel changed since the last picture (`repeatPixels`, 24 by default), it's the same camera picture handed over again, so it's skipped (`dup`). Safari does this when the screen refreshes faster than the camera.
   - First it checks whether the camera moved: about 700 sharp points (rim, backboard edges) are compared, and the frame is lined up with the background (`_register`). If the same shift lasts 8 frames, the window moves with the rim (`followRim`).
   - A pixel counts as "changed" only if it differs from **all** its background neighbors (`lo`/`hi`), so tiny shakes don't create fake balls. Brightness changes (auto-exposure) are subtracted first.
   - Changed pixels are grouped into *blobs*; ball-sized, round blobs become **candidates**. Color is optional (`colorMode`: `any` by default).
3. **Rim units:** positions are converted to `u` (left/right) and `v` (up/down). `1` = one rim width, `(0,0)` = rim center, `v < 0` = above the rim.
4. **Flicker filter (v3, `ShotTracker._unstick`):** remembers where candidates showed up in the last 1–1.5 s. A candidate in a spot that keeps lighting up (in 25%+ of recent frames) is dropped. Each candidate is also marked *fresh* if nothing was at that spot a moment ago. The same history drives the flicker meter (`busy`) that the app shows as a warning.
5. **ShotJudge:** `idle → attempt → make / miss / cancel`.
   - While idle it follows every candidate. A **shot starts** only when one flies a smooth path (4+ sightings in frames close together, moving on every step, same size, 3+ fresh) with 2+ sightings above the rim. v4: a sighting at exactly the same spot a split second later is dropped as a repeat instead of failing the flight.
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
Screens, camera/video, rim setup (with the zoomed view), drawing on top of the video, buttons, timer, voice, saving, history and CSV. Each section is numbered 1–9 in its header comment. v3 added `APP_VERSION` (top of PART 4), the **touch pause** (`touchUntil` / `settling`, used in `onFrame`) and the **update check** (`checkForUpdate`). v4 adds the **ANALYZE A RECORDING** section near the end: `S.an.phase` goes `setup → running → review`; `anStart` plays the video from 0, `anTick` moves the progress bar and changes the speed (faster while it still sees 27+ pictures per second of video, slower below 24), `anFinish` opens the review, and `renderReview` / `watchShot` / `reviewAdd` are the review list.

### Tests (kept outside the app)
- Simulated shots (swishes, bank shots, rattle-ins, front/back-rim misses, airballs, off the glass) at 30 and 60 fps, with blur, noise, dropped frames, a lighting change and a person walking by: 44/44 checks pass.
- The whole app in a fake browser (every button, rim and court setup, analyze → review → save, drills from a recording, automatic speed, version/update check, touch pause, camera pictures repeated 3×): 159/159 checks pass.
- **Your real court videos:** Dec 24 = 16/16 shots called right (also with every picture repeated 2–3×, simulated shake, bumps and a rim tapped slightly off). Dec 27 sunset recording = 0 fake shots. Dec 30 free throws = 5/5. The answers are in `tools/truth/` in the dev kit, so every future change is re-checked against your court.

---

## 5. Known limits in v4

- **Not tested live yet.** The repeated-picture fix is checked on your recordings and in the app test, but your next court session is the real test (both ways).
- **Analyzing takes time.** It plays the video at up to 3× speed, so a 9-minute video takes about 3–9 minutes, with Safari open and the screen on. If you switch apps, it continues when you come back.
- **Big videos.** iPhone may take a moment to prepare a long video when you pick it. 1080p and one drill per video keep it quick.
- **Low light.** At sunset and at night without court lights the camera picture gets noisy. The flicker filter helps, but daylight is best.
- **Camera far away.** In your Dec 30 videos the rim was small on screen. It still counted 5 of 5, but closer (6–10 m) is safer.
- **Far side of the court is less precise** for shot spots (2 vs 3 on the line). Near and middle spots are accurate.
- **One player, one ball.** Other people moving can be mistaken for you; a second ball near the rim can confuse the make/miss call.
- **Ball-handling drills** (front camera, dribble counting) come later.

---

## 6. Your clips for tuning

- Phone on a tripod, **landscape, 1080p at 60 fps** (Settings → Camera → Record Video)
- **Side view** (free-throw line extended, 6–10 m away): about 50 shots, with makes, misses, rim-outs, a few bank shots and layups
- **Baseline-corner view** (about 45°): about 30 shots
- If you play at night, one clip **under the lights**
- Keep each clip **2–3 minutes** so it uploads easily. Write down your real makes/attempts for each clip so we can compare.
- **Best now: the same video you analyzed.** If the app got shots wrong, send me that video and the real makes/attempts: I replay it through the exact same code.
- **Screen recordings of the live app** are still useful: they show what the app saw and decided. Start the recording, then don't touch the phone until you stop.
