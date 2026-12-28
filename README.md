# Daktronics OmniSport 2000 Lane Timing System Splash Guard

A custom 3D-printed, two-piece water-resistant enclosure designed for the lane timing interface modules used with the **Daktronics OmniSport 2000** timing system and **T-7000 series touchpads** for my school's varsity swim and dive team. It replaces the unreliable Ziploc bag setup with a snug, stepped clamshell housing that seals around the module and routes all deck cables cleanly.

![Closed Splash Guard Installed on Pool Deck](Images/closed-splashguard-with-module.jpeg)

## Problem & Motivation
Previously, the team protected lane timing modules from pool deck splashes using disposable Ziploc bags. While inexpensive, the bags trapped moisture, shifted around the connectors, tore easily, and slowed down setup and teardown on the pool deck.

**Design Goals:**
* Custom stepped geometry tailored specifically to the lane interface module and connector layout
* Two-piece clamshell design (`Shell Left` and `Shell Right`) for fast, tool-free installation and removal
* Dedicated pass-through ports for the yellow **To Next Lane** / trunk cable on one side and the grey **Touchpad** and **Button** leads plus yellow cable on the other
* Snug perimeter fit to deflect splashes on a wet pool deck without risking bent connectors or pinched cables

---

## Visual Overview

| Bare Timing Module | Open Housing (Empty) | Closed Housing (Empty) |
| :---: | :---: | :---: |
| ![Bare Module](Images/bare_module.jpeg) | ![Open Empty](Images/empty-open-splashguard.jpeg) | ![Closed Empty](Images/empty-closed-splashguard.jpeg) |

| Left Side (Empty vs. Installed) | Right Side (Empty vs. Installed) |
| :---: | :---: |
| ![Left Empty](Images/empty-left-view.jpeg) ![Left With Module](Images/cable-left-view.jpeg) | ![Right Empty](Images/empty-right-view.jpeg) ![Right With Module](Images/cable-right-view.jpeg) |

---

## Repository Contents
* **`CAD Files/`**
  * `Assembly.step` – Complete two-piece stepped enclosure assembly
  * `Shell Left.step` – Left half of the splash guard
  * `Shell Right.step` – Right half of the splash guard
* **`Print Files/`**
  * `Splashguard.3mf` – Ready-to-slice 3D printing project containing both shells and all custom slicer settings
* **`Images/`** – Reference photos showing the bare timing module, empty enclosure, port clearances, and pool-deck installation

---

## Compatibility
* **Timing System:** Daktronics OmniSport 2000 lane interface module
* **Touchpads:** T-7000 series touchpads (dual grey leads)
* **Ports Covered:**
  * Button 1 / 2 / 3 banana jacks
  * Touchpad banana jacks
  * Main yellow lane-to-lane cable (`TO NEXT LANE` / deck trunk)

---

## 3D Printing & Materials
* **Printer:** Bambu Lab P1S
* **Filament:** SUNLU PETG black* (chosen for moisture/chlorine resistance and durability on a wet pool deck)
* **Base Profile:** `0.24mm Draft @BBL X1C` *(all unlisted settings are left at default)*

**Modified Slicer Settings:**
* **Wall Generator:** Arachne
* **Wall Loops:** 3
* **Sparse Infill:** 10% Rectilinear
* **Speeds:**
  * Outer wall: `150 mm/s`
  * Inner wall: `250 mm/s`
  * Sparse infill: `270 mm/s`
  * Internal solid infill: `250 mm/s`
* **Adhesion & Other:**
  * Brim type: Outer brim only (`5 mm` width, `0.1 mm` brim-object gap)
  * Prime tower: Disabled
* **Per-Object Modifier (`Shell Right` / Part 2):**
  * **Height Range:** `30.00 mm – 36.50 mm`
  * Outer wall speed: `70 mm/s`
  * Inner wall speed: `120 mm/s`

*\*Differences due to the color of filament used are small and negligible here: hides imperfections better, is easier and less damaging to print, cheaper than other colors, is more consistent across prints, and matches my school's colors better.*

---

## License
This project is licensed under the MIT License—see the [LICENSE](LICENSE) file for details.
