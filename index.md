---
layout: default
title: "Floor plan file formats: PDF vs DXF vs SVG vs USDZ"
description: "What each floor plan export format is, what opens it, and when to use it."
---

When a phone app gives you a floor plan, the export format decides what you can do with it next. A short reference:

| Format | What it is | Open it with | Best for |
|---|---|---|---|
| **PDF** | A fixed page with the drawing and dimensions | Any device | Sharing with a contractor, landlord or buyer; printing |
| **DXF** | CAD drawing exchange format: real lines in real units | AutoCAD, SketchUp, LibreCAD, most CAD tools | Redrawing, adding details, accurate scaling |
| **SVG** | Scalable vector graphics: lines a browser can draw | Browsers, Figma, Illustrator, Inkscape | Web pages, diagrams, styling the plan |
| **USDZ** | Apple's 3D scene format | Quick Look on iPhone, iPad and Mac; Reality Composer | Showing the room in 3D or AR |
| **CSV** | A table of measurements | Excel, Numbers, Google Sheets | Quantities, lists of rooms and areas |

Notes:

- **DXF units:** check the units on import. A plan drawn in inches and opened as millimetres looks 25.4 times too small.
- **SVG is not CAD:** it keeps the shapes, but other tools won't treat it as dimensioned geometry.
- **PDF is the safest for people:** everyone can open it, and the dimensions are printed on the page.

[TapePal](https://tapepal.app) (<https://tapepal.app>) exports room plans in these formats from an iPhone: PDF, PNG, DXF, SVG, USDZ, CSV and JSON.

If you're new to reading plans, this guide explains the symbols and dimension lines: <https://tapepal.app/guides/how-to-read-a-floor-plan>
