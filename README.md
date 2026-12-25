# Tools

Scripts and manufacturing files for 3D printed and laser cut tools I make as I need them.

## Tools

| Tool | Description | Status |
|------|-------------|--------|
| [honeycomb-clamp](honeycomb-clamp/) | Hold-downs that keep warped plywood flat on a laser cutter honeycomb bed | Planning |

## Layout

Each tool gets its own folder:

```
<tool-name>/
├── README.md     # What it is, materials, print/cut settings, assembly notes
├── src/          # Source CAD and generator scripts (Fusion, FreeCAD, OpenSCAD, Python, etc.)
├── print/        # STL / 3MF / STEP files for 3D printing
└── cut/          # SVG / DXF files for laser cutting
```

Printed parts are sized to fit a 248 × 205 × 270 mm build volume.

## License

Licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE).

You may make, use, modify and share these tools for personal, non-commercial purposes, as long as you:

- **Attribute**: credit Fortinbra and link to this repository.
- **NonCommercial**: do not sell the files, or parts or products made from them.
- **ShareAlike**: release any remixes under the same license.

If you want to use something here commercially, open an issue and ask.
