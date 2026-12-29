<div align="center">

# Draw Die Parameters for a Tapered Shell

### Numerical and experimental analysis of draw bead position and sheet thickness in deep drawing

[![Paper](https://img.shields.io/badge/IJERT-Vol.%209%20Issue%203-b31b1b)](https://www.ijert.org/research/numerical-and-experimental-analysis-of-draw-die-parameters-for-a-tapered-shell-IJERTCONV9IS03108.pdf)
![Conference](https://img.shields.io/badge/NTASU-2020-1f6feb)
![Simulation](https://img.shields.io/badge/FEA-HyperForm%20%2B%20LS--DYNA-2ea44f)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

[**Read the PDF**](numerical-and-experimental-analysis-of-draw-die-parameters-for-a-tapered-shell-IJERTCONV9IS03108.pdf) · [Results](#results) · [Experiment](#experimental-validation) · [Cite](#citation)

<img src="images/cup-finished.jpg" width="360" alt="Finished tapered cup, 0.85 mm sheet, drawn with a draw bead">

*Finished tapered cup: 0.85 mm sheet, drawn with a draw bead*

</div>

---

## Overview

Tapered shells tend to **wrinkle** across the wall during deep drawing, and restraining the material too much makes them **thin and crack**. This work studies a **rectangular draw bead** on the die surface to control material flow, using finite element simulation and physical press trials.

**Key findings**

- A bead position of **33 mm** from the end radius of the die cavity was selected as optimal.
- **0.85 mm** sheet with the draw bead gave the best result: a finished cup without wrinkles.
- **0.6 mm** sheet failed even with the bead.
- The paper reports close agreement between simulation and experiment.

```mermaid
flowchart LR
    A[Die and bead design] --> B[Pre-processing<br/>HyperForm]
    B --> C[Forming simulation<br/>LS-DYNA]
    C --> D[Bead position study<br/>31 to 35 mm]
    D --> E[Die manufacture]
    E --> F[Press trials<br/>100 ton]
    F --> G[Compare and validate]
```

## Setup

<div align="center">
<img src="images/drawbead-schematic.png" width="380" alt="Schematic showing punch, die, blank, blank holder and draw bead">
<img src="images/drawbead-geometry.png" width="420" alt="Draw bead geometry: 4 mm depth, 1 mm radii">
</div>

<table>
<tr><th>Tooling and process</th><th>Draw bead (rectangular)</th><th>Material (SS 202)</th></tr>
<tr valign="top">
<td>

| Parameter | Value |
|---|---|
| Punch diameter | 120 mm |
| Die diameter | 122.7 mm |
| Cup height | 130 mm |
| Taper angle | 14° |
| Blank diameter | 330.2 mm |
| Sheet thickness | 0.6, 0.75, 0.85 mm |
| Friction coefficient | 0.25 |
| Holding pressure | 1000 psi |

</td>
<td>

| Parameter | Value |
|---|---|
| Depth | 4 mm |
| Entrance radius | 1 mm |
| Groove radius | 1 mm |
| Entrance angle | 2° |
| Groove angle | 2° |

</td>
<td>

| Property | Value |
|---|---|
| Yield strength | 275 MPa |
| Tensile strength | 515 MPa |
| Elastic modulus | 207 GPa |
| Poisson's ratio | 0.27 to 0.30 |

</td>
</tr>
</table>

## Results

### Draw bead position

The bead was simulated at 31 to 35 mm in 1 mm steps, tracking effective strain, von Mises stress and thickness.

<div align="center">
<img src="images/bead-position-study.png" width="560" alt="Strain, stress and thickness plotted against draw bead position">
</div>

### Without vs. with draw bead (0.6 mm sheet)

| | Without draw bead | With draw bead |
|:-:|:-:|:-:|
| **Forming limit diagram** | <img src="images/fld-without-bead.png" width="400" alt="FLD without draw bead"> | <img src="images/fld-with-bead.png" width="400" alt="FLD with draw bead"> |
| **Thickness reduction** | <img src="images/thinning-without-bead.png" width="400" alt="Thickness reduction without draw bead"> | <img src="images/thinning-with-bead.png" width="400" alt="Thickness reduction with draw bead"> |
| **Outcome** | No failure zone, but heavy wrinkling | Severe thinning and failure |

### Effect of thickness (with draw bead)

| Sheet thickness | Thickness reduction | FLD result |
|:-:|:-:|:-:|
| 0.6 mm | 70 to 75 % | ❌ Failure |
| 0.75 mm | 58 to 62 % | ⚠️ Marginally safe |
| 0.85 mm | 48 to 50 % | ✅ Marginally safe / safe |

## Experimental validation

A cast iron die set was designed, manufactured and mounted on a **100 ton hydraulic press** (ram speed 20 mm/s). Cups were drawn with and without the bead at all three thicknesses.

<div align="center">
<img src="images/hydraulic-press.jpg" height="380" alt="100 ton hydraulic press">
<img src="images/die-setup.jpg" height="380" alt="Draw die mounted on the press">
</div>

<div align="center">
<img src="images/cup-semi-finished.jpg" height="300" alt="Semi-finished cup, 0.85 mm with draw bead">
<img src="images/cup-finished.jpg" height="300" alt="Finished cup, 0.85 mm with draw bead">

*Semi-finished (left) and finished (right) cups, 0.85 mm with draw bead*
</div>

### Numerical vs. experimental

<div align="center">
<img src="images/numerical-vs-experimental.png" width="560" alt="Numerical and practical results plotted against sheet thickness">
</div>

## Future work

Vary the taper angle of the component: the more tapered the shell, the more wrinkling is observed.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── images/        # figures from the paper
└── numerical-and-experimental-analysis-of-draw-die-parameters-for-a-tapered-shell-IJERTCONV9IS03108.pdf
```

## Authors

**Pruthvi Omkar Geedh**, Tanmay Churi, Mufaddal Kagalwala, Darshan Palav, Prof. Sanjay Lohar
<br>Department of Mechanical Engineering, Vidyavardhini's College of Engineering and Technology, Vasai, India

📫 geedhpruthvi@gmail.com

## Citation

```bibtex
@article{geedh2021drawdie,
  title   = {Numerical and Experimental Analysis of Draw Die Parameters for a Tapered Shell},
  author  = {Geedh, Pruthvi and Churi, Tanmay and Kagalwala, Mufaddal and Palav, Darshan and Lohar, Sanjay},
  journal = {International Journal of Engineering Research \& Technology (IJERT)},
  volume  = {9},
  number  = {3},
  pages   = {533--538},
  year    = {2021},
  issn    = {2278-0181},
  note    = {NTASU 2020 Conference Proceedings, Special Issue}
}
```

## License

Released under the [MIT License](LICENSE).
