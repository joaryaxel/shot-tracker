# Shot Tracker — v1 (Safari web app)

This app uses your iPhone camera to count makes and misses, colors your shot chart hot or cold by zone, runs drills with a score out of 100, and gives you coaching tips after each session.

Everything is in **one file: `index.html`**. There's nothing to install. Your data stays on the phone in Safari's storage.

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

**To update the app later:** upload the new `index.html` to the same repository (it replaces the old one), wait about a minute, and refresh.

> On your Mac you can open the same link in Safari or Chrome. Use **Test with a video** to try your recorded clips there.

---

## 2. How to set up at the court

| Step | What to do |
|---|---|
| 1 | Put the phone on a tripod **sideways (landscape)**, on the **side of the court** near the free-throw line extended, 4–7 m from the rim. |
| 2 | Keep the **whole rim, the net and about 2 m of space above the rim** in view. Don't zoom in. |
| 3 | Tap **Set rim** → tap near the rim → in the zoomed view, tap the **left edge** and then the **right edge** of the rim. Use the arrows until the orange ring sits exactly on the rim, then tap **Done**. |
| 4 | Pick your spot on the court map (spot drills pick it for you) and start shooting. |
| 5 | If the app gets a shot wrong, fix it with **+ Make / + Miss / Flip last / Undo**. Every fix is saved. |

Why a side view? From the side, the app can clearly see whether the ball dropped **in front of, through, or behind** the rim. From straight behind the shooter, a short miss can look like a make.

---

## 3. What's in v1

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
1. **Crop:** every frame, it cuts a small window around the rim and resizes it so the rim is always **40 pixels wide**. That way the same rules work whether the phone is close or far.
2. **BallFinder:** it compares the window with a slowly learned picture of the empty scene (the *background*). Pixels that **changed** and are **basketball-orange** become ball pixels. Touching pixels are grouped into *blobs*, and the most ball-like blob wins (right size, round shape, close to where the ball should be).
3. **Rim units:** the ball position is converted to `u` (left/right) and `v` (up/down). `1` equals one rim width, `(0,0)` is the rim center, and `v < 0` means above the rim.
4. **ShotJudge:** a small *state machine*: `idle → attempt → make / miss`.
   - Ball seen above the rim twice → a shot is in the air.
   - It draws a straight line between the last point above the rim and the first point below it. If that line crosses the rim line **inside the rim** (`|u| ≤ 0.55`), it's a **pending make**.
   - Ball back above the rim within 0.45 s → it rattled out, so the make is cancelled.
   - Ball falls outside the rim, or disappears without going through → **miss**.
   - If the ball hides in the net, **net movement** can confirm the make.

All the numbers it uses are in `DEFAULTS` at the top of PART 1, each with a comment.

### PART 2 — The court (`Court`)
- FIBA half court in meters. `zoneAt(x, y)` tells you which of the 11 zones a point is in.
- `zoneStatus()` decides Hot / OK / Cold using the targets above.
- `CourtMap` draws the shot chart and lets you tap a zone.

### PART 3 — Drills, score and advice (`Drills`)
- Each drill is plain data, so it's easy to add your own. Copy one, change the spots, shots and target.
- **Score:** spot drills = 80 points for accuracy vs. the target + 20 points for being steady across spots. Timed drills = 90 points for makes vs. the target + 10 for accuracy.
- **Advice:** simple `if` rules (cold zone, hot zone, second-half drop, streaks, too easy / too hard).

### PART 4 — The app
Screens, camera/video, rim setup (with the zoomed view), drawing on top of the video, buttons, timer, voice, saving, history and CSV. Each section is numbered 1–9 in its header comment.

### Tests (kept outside the app)
The tracker was tested with simulated shots: swishes, bank shots, rattle-ins, front-rim and back-rim misses, airballs and off-the-glass misses. It ran at 30 and 60 fps, with blur, noise, dropped frames, a lighting change and a person walking by. **Real court video is the next test.**

---

## 5. Known limits in v1

- **You tell it your spot** (map tap or the drill). Automatic shot location from body tracking comes in Phase 2.
- **One ball, one rim.** A second ball near the rim can confuse it.
- **Strong backlight** (sunset behind the rim) or a **non-orange ball** → use *Ball color → Use the color I tap*.
- **Layups with your hands near the rim** can sometimes be mistaken for the ball. Use the fix buttons and tell me when it happens.
- **Ball-handling drills** (front camera, dribble counting) come in Phase 4.

---

## 6. Your clips for tuning

- Phone on a tripod, **landscape, 1080p at 60 fps** (Settings → Camera → Record Video)
- **Side view** (free-throw line extended, 4–7 m away): about 50 shots, with makes, misses, rim-outs, a few bank shots and layups
- **Baseline-corner view** (about 45°): about 30 shots
- If you play at night, one clip **under the lights**
- Keep each clip **2–3 minutes** so it uploads easily. Write down your real makes/attempts for each clip so we can compare.
