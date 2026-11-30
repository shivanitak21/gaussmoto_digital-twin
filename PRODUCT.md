# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Diagnostic and vehicle engineers evaluating a simulated concept EV. They inspect zones, inject faults, and review signals in a browser. No physical vehicle is connected. Recorded from the shipping workspace and its README, then confirmed by the request to make that workspace fully operable.

## Product Purpose

A diagnostic digital twin for a concept EV. Success means an engineer can select a zone, read simulated health, run a scenario, and export evidence without leaving the workspace.

## Positioning

The 3D vehicle is the navigation surface: zones are pinned to the model, and engineering tools stay beside the viewport. Diagnostic, firmware, and calibration actions are simulations.

## Operating Context

Local browser session (`npm start`, then the workspace). Virtual CAN / DoIP. Sidebar layout is stored on the device. Theme is stored on the device.

## Capabilities and Constraints

Twelve simulated modules, fault scenarios, guided repair, tests, calibration, firmware, requirements, metrics, and JSON evidence export. Body, lighting, and camera controls operate on the loaded vehicle model. Internal zones are proxy geometry, not verified ECU locations. The vehicle file is not replaced. All diagnostic results stay simulated.

## Brand Commitments

Name: Gauss Moto. The interface is iOS-inspired, as requested: system typography, grouped lists, segmented controls, and San Francisco-style UI chrome on this web app.

## Evidence on Hand

`index.html` workspace, `vehicle.glb` (concept supercar with doors, engine cover, canopy glass, lamps, and one aero clip), `README.md`. No customer quotes, fleet data, or measured ECU maps. Do not invent them.

## Product Principles

- Every visible control completes an action or explains exactly what is blocking it.
- The vehicle model stays the source of geometry; motion is applied at runtime.
- Simulation is labeled as simulation.
- Layout and appearance survive a reload.
- Dense engineering data stays scannable in a single workspace.
