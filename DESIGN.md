---
name: Gauss Moto Diagnostic Twin
description: iPad-style diagnostic workspace for a simulated concept EV.
colors:
  bar: "#0057c2"
  bar-dark: "#00356f"
  blue: "#0057c2"
  blue-dark: "#409cff"
  on-blue: "#ffffff"
  on-blue-dark: "#041226"
  bg: "#f2f2f7"
  bg-dark: "#000000"
  grouped: "#ffffff"
  grouped-dark: "#1c1c1e"
  label: "#1c1c1e"
  label-dark: "#f2f2f7"
  stage: "#e8e8ed"
  stage-dark: "#2c2c2e"
  green: "#1b7a38"
  green-dark: "#3ddc84"
  red: "#c41818"
  red-dark: "#ff6961"
  orange: "#9a4e00"
  orange-dark: "#ffb340"
  switch-on: "#34c759"
typography:
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, \"SF Pro Text\", \"Segoe UI\", sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.35
  title:
    fontFamily: "-apple-system, BlinkMacSystemFont, \"SF Pro Text\", \"Segoe UI\", sans-serif"
    fontSize: "22px"
    fontWeight: 700
    letterSpacing: "-0.03em"
  brand:
    fontFamily: "-apple-system, BlinkMacSystemFont, \"SF Pro Text\", \"Segoe UI\", sans-serif"
    fontSize: "20px"
    fontWeight: 700
    letterSpacing: "-0.03em"
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, \"SF Pro Text\", \"Segoe UI\", sans-serif"
    fontSize: "13px"
    fontWeight: 600
rounded:
  sm: "8px"
  md: "12px"
  lg: "16px"
  pill: "999px"
spacing:
  sm: "8px"
  md: "12px"
  lg: "16px"
components:
  button-primary:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.on-blue}"
    rounded: "{rounded.md}"
    padding: "0 16px"
    height: "44px"
  button-fill:
    backgroundColor: "rgba(120, 120, 128, 0.16)"
    textColor: "{colors.label}"
    rounded: "{rounded.md}"
    padding: "0 16px"
    height: "44px"
  nav-bar:
    backgroundColor: "{colors.bar}"
    textColor: "{colors.on-blue}"
    height: "64px"
  inset:
    backgroundColor: "{colors.grouped}"
    rounded: "{rounded.md}"
  chip-active:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.on-blue}"
    rounded: "{rounded.pill}"
---

## Overview

Gauss Moto is a single browser workspace for a simulated concept EV. A blue navigation bar names the product. Under it, a split view holds zones, the 3D vehicle, and the inspector. Selecting a zone drops a map pin and callout on the body and retitles the inspector. Light appearance is the bench default. Dark appearance uses iOS elevated gray.

## Colors

The shell is `{colors.bar}` with white type. The work surface is `{colors.bg}`, and groups are `{colors.grouped}`. `{colors.blue}` marks selection, primary actions, and the zone pin. Green, orange, and red appear only for health, warnings, and faults. The 3D stage is `{colors.stage}`, separate from the page ground.

## Typography

The system face carries every role. Brand is 20px bold. Tool and inspector titles are 22px bold. Body is 16px. Group labels are 13px semibold in the secondary label color. Numbers use tabular figures.

## Layout

Desktop is three columns: 292px zones, a flexible center, 332px inspector. The center stacks status, the vehicle, the scenario, tool chips, and the tool body. Below 800px the columns stack, the vehicle leads, and a tab bar switches Vehicle, Systems, Inspector, and Tools. Focus view can show one region. Panel collapse is stored on the device.

## Elevation & Depth

Groups sit flat on the gray ground and separate by fill, not by nested borders. The vehicle stage is the one elevated surface: a 16px radius and a soft offset shadow. The zone pin uses a small offset shadow. The confirmation toast is a dark floating label.

## Shapes

Controls use 12px corners. The stage uses 16px. Chips, the simulation pill, and header actions are capsules. List rows are square to the group and separated by a hairline. Swatches are circles. Switches are the standard 51 by 31 control.

## Components

Primary actions are filled blue, 44px tall. Secondary actions use the gray fill. Camera choice and Controls / Appearance are segmented controls. Zones and tools are rows with a status dot and a chevron. Body and lighting actions are two-column tiles that show a pressed state. Paint is a row of circular swatches. Tables are inset, and a row selects its module.

## Do's and Don'ts

Do keep simulation labeled as simulation. Do make every control complete an action or name what is blocking it. Do use green, orange, and red only for state. Don't add a second accent, a HUD reticle, or a card inside a group. Don't replace `vehicle.glb`.
