# How SoundandSun.com Maps Tree Shadows: Data and Methods

*Parcel-scale estimation of sunlight, tree shadows, tree canopy and road traffic noise in Seattle*

Dan Sanchez, SoundandSun.com, Seattle, Washington, USA. Technical Report, Version 1.0, December 2026.

[SoundandSun.com](https://soundandsun.com) is a free tool that shows sun, shade, trees and road noise for any Seattle address. This repository holds the technical report that documents the datasets, equations and numerical methods behind it.

Website: https://soundandsun.com

Methods page: https://soundandsun.com/research/

DOI (Zenodo): https://doi.org/10.5281/zenodo.25338841

## Abstract

SoundandSun.com maps tree shadows and tree canopy cover and estimates direct sunlight duration and road traffic noise at residential addresses in Seattle using public datasets. A 2021 LiDAR-derived tree inventory provides individual tree locations, 98th-percentile canopy heights, crown radii, and leaf classifications. Tree crowns are represented as cylindrical volumes using measured canopy-top heights. Building footprints and street geometry are sourced from open map data, terrain from a 1 m LiDAR-derived digital elevation model, and traffic volumes from public traffic counts.

For each address, the system constructs a 1,040 × 1,040 m computational domain at 1 m raster resolution. Solar position is calculated using astronomical equations with an angular accuracy of approximately 0.01°. Ray marching determines whether terrain, buildings, or tree crowns obstruct direct sunlight at receiver points, sampled at 10-minute intervals on the 21st of each month. The model also generates block-level tree shadow maps for Seattle's community reporting areas outside downtown.

Road traffic noise is calculated by discretizing streets into incoherent acoustic point sources. Source emission levels at a reference distance of 15 m are estimated from traffic volumes, bus counts, and posted speeds. Acoustic propagation accounts for geometric spreading, barrier attenuation, excess ground attenuation, and shielding by foliage.

This report documents the datasets, equations, and numerical methods implemented in December 2026. Model limitations include the age of the tree inventory, simplified crown geometry, assumed year-round foliage in address-level reports, inferred building heights, and single-point sampling on each side of a building. Neither the sunlight nor the noise estimates have been validated against field measurements.

## How to cite

Sanchez, D. (2026). How SoundandSun.com Maps Tree Shadows: Data and Methods (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25338841

## License

The report is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).
