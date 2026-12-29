# OSSM 3 cheatsheets

**Start here:** open `index.html` (tile grid, links to all topics). One topic = one folder, one zero-dependency `<topic>.html` (dark/light toggle). Every topic page has a header dropdown (`.topicnav`, before the CHEATSHEET badge) to jump home or to any other topic, injected identically in all pages. Goal: quick grasp of OSSM 3 for someone new.

## Series (HTML, chosen format 2026-12-28)

| Topic | Folder | Focus | Status |
|---|---|---|---|
| Architecture | `architecture/` | the map: control/data/obs/ambient, first 5 checks, ports, SM2→SM3, inline YAML examples | v3 (doc-checked 2026-12-29, SM 3.5) |
| Install & upgrade | `install-upgrade/` | 6-step install, revisioned canary A→B, sidecar/ambient toggle, top failures | v1 (doc-checked 2026-12-29, SM 3.5) |
| Sidecar vs ambient | `sidecar-vs-ambient/` | two data planes, comparison table, migration sketch | DRAFT v0 |
| xDS | `xds/` | watch→debounce→push→ack, 5 xDS types, debugging ladder | DRAFT v0 |
| Observability & tracing | `observability-tracing/` | metrics/logs/traces lanes, minimal OTel wiring, PromQL starters | DRAFT v0 |
| Request flows | `request-flows/` | 7 flows basic→advanced, objects involved | DRAFT v0 |

Render-check: `google-chrome --headless=new --window-size=1400,1050 --screenshot=/tmp/out.png file://.../architecture/architecture.html`

Series conventions (clone `architecture/architecture.html` shell):
- CSS custom properties, light+dark (prefers-color-scheme + `[data-theme]` toggle button)
- header band + CHEATSHEET badge + ◐ theme button
- prev/next topic pagination at TOP and BOTTOM of every page (index: PREV disabled "Start of series"); order: Architecture → Install & upgrade → Sidecar vs ambient → xDS → Observability & tracing → Request flows → ⌂ All topics
- single file, no external assets, no frameworks
- footer: "PORTS WORTH MEMORIZING" chips + DRAFT v0 caveat note
- caveats: SM3 details (ambient status, Gateway API, metric names, CR apiVersions) change per minor: verify against docs for the target version before publishing

Caveats: content not yet fact-checked against a specific OSSM 3.x doc set. Each DRAFT awaits a dedicated tune session.
