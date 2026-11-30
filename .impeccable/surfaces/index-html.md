---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Workspace

Mode: Operate

Audience: a diagnostic engineer at a bright bench, reviewing a simulated concept EV.
Task: select a zone, read health, run a scenario, operate the vehicle, export evidence.
Constraints: existing modules, copy, and vehicle file stay. Every control completes an action. Simulation stays labeled.

## Direction contract

THESIS: An iPad split view for a simulated vehicle, refused as a flight-deck HUD. The car is the map; the lists are the work.
OWN-WORLD: iOS grouped light ground (#f2f2f7) under a committed blue navigation bar (#0057c2, white type). System face. Inset groups, hairline separators, capsule filters, switches, and a 12px continuous radius. State ink is green, orange, and red only when health changes. Dark appearance uses iOS elevated gray, not neon.
STORY: The engineer sees live health, pins a zone on the car, and runs the fault or the body control without hunting.
FIRST VIEWPORT: Blue bar with Gauss Moto and appearance/pause. Under it, a toolbar for panels and focus. Then a three-column split: zone list, status group plus the 3D stage plus scenario, inspector. Primary action is Run scenario, on the right of the scenario group. The stage fills the center.
FORM: Brief-pinned iOS interface language. It lends type, palette, density, and one move. Navigation stays a split view with standard buttons, selects, and tabs. No seed; the request named the world.
SIGNATURE: Selecting a zone drops a map pin and callout on the body, and the inspector title becomes that module.
FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance.
