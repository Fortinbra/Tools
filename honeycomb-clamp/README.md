# Honeycomb Clamp

Hold-downs that keep slightly warped plywood flat against the honeycomb bed of a laser cutter, so focus stays consistent across the sheet.

**Status:** Planning. No CAD yet.

## Target machine

**Creality Falcon A1** (enclosed diode laser) with the **official Creality honeycomb panel**, and an aluminum sheet underneath as a sacrificial layer.

| Spec | Value | Source |
|---|---|---|
| Honeycomb panel + aluminum plate | 460 × 346 × 15 mm | Creality listing / manual |
| Max work area | 430 × 316 mm (some sources say 381 × 305, so **verify**) | Creality listing |
| Enclosure | Fully enclosed, lid-open stop, camera + IR flame detection | Reviews |
| Z clearance | Tight. A reviewer couldn't fit 10 mm stock on the honeycomb | Review |

**What this means for the design:**
- **Safe border:** the panel is about 15 mm larger than the work area on each side. If the panel sits in a fixed spot, a band around its edge is **physically out of the beam's reach**, which makes it the ideal clamp zone. Map the edges by jogging the head to its limits.
- **Height is the hard limit.** Total height (honeycomb + plywood + clamp) has to stay under the head/nozzle travel. Clamps should sit **no higher than the plywood surface + ~3 mm**, or stay entirely in the safe border where the head never passes over (confirm the gantry's clearance there too).
- **Camera:** the A1's camera can show clamp positions before a job. Bright, high-contrast filament (orange/yellow) makes them easy to spot and keep out of the design area.
- **Aluminum underneath:** the sacrificial plate isn't magnetic and blocks anything that would hook under the honeycomb, so concept 6 is limited to gripping inside the cells. Whether concept 4 (magnets) works depends on the honeycomb foil itself (test with a fridge magnet).
- **No room at the frame edge:** the panel nearly fills the enclosure floor, so a C-clamp around the frame lip (concept 3) may not physically fit. Check the gap between the panel and the enclosure walls.

## Requirements

- Pull or press warped plywood (about 3–6 mm, bowed a few mm) flat against the honeycomb.
- Anchor to the honeycomb itself (cells or frame edge) without permanent modification.
- **Low profile:** nothing above the material may hit the laser head or air-assist nozzle as it moves over the work.
- Stay clear of the cut path. Clamp only at sheet edges or in scrap areas.
- **Never in the beam path.** No clamp material (PLA, PETG, ASA, wood, acrylic) will survive a direct hit, and all of them can ignite. Place clamps outside the job boundary with margin, and check with the machine's frame/boundary trace before firing.
- Avoid shiny metal near the work area that could reflect the beam.
- Quick to place and remove. No tools if possible.
- Printed parts must fit within the 248 × 205 × 270 mm build volume (trivial for parts this size).

## Concepts

### 1. Cell pin + cam lever ⭐ leading candidate
A pin drops into a honeycomb cell and locks with friction (a split or flexure pin) or by twisting (a hex key shape turned 30° to wedge against the cell walls). A low eccentric cam on top rotates down onto the plywood edge.
- ✅ Place it anywhere on the bed, fast, no tools.
- ⚠️ Needs the exact cell size. Hold-down force depends on how well the pin grips the thin foil walls.

### 2. Cell pin + hook ("pin and finger")
A simpler version of #1: a pin with a fixed overhanging finger. Tip the pin, slide the finger over the sheet edge, then push the pin into a cell. The wood's own springback keeps it under tension.
- ✅ One part, no moving pieces, cheap to print in quantity.
- ⚠️ Fixed reach and height. One size per material thickness, or a small family of sizes.

### 3. Frame-edge clamp
A C-clamp or toggle clamp that hooks under the aluminum frame lip around the honeycomb and presses the sheet edge down with a thumbscrew or cam.
- ✅ Strong and positive. Doesn't rely on the thin honeycomb walls.
- ⚠️ Only works near the frame edge. Depends on the bed's frame geometry.

### 4. Magnetic hold-downs
Printed caps with embedded neodymium magnets placed on top of the sheet, if the honeycomb is steel. Many are galvanized steel, but some are aluminum.
- ✅ Very fast to place, and they work anywhere.
- ⚠️ Weak through 3–6 mm of wood. Useless on aluminum honeycomb. Nickel-plated magnets are reflective, so cover them fully with the printed cap and keep them out of the beam path.

### 5. Laser-cut cam clamps (tool makes tool)
Cut concepts 1 and 2 from 3–6 mm plywood or acrylic on the laser itself, with a printed or dowel pin.
- ✅ No printer needed and easy to iterate.
- ⚠️ Plywood and acrylic are both flammable, so these clamps must stay outside the beam path like any other. Acrylic cams can also crack.

### 6. Through-the-honeycomb tension
A pin through a scrap area of the sheet grips inside a honeycomb cell (an expanding or twist-lock tip) and tightens with a wing nut from above. The aluminum plate under the honeycomb rules out hooking underneath.
- ✅ Pulls the center of the sheet flat, which edge clamps can't do.
- ⚠️ Costs a drilled or lasered hole in scrap material.

## Material notes

- **Safety first:** no printable plastic is laser-safe. PETG and ASA melt and burn under the beam just like PLA, and ASA gives off hazardous fumes when it burns. Placement keeps the clamps safe, not material choice. Keep every clamp outside the beam path with clearance, frame the job first, and never leave the cutter running unattended.
- **PETG or ASA** for final parts, only because they resist softening from a warm bed and handle long-term clamping stress better than PLA. That doesn't make them beam-tolerant.
- PLA is fine for quick fit-test prototypes of pin-to-cell geometry.
- High-visibility filament colors help you spot clamps during job framing.
- Avoid shiny metal hardware in the work area. Use black-oxide screws if hardware is needed.

## Open questions / measurements needed

- [x] Laser cutter: Creality Falcon A1, official honeycomb panel (460 × 346 × 15 mm), aluminum sacrificial plate underneath
- [ ] Is the honeycomb foil magnetic? (fridge magnet test)
- [ ] Honeycomb cell size (hex across flats), wall thickness, and cell depth (calipers)
- [ ] Panel frame edge profile, and the gap between the panel and the enclosure walls
- [ ] Is the panel position fixed/registered? Jog the head to its X/Y limits and mark the actual safe border on the panel
- [ ] Clearance from the nozzle tip/head underside to the material at focus, plus gantry clearance over the border zone
- [ ] Typical plywood thickness(es) and how much warp
- [ ] How many clamps per job, and whether the center of the sheet needs holding

## Next steps

1. Take the measurements above. The safe-border map and the head clearance decide everything else.
2. Print a quick PLA fit-test strip of cell pins with a range of diameters/flex to dial in the grip.
3. Prototype concept 2 sized to grip the sheet edge from the safe border, then concept 1 if more force is needed.
4. Move the parametric source into `src/` once Fusion (or another CAD tool) is available.

## Folders

- `src/`: source CAD and generator scripts
- `print/`: STL / 3MF / STEP for printing
- `cut/`: SVG / DXF for laser cutting
