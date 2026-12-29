# B0008 Automatic Toolpath Generator

Generates 2.5D roughing toolpaths for a 3-axis mill from an STL file and writes them as G-code.

Experimental. It has only been run on the sample meshes in this repo. Check the output in a simulator before cutting.

## Setup

The sample meshes are stored in Git LFS. Install it before cloning.

```sh
git lfs install
git clone https://github.com/MichealElrodMocek/B0008-automatic-toolpath-generator.git
cd B0008-automatic-toolpath-generator
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

Run from the repo root:

```sh
python Source/main.py
```

This writes `output.gcode` and opens a window for viewing the toolpaths layer by layer.

Settings are constants at the top of `Source/main.py`:

| Setting | Default | Description |
|---|---|---|
| `STL_PATH` | `Meshes/CAM Testing V2.stl` | Input model |
| `SLICE_STEP` | `1.1` | Layer depth, mm |
| `TOOL_DIAMETER` | `3.175` | Flat end mill diameter, mm |
| `MIN_POCKET_AREA` | `0.5` | Pocket holes smaller than this are ignored, mm² |
| `MIN_HOLE_AREA` | `300` | Holes in a pocket smaller than this are cleared with the pocket, mm² |

Step-over is 0.4 of the tool diameter, set in `main()`. Feeds, spindle speed and safe height are arguments to `export_gcode()` in `Source/exporter.py`. Defaults: 300 mm/min feed, 100 mm/min plunge, 1000 RPM, 30 mm safe height.

## Method

1. Slice the mesh into horizontal cross-sections.
2. Convert each section to polygons. Merge each layer with the layers above it so overhangs are not undercut.
3. Subtract adjacent layers to find the pockets.
4. Offset the contours by the tool radius and fill the pockets with raster passes.
5. Order the cuts by nearest neighbor and link them with rapid moves.
6. Write G-code in millimeters with absolute positioning.

## Files

| Path | Purpose |
|---|---|
| `Source/main.py` | Entry point, settings, layer viewer |
| `Source/slicer.py` | Slicing, contours, pockets |
| `Source/toolpath_generator.py` | Offsets, raster fill, linking |
| `Source/exporter.py` | G-code and SVG export |
| `Source/stl_viewer.py` | Separate OpenGL viewer that colors faces by type. Not used by the toolpath code. |
| `Meshes/` | Sample models |
| `output.gcode` | Sample output |

## Limitations

- Work zero must match the STL origin.
- Flat end mills only. Sloped faces are cut as steps of `SLICE_STEP`.
- No command-line options.

## License

GPL-3.0. See [LICENSE](LICENSE).
