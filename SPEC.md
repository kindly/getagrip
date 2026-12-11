# Get a Grip — game spec

An original single-click/tap ball game: fire balls into a box, each placed ball
counts down 3 → 2 → 1 → gone as it is hit, and you score a point for every
ball you clear. Inspired by mechanics of a 2007 Flash game, with its own name
and look.

## Platform

- Single `index.html`, plain JavaScript + `<canvas>`, no build step.
- Mouse and touch (one click/tap fires). Mobile first, portrait friendly.
- Hosted on GitHub Pages (user pushes and configures Pages).
- Music: generated with Web Audio (no files). ~70 BPM, dark and soft.
  16-bar form: a 4-bar cycle (Am9–Fmaj9–Dm9–Em7, one chord per bar) with a
  fixed drum groove and melody motif (played by a low pulsing chord synth on a
  16th-note accent pattern, not a bell), played three times; then a closing line
  (Dm9–Fmaj9–Esus4/E7–Am9) with a long fill in bar 15 and a sparse last bar that
  lands on A and swells back to the top. Very fast snare/tom rolls (64ths or
  32nd-triplets) are part of the groove, 1–2 per bar. The groove is fixed per
  game; the motif shifts a few notes each loop. Original progression and melody.
  Starts when a game starts, stops at game over and while the menu is open,
  restarts on redo/resume. Music is OFF by default for now; the ♪ button turns it on (remembered). No sound effects yet.

## Units

All four settings are in **classic units**: 1.0 = the original board height
(top wall to dashed line). The canvas scales to fit the screen, so a bigger
board zooms out rather than changing the ball/power relative to each other.

## Board

- Playing area: `width × height` (classic units), walls on top, left and right.
- Dashed line forms the bottom of the playing area.
- Turret strip below the dashed line, 0.215 × classic height tall
  (decoration + turret; measured from the original). It is not part of play.

## Turret

- Shape (measured from the original): a dome of radius 0.0792 on a rectangle
  of the same width running to the page bottom. The barrel pivots at the dome
  centre, 0.141 below the dashed line; pointing straight up its tip stops
  0.0093 below the line.
- The ball spawns in the barrel mouth, so flat shots start low in the strip.
- Swings automatically at **constant angular speed**, instantly reversing at
  each end; default **5 s from one end to the other** (tunable).
- Swing range ±88° from vertical; anything hanging below the board is clipped.
- One click/tap anywhere fires in the current direction.
- Cannot fire while a ball is moving or growing.

## A shot

1. The ball spawns in the barrel mouth, diameter = `ball` setting, number **3**.
2. Friction has two phases, for suspense at the end: drag `dv/dt = -v/τ` until
   the ball is down to a **crawl speed**, then a gentle constant slow-down over
   the **crawl time** to a stop, so the ball visibly creeps before it settles.
   τ is solved so the original straight-up shot still takes 6 s of Normal time
   (a longer crawl makes the fast part quicker). The launch speed is solved so
   that with no interruptions it travels exactly `power` classic units before
   stopping.
3. Bounces off walls and placed balls are **perfectly elastic** (speed kept,
   direction reflected); only friction slows it.
4. Placed balls are **fixed** — they never move.
5. Each collision with a placed ball is a **hit**: that ball's number drops by 1.
   Every collision counts, including repeated hits on the same ball in one shot.
6. A ball at **1** that is hit **disappears** (pop/shatter animation) and the
   player scores **+1**. The fired ball still bounces off it as normal.
7. A hit that doesn't clear a ball gets a short flash/pulse animation.
8. The number on each ball rotates as the ball rolls (spin follows travel).

## Crossing, retakes and death

A ball has **crossed** once it is entirely above the dashed line.

| Case | Result |
|---|---|
| Ball never fully crosses and stops (whether or not it hit anything) | **Retake**: board restored to before the shot (any hits undone), shot is free, redo not used |
| Ball has fully crossed and then touches the dashed line while moving | **Game over** |
| Ball has not fully crossed yet and starts moving downward | **Game over** |
| Ball stops fully above the line | Grows (see below) — touching the line while growing is fine |

## Growing

- When the ball stops (and has crossed), it grows until it touches a wall,
  another ball, or the dashed line, then becomes a placed ball showing 3.
- Hits only happen from the moving ball; a growing ball touching others is not
  a hit.

## Redo

- **Optional setting** (part of the settings code, `-R0`/`-R1`); **off in Original**.
- When on: **one redo per shot.** After a shot resolves (placed, or game over), a Redo
  button appears until the next shot is fired.
- Redo restores the full state from just before the shot (board, score, numbers,
  turret angle and swing direction) and lets the player fire again.
- The second attempt is final (no redo of the redo).
- Redo can undo a game-over shot.

## Score & game over

