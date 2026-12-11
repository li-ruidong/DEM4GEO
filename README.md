<div align="center">

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/DEM4Geo-header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/DEM4Geo-header-light.svg">
    <img alt="DEM4Geo" src="assets/DEM4Geo-header-light.svg" width="580">
  </picture>
  <br>
  <strong>Discrete Element Method for Geomechanics</strong>
  <br>
  GPU-accelerated simulation of granular materials
</p>

<p>
  Developed by <strong>Ruidong Li</strong> and <strong>Zhen-Yu Yin</strong><br>
  GeoInvention
</p>

<p>
  <a href="https://github.com/li-ruidong/DEM4GEO/releases"><strong>Download &amp; Releases</strong></a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#applications">Applications</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/li-ruidong/DEM4GEO/issues">Feedback</a>
</p>

</div>

---

## Overview

**DEM4Geo** is a GPU-accelerated simulation platform for granular mechanics and geotechnical engineering based on the discrete element method (DEM). It integrates model preparation, numerical simulation, interactive visualization, and micromechanical analysis into a unified workflow.

## Download & Releases

**Status:** Under development. The first public software release is in preparation.

<p>
  <a href="https://github.com/li-ruidong/DEM4GEO/releases"><strong>View all releases →</strong></a>
</p>

Software packages, installation instructions, and release notes will be published on the [Releases](https://github.com/li-ruidong/DEM4GEO/releases) page when available.

This repository is the public software distribution and support channel for DEM4Geo. The software will be distributed as executable packages; its source code is not publicly available at this stage.

## Features

The development scope of DEM4Geo includes:

| Module | Capabilities |
| :--- | :--- |
| **Particle modelling** | Spheres and clumps, particle assembly generation, and material properties |
| **GPU computation** | Contact detection, contact mechanics, and large-scale particle dynamics |
| **Boundary modelling** | Rigid and deformable boundaries and controlled loading conditions |
| **Simulation control** | Model configuration, simulation execution, and monitoring |
| **Visualization and analysis** | 3D rendering, field visualization, and micromechanical analysis |

### Simulation workflow

```mermaid
flowchart LR
    A["Model preparation"] --> B["GPU simulation"]
    B --> C["Visualization and analysis"]
```

## Applications

| Laboratory testing | Granular flow |
| :--- | :--- |
| Triaxial compression | Silo discharge |
| Direct shear | Granular column collapse |
| Micromechanical analysis | Rotating drums |

## Feedback & Support

Questions, bug reports, and feature suggestions are welcome via [GitHub Issues](https://github.com/li-ruidong/DEM4GEO/issues).

## Development

DEM4Geo is developed by **Ruidong Li** and **Zhen-Yu Yin** at **GeoInvention** for research in computational granular mechanics and geotechnical engineering.

---

<div align="center">

**DEM4Geo** · GeoInvention

</div>
