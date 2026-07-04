# Dr.Strange Effect For Claude Prompt
Build a single-file HTML/CSS/JS webcam hand-tracking visual effects app called "Sling Ring — Mystic Mandala," inspired by Doctor Strange, using MediaPipe Hands for hand tracking.

VISUAL THEME: Gold/orange mystic mandala aesthetic (not the reference's red/orange combat theme). Dark background, dimmed webcam feed behind the effects (opacity ~0.55, slightly desaturated), full-screen canvas overlay for effects.

SETUP:
- Load MediaPipe Hands (@0.4.1675469240) and Camera Utils (@0.3.1675466862) from CDN
- Video element (mirrored horizontally) behind a canvas; both fixed full-screen
- Start screen with title, instructions, and an "Open The Portal" button that requests webcam permission
- Show a clear on-screen error message (not a blank/white screen) if camera access fails
- Top HUD with status badges: Hand Trace, Mandala, Portal Blast, Sling Trace — each lights up gold when that effect is currently active
- FPS counter in the corner

HAND TRACKING BASICS:
- Track up to 2 hands
- Helper to classify each hand's gesture: "all fingers extended" (open palm) vs "index finger only extended" vs raw per-finger extension flags, based on comparing tip-to-wrist vs pip-to-wrist distances
- Helper to measure palm span (sum of two diagonal palm landmark distances) as a proxy for how close the hand is to the camera
- Draw the full MediaPipe hand skeleton overlay (21 joints + connections) as a translucent white overlay on each detected hand

EFFECT 1 — Palm Mandala (open palm):
- When a hand shows all fingers extended, spawn a gold mandala centered on the palm, following the palm position smoothly
- Mandala SIZE maps continuously to palm span (closer to camera = bigger; default/base size should be generous, around 140px radius minimum, scaling up to ~400px when very close)
- Mandala visual: layered gold sacred geometry — outer notched ring, rotating hexagram (two overlapping triangles) layers, concentric rings, radial sun-ray ticks, glowing core "eye" — all rotating slowly and continuously, with a pulsing glow
- When palm span grows quickly (hand pushed toward camera), trigger a "portal blast": an expanding gold shockwave ring plus a burst of spark particles
- CRITICAL: the mandala must respawn fresh every single time a palm opens — track each hand slot's mandala reference and force-clear/respawn it whenever that hand slot was absent on the previous frame, don't rely solely on radius-decay-based "is it dead" checks, since fast open/close cycles can leave stale state
- When the hand closes or disappears, the mandala should shrink out and fade rather than vanish instantly

EFFECT 2 — Palm Clap Burst:
- When both open palms come within ~70px of each other, trigger a "clap": spawn 4 mandalas of IDENTICAL size (matching the normal palm-mandala size formula, not random sizes), all stacked at the same clap point
- Each of the 4 stacked mandalas should spin at a slightly different offset speed so they read as layered rotating rings, not a static stack
- They should linger, continuously spinning, for several seconds before fading out (not disappearing quickly)
- Include a cooldown (~700ms) so rapid re-clapping doesn't spam bursts
- Include a burst of spark particles at the clap point

EFFECT 3 — Explosion + Vibration (chained off Effect 2):
- After a clap-burst exists, if the user then spreads both open palms wide apart (>~220px) while also pushing them toward the camera (palm span growing quickly), trigger an explosion: each stacked mandala flies outward in a random direction with jittery vibration motion, spinning faster, shrinking, and fading over about 1.4 seconds
- Simultaneously trigger a whole-canvas screen-shake/vibration effect (random small translate offset per frame, decaying exponentially over time) to sell the impact
- Add another spark burst at the moment of explosion

EFFECT 4 — Index Finger Trail ("Sling Trace"):
- When a hand shows index-finger-only extended, draw a smooth glowing gold trail following the fingertip, using Catmull-Rom spline interpolation between recent points for smoothness, with three layered stroke passes (soft wide glow, medium glow, bright thin core) and time-based fade-out (~900ms point lifetime)
- Track left/right hand trails independently so two fingers can draw two separate lines simultaneously

EFFECT 5 — Dual Index Red Streaks:
- When BOTH hands simultaneously show index-finger-only extended, in addition to the normal gold trails, spawn a dense burst of short RED streak line segments radiating outward from each moving fingertip (perpendicular jitter + directional length based on movement speed), with glow, that quickly fade out
- Streak density should scale with how fast the fingertips are moving

EFFECT 6 — Ambient 3D Dust Motes:
- Around each active mandala, spawn ghostly low-opacity gold dust particles that spiral slowly inward toward the mandala's center, shrinking and dimming as they approach it, to suggest depth/being pulled into the portal — kept very subtle (low alpha, additive blending) so it never obscures the person on camera

RENDERING NOTES:
- Use globalCompositeOperation = 'lighter' for all glow-based effects so they add light rather than darken
- All particle/trail classes should have a life/decay value and an `alive` getter, with arrays filtered each frame to remove dead entries
- Keep the whole thing in one HTML file, vanilla JS, canvas 2D API only (no external effect libraries)
