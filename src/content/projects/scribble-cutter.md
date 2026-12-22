---
title: Scribble Cutter
summary: An Android app that turns a child's drawing, a doodle on the screen or any photo with a clear silhouette into a cookie cutter ready for 3D printing. Everything runs on the phone, offline, with no account.
group: product
status: First version built, preparing for Google Play
stack: [Kotlin, Jetpack Compose, JTS, ML Kit, GitHub Actions]
order: 6
---

## The idea

A parent with a 3D printer should get from a child's drawing to a printable cookie cutter in two or
three minutes, without CAD and without signing up anywhere. There are three ways in, and they all end
on the same contour screen: draw with a finger on the phone, photograph a drawing on paper (the
scanner straightens it and crops the edges), or cut the subject out of any photo, such as a toy or a
leaf.

From there you see the blade outline over the picture, tap away specks, join separate shapes into
one cutter or keep each as its own, set the size, height and wall, turn the result in 3D and save it
as 3MF or STL. A kid mode keeps the buttons big and goes straight from drawing to cutter.

## Where it is now

The first version is in `main`, and every merge builds a test APK. It runs in ten languages
(English, Ukrainian, German, Spanish, French, Italian, Portuguese, Polish, Czech and Japanese), with
store listings, a privacy policy and terms for each. Next are the Google Play release with a closed
test, and then a one-time Pro purchase for stamps, cutter-and-stamp pairs and text on gingerbread.

## How a drawing becomes a cutter

```mermaid
flowchart LR
  IN["Drawing, scan<br/>or photo"] --> BW["Black and white<br/>Otsu or adaptive"]
  BW --> SIL["Silhouette<br/>fill, drop specks"]
  SIL --> CON["Contour<br/>in millimetres"]
  CON --> CHK["Printability<br/>check"]
  CHK --> RINGS["Wall, edge<br/>and brim rings"]
  RINGS --> MESH["Closed mesh"]
  MESH --> OUT["3MF / STL"]
```

## Decisions worth explaining

### Geometry with no Android in it

The whole pipeline, from picture to mesh and file, lives in a plain Kotlin/JVM module with no
Android dependency. It is tested on a laptop, has its own command-line tool for printing test
cutters before the app existed, and can move to Kotlin Multiplatform for iOS later. The Android app
is a thin Compose layer on top.

### Everything in 2D until the last step

A cookie cutter is a flat outline, so the hard work is polygon offsets, not 3D modelling. The wall
is a ring between the contour and its outward offset, the cutting edge is a thinner ring above it,
and the brim is a wider ring at the base that sits on the print bed and gives the fingers something
to push on. Only at the end are the rings extruded to their heights and joined into one body. The
inner edge stays exactly on the contour, so the cookie keeps its shape.

### Printability checked before the printer finds out

Shrinking the outline by a radius and growing it back removes necks and spikes narrower than the
dough can pass; the reverse fills slots where dough would get stuck. The app shows what it removed
or filled in red, so the user decides whether the cat still looks like a cat. Heights snap to the
printer's layer height, and every mesh is checked to be closed (each edge shared by exactly two
triangles) before a file is written, so slicers don't reject it.

### Any printer, or none

There is no built-in printer. A profile (bed size, nozzle, layer height, material) can come from a
catalogue of popular models or be entered by hand, and it sets the defaults and limits. Without a
printer, the app still shows the size and the plastic needed, and the file can go to a print
service.

### Honest about food safety

The app can't promise that a printed cutter is safe for food, so it says what it can: a stainless
steel nozzle, undyed PLA or PETG, washing by hand and replacing the cutter often. It shows this
before the first print, and the store listing says the same.

### Translations with a paper trail

User-visible text never appears in code. A test fails when a string, a placeholder or a plural form
is missing in any language. Each translation was made by one AI agent and reviewed by two more,
working separately, with a note for every change kept in the repository until a native speaker
checks it.

The source code is private. I'm happy to walk through the architecture on a call.
