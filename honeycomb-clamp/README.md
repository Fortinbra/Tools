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
- **Steel honeycomb (confirmed magnetic), aluminum underneath:** magnets stick to the honeycomb. The sacrificial plate blocks anything that would hook under the honeycomb, so concept 6 is limited to gripping inside the cells.
- **No room at the frame edge:** the panel nearly fills the enclosure floor, so a C-clamp around the frame lip (concept 3) may not physically fit. Check the gap between the panel and the enclosure walls.

## Honeycomb geometry

Measured cell size is **9–11 mm and inconsistent**. That's expected for two reasons:

1. **A hexagon measures differently depending on direction.** Corner-to-corner is about 1.155× flat-to-flat, so a cell of roughly **9.5 mm across flats** measures about **11 mm across corners**. The 9–11 mm range may be mostly this effect.
2. **Expanded-foil honeycomb is never a perfect hexagon.** The cells are stretched and slightly crushed, and they vary across the panel.

**Design rule:** don't rely on any pin fitting a cell precisely. Anything that goes into a cell must be **compliant or self-centering**: a tapered/conical tip, split flexure fingers, or a pin well under 9 mm with flexible fins. Better still, make the magnets do the holding and use the cells only to stop the clamp sliding sideways.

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

### 0. Magnetic edge foot ⭐ leading candidate
A low printed body with magnets embedded in its **base**, sitting **directly on the steel honeycomb** beside the sheet (ideally in the safe border), with a thin finger reaching over the plywood edge. Optional short tapered nubs underneath drop into cells to resist sliding.
- ✅ Gets the full magnet pull, unlike concept 4, which loses most of it to the wood gap (pull drops off steeply with distance).
- ✅ Nothing above the sheet except a thin finger, so it's low profile. Place it anywhere, with no tools.
- ✅ It works with the inconsistent cells because the magnets do the holding, not the pins.
- ⚠️ The finger is a lever. Plywood springback tries to tip the foot up around its back edge, so put the magnets **close behind the finger** and keep the finger short. More, smaller magnets spread over the base beat one large magnet, because the thin foil saturates and can only carry so much flux under one spot.
- ⚠️ The magnets on hand are too weak. See the magnet notes below.

### 1. Cell pin + cam lever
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
Printed caps with embedded neodymium magnets placed **on top of the sheet**.
- ✅ Very fast to place, and they work anywhere.
- ❌ Confirmed too weak with the magnets on hand: 3–6 mm of wood is a large gap and kills the pull. Superseded by concept 0, which puts the magnets in direct contact with the steel.
- ⚠️ Nickel-plated magnets are reflective, so cover them fully with the printed cap and keep them out of the beam path.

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

## Magnet notes

- **Contact is everything.** Holding force falls off steeply with any gap, including the printed plastic floor. Seat magnets **flush with the base, or 0.2–0.4 mm recessed under a single thin layer**, never under several millimetres of plastic.
- **Thin steel foil limits the force.** The honeycomb walls are thin and touch the magnet only along their edges, so expect far less than the rated pull (which assumes thick, flat steel). Spreading several small magnets across the base helps.
- **Cup/pot magnets** (a magnet in a steel cup) focus flux on the contact face and hold better on thin steel for their size. They're worth trying if plain discs disappoint.
- **Candidate upgrade:** N42–N52 **bar/block magnets about 30–40 × 10 × 3–5 mm, magnetized through the thickness**, 1–2 per foot. A bar spans several 9–11 mm cells, so it always touches several walls. A small disc (10–15 mm) covers about one cell and grips inconsistently depending on where it lands. If you use discs, go ≥ 20 mm. Rule of thumb: the magnet face should be at least twice the cell size. Pick sizes before modelling the pockets.
- **Shortlisted:** 60 × 10 × 5 mm N52 bars ([SRENMSMT on Amazon](https://www.amazon.com/dp/B0F42TXWBS)). They span about 5–6 cells and fit inside the ~15 mm safe border. Rated around 9–14 kg on thick steel, but expect only a fraction of that on foil. Plan one bar per foot, and confirm they're magnetized through the 5 mm thickness.
- **Status:** 4-pack ordered for testing. If testing goes well, buy the 30-pack for production feet and spares.

### Magnet test plan (when the 4-pack arrives)

1. **Confirm the specs:** measure the bars with calipers (real tolerances matter for the pockets), and check that the poles are on the 60 × 10 faces (the bar should snap flat onto the honeycomb).
2. **Measure the pull:** set a bar flat on the honeycomb and pull straight up with a luggage scale through a string loop. Do it at several spots and orientations (along vs across the cell rows). Record min/max.
3. **Measure the gap loss:** repeat through 0.2, 0.4, and 0.6 mm printed shims. This sets how thick the pocket floor can be, if any.
4. **Try pole patterns:** with two bars side by side, compare same poles vs alternating poles.
5. **Edge test:** with a bar beside warped plywood and a stick finger over the edge, does it flatten the sheet without lifting off?

Record results here before designing the pockets.
- **Pole arrangement:** alternating poles between neighbouring magnets shortens the flux path through thin steel and usually adds grip. It's an easy test once the magnets arrive.
- **Handling:** strong neodymium magnets pinch hard and shatter if they snap together. Glue or press-fit them into pockets, with the cap fully covering them.

## Open questions / measurements needed

- [x] Laser cutter: Creality Falcon A1, official honeycomb panel (460 × 346 × 15 mm), aluminum sacrificial plate underneath
- [x] Is the honeycomb foil magnetic? **Yes, it's steel.** Magnets on hand are too weak through the wood.
- [ ] Honeycomb cell size: **9–11 mm, inconsistent** (measured). Still needed: flat-to-flat vs corner-to-corner, wall thickness, and cell depth
- [ ] Magnets on hand: size, grade, and count (could they work in concept 0 with direct steel contact?)
- [ ] Panel frame edge profile, and the gap between the panel and the enclosure walls
- [ ] Is the panel position fixed/registered? Jog the head to its X/Y limits and mark the actual safe border on the panel
- [ ] Clearance from the nozzle tip/head underside to the material at focus, plus gantry clearance over the border zone
- [ ] Typical plywood thickness(es) and how much warp
- [ ] How many clamps per job, and whether the center of the sheet needs holding

## Next steps

1. Take the measurements above. The safe-border map and the head clearance decide everything else.
2. Test the on-hand magnets in **direct contact** with the honeycomb, beside the sheet, pressing a finger or stick over the edge. They may be enough once the wood gap is gone.
3. Print a PLA concept-0 test foot with pockets for the on-hand magnets. Upgrade the magnets only if it doesn't hold.
4. If the foot slides, add tapered cell nubs underneath. Fall back to concepts 1 and 2 if magnets don't work out.
5. Move the parametric source into `src/` once Fusion (or another CAD tool) is available.

## Folders

- `src/`: source CAD and generator scripts
- `print/`: STL / 3MF / STEP for printing
- `cut/`: SVG / DXF for laser cutting
