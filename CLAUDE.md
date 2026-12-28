# CLAUDE.md — Kitty Unicorn Dolphin Rider

## What this is
A cute, gentle browser game built with my young daughter Vivian (7), who designed it. This
project is also how I'm learning Claude Code, so favor small, readable, incremental changes
over big clever ones, and explain what you changed in plain language.

## Golden rules (do not break these)
- Everything lives in ONE self-contained file: `index.html` (HTML + CSS + JS together).
- No build step, no npm, no frameworks, no external libraries, no separate asset files.
- Must run by just opening the file in a browser. **The GAME is fully offline** — the only
  network call in the project is the high-score board, and every one of those is wrapped so
  failure is normal: no scores shown, nothing submitted, gameplay untouched. If you add a
  feature that *requires* the network to play, that's a rule change to discuss first.
- All art is drawn with canvas 2D (plus a few emoji for scenery). No image files, no sprite
  sheets, no loaded fonts.
- Works with BOTH touch (tap/hold) and mouse (click/hold), plus Space/Enter on a keyboard.
- Kid-friendly: gentle pace, forgiving, bright and happy. No violence, nothing scary.
- Vivian's art and design choices are the heart of this. Don't "improve" the look or the
  feel without asking — fix bugs, add what's requested.

## The game
You play a "kitty unicorn" — a pink cat with a unicorn horn and ears — riding a dolphin
across the ocean. Press and hold to rise, release to dive; collect gems, donuts and hearts
while dodging spiky shells. Endless.

## Controls
- In water: press/hold (touch, mouse, or Space) → dolphin rises. Release → it sinks.
- In the air: you're ballistic — gravity brings you back down. Leaping out of the water and
  arcing through the sky is the signature move.
- The world auto-scrolls; the dolphin holds a fixed x position and only moves up/down.
- Enter or click starts / restarts the game.

## What's actually built (all working)
- **Hand-drawn hero**: the dolphin (gradient body, animated tail and flipper) ridden by
  Vivian's redesigned kitten — lavender, chibi proportions, a rainbow mane that drifts, a
  flower crown, a rainbow-striped horn, closed happy eyes, blushed cheeks and a paw that
  waves. Everything on the cat is outlined; that dark line is what makes it read as a
  drawing rather than soft blobs.
- **DO NOT REDRAW THE DOLPHIN.** It was attempted five times across one session and every
  version was worse — "closer", then "looks like a shark", then "worse". It already has what
  matters: a long snout, a rounded body, a friendly eye and a big smile curve. When someone
  says the hero looks wrong, change the cat. Isolate one animal at a time.
- **Two-zone physics** with a wavy animated water surface; sky above, ocean below.
- **Splash system**: 30 particles at each surface crossing.
- **Web Audio from scratch** — collect, donut, heart, hit, splash, the rainbow's rising
  arpeggio and the x2 fanfare, all synthesized in code (no audio files). Unlocked on first
  tap. Each one is deliberately a different shape so you can tell them apart by ear.
  **Sound on/off**: a speaker button in the top-right corner of the start screen and the
  pause menu (`soundButtonRect()` is the pause button's corner, which is free on those
  screens), or the M key. Every sound connects to one master volume, `soundOut`, never
  straight to `audioCtx.destination` — connect new sounds the same way or the mute button
  won't silence them. The choice is saved as `kudr.sound`; only the exact word `off` mutes.
- **Collectibles**: gems (10 pts) spawn anywhere; donuts (50 pts), hearts (+1 life) and
  **rainbows (116 pts)** are **air-only**, so the valuable stuff costs you a leap. They bob
  and drift in.
- **The rainbow** is Vivian's design: a big rainbow inside a rainbow-rimmed bubble with a
  shine and twinkling sparkles. It's the rarest thing in the game (3% of items, rarer than a
  heart — about three per game, but a long run can have more) and the only one with its own
  sound, a five-note rising arpeggio. 116 because 16 is her lucky number. It gets wider spawn
  margins (`RAINBOW_MIN_Y`, `RAINBOW_MARGIN`) than the other sky items because the bubble is
  much bigger, so it stays fully on screen and clear of the waves.
