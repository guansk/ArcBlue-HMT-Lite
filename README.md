# ArcBlue HMT-Lite

Open-source 18-inch astrograph structure derived from the Half Meter Telescope (HMT) project.

[中文版本 / Chinese Version](./README_zh.md)

> A practical open-source telescope structure for teams building large-aperture survey and deep-sky imaging systems.

## ArcBlue

ArcBlue is also preparing the launch of **C42**, a professional astrophotography and wide-field imaging system planned for public sale.

C42 is a camera-and-mount integrated platform designed to deliver professional-grade astronomical images in a DSLR-sized form factor. According to the currently available project description, its key characteristics include:

- integrated camera and mount system
- compatibility with a wide range of lenses and even telescope setups
- guiding capability without requiring an additional guide scope
- a full-frame cooled camera architecture

Learn more at [arcblue.net](https://arcblue.net).

## Overview

`ArcBlue HMT-Lite` is an open-source 18-inch telescope mechanical structure derived from the engineering lineage of the original Half Meter Telescope (`HMT`) project in China.

This repository publishes the core manufacturing assets required to reproduce the structure of the telescope:

- fabrication drawings
- welding sequence references
- bill of materials (`BOM`)
- a lightweight assembly model

The goal is practical replication, not concept presentation. This is an engineering-oriented repository for teams capable of fabrication, welding, assembly, optical integration, and system-level tuning.

## Background

The original **Half Meter Telescope (HMT)** project was initiated in 2014 by Chen Song (`BG4AHZ`) through a small-scale internet crowdfunding effort. Its purpose was to design, manufacture, install, and operate a large survey telescope for astronomical research activities such as comet search, asteroid search, supernova survey, and exoplanet discovery.

The original HMT reached first light on **July 12, 2016**, then entered testing and later long-term operation at Xingming Observatory under the stewardship of Gao Xing. The project was notable not only for its scientific ambition, but also because it represented a serious amateur-led engineering effort built with a strong "designed in China, made in China" spirit.

The original HMT relied on aluminum CNC parts and carbon-fiber structures. That approach delivered strong performance, but it also kept the manufacturing cost high.

`HMT-Lite` was created to explore a more accessible path for large-aperture survey telescope construction. By redesigning the structure around **stainless steel profiles and welded fabrication**, the project aims to preserve structural practicality while reducing the build cost of the telescope structure to roughly **one eighth** of the traditional HMT material and manufacturing route.

## Why Open Source

Large-aperture survey telescopes have historically been difficult to replicate outside well-funded observatories or specialized teams. `HMT-Lite` is published openly so that more builders can:

- reproduce a large-aperture telescope structure from documented engineering assets
- adapt the design to local fabrication methods and supply chains
- modify interfaces for their own optical system, focuser, camera train, or mount
- use the platform for education, public outreach, astrophotography, or research practice

This is an engineering-first open-source project. It assumes readers have baseline competence in mechanical fabrication, welding, structural assembly, optical integration, and telescope commissioning.

## Design Direction

- **18-inch aperture class**: intended for serious imaging and survey-oriented use
- **Low-cost fabrication route**: primary structure uses SUS304 stainless steel square and round tubing
- **Locally manufacturable**: based on common sheet-metal, machining, and welding processes
- **Adaptable interfaces**: suitable as a base for different optical and mechanical integration choices
- **Complete core assets**: drawings, BOM, welding references, and assembly model are already included

## Repository Contents

```text
.
├── fabrication_drawings/         # PDF + STEP manufacturing files
├── welding_sequence/             # Welding order reference images
├── 18in_ota_assembly_0806.easm   # eDrawings assembly model
├── materials_bom.csv             # Bill of materials
├── README.md                     # English
└── README_zh.md                  # Chinese
```

### `fabrication_drawings/`

This directory contains the manufacturing files for machined parts, sheet-metal parts, and structural members. Current contents include:

- base mounting plates and equatorial mount adapter plate
- mirror cell related parts
- focuser drawtube and focuser mounting block
- upper frame, lower frame, and middle structural members
- stainless steel tube components, tabs, and welding jigs
- spider support related parts

Most parts are provided in both `PDF` and `STEP` format for fabrication and downstream modification.

### `welding_sequence/`

This directory contains reference images for upper-frame welding, lower-frame welding, and final on-site welding. These references are important because welding order directly affects thermal distortion and final structural geometry.

### `materials_bom.csv`

This file contains the complete bill of materials, covering:

- standard parts
- sheet-metal parts
- tube parts
- machined parts
- surface finish notes and manufacturing remarks

### `18in_ota_assembly_0806.easm`

This is a lightweight overall assembly model for quick inspection of the structural relationship between parts.  
It is best opened with [eDrawings Viewer](https://www.edrawingsviewer.com/).

## Known Project Information

The following information reflects what is currently supported by the repository contents and the project background provided so far:

| Item | Description |
|---|---|
| Project name | ArcBlue HMT-Lite |
| Lineage | Derived from the Half Meter Telescope (HMT) project |
| Aperture | 18 in (~457 mm) |
| Scope | Open-source telescope mechanical structure |
| Structural route | SUS304 welded steel structure with selected aluminum parts |
| Published assets | Drawings, welding references, BOM, assembly model |

## Historical HMT Reference

The following parameters belong to the original **Half Meter Telescope (HMT)** background reference and should **not** be interpreted as the final specification of this 18-inch open-source version:

- mount: `ASA DDM85`
- CCD: `QHY11`
- aperture: `508 mm`
- focal length: `2052 mm`
- field of view: `61 arcmin (RA) x 42 arcmin (DEC)`
- pixel scale: `1.809 arcsec/pixel` at `BIN 2x2`
- filters: `C`, `G`, `R`, `B`, `V`, and others
- example imaging parameters: `90 s`, `FITS`, `BIN=2`, `2048 x 1360`
- limiting magnitude: approximately `20.5`

These values are useful as project heritage context only.

## Intended Audience

This repository is most relevant for:

- telescope builders with access to metal fabrication and welding resources
- observatory or advanced amateur teams building a large-aperture imaging platform
- engineering teams adapting an open structure for their own optical system
- educational, outreach, or experimental astronomy institutions

## Before You Build

Before starting fabrication, it is strongly recommended to:

1. review all `STEP` and `PDF` files for consistency and revision alignment
2. verify material availability, tolerances, and welding capability with local suppliers
3. validate interfaces against the intended primary mirror, secondary mirror, focuser, and imaging train
4. create a separate engineering plan for mount interface, balancing, transport, and installation
5. perform a full digital assembly review before releasing parts for manufacturing

## License

This repository is licensed by content type:

- **Hardware design files** are licensed under **`CERN-OHL-S-2.0`**
- **Documentation and illustrative materials** are licensed under **`CC BY-SA 4.0`**

Unless otherwise noted:

- `fabrication_drawings/`, CAD exports, assembly models, and other hardware design assets are covered by [`LICENSE-HARDWARE`](./LICENSE-HARDWARE)
- `README.md`, `README_zh.md`, process notes, and instructional image-based materials such as welding references are covered by [`LICENSE-DOCS`](./LICENSE-DOCS)

## Disclaimer

This repository publishes mechanical structure documentation only. It does not guarantee any specific manufacturing result, optical performance, operational safety, or scientific outcome.

Large-aperture telescope fabrication, welding, transport, installation, and operation all carry real engineering risk. Anyone reproducing or adapting this project is responsible for their own review, validation, and safety decisions.

## Acknowledgements

The engineering direction of this project stands on the work of the original HMT contributors and the broader amateur astronomy engineering community behind it.

Special thanks to Chen Song (`BG4AHZ`) for initiating the Half Meter Telescope project, and to the contributors involved in its design, manufacturing, installation, and long-term operation.
