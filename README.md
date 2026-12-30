# Dive simulator

A scuba dive simulator for seeing how a dive plan might play out: gas use, nitrogen loading, oxygen exposure, buoyancy and a rough decompression sickness (DCS) estimate.

**Educational use only.** It has not been tested or validated. Do not use it to decide that a real dive is safe.

## Running it
Open `dive-simulator.html` in a modern web browser. There is nothing to install and no server. The font loads from Google Fonts, with a system font as fallback.

## Using it
- **Dive by hand:** drag in the water column, or click it and use ↑ ↓ (Shift for 5 m). Space pauses.
- **Plan first:** enter one leg per line as `depth minutes`, for example `30 15`. The minutes are time spent at that depth; travel time is added from the swim speed. The plan ends with a direct ascent to the surface, so enter any stops as legs.
- **Play plan** runs it at the chosen time speed. **Run plan instantly** calculates the whole dive at once. Dragging or using the arrows takes over from a playing plan.
- **Swim speed:** safe limit (up 9, down 30 m/min) or too fast (up 18, down 40), which shows a warning.
- **Dive report:** on surfacing, a report lists recorded hazards (gas supply, oxygen, gas density, narcosis, swim speed, ceiling and safety stop) with the DCS estimate. Time ascending too fast raises the estimate by an assumed factor of up to 3.
- **Review:** graphs show depth, ceiling, gradient factor and tank pressure.
- **Save:** “Save dive” stores a compact code in the browser. Copy it to keep it elsewhere, or paste a code and replay it.
- **Restart dive** clears tissue loading, gas use and the record. Running a plan also restarts.

## Settings
Tank (preset, material, volume, fill pressure, empty mass), oxygen and nitrogen percentages (independent, so they need not total 100%), surface breathing rate, wetsuit, lead weight, salt or fresh water, gradient factor, and an option to ignore gas used to inflate the BCD.

## Models
| Area | Method |
|---|---|
| Nitrogen | Bühlmann ZHL-16C, ZHL-16B, or Workman 1965 |
| Oxygen | Partial pressure, CNS clock (NOAA limits), pulmonary OTU |
| Gas | Ideal gas; use scales with depth |
| Buoyancy | Tank, gas mass, wetsuit compression, lead, BCD |
| DCS estimate | Assumed curve against peak ZHL-16C gradient factor |

## Code layout
Everything is in one HTML file. The script has a dive model and tracker (`step`, `analyse`), followed by the interface, recording (`encode`, `replay`) and planner (`legs`, `follow`).

## Dive record format
JSON with `e` (gear settings and when they changed) and `d` (depth changes in 0.1 m units, sampled every 10 s, with repeats written as `value`x`count`).

## Limitations
- No helium, VPM-B or RGBM, and no gas switching schedule.
- No full decompression schedule; it shows the current ceiling and stop depth.
- CNS values above 1.6 bar and the DCS curve are assumptions.
- Workman constants were entered from memory and should be checked.
- Breath-holding, panic, cold, entanglement and equipment failure are not simulated.
- Tank and suit figures are approximate. Temperature, workload and earlier dives (before a restart) are ignored.