- **Obstacles**: three kinds, all underwater, all costing a life. The **spiky shell** is the
  usual one (~76%); a **sea urchin** and a **jellyfish** turn up now and then (~12% each,
  about 2.6 of each per minute) — Vivian wanted them occasional, not constant. The jellyfish
  is her colour scheme: deep pink dome, darker tentacles. All three shimmer **red** for the
  last 600px (~1.7s), drawn by one shared `drawHazardShimmer()`.
- **Hit boxes are per-kind** (`OBSTACLE_HITBOX`), not one square for all three. The jellyfish
  is a narrow dome with long trailing tentacles, so a wide box would sting you through empty
  water at its sides; its box is also shifted down (`oy`) to cover the tentacles. Don't
  collapse these back into a single box.
- **Seaweed**: background scenery rooted in the seafloor — bubble weed (beaded stems) and
  leafy clumps, mixed, swaying gently. It scrolls at `SCROLL_SPEED` to stay locked to the
  sand, and `updateSeaweed()` is called from `loop()` rather than `update()` on purpose:
  `update()` stops on the start screen but the floor keeps sliding, and frozen weeds growing
  out of moving sand looks broken.
- **Difficulty ramps on SCORE, not time.** `difficultyTarget()` is `score /
  DIFFICULTY_SCORE` (2000), clamped to 1, then everything scales up to `MAX_SPEED_MULT`
  (1.7x) and `MAX_HAZARD_MULT` (2x) and **plateaus**. Time-based punished a beginner for
  surviving and let a strong player coast: at 2000 points a beginner takes ~320s to get
  there, an expert with the x2 bonus ~47s. The x2 bonus therefore cuts both ways — double
  points also means double the rate of getting harder. That's deliberate.
  `warnDistance()` scales with speed so the red shimmer always gives ~1.7s of warning;
  without that, the warning shrinks exactly when you need it most.
- **`difficultyNow` EASES toward the target, it doesn't snap to it.** A doubled rainbow is
  232 points — jumping straight to the new speed would jerk the world 24px/s mid-flight.
  The easing is in `loop()`, not `update()`, with the target forced to 0 when you're not
  playing, so the world visibly calms down on the game-over and start screens.
- **The seafloor position is ACCUMULATED (`worldScroll`), never `elapsed * SCROLL_SPEED`.**
  Multiplying total elapsed time by the current speed makes the floor lurch the moment the
  speed can change. Anything that scrolls must integrate distance, not recompute from `elapsed`.
