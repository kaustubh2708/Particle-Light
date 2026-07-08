# Particle Light — Memory Core

A hand-gesture-controlled 3D particle visualization: a "brain activity" sphere of glowing nodes firing signals across their connections, floating in a twinkling starfield, styled as a Jarvis-like holographic memory core. Everything runs in the browser from one file — `particle-light.html`. Your webcam tracks your hand, draws its glowing skeleton on screen, and drives the scene.

## Quick start

1. Open `particle-light.html` in Chrome or Edge.
2. Allow camera access when prompted.
3. Raise a hand — the outline appears and the gesture list is shown top-right.

Requires an internet connection (libraries load from CDNs). If the camera is blocked when opening the file directly, serve it locally instead:

```bash
cd "Particle light" && python3 -m http.server
# then open http://localhost:8000/particle-light.html
```

## Gestures

| Gesture | Effect | Outline color |
|---|---|---|
| ✋ Open hand, slide any direction | Spins the sphere; release to "throw" it with inertia | Green |
| 🤏 Pinch (thumb+index), then spread / close | 3D zoom in / out (camera dolly) | Orange |
| ✊ Fist | Freezes all rotation until you spin again | Red |
| 🖐🖐 Two hands up | Roles lock: **right hand spins/freezes, left hand zooms** — no interference | Per hand |
| No hand | Rotation drifts back to a slow auto-spin | — |

## What's on screen

- **Neural sphere** — 1,500 nodes placed on a Fibonacci sphere (radius 11), each linked to its 3 nearest neighbours (~2,600 links). 14 gold-tinted "memory" nodes are scattered among them.
- **Firing waves** — every 0.2–0.7 s a random node fires; the signal spreads outward hop-by-hop (breadth-first, 6 hops, 75 ms per hop). Activated nodes flash orange-white and decay exponentially; links brighten with their endpoints. The core glow pulses with overall activity.
- **Holo shell & gyro rings** — faint wireframe lat/long shell around the sphere plus two slowly precessing rings (cyan, orange).
- **Starfield** — 2,400 stars rendered with a custom shader (soft core + cross flare, per-star twinkle), independent slow rotation.
- **HUD** — title, mode chip (IDLE / SPIN / ZOOM / FROZEN), live readouts (nodes, links, activity, zoom, spin, detected hands), gesture list, scanline + vignette overlay.
- **Hand overlay** — 21 landmarks per hand drawn as a glowing skeleton on a 2D canvas, mirrored to match your movement; green motion trail while spinning, dashed pinch ring while zooming.

## How it works

### Rendering (Three.js r128)

All particles are `THREE.Points` with custom `ShaderMaterial`s and additive blending. Node color/size buffers are rewritten every frame from an `energy` array (the firing simulation). The whole sphere lives in a `world` group — gestures rotate that group; zoom moves the camera along its view axis (a real 3D dolly, smoothed with an exponential lerp).

### Hand tracking (MediaPipe Tasks Vision 0.10.14)

`HandLandmarker` runs in VIDEO mode on the webcam feed (640×480, up to 2 hands, GPU delegate with CPU fallback). Each frame yields 21 normalized landmarks per hand plus handedness. Landmarks are mirrored and cover-fit mapped to the screen for the overlay.

### Gesture engine

Per frame, each hand is reduced to a few scale-invariant features:

- `pinch` = distance(thumb tip, index tip) ÷ distance(wrist, middle knuckle)
- `ext` = number of extended fingers (tip clearly further from wrist than its middle joint)
- `isOpen` = ext ≥ 3 and pinch > 0.7 · `isFist` = ext = 0 and pinch ≥ 0.45

**Zoom** engages when `pinch < 0.40` with fingers curled (`ext ≤ 1`). While engaged, the camera distance is multiplied by `(prevPinch / pinch)^1.35`, rate-capped to ±7.5% per frame. It releases *instantly* when `ext ≥ 3` or `pinch > 1.35` — this is the fix that stops a hand opening after a pinch from registering as a zoom.

**Spin** uses the palm-center velocity (exponentially smoothed) mapped to angular velocity (gain 3.1, clamped ±3.4 rad/s). When the hand leaves or closes, the velocity persists and decays slowly toward the auto-spin — the "throw" inertia.

**Freeze** sets a `frozen` flag that damps rotation to zero quickly and suppresses auto-spin until the next open-hand slide.

**Two hands**: handedness (mirrored for selfie view) locks the right hand to spin/freeze and the left to zoom, eliminating gesture conflicts entirely. A single hand can still do everything. A hand unseen for 0.35 s releases its gesture.

## Tuning knobs (constants near the top of the script)

| Constant | Default | Meaning |
|---|---|---|
| `NODE_COUNT` / `RADIUS` | 1500 / 11 | Sphere density and size |
| `ROT_GAIN` | 3.1 | Spin sensitivity |
| `ZOOM_EXP` | 1.35 | Zoom sensitivity |
| `AUTO_SPIN.y` | 0.12 | Idle rotation speed (rad/s) |
| `camDistTarget` clamp | 15–95 | Min/max zoom distance |
| Pinch engage / release | 0.40 / ext ≥ 3 | Zoom thresholds |
| Energy decay | `exp(-2.4·dt)` | How fast pulses fade |
| Fire interval | 0.2–0.7 s | How often waves start |

## Embedding in a website (portfolio)

Three files ship in this folder:

- `particle-light.html` — standalone, full-screen, camera starts on load.
- `particle-light-embed.html` — portfolio version: the scene animates immediately, the camera only starts when the visitor clicks **◉ ENABLE HAND CONTROL** (click again to stop), rendering pauses automatically when scrolled out of view, and the side panels hide at small sizes.
- `embed-example.html` — a working example of a portfolio section embedding the app.

Drop it into any site section with an iframe:

```html
<iframe src="particle-light-embed.html" allow="camera" loading="lazy"
        style="width:100%; height:72vh; border:0;"></iframe>
```

Two requirements: the `allow="camera"` attribute (without it the camera prompt can't appear inside an iframe), and hosting over HTTPS (GitHub Pages, Vercel, Netlify are — browsers block camera access on plain http). Host the file on the same domain as the portfolio. This works identically in plain HTML, React/Next, Vue, etc. — in JSX it's the same tag with `allow="camera"`.

## Limitations

Tracking quality depends on lighting and distance from the camera. Handedness assumes a selfie (mirrored) view. Safari may require localhost/https for the camera. The two CDN dependencies (Three.js from cdnjs, MediaPipe from jsDelivr + Google model storage) mean the page needs network access on first load.
