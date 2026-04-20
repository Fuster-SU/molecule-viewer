# Molecule Viewer

A lightweight, cross-platform molecular visualiser for quantum-chemistry results,
with a focus on **molecular orbital (MO) isosurfaces**, **2D iso-contours**, and
**Jmol-style measurements**.

Written in Python 3 with **PyQt6** and **PyOpenGL**.

!\[Python](https://img.shields.io/badge/Python-3.9%2B-blue)
!\[License](https://img.shields.io/badge/License-GPLv3-green)
!\[Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

\---

## Features

* **Rendering** — Ball \& Stick, Spacefill, Wireframe, Licorice.
* **MO isosurfaces** — smooth, glossy lobes à la VMD (Taubin λ/μ smoothing,
field-gradient normals, 9 material presets).
* **2D iso-contours** on a movable X/Y/Z cutting plane, optional nodal contour.
* **Slicing / clipping plane** to expose the interior of a lobe.
* **Measurements** — distances, angles, signed dihedrals (IUPAC convention),
auto-detected H-bonds.
* **Atom / bond coloring** — CPK, by partial charges (ESP / Mulliken / NPA /
Hirshfeld), by bond length.
* **25 UI themes**, 9 camera bookmarks, MSAA 2×/4×/8×, orthographic projection,
article-ready preset.
* **PNG export** at 1×/2×/4×/8×, clipboard copy, XYZ export.
* **20 input formats** — WFN / WFX / FCHK / Cube / XYZ / MOL / SDF / PDB / CIF /
Molden / Gaussian / NWChem / ORCA / Q-Chem / Psi4 / GAMESS-US / TURBOMOLE /
VASP / DFTB+ / CP2K / FHI-aims.

A full in-app user guide is available under **Help → User guide…**.

\---

## Installation

### From source (all platforms)

Requires Python 3.9 or newer.

```bash
git clone https://github.com/Fuster-SU/molecule-viewer.git
cd molecule-viewer
pip install -r requirements.txt
python molecule\\\_viewer.py
```

### Dependencies

|Package|Role|Required|
|-|-|-|
|`PyQt6`|GUI toolkit|yes|
|`PyOpenGL`|OpenGL bindings|yes|
|`PyOpenGL\\\_accelerate`|PyOpenGL C-accelerator|yes|
|`numpy`|arrays, linear algebra|yes|
|`scikit-image`|fast marching-cubes (for isosurfaces)|recommended|
|`Pillow`|PNG export, embedded icons|recommended|

One-liner:

```bash
pip install PyQt6 PyOpenGL PyOpenGL\\\_accelerate numpy scikit-image Pillow
```

\---

## Quick start

```bash
# Open a file from the command line
python molecule\\\_viewer.py my\\\_molecule.fchk

# Or just launch the app and use File → Open
python molecule\\\_viewer.py
```

Drag-and-drop of files onto the 3D viewport also works.

\---

## Citing

If you use Molecule Viewer in academic work, please cite it using the
metadata in [`CITATION.cff`](./CITATION.cff) (GitHub renders a
*"Cite this repository"* button from this file).

\---

## License

Molecule Viewer is free software released under the
**GNU General Public License v3.0 or later** — see [`LICENSE`](./LICENSE).

**Why GPL v3?** Molecule Viewer depends on **PyQt6**, which is dual-licensed
under GPL v3 or a commercial licence from Riverbank Computing. Distributing
Molecule Viewer under GPL v3 is the natural choice in a purely-libre
distribution channel.

### Dependencies \& licences

|Package|Licence|
|-|-|
|PyQt6|GPL v3 (or commercial)|
|Qt 6 runtime|LGPL v3|
|PyOpenGL|BSD-3-Clause|
|NumPy|BSD-3-Clause|
|scikit-image|BSD-3-Clause|
|Pillow|HPND (MIT-like)|

\---

## Author

**Dr Franck Fuster**
Laboratory of Theoretical Chemistry (LCT)
Faculty of Science and Engineering
Sorbonne Université / CNRS UMR 7616, France

* Homepage — [http://www.lct.jussieu.fr/pagesperso/fuster](http://www.lct.jussieu.fr/pagesperso/fuster)
* Bug reports / questions — [franck.fuster@sorbonne-universite.fr](mailto:franck.fuster@sorbonne-universite.fr)

\---

## Contributing

Bug reports and patches are welcome via the issue tracker / pull requests.
All contributions are accepted under GPL v3.