- Score = number of balls cleared.
- **Shots** are counted alongside the score: every shot that sticks (a placed
  ball, or the shot that ends the game). Retakes and redone shots don't count.
  Shown in the top bar ("14 shots") and on the game-over screen ("cleared in 23
  shots"). Display only: not stored with high scores and not used for ranking.
- Game over only by the dashed-line rules above.
- Game-over screen: score, settings summary, best for these settings, Redo (if
  still available for that shot), Play again, Settings.

## Settings (start screen)

| Setting | Range | Step | Original |
|---|---|---|---|
| Width | 0.6 – 2.0 | 0.1 | 1.0 |
| Height | 0.6 – 2.0 | 0.1 | 1.0 |
| Ball diameter | 0.02 – 0.12 | 0.01 | 0.05 |
| Power | 0.6 – 3.0 | 0.1 | 1.4 |
| Redo | off / one per shot | – | off |

- Labels: Board width, Board height, Ball size, Shot power. Values are shown as a
  **percentage of the original** (e.g. Width 120%, Ball 60%).
- "Reset to original" button resets all four and redo.
- Players see a **readable summary** rather than the code: "Original" when nothing
  is changed, otherwise only what differs, e.g. "Width 120% · Ball 60% · Redo on"
  (top bar, settings, game over, score sheet, live lobby/result).
- The code (e.g. `W10-H10-B05-P14-R0`) is still the key for high scores and is
  used for sharing: **Share these settings** gives a link `…/#s=CODE` (phone share
  sheet, or copied). Opening it loads those settings (saved), with a short message;
  a bad code says so. Hidden while setting up a live match.
- Score sheet: tapping a row loads its settings.

## Speed (menu, not part of the settings code)

| Speed | Original straight-up shot |
|---|---|
| Normal (default) | 6 s |
| Fast | 3 s |
| Very fast | 1 s |

Physics runs in "Normal time" and is fast-forwarded, so the same shot gives
exactly the same result at every speed; speed only changes how long you wait.
Turret sweep is fixed at 5 s. The crawl scales with speed like everything else.

**Feel (temporary tuning)**, a collapsed block on the settings screen: Crawl
speed (0.4–4 ball widths/s, default 0.4) and Crawl time (0.5–4 s, default
2), with Reset feel. Per device (localStorage), not part of the settings code
or high scores, and not synced in live matches. To be fixed in code once tuned.

## Emulated collision bug (always on, balls only)

Copies the original's Flash-style collision: the ball moves in fixed frames
(30 per Normal-time second, split only when fast so it can't tunnel), any
overlap with a placed ball is a hit and reflects the velocity, and nothing
pushes the ball back out. A contact can then stay overlapping for several
frames and shudder, scoring a hit each frame (up to clearing a fresh 3). If the
ball stops while overlapping, it is nudged out before growing.

## High scores

- Stored in `localStorage`, keyed by settings code. No global high score.
- **One top score per settings combination**, with its date.
- Score sheet screen: every combination played (code, top score, date).

## Repo

- `git init` in this folder; the user handles push + GitHub Pages.

## Open / to tune later

- Visual style (completely new look). Name decided: Get a Grip.
- Exact swing range, ball growth speed, and the hit/clear animations.
- Sound.

## Live match (two-link WebRTC, no signaling service)

- Settings screen → "Play live with a friend". Host gets an invite link
  (`#join=o1.…`, ~500–800 chars: compressed SDP) to send by any messenger.
- Friend opens it → their game shows a reply code (`r1.…`) with Copy/Share.
- Host pastes it into the paste box (Paste button or long-press) → Connect.
- Free public STUN (Google) only, no TURN: some network combinations may not
  connect. Clear "failed / expired, make a new invite" messages.
- Lobby: host taps Start → shared countdown on both, drawn as a ball that
  is "hit" 3 → 2 → 1 (game flash) and then pops (game burst) as play starts.
- Host's settings (W/H/B/P/R) apply to both; Speed stays per player.
- Score, shot count + board sent after every shot (and on retake/redo/finish).
  The friend's shot count shows on the 👁 button, the "out" screen and the result screen.
- 👁 button in the top bar shows the friend's score; **tap** it to see their
  board full size (updates live), tap anywhere on it to close. Also "Watch
  your friend" on the "out" screen while waiting.
- When you die: with redo available you choose Redo or Finish; otherwise you
  finish automatically. Result screen (both scores and boards) once both have
  finished, or the friend's connection is gone (last score shown).
- Host can change settings without reconnecting, in the lobby and on the
  result screen ("Change settings" → settings screen → Start match / Back).
  The guest sees the chosen settings update live; no approval needed. Never
  mid-match.
- Host can Rematch (same connection; uses the host's current settings). Either can Leave.
- Live scores count toward the normal per-settings high scores.
- Menu during a match: Resume / Leave match.

Later: one-way results link (score + board in a URL), reply-as-link handover.
