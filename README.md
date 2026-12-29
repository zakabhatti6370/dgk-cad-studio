# DGK CAD/CAM Studio (v3.4.3)

**Ek complete CAD/CAM desktop tool** — photo se DGK/DXF/STL/G-code tak, PowerMILL/PowerSHAPE projects ka browser, 30+ CAD drawing tools, aur 3D preview — mehngay CAD software ki zaroorat ke baghair.

<p align="center">
  <img width="1244" height="848" alt="DGK CAD/CAM Studio" src="https://github.com/user-attachments/assets/327a17f3-fd64-480b-a128-7efb5a42c24c" />
</p>

---<img width="1279" height="1023" alt="Screenshot 2026-12-29 201736" src="https://github.com/user-attachments/assets/e788ec00-03e3-455e-9655-9f30bbc72a1a" />


## Install

- **Setup Installer:** `DGK_CAD_Studio_Setup_v3.exe` *(double-click → Next → Install)*
- **Portable EXE:** `DGK_CAD_Studio_v3.2.1.exe` *(kisi bhi folder se seedha chalega — extra software ki zaroorat nahi)*

Download -link https://zakabhatti6370.github.io/dgk-cad-studio/
---

## PowerMILL / PowerSHAPE Projects (Sab Se Important)

Factory mein PowerMILL / PowerSHAPE se bani files is tab mein seedha khulti hain — **project folder**, **`.zip`**, ya **`.pmlprj`** file.

### Step-by-Step Workflow
1. **PowerMILL Tab** kholein → **Open Folder** (ya **ZIP / .pmlprj**) par click kar ke apna project folder select karein *(jaise `172`, `789`, `sw26` waghera)*.
2. **Left Side Tree** mein saari files dikhti hain: `Toolpaths` / `Tools` / `NC Programs` / `Models` / `Workplanes` / `Levels` → kisi bhi file par click karein → **Right Side** par Details + Preview khul jayega.
3. **Preview Tab** — file ki picture khud ban kar dikhti hai:
   - `.h` / `.nc` file → toolpath ki picture *(blue = cutting)*
   - `.stl` / `.obj` file → 3D model ki picture
   - Project kholte hi pehli STL/OBJ file ki picture auto load hoti hai.
4. **3D Model Chahiye (Poora Solid Dekhna Ho)?**
   *(PowerSHAPE `.psmodel` file encrypted hoti hai — is liye neeche diye steps follow karein)*:
   - Tree mein `.psmodel` file select karein.
   - Toolbar par chhota **`PS`** button dabayein *(ya right-click → **Open in PowerSHAPE**)* → file PowerSHAPE mein khul jayegi.
   - PowerSHAPE mein: `File > Save As > .stl` *(ya `.obj`)*.
   - Wapas **DGK CAD Studio** mein aa kar woh `.stl` file select karein → **3D Preview** → poora 3D model + **Save STL** / **Save OBJ** buttons.
5. **G-code File (`.h` / `.nc`) Dekhna Ho?**
   - File select karein → **G-code** button → editor mein code dekhein → **3D Preview** → color-coded toolpath *(orange = deep, cyan = top)*.

> **Note:** `.h` / `.nc` files sirf machine paths hain — un se solid STL nahi banta. Solid model ke liye hamesha `.stl` / `.obj` chahiye.

---

## Draw Tab — Apni Drawing Banayein (30+ Tools)

AutoCAD-style 2D CAD canvas:
`Select`, `Move`, `Line`, `Polyline`, `Rectangle`, `Circle`, `Ellipse`, `Centre Mark`, `Ring/Washer`, `Star`, `Round Rect`, `Slot`, `Offset`, `Mirror`, `Pocket`, `Fillet`, `Chamfer`, `Rotate`, `Array (Grid & PCD)`, `Text`, `Trim`, `Extend`, `Spline`, `Arc`, `Hatch`, `Scale`, `Copy`, `Dimension`, `Measure`, `Erase`, `Cut Region`, `Join`.

