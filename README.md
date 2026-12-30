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
- Breath-holding, panic, cold, entanglement and equipment failure are not simulated.
- Tank and suit figures are approximate. Temperature, workload and earlier dives (before a restart) are ignored.

## Diver and condition factors
These multiply the DCS estimate (combined cap ×10). **The sizes are judgment calls, not fitted values.** Stacking them assumes they act independently, which is unproven.

| Factor | DCS risk | Gas use | Basis |
|---|---|---|---|
| Age over 40 | +2% a year, max ×1.6 | none | [5] direction |
| BMI over 25 | +4% a point, max ×1.5 | none | [5] bubbles; mixed for DCS |
| Female | ×1.3 | none | [5] association, damped |
| Fitness | good ×0.85, poor ×1.3 | ×0.9 to ×1.15 | assumption |
| Known PFO | ×4 | none | [6] odds ratio about 4, neurological DCS |
| Cold water | ×1.3 under 15 °C, ×1.6 under 5 °C | ×1.2 under 10 °C | assumption |
| Strong current | ×1.5 | ×1.3 | [5] association; size assumed |
| Hard work | ×1.5 | ×1.5 | [5] association; size assumed |
| Heavy exercise in last 24 h | ×1.3 | none | [5] association, damped |
| Dehydration | ×1.3 | none | assumption |

Numbers in brackets refer to the source list below. Published summaries were used, not raw datasets.

## Where each part comes from

| Part of the simulator | What was taken | Sources |
|---|---|---|
| Nitrogen: ZHL-16B and 16C | Half-times, surfacing limits and slopes, compared with the published table | [1] |
| Nitrogen: Workman | Half-times, surfacing limits and slopes, compared with the published table | [1] |
| Gradient factor | Definition of percent of the M-value gradient | [1] |
| Oxygen CNS clock | Time limits from 0.6 to 1.6 bar | [2] |
| Hypoxia warning | Below 0.16 bar | [3] |
| Gas density warning | 6.2 g/L maximum | [4] |
| Safe ascent speed | 9 m/min (source gives 9 to 10) | [5] |
| DCS estimate | Incidence of 0.01 to 0.1% per dive, for scale only | [5] |
| Age, BMI, sex, current, work, exercise factors | Direction of each association; sizes are judgment | [5] |
| PFO factor | About 4 times the odds of neurological DCS | [6] |

## Not backed by a checked source
These come from general background knowledge or are assumptions. Verify them before relying on any result.

- The tissue loading, ceiling and no-stop equations.
- CNS values at 1.8 and 2.0 bar, the 90 minute surface recovery, and the OTU formula.
- The 1.4 and 1.6 bar, 80% CNS and 300 OTU warning levels.
- The narcosis depth, descent speed, safety stop rule and 50 bar reserve.
- The DCS risk curve and the fast-ascent multiplier.
- Fitness, cold and dehydration factors, and all gas-use multipliers.
- Tank specifications, wetsuit buoyancy, breathing rate, gas and water densities.

## Sources
1. E. C. Baker, *Understanding M-values*: https://njscuba.net/wp-content/uploads/gear/pdf/deco_m-values.pdf
2. NOAA, inert gas narcosis and oxygen toxicity slides: https://www.omao.noaa.gov/sites/default/files/documents/Inert%20Gas%20Narcosis%20and%20O2%20Toxicity_slides121316.pdf
3. L. P. Taylor, nitrox review answers: https://websites.umich.edu/~lpt/Divegeek/EANxReviewAnswers.pdf
4. DAN, *Performance Under Pressure*: https://dan.org/alert-diver/article/performance-under-pressure/
5. Cialoni et al. 2017, DAN Europe database: https://pmc.ncbi.nlm.nih.gov/articles/PMC5610843
6. Lairez et al. 2009, meta-analysis: https://mail.uhms.org/images/DCS-and-AGE-Journal-Watch/lairez_umo_neurological_deco.pdf

## Related reading (no numbers taken)
- BMI and DCS in fishermen-divers: https://pubmed.ncbi.nlm.nih.gov/30241124/
- Right-to-left shunt meta-analysis, 2023: https://www.mdpi.com/2227-9032/11/10/1407
- European position paper on PFO, part II: https://pmc.ncbi.nlm.nih.gov/articles/PMC9724983