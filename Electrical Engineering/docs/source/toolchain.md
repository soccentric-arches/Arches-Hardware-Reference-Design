# Arches rev-A — Toolchain

All toolchain steps run inside the pinned Docker image (`docker/Dockerfile`):

| Tool | Version | Check |
|---|---|---|
| KiCad `kicad-cli` and `pcbnew` | 10.0.8 | `kicad-cli version` -> 10.0.8; `pcbnew.Version()` -> 10.0.8 |
| FreeCAD `freecadcmd` | 26.3.0 | `FreeCAD 26.3.0 Revision 20261203` |
| Python libs | numpy / PyYAML / Pillow | installed in image |
| Freerouting | v2.1.0 | optional jar in image |

Exports available in KiCad 10: Gerber X2, Excellon drill + map PDF, IPC-D-356,
IPC-2581, ODB++, pick-and-place CSV, STEP, DXF, PDF, SVG, renders, ERC/DRC JSON.
`make setup` prints these versions; `make build`, `make check`, `make release`
all run inside the image via `docker run --rm --user $(id -u):$(id -g)`.
