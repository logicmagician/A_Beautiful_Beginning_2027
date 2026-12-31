# Audit report
## Run in headless Chromium (390×844, 320×568, 1280×720)
- Message closed mid-flip, open afterwards without a second click: pass
- Escape closes, reopen button works, replay returns to 2026: pass
- No page errors; no horizontal overflow (checked after replay): pass
- Visual check, 390×844 only, before final spacing/timing tweaks: opening, mid-flip, message, garden. The tweaks were re-run functionally, not re-viewed.

## Code inspection only
- Only the last digit is in the 3D cube; fixed widths prevent shifting
- Message is called only after the flip resolves (with fallback) and the scene change; about 4.4 s from click
- One animation loop, listeners added once, bursts capped at 160, stale sequences cancelled on replay
- Native dialog provides focus trap and Escape; reduced-motion path; canvas-less fallback still shows the message
- No images, image data, external files or network requests; artwork is Canvas, CSS and one inline SVG
- Two scenes; no character storyline

## Not tested
Safari, Firefox, real phones, tablets, landscape, frame rate, long replay cycles, rapid clicks, reduced motion, screen readers, contrast measurement, background-tab behavior (relies on the browser pausing animation frames). Celebration, replayed and reopened states were not visually reviewed.
