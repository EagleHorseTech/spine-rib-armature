# Spine-Rib Armature

A tool for measuring the X, Y, Z coordinates of sample points along a horse's back under the saddle region. Designed in **FreeCAD 1.0**. All parts are provided as `.FCStd` source files and `.stl` files ready for 3D printing.

---

## How It Works

A **½-13 threaded steel rod** is placed between the **Withers Bracket** (front) and the **Croup Bracket** (rear), spanning the full length of the horse's back along the saddle region. Six equally spaced **Mid-Brackets** hang from this rod and are adjustable vertically so each one touches a rocker point along the curve of the horse's spine.

At the bottom of each Mid-Bracket is a **clamshell pinch clamp** that grips a flexi-ruler or soft flexible wire. This wire is folded along the horse's side to capture a **transverse profile** (rib cage cross-section) at each measurement plane.

Together, the longitudinal rod and the six transverse profiles give a full 3D point-cloud description of the horse's back geometry under the saddle.

---

## Parts

| Folder | Part | Description |
|--------|------|-------------|
| `Part01-Withers-Bracket-Standard` | Withers Bracket (Standard) | Front anchor bracket; mounts at the withers end of the ½-13 rod. Standard height variant. |
| `Part01A-Withers-Bracket-Tall` | Withers Bracket (Tall) | Taller variant of the withers bracket for horses with higher withers. |
| `Part02-Croup-Bracket` | Croup Bracket | Rear anchor bracket; mounts at the croup end of the ½-13 rod. |
| `Part03-Mid-Bracket` | Mid-Bracket (Body) | One of six equally spaced hanging brackets. Slides and locks vertically on the ½-13 rod to contact rocker points along the spine. |
| `Part03A-Mid-Bracket-Cap` | Mid-Bracket Pinch Cap | Clamshell cap that mates with the Mid-Bracket body to pinch and hold a flexi-ruler or flexible wire for transverse profile capture. |
| `Part04-Stand-Tripod` | Stand Tripod Base | Wide tripod base for supporting the armature off the horse during setup or bench use. |
| `Part04A-Stand-Top` | Stand Top | Top piece that interfaces the tripod base to the ½-13 rod. |
| `Part05-Pad-Tracer-Thick` | Pad Tracer (Thick) | Offset tracer tool for capturing saddle pad profile — thick variant (XL). |
| `Part05A-Pad-Tracer-Thin` | Pad Tracer (Thin) | Offset tracer tool for capturing saddle pad profile — thin/NIB variant (XL). |

Each part folder contains:
- `.FCStd` — FreeCAD 1.0 source file (fully parametric)
- `.stl` — Mesh export ready for 3D printing
- `.png` — Rendered preview image

---

## Hardware Required

- **1× ½-13 threaded steel rod** — length to suit the horse (typically 600–900 mm)
- **½-13 hex nuts and washers** — for securing brackets along the rod
- **Flexi-ruler or soft flexible wire** — for transverse profile capture at each Mid-Bracket station

---

## Assembly Overview

1. Thread the ½-13 rod through the Withers Bracket and Croup Bracket, positioning them at each end of the horse's back.
2. Hang six Mid-Brackets at equal intervals along the rod.
3. With the armature resting across the horse's back, adjust each Mid-Bracket vertically until its contact point touches the spine.
4. Lock each Mid-Bracket in place.
5. At each Mid-Bracket station, clamp a flexi-ruler or flexible wire in the pinch cap and fold it down along the horse's side to capture the transverse rib profile.
6. Record X (along-spine), Y (lateral), and Z (vertical) coordinates at each sample point.

---

## File Format Notes

- **FreeCAD version:** 1.0
- **STL units:** millimeters
- All parts are designed to be 3D printed in PLA or PETG at standard settings.

---

## License

Released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. You are free to share and adapt these files for any purpose, provided appropriate credit is given.
