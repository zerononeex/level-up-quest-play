# Level Up Quest

A free kids' question game — math first (Kindergarten to Grade 8, BC curriculum), expanding later to English, Science and Coding. Starts as a study tool for my own boys; no ads, no accounts, no server, no data collection — everything lives on the device in localStorage.

## Status
Design is FINAL (2026-12-03). Every screen and all 15 original math types were designed (Rounding joined as the 16th on 2026-12-04) and approved with the owner. Build has not started yet.

## The spec
**[SPEC.md](SPEC.md) is the single source of truth.** It contains:
- The notebook-paper theme and every screen's final layout (main menu, subject select, math menu, question screen, dashboard, calendar, settings)
- All 15 math types with their per-type rulings (vertical columns, long-division bracket, Canadian money, big analog clock, two-box fraction entry, comparing signs you can tap or drag, and more)
- The universal (i) hint system — every generated question generates its own hint
- 4,000 generated questions per grade, K–8 (generated on the fly, never stored)
- Storage rules: counts for every answer (right/wrong per topic/grade/day), plus one small record per first-try miss (newest 1,000, tagged by pattern) for the Trends screen

## Build notes
- Single-file HTML app (`index.html`, inline CSS/JS), GitHub Pages friendly, works offline
- Counting and money need generated images: the game references an `images/` folder and must stay fully playable with drawn placeholders until the real images land. `IMAGE_PROMPTS.md` (created during the build) holds one ready-to-paste Gemini prompt that generates every required image.
- Play mirror: https://github.com/zerononeex/level-up-quest-play (live after first build is verified)
