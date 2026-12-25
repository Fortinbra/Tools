# Honeycomb Clamp

Hold-downs that keep slightly warped plywood flat against the honeycomb bed of a laser cutter, so focus stays consistent across the sheet.

**Status:** Planning. No CAD yet.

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
A pin through a scrap area of the sheet hooks underneath the honeycomb (or into the cell) and tightens with a wing nut from above.
- ✅ Pulls the center of the sheet flat, which edge clamps can't do.
- ⚠️ Costs a drilled or lasered hole in scrap material.

## Material notes

- **Safety first:** no printable plastic is laser-safe. PETG and ASA melt and burn under the beam just like PLA, and ASA gives off hazardous fumes when it burns. Placement keeps the clamps safe, not material choice. Keep every clamp outside the beam path with clearance, frame the job first, and never leave the cutter running unattended.
- **PETG or ASA** for final parts, only because they resist softening from a warm bed and handle long-term clamping stress better than PLA. That doesn't make them beam-tolerant.
- PLA is fine for quick fit-test prototypes of pin-to-cell geometry.
- High-visibility filament colors help you spot clamps during job framing.
- Avoid shiny metal hardware in the work area. Use black-oxide screws if hardware is needed.

## Open questions / measurements needed

- [ ] Laser cutter make/model and bed size
- [ ] Honeycomb material: steel (magnetic?) or aluminum
- [ ] Honeycomb cell size (hex across flats), wall thickness, and cell depth
- [ ] Frame edge profile around the honeycomb (lip thickness, gap underneath)
- [ ] Clearance between nozzle tip and material at focus (sets the max clamp height above the sheet)
- [ ] Typical plywood thickness(es) and how much warp
- [ ] How many clamps per job, and whether the center of the sheet needs holding

## Next steps

1. Take the measurements above.
2. Print a quick PLA fit-test strip of cell pins with a range of diameters/flex to dial in the grip.
3. Prototype concept 2 (simplest), then concept 1 if more force is needed.
4. Move the parametric source into `src/` once Fusion (or another CAD tool) is available.

## Folders

- `src/`: source CAD and generator scripts
- `print/`: STL / 3MF / STEP for printing
- `cut/`: SVG / DXF for laser cutting
