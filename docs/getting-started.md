# Getting started with Arches-Hardware-Reference-Design

## Prerequisites

- KiCad for the electrical design.
- FreeCAD, or another CAD tool that reads STEP, for the enclosure.

## Build

Not applicable: there is no software build. Open `Electrical Design/kicad/Arches.kicad_pro` in KiCad; fabrication outputs are already in the repository.

## Run

Not applicable: this is a design, not a program.

## Test

Not applicable: there are no test scripts. ERC and DRC reports are in `Electrical Design/reports/` and the fit check in `Mechanical Design/fit-check.txt`.

## Troubleshooting

- Re-run ERC, DRC and the fit check after changes, before ordering boards or tooling.
- Keep `interface.yaml` identical in the electrical and mechanical folders.
