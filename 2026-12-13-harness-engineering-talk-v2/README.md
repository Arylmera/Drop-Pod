# Harness engineering — intro talk, v2 (with install slide)

## Context
A 30-minute session for developers and testers new to AI agents: 15-18 minutes of talk, then Q&A. Teaches harness engineering principles, with Geneseed as the worked example.
Target: no code project. Presentation material to open and present from the work machine. Follows 2026-12-13-harness-engineering-talk; use this pod, not that one.

## Decisions
- Same 15 slides and notes as the first pod, plus slide 16 "Install Geneseed — the basic setup", shown during or after Q&A.
- Slide 16 does not name the clone URL: it shows `<internal-mirror-url>`, and the presenter shares the internal mirror link live. The install is the README's starter one-liner, `.\install.cmd --profile starter`, split into `cd` and the install so that it also runs in PowerShell 5.1.
- English slides and English speaker notes. Two variants with the same content: `deck-terminal.html` (console look, text-led) and `deck-blueprint.html` (diagram-led).
- Self-contained offline HTML: no CDN, no web font, no install.

## Apply
1. Open `deck-terminal.html` or `deck-blueprint.html` in a browser (double-click).
2. Use F for fullscreen. → / Space / PageDown go to the next slide, ← / PageUp to the previous one, and Home / End jump to the first / last slide. `#N` in the URL opens slide N, for example `#16` for the install slide.
3. Press N to show or hide the speaker notes. The notes panel shows on the same screen, so hide it before you share your screen.
4. Ctrl+P exports one slide per page to PDF. Turn on "Background graphics" to keep the dark background.

## Files
- deck-terminal.html — variant O1: dark console look, monospace, more text (16 slides)
- deck-blueprint.html — variant O2: blueprint look, diagram on almost every slide (16 slides)
