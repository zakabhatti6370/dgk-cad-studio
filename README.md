DGK CAD/CAM Studio (Python)
===========================
Install : pip install -r requirements.txt
Run GUI : python dgk_cad_studio.py
CLI     : python dgk_cad_studio.py photo.png --width 150 --thickness 5 --out output
EXE     : build_exe.bat  ->  dist\DGK_CAD_Studio.exe
<img width="1244" height="848" alt="photo-cad-vectors" src="https://github.com/user-attachments/assets/327a17f3-fd64-480b-a128-7efb5a42c24c" />

Photo workflow
--------------
Open photo loads an existing JPG / PNG / BMP / TIFF / WebP image for tracing.
Photo -> DGK saves the current photo's traced wireframe contours directly as
a .dgk file. Camera -> DGK opens the default Windows camera; Capture photo ->
DGK loads the captured image and prompts for the output .dgk path. The app
uses Python and OpenCV for image processing and camera capture.

3D CAD Preview (PowerSHAPE style)
 Photo texture        : "Photo" checkbox on ho to original photo 3D model ki
                        top face par textured nazar aati hai (Top/Iso/Bottom
                        views mein); sides extruded plate ki tarah shade hote hain
 Left drag            : Rotate (orbit)
 Right / Middle drag  : Pan   (Shift + Left drag bhi pan karta hai)
 Mouse wheel          : Zoom (cursor ki jagah par)
 Double click         : Fit view
 Buttons / keys       : Top (T), Front (F), Right (R), Iso 3D (I), Fit (Home)
 Live readout         : cursor X/Y mm, centre se kitna Left/Right/Up/Down,
                        aur Left edge se / Right edge tak / Bottom se / Top tak
 Snap                 : vertex ke paas jayen to Loop/Point number + circle radius
 Note                 : Front/Right view mein X/Y plane edge-on hota hai, wahan X/Y nahi dikhta (Top ya Iso use karein)
 Coordinate table     : Har vector point ka X/Y/Z; photo vectors ka Z = 0 mm (cut depth CNC settings mein hai)

Outputs
 .dxf  - contours (circles as CIRCLE)   -> PowerSHAPE: File > Open / Import
 .stl  - plate (extruded, holes) and relief (ArtCAM-style heightmap), both watertight
 .svg  - vector preview
 .dgk  - PowerSHAPE-compatible wireframe export. Detected circles are written
         as exact /wireframe/Arc records; contour segments are written as
         shallow circular arcs (max ~0.02 mm deviation) so PowerSHAPE can open
         the file directly. Export DGK also opens the Checker on that exact
         saved file.

For a solid/surface .dgk, open the DXF/STL in PowerSHAPE and File > Save As .dgk.

File Convert (DXF / SVG / STL / OBJ / DGK)
------------------------------------------
"Convert File..." button (Export panel) se direct file-to-file conversion:
  DXF  -> DXF, SVG, DGK, CSV, STL (5 mm plate extrude)
  SVG  -> DXF, SVG, DGK, CSV, STL
  DGK  -> DXF, SVG, DGK, CSV, STL
  STL  -> STL (binary), OBJ
  OBJ  -> STL (binary), OBJ
DXF reader supports LINE, LWPOLYLINE (incl. bulges), POLYLINE/VERTEX,
CIRCLE, ARC, ELLIPSE. SVG reader supports path (M/L/H/V/C/S/Q/T/A/Z,
relative coords), shapes, and transforms. Vector inputs are recentred to
mm coordinates; nested contours become holes automatically.

PowerSHAPE bridge (optional)
----------------------------
If PowerShape/PowerMill is installed and licensed on the PC, the GUI button
"Export Solid DGK via PowerSHAPE" builds a watertight plate STL, imports it into
PowerSHAPE through the PowerShape.Application COM object, and asks PowerSHAPE to
export a native .dgk. This path needs a working PowerSHAPE install/registration;
it is not a standalone writer. If PowerSHAPE is not installed, the button reports
the missing install instead of producing a fake solid DGK.

Open DGK
--------
The GUI can open and geometrically validate DGK files containing planar full
circles (dgkArc3) and closed polylines (dgkPolyline2). These imported contours
can be previewed, exported, and used for the existing CNC toolpaths. The reader
is tolerant: solid/surface/topology records (topFace, dgkSurf, NURBS, etc.) are
skipped and counted in the status bar instead of rejecting the whole file;
if a file has usable wireframe geometry it still imports. Files that are pure
solid B-rep (geometry stored in faces/curves-on-surfaces, e.g. KUPPA/lah style)
report that no standalone wireframe contours were found. Contour crossings are
reported as warnings in the status bar; only degenerate zero-area contours are
rejected. The 15-marker DGK Checker remains a structural marker scan; geometry
validation is a separate check.
The reader currently supports the project's known PowerSHAPE DGK 20118
container signature; compatibility with other DGK versions should be verified
against files saved by those versions.

The CNC posts currently included are Fanuc, Heidenhain, and GRBL (metric,
absolute coordinates, standard G0/G1/G2/G3). GRBL tool changes are manual;
select the tool before running the program. Coolant commands are optional.
Toolpath offsets use the exact Clipper library (pyclipper) when installed;
otherwise a raster fallback is used and the CNC status line notes it.
Heavy operations (photo tracing, DGK parsing, toolpath build, exports) run in
a background thread with an animated spinner, so the UI stays responsive.
Always verify controller settings, travel limits, work zero, and generated
programs for the target machine, then perform a safe simulation or air-cut
before machining. Other machines/controllers need their own verified post.

PowerSHAPE test order (samples folder):
 1. samples/test_plate_circles.dgk   (3 circles: r=3, 6.25, 11.25 mm)
 2. samples/test_plate.dxf
 3. samples/test_plate_plate.stl
