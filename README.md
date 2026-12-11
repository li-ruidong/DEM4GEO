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
  GPU-accelerated simulation of granular materials and geomechanics.
</p>

Developed by **Ruidong Li** and **Zhen-Yu Yin**

`Under development` · `GPU computing` · `Discrete element method`

**[Overview](#overview) · [Capabilities](#capabilities) · [Workflow](#workflow) · [Applications](#applications) · [Availability](#availability)**

</div>

---

## Overview

**DEM4Geo** is a research-oriented simulation platform based on the discrete element method (DEM) for granular mechanics and geotechnical engineering. The platform is designed to integrate model preparation, GPU-accelerated simulation, and interactive visualization within a unified workflow.

## Capabilities

The development scope of DEM4Geo includes:

| Module | Scope |
| :--- | :--- |
| **Particle modelling** | Spherical particles and clumps, particle assembly generation, and material properties |
| **GPU solver** | Contact detection, contact mechanics, and large-scale particle dynamics |
| **Boundary modelling** | Rigid and deformable boundaries and controlled loading conditions |
| **Simulation control** | Model configuration, simulation execution, and monitoring |
| **Visualization** | Three-dimensional rendering, field visualization, and post-processing |

## Workflow

```mermaid
flowchart LR
    A["Model preparation"] --> B["GPU simulation"]
    B --> C["Post-processing"]
    C --> D["Micromechanical analysis"]
```

## Applications

- Triaxial compression and direct shear tests
- Granular flow and silo discharge
- Granular column collapse and rotating drums
- Particle-scale analysis of geomaterials

## Availability

DEM4Geo is **under development**. This repository currently serves as the project landing page. Source code, installation instructions, executable releases, and example files are not yet available in this repository.

## Research and development

DEM4Geo is a research project of **GeoInvention**, focused on computational granular mechanics and geotechnical engineering.

---

<div align="center">

**DEM4Geo** · GeoInvention

</div>
