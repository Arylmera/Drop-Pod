# Harness engineering — intro talk (two deck variants)

## Context
A 30-minute session for developers and testers new to AI agents: 15-18 minutes of talk, then Q&A. Teaches harness engineering principles, with Geneseed as the worked example.
Target: no code project. Presentation material to open and present from the work machine.

## Decisions
- English slides and English speaker notes; 15 slides, timing in each note (about 17 minutes, Q&A from slide 15).
- Angle: about 70 % principles (asked vs. enforced, constitution, gates, proof before "done", specialists, memory, human ownership), about 30 % Geneseed.
- Two variants with the same content and the same notes: `deck-terminal.html` (console look, text-led) and `deck-blueprint.html` (diagram-led). Pick one on the day.
- Self-contained offline HTML: no CDN, no web font, no install. Slide 13 is an illustration with simplified output, marked as such. There is no live demo.

## Apply
1. Open `deck-terminal.html` or `deck-blueprint.html` in a browser (double-click).
2. Use F for fullscreen. → / Space / PageDown go to the next slide, ← / PageUp to the previous one, and Home / End jump to the first / last slide. `#N` in the URL opens slide N.
3. Press N to show or hide the speaker notes. The notes panel shows on the same screen, so hide it before you share your screen.
4. Ctrl+P exports one slide per page to PDF. Turn on "Background graphics" to keep the dark background.

## Files
- deck-terminal.html — variant O1: dark console look, monospace, more text
- deck-blueprint.html — variant O2: blueprint look, diagram on almost every slide
