# Remap RCM Data to Observations

This page will contain a notebook for remapping RCM output to the locations of observational datasets (e.g. weather station records).

## Background

Point observations from weather stations or other in-situ measurements are a key reference for evaluating RCM performance. Because RCM output is on a regular grid, a remapping step is needed to extract simulated values at the observation locations.

Common approaches include:
- **Nearest-neighbour interpolation** — assign the value of the closest grid cell to each station location.
- **Bilinear interpolation** — weight the contribution of surrounding grid cells by distance.

## Notebook

> A notebook demonstrating the remapping workflow will be added here.