- **Object Snap:** Endpoint / Midpoint / Centre / Quadrant / Grid
- **Shortcuts:** Ortho (`F8`), Grid (`F7`), Snap (`F9`), Undo/Redo (`Ctrl+Z` / `Ctrl+Y` — 150 steps)
- **Multi-Sheet:** `File > New Sheet` (`Ctrl+N`) — har sheet par alag job/part
- **Command Line:** `x,y` | `@dx,dy` | `length<angle` | `20x10` | `D20`

---

## Photo → DGK / DXF / STL (Photo Tracing)

- **Photo Tab** se `JPG` / `PNG` / `BMP` photo load karein → contours auto trace hote hain → `.dgk` / `.dxf` / `.stl` export karein.
- Webcam/Camera se direct capture bhi maujood hai.
- **3D Preview** mein photo texture ke saath model dekhein.

---

## CNC / G-code Tab

- **Supported Controllers & Posts:** Fanuc ISO, Heidenhain `.h` (Conversational: `TNC 155`, `TNC 355`, `TNC 640`, `TNC 2500`, `iTNC 530`), `GRBL`, aur ISO variants (`Siemens 828D/840D`, `Mitsubishi M80/M800`, `Haas NGC`, `Syntec 21MA/22MA`, `GSK 980M/25i`, `Fagor 8055/8060`, `Mach3/Mach4`, `LinuxCNC`) + **60+ machine posts** (`.cut` se).
- **Operations:** `Cutout`, `Pocket`, `Engrave`, `Drill`
- **Canned Drill Cycles:** `G81` (Drill) / `G83` (Peck Drill)
- **Advanced Toolpath Controls:** Ramp Entry, Holding Tabs, T-Slot Cutter (undercut), V-Bit engraving (auto width/depth), Pending/Skin allowance, Stepover/Finish %
- **Options:** Climb/Conventional milling, Corner/Centre zero, Coolant `M8`, `N` line numbers
- **Preview & Estimate:** Color-coded 3D toolpath + estimated machining time + cut/rapid length
- **Export & Presets:** Save G-code (`Fanuc .nc` / `Heidenhain .h`) + Save/Load presets (feeds, tool, custom header/footer)

> **Note:** ISO variant posts abhi **BETA** mein hain — machine par chalane se pehle simulation / air-cut zaroor karein.

---

## File Converter & 3D Preview Tab

| Input Format | Output Formats | Use |
| :--- | :--- | :--- |
| `DXF` / `SVG` / `DGK` | `DXF`, `SVG`, `DGK`, `CSV`, `STL` | Batch vector conversion |
| `STL` / `OBJ` | `STL` (binary), `OBJ` | 3D mesh conversion |

- **3D Preview:** Shaded 3D model viewer (`drag = rotate`, `wheel = zoom`), `Save STL / Save OBJ`, `Slice -> G-code`, aur photo texture overlay.

---

## License & Free Trial

- **Free Trial:** **6 exports** free *(save / convert / G-code export count hota hai)*. Trial ke baad app khulta aur preview dikhata hai, lekin export lock ho jata hai.
- **Activation:**
  1. `Help > Activate License` par click karein.
  2. Apna **Machine ID** copy karein.
  3. **WhatsApp:** `0321-6926370` par bhejein aur license key hasil karein *(lifetime ya 3/6/12/24 months plans)*.

> **Note:** Machine ID har PC ka alag hota hai aur key usi PC par kaam karti hai. Clock-tamper protection shamil hai — system date sahi rakhein.

---

## Important Safety Notice

Machine par G-code chalane se pehle **controller settings, travel limits, G43 tool offset, G54 work zero verify karein** aur **air-cut / simulation zaroor karein**. Ye software program generate karta hai — machine aur operator safety aap ki apni zimmedari hai.

---

## Technical Details (Developers Ke Liye)

- **Source:** `dgk_cad_studio.py` + `dgk_*.py` modules
- **Run from Source:** `python dgk_cad_studio.py`
- **Build Scripts:** `build_quick.bat` *(PyInstaller test exe)* | `build_release.bat` *(Nuitka + Inno Setup installer)*
- **Environment:** Python 3.15 | Dependencies: `numpy`, `opencv`, `pillow`, `pyclipper`, `mapbox_earcut`, `cryptography`