- **x2 bonus at 6 hearts** (Vivian's idea): `scoreMultiplier()` doubles gems, donuts and
  rainbows — not hearts, which still give a life. Shown as a pulsing gold badge next to the
  hearts, sized from the MEASURED text width. Hearts past `HEART_DISPLAY_MAX` (8) collapse to
  `❤️ xN` so a long row can't run off a phone screen. Crossing into it plays a two-note
  fanfare, fired from `checkDoubleBonus()` on the **transition** — call that after anything
  that changes `lives`, or it'll either never fire or fire every frame. It returns whether it
  played so the heart pickup can skip its own chime: the fanfare **replaces** the heart sound
  on the unlocking heart rather than stacking on top of it.
- **Personal best** in `localStorage` (`kudr.best`), shown on the start and game-over screens.
  Separate from the online board on purpose — something to beat on every run, not just the
  ones good enough for the top ten. Reads/writes are wrapped in try/catch because
  `localStorage` *throws* in some privacy modes rather than returning nothing.
- **Lives (3 to start) and a GAME OVER screen** with the final score and a **Try Again
  button** you have to actually hit — tapping anywhere used to wipe the score before you'd
  read it. Enter still works.
- **Privacy link** (Dec 2026): small underlined "Privacy" in the start screen's bottom-left,
  opening `PRIVACY_URL` (https://sheridan.llc/kudr/privacy/). Google Play requires the policy
  to be linked INSIDE the app, not just on the store page. It opens on RELEASE, not press —
  browsers only allow a new tab from a click/lift — and in the apps both wrappers hand any
  non-game URL to the phone's browser. Its tap area is floored at 44px like other controls.
- **Start screen** with the title, your personal best, **How to play** and **High scores**
  buttons side by side, and a blinking prompt. **No credit line, anywhere public** (Erik,
  Dec 2026): the "Designed and built by 7 year old Vivian, with some help from AI" line was
  taken off the game, the web page's descriptions, both store listings, the Play banner and
  the sheridan.llc pages. Don't add Vivian's name or age back to anything players or the
  stores see without asking; it's fine in code comments and these notes. Tapping a button opens that page; tapping
  anywhere else still just starts the game.
- **Pause menu** (`PAUSED` state): a pause button top-right during play (also Escape / P,
  and automatic when you switch apps), with Resume, Restart, How to play and High scores —
  so the board is reachable mid-run, not only after earning a place on it. **Restart takes
  two taps**: the first arms it for `RESTART_CONFIRM` (3s) and it turns gold ("Tap again to
  restart"); tapping anything else, waiting, or leaving the app stands it down. A stray
  tap must never cost a kid a good run. `restartRun()` saves the abandoned score as the
  personal best if it beat it, but never offers it to the online board. Those pages go Back to
  the paused run; the world is frozen until you resume. Only the buttons respond, so a
  stray tap can't drop a kid back into the ocean.
- **High scores** (`LEADERBOARD` + `ENTER_INITIALS` states), backed by Supabase. Traditional
  3 initials, with All time / This month / This week tabs. Periods are **calendar** periods
  (week starts Monday), not rolling windows, so everyone's board resets together. You're only
  asked for initials if you beat the 10th all-time score — and never if the server is
  unreachable, so the game can't ask for initials it then fails to save.
  Your initials are remembered in `localStorage` (`kudr.initials`) so the entry screen starts
  from last time instead of AAA. The stored value is **validated on read** — anything that
  isn't exactly `^[A-Z]{3}$` falls back to AAA, so a corrupted or hand-edited value can't put
  junk in the boxes. What gets stored is what actually went on the board, so a name the
  blocklist tidied isn't offered back.
- **How-to-play page** (`HOWTO` state): explains the physics (hold to swim up, and that
  dolphins can't fly so you have to jump), then lists every collectible with its value and
  every hazard. Two things keep it honest: the icons are drawn by calling the game's OWN
  drawing functions, and the values are printed from `GEM_VALUE` / `DONUT_VALUE` /
  `RAINBOW_VALUE` / `START_LIVES`. Restyle a sprite or change a score and the page follows —
  don't replace either with hand-drawn copies or typed-in numbers.
  The hazards are drawn mid-warning (`warn: 0.55`) so you learn the red glow here rather than
  the first time it costs a life. The hero is deliberately NOT drawn behind this page — she
  bobs at screen centre, right where the icon legend sits.
- Clouds, a scrolling sandy seafloor, and a responsive HUD that scales to the screen.
- **Feedback layer** (the Nov 2026 polish pass — additive, none of it redraws Vivian's art
  or changes a rule except the one noted):
  - Pickups throw a ring of four-point stars and float a "+10" (`addPopup`, `addSparkles`,
    `drawPickupEffects`). The number is the points ACTUALLY gained, so it doubles with the
    x2 bonus. Pop-ups start above the pickup point, because a pickup always happens on top
    of the kitten's head.
  - A bump makes the hero blink with a soft pink edge glow (`drawHurtFlash`, deliberately
    gentle), and **she can't be hit again for `HURT_TIME` (1.2s)**. That IS a rule change,
    on the forgiving side: two hazards close together used to take two hearts at once.
  - The HUD score rolls up (`scoreShown`) instead of jumping, and the HUD words have a soft
    white outline so they read over treasures and clouds. Only the word "Lives:" is
    outlined — stroking the heart emoji is unpredictable across devices.
  - **Resume counts "3, 2, 1"** (`resumeCountdown`, ticked in `loop()`, drawn by
    `drawPauseMenu()`). `gameState` stays `PAUSED` throughout; `finishResume()` flips it.
    `pauseGame()` always cancels the countdown, so switching apps mid-count can't resume
    the game behind your back. A press during the count is kept, so you can start swimming
    the instant it ends.
  - The game-over and pause panels pop in (`beginScreenPop()`, ended by a `ctx.restore()`
    at the bottom of each panel). It finishes inside `INPUT_GRACE`, so on game over the
    buttons are never tappable while still moving.
  - **The donut's hole is real transparency** (`destination-out`), showing the page's sky
    colour through the canvas. Any image exported with `canvas.toDataURL` has see-through
    pixels there — flatten onto `#87CEEB` first (store screenshots must have no alpha).
- **Landscape only** (Erik's call, Nov 2026: upright, a phone is too narrow to see what's
  coming). The native apps lock the orientation; the website can't, so when the screen is
  taller than wide it shows a "Turn your phone sideways" page (`isPortrait()`,
  `drawRotatePrompt()`), ignores input, and pauses a run in progress. The portrait layouts
  in the page code still exist and still work — they're just not reachable on a phone.
- **One zoom for the whole game** (`zoom` in `resizeCanvas()`): every screen shows the same
  amount of ocean, `GAME_HEIGHT` (540) game units tall, and everything — world, dolphin,
  text, HUD — is zoomed to fit. A phone held sideways zooms DOWN to ~0.7-0.8 (at 1:1 it
  "looks like you're swimming in a puddle", Erik, Nov 2026); an iPad zooms UP to ~1.4-1.9
  (at 1:1 it was a tiny dolphin in a huge ocean). Two things must NOT shrink with it:
  touch-target floors are in real pixels (`realPx(48)`), and the how-to / high score /
  initials pages may grow back to readable size (`pageMaxScale()`). Pointer positions are
  divided by `zoom`; anything new that reads raw screen pixels (`clientX`, `innerWidth`)
  must do the same. Shrinking only the sprites was tried first and was the wrong fix —
  the complaint was the whole scene, not the dolphin.
- **The dolphin's x position is responsive** (`playerHomeX()`): a quarter of the screen
  width, capped at 200px, floored at 90px. On a phone a fixed 200px was over half the screen
  and you couldn't see what was coming.

## Design rules learned from playtesting (don't undo these)
- **Hazards must not look shiny.** A gold/white sparkle on the shells read as *treasure* and
  made players swim toward them. Danger is red; rewards are bright/cyan/pink.
- **Judge underwater art THROUGH the water layer.** The translucent water is painted over
  everything below the surface, so it shifts colours a lot — a pale pink jellyfish reads as
  lavender. I once flagged the jellyfish as looking too much like the pink donut; it doesn't,
  because the jellyfish is always tinted and the donut is always in the untinted sky. Judging
  an underwater sprite in isolation gives the wrong answer.
- **Full-screen pages need a landscape layout, not just smaller text.** A phone held
  sideways is only ~375px tall. Shrinking the how-to page to fit drove its text to ~9px, so
  it switches to two columns instead (`howToLayout().wide`). Scaling alone is not a
  responsive strategy when a child has to read the result.
- **Tap targets need a floor that does NOT scale with the layout.** Scaled pages shrink
  their buttons along with the text; a Back button at `46 * scale` became 30px in landscape.
  Text may shrink, touch targets may not — use `Math.max(floor, natural * scale)`. And anchor
  what follows a floored element to its ACTUAL rect, not to the natural grid, or the floor
  pushes it into the next thing.
- **Draw optional text only when it fits.** The game-over "(or press Enter)" hint fell off
  the bottom on short landscape screens — it now checks `hintY <= viewH - 6` first. That's
  more robust than another viewport threshold, and a phone held sideways has no keyboard
  anyway.
- **Buttons need a floor of 48px, not 42.** Height-based sizing bottoms out in landscape and
  silently lands under the 44pt minimum tap target.
- **Test on phone-sized LANDSCAPE screens, and an iPad.** Every bug Vivian and Erik have hit
  was mobile-only and invisible on a desktop viewport — the dolphin sitting too far right,
  the game-over misfire, and a wedge of missing water caused by a loop that stepped in 20px
  jumps. Check at least 667x375 (small iPhone), 800x360 (small Android), 874x402 (iPhone
  Pro) and 1376x1032 (13" iPad) before calling a visual change done. Touch targets floor at
  44 (Apple's minimum) for small controls and 48 for buttons.

## Compatibility and robustness (from the Sep 2026 QA pass — don't regress these)
- **Older iPads matter** — a 7-year-old is exactly who gets the hand-me-down on iPadOS 15.
  Before using any canvas or web API newer than ~2021, check it exists there or add a fallback.
  - `ctx.roundRect` doesn't exist before Safari 16 / Firefox 112. Without the stand-in at the
    top of SETUP, **every screen crashed** on its first button — a blank blue page.
  - `AbortSignal.timeout` doesn't exist before Safari 16; it threw inside `loadScores`, so the
    leaderboard was silently dead. Always go through `timeoutSignal()`.
- **A press must always be able to end.** `touchcancel` (iOS gestures, notifications), window
  `blur` and `visibilitychange` all release `isPressing`; without them the dolphin rose
  forever. `touchend` only releases when the LAST finger lifts.
- **The game-over block runs once.** It `break`s out of the obstacle loop — two hazards
  overlapping on one frame used to take `lives` to -1 and end the run twice.
- **Screens that appear on their own ignore input for `INPUT_GRACE` (0.6s).** Game over, and
  the initials screen a moment later, would otherwise let a kid still mashing from the last run
  hit Skip on a high score they never saw.
- **Nothing from storage or the network is trusted.** `loadBest()` accepts only `^\d{1,7}$`
  (a hand-edited `-500` made a 0-point run a "new best"). `loadScores()` returns null for any
  non-array body and filters out malformed rows.
- **Leaderboard tabs have per-tab state**: `board[period]` is `undefined` while loading, `null`
  if it failed, an array when loaded, and superseded responses are discarded via
  `boardRequest`. One shared status let a fast "this week" reply mark "all time" as loaded
  while it was still in flight, so it wrongly claimed the board was down.
- **From the Nov 2026 QA pass:**
  - **Read the finger the event is about** (`changedTouches`, not `touches[0]`). While one
    finger held down to swim, a second finger on Pause was read at the FIRST finger's spot,
    so you couldn't pause without letting go.
  - **A button that appears under a finger needs a grace period.** The sound button shows up
    exactly where the pause button was; a double-tap on Pause muted the game. It ignores
    taps for `MENU_TAP_GRACE` after the menu opens.
  - **Leave Cmd/Ctrl/Alt key combinations to the browser**, and count only the LEFT mouse
    button as a press (a right-click's "mouse up" never arrives; the dolphin kept rising).
  - **Resume the audio whenever it isn't `running`**, not only when `suspended` — iOS leaves
    it `interrupted` after a call or app switch.
  - **A page with floored buttons must count those floors when it picks its scale**
    (`boardLayout()`). The high-score page shrank around its fixed-size tabs and Back button
    until Back fell onto the iPhone home bar. And on WIDE screens the Back button now sits
    beside the list rather than under it, which is what keeps the scores at 13px+ on every
    phone instead of ~10px.
  - The reusable fuzzer lives at `~/Desktop/kudr-app/qa/fuzz.js` (NOT in this folder — it
    would be published with the site). Load it into the running game and call
    `runFuzz(frames, seed)`: random taps, touches, keys, resizes, notch insets, broken
    storage and ten kinds of network failure, with every request faked locally so it can
    never touch the real board. It checks for crashes, stuck presses, leaked canvas state
    and impossible states. 60,000 frames ran clean after these fixes.
- **Test the Android app on a real phone, not an emulator.** Erik removed the Android
  emulators from this Mac (Nov 2026) and tests on his Pixel 10 Pro over USB
  (`adb devices`, then `adb -s <serial> install -r app-debug.apk`). The emulator was never
  a good judge anyway: it has no camera cutout (so it hid a doubled-inset bug), ran at
  3-8fps on a busy Mac (the Pixel does 120), and on a fresh boot its "System UI isn't
  responding" dialog and one-time full-screen tip swallow taps. If one is ever needed
  again, create it in Android Studio's Device Manager and check
  `dumpsys window | grep mCurrentFocus` shows the app before trusting a touch test.
- **Testing trap:** when you stub a game function in the console (`spawn = () => {}`), reload
  before the next test. A leftover stub made a whole fuzzer run meaningless.

## Code style
- Code is organized into labeled sections: SETUP, INPUT, UPDATE, DRAW, MAIN LOOP.
- Animate with `requestAnimationFrame`. **All movement is frame-rate independent**: every
  speed is expressed per SECOND and multiplied by `dt`. Never write a per-frame value like
  `x -= 5` — it makes the game run at double speed on a 120Hz screen.
  - Gotcha: because speeds are per-second they're large (~1000). Any constant multiplied by
    a speed must be scaled to match (this is what caused the dolphin to somersault once).
- The canvas is scaled by `devicePixelRatio` so art is sharp on Retina screens. Game logic
  uses `viewW`/`viewH` (CSS pixels), never `canvas.width`/`canvas.height` (device pixels).
- Tuning values (scroll speed, gravity, rise force, spawn rates, tilt) are named constants
  in one block at the top of the script.
- Prefer simple, readable code a beginner can follow over clever optimizations.
- Add short comments explaining the "why," not just the "what."

## How the code actually works
See **[ARCHITECTURE.md](ARCHITECTURE.md)** — draw order, the delta-time and `viewW`/`viewH`
invariants, spawn tables, collision boxes, and an "if you change X, check Y" table. Read it
before any non-trivial change; this file is the rules, that one is the mechanics.

## Working on this file
- **`index.html` needs its `<meta charset="utf-8">`.** GitHub Pages sends `charset=utf-8` in
  its headers, which masked the fact that the file never declared one. Serve it from anything
  else (`python3 -m http.server`, say) and every emoji mangles — the hearts in the lives
  counter render as `a ¤i`. Don't remove that tag.
- **The preview pane snapshots `index.html` as a `data:` URL.** `navigate` and
  `location.reload()` will NOT pick up your edits — close the tab and open a fresh preview,
  or you'll screenshot stale art and think a change didn't apply.
- Handy when checking art: freeze the scene with `update = () => {}; spawn = () => {}`, then
  push items/obstacles in by hand. Set each item's `y` as well as `baseY` — `update()` is
  what normally derives `y`, so a frozen item with only `baseY` renders at `NaN`.

## Installable web app (PWA)
`manifest.webmanifest` + `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` sit beside
`index.html`. That's the same layout `erikrocks/bubble` uses, and it's why the one-file rule
still holds: the rule is about the GAME having no build step or loaded assets, not about the
repo containing nothing else.

- **No service worker, and none is needed.** Chrome dropped that requirement; bubble installs
  without one. Don't add one to "fix" installability.
- **The icons are generated from canvas 2D code**, not hand-drawn files — the same drawing
  API as the game's art. The generator is recorded in ARCHITECTURE.md so they can be redrawn.
- **The icon background is flat on purpose.** A gradient pushed the 512px PNG from 40KB to
  143KB, because smooth gradients defeat PNG compression.
- iOS status bar is `default`, not `black-translucent`: the top of the screen during play is
  pale sky blue, and a translucent bar draws its clock in white on top of it.

## Native apps (iOS + Android) — `~/Desktop/kudr-app`
Separate repo, same arrangement as `bubble-app`: a thin native wrapper per store (Swift
`WKWebView` / Java `WebView`), landscape-locked, app ID `llc.sheridan.kudr`. **Both pull
THIS `index.html` in at every build** — Xcode by file reference, Gradle by a sync task — so
any change here ships in the apps next time they're built. Never edit a copy there. Build
and store steps are in that repo's README.

- The game runs edge to edge in the apps (`viewport-fit=cover`); the HUD, pause button and
  dolphin are offset by the safe-area insets (`readSafeArea()`, re-read twice a second by
  `refreshSafeArea()`), and the how-to / high score / initials pages stay above the home
  bar (`pageH()`). **The iOS wrapper must NOT set
  `scrollView.contentInsetAdjustmentBehavior = .never`** — that made WebKit report every
  inset as 0, so the score sat under the island's side and the Back buttons sat on the home
  bar. It looked like "the insets read 0 in the app" for a week before testing found the
  cause was that one line in `App.swift`, not the game.
- Android does the same — NO native padding around the camera cutout. It had some at
  first, and on a real Pixel 10 Pro the inset was applied twice (a navy bar down the left,
  then the score pushed in again). **Emulators have no cutout and no real GPU load: check
  layout and speed on a real phone.** The game runs at 120fps on that Pixel; the emulator
  managed 3-8fps on a busy Mac and said nothing true about performance.

## Hosting — DONE, live
**<https://kudr.sheridan.llc>** — GitHub Pages from `erikrocks/kitty-unicorn-game`, custom
domain set by the `CNAME` file, HTTPS enforced. DNS: `CNAME kudr → erikrocks.github.io` in the
sheridan.llc Cloudflare zone, **DNS only (grey cloud)** — proxied, GitHub can't renew its
certificate. **Push to `main` and it redeploys.** Nothing else to configure.

**Moved from `kudr.eriksheridan.com` in Dec 2026** so the game lives under the company that
publishes the apps. A Pages site can have only ONE custom domain, so the old address is a
Cloudflare redirect (eriksheridan.com zone: the `kudr` record proxied, plus a Redirect Rule
sending every path to the same path on kudr.sheridan.llc). Don't put the old domain back in
`CNAME`. One side effect: the web version's saved best score, initials and sound setting
live per address, so they didn't carry over (the apps are unaffected — they bundle the game).

Why a subdomain and not a path like `eriksheridan.com/kudr`: a custom domain on a GitHub
*project* repo serves ONLY that repo, so a path pointing at a different repo always 404s.

**Verifying a deploy:** the Pages builds API (`/pages/builds/latest`) reports a *stale commit
sha* — polling it will look like the deploy hung when it already shipped. Check the actual
bytes instead:
```
curl -sS -o /tmp/live.html "https://kudr.sheridan.llc/?cb=$RANDOM"; diff /tmp/live.html index.html
```

Separately: `erikrocks/eriksheridan.com` now has **Enforce HTTPS on** (flipped Sep 2026),
and the apex is no longer a resume — it's a menu linking to this game, EBAAPL and
`resume.eriksheridan.com`. Full architecture lives in that repo's `CLAUDE.md`.

## Roadmap (later — one at a time, don't build ahead)
1. ~~Gem types worth different amounts~~ — done (gem 10 / donut 50 / heart +1 life).
2. Customization shop: spend points on kitty outfits/colors and dolphin colors.
   (`// TODO:` hooks in `drawHero()` and `draw()`.)
3. Dolphin upgrades: colors or a horn that affect speed or jump height.
4. Save progress (unlocks) to `localStorage` — the personal best already lives there.

~~High scores~~ — done. Supabase project `kudr-leaderboard`, table `public.scores`, RLS
allows SELECT and INSERT only (verified: PATCH and DELETE match zero rows). The publishable
key in `index.html` is meant to be public. **Free-tier Supabase pauses after ~7 days with no
activity** — and it DID, around 2026-09-24. The symptom is that the project hostname stops
resolving entirely (NXDOMAIN), not an HTTP error. Fix: Restore the project in the Supabase
dashboard. The game degrades correctly while it's down: no board, no initials prompt, no crash.
**Kept awake since Oct 2026** by a daily GitHub Action in `erikrocks/bubble`
(`.github/workflows/keep-leaderboard-awake.yml`). Bubble's board lives in this SAME Supabase
project (table `bubble_scores`), and the job reads one row from both `bubble_scores` and
`scores`. Nothing to add here. A red run means the project already paused (restore it in
the dashboard); GitHub disables scheduled workflows after 60 days without commits to bubble.

Dropped: an "underwater section" the dolphin dived into. It was one unexplained line in the
original roadmap, Vivian never asked for it, and the ocean is only ~300px deep so there was
nowhere to dive to. Don't reintroduce it without her asking.

## How I like to work
- I'm learning, so after a change, tell me how to run/test it and what to look for.
- When you finish a feature, offer a one-line "next we could…" suggestion, but don't build it
  until I ask.
- Keep it concrete — I'd rather get the file running than read a long explanation.
- `main` holds the last known-good version. Do work on a branch so we can always get back.
