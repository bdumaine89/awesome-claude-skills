# AGENTS.md

<!-- handoff:learnings:begin -->
## Session Learnings (auto-updated by handoff)

### Implicit Rules
- Units inches; three r128; face frame local +x along face, +z to aisle
- Render check: Playwright chromium with --use-gl=swiftshader --enable-unsafe-swiftshader on scratchpad preview.html
- Publish via Artifact tool same file path (artifact N52eqRZmVR5N2BMKZ4PP7D); commit+push to claude/hopeful-rubin-vo6930 with Co-Authored-By + Claude-Session trailers
- BOM recalc: python3 /mnt/skills/public/xlsx/scripts/recalc.py
- User prefs: direct, challenge weak ideas, rate out of 10, flag uncertainty

### Key Decisions
- Decision: unit depths 18.625 stat L, 36.625, 48.625, 48.625, 18.625 far right; aisle 42.72; UNIT_GAP 0.7 — Reason: HBI sheet 26 printed Flames dims, total matches 216-21/32in
- Decision: carriage length 216in (5 x 42in sections, cw=42) — Reason: derived from sheet 29 section widths + plan measurement ~220in; NOT printed in PDF
- Decision: H 90.5 via ch=27.5 — Reason: sheet 26 height
- Decision: drawer bank shares M3 west with protective stock (3 + 2 sections via subFace/buildStockDrawers) — Reason: HBI layout has 8 faces vs user's 9, keep user bay order
- Decision: cubby wall B on far-right 18-5/8in unit, ~18in deep — Reason: cubby walls must face each other across aisle 4
- Decision: FACE_D is per-face let set in build loop — Reason: faces now differ in depth (18 vs 24)
- Decision: far-right unit now single-sided Mobile 4 with 'Wall side' aisle 5 — Reason: user request; flagged as low value (blank back) and needing HBI sign-off
- Decision: walls measured from PDF sheet 10 scaled by 216-21/32in run — Reason: replaces screenshot estimates; left 9in, back 9in, right 5in ending 28in past handles, front angled 94-124in low cut-away, 42in door 16-58in past handles swinging into jersey room, 30in column
- Decision: HBI PDF not committed — Reason: marked proprietary/confidential

<!-- handoff:learnings:end -->
