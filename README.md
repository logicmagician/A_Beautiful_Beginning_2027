# A Beautiful Beginning — 2027
A private New Year surprise in one offline file: 2026 flips to 2027, then a code-drawn garden and your message.

**Run:** open `index.html` in a current browser.

**GitHub Pages:** upload `index.html` to a repository, then Settings → Pages → Deploy from a branch → main / root. A published page can be opened by anyone with the link, so don't treat it as private.

**Customize** (inside `index.html`)
- Message: `CONFIG.message` (blank line = new paragraph). Title: `<h2 id="title">`.
- Timing and ambient particle count: `CONFIG`.
- Colors: `:root` variables, the sky gradient in `resize()`, flower colors in `COL`, rabbits in `bun`.
- Artwork: `flower`, `rabbit`, `butterfly`, `bit`.

**Browsers:** written for current Chrome, Safari, Firefox and Edge; only Chromium was tested.

**Limitations:** fonts vary by device; no sound; long message scrolls on phones; while the message is open, garden taps are off.
