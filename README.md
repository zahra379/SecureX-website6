# Secure X Q&A - Mobile Overflow Fix (v2)

## What was fixed
- Hardened `html, body` with `max-width: 100%` and `overflow-x: clip` to prevent horizontal scrolling on mobile.
- Added `min-width: 0` on Grid/Flex children (`.qa-layout > *`, `.cats`, `#qa`, `.qa li p`) so long Arabic text/URLs never push the page wider than the phone screen.
- Kept inputs at `16px` on mobile to prevent iOS Safari auto-zooming and breaking layout bounds.

## Upload
Upload `index.html` and `.nojekyll` to your GitHub Pages repository root and hard-refresh your phone (`Ctrl+F5` / clear site cache).
