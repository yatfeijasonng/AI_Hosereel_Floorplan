# AI_Floorplan

## AI-Driven Floor Plan Interpretation and Obstacle-Aware Distance Modelling for Fire Hose Reel Coverage Analysis

This repository contains the implementation code used for a dissertation project on AI-assisted fire hose reel coverage assessment from floor plan images. The workflow combines vision-language model (VLM)-based walkable-area extraction with deterministic obstacle-aware geodesic distance modelling.

The aim is to move beyond simple straight-line distance checking by estimating whether a hose reel can reach internal areas through physically walkable routes, while respecting walls, partitions, and other non-walkable barriers.

## Project Overview

The proposed workflow includes:

1. Preparing raster floor plan images for interpretation.
2. Using a VLM to identify internal walkable areas.
3. Extracting the VLM-generated walkable overlay as a binary mask.
4. Cleaning and post-processing the walkable mask.
5. Calibrating drawing scale.
6. Placing hose reel source points.
7. Computing obstacle-aware geodesic distance over the walkable domain.
8. Visualising covered and uncovered areas based on a 30 m hose reel coverage threshold.

## Repository Contents

```text
AI_Floorplan/
│
├── Review IoU for Cubicasa5K.ipynb
│
├── Housing Layout.ipynb
│
├── cubicasa5K for VLM
│
├── Housing Layout Plans
│
├── results (for cubicasa5K)
│
└── README.md
