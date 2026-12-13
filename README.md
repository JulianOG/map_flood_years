# Mapping Flood Years

This web visualiser was developed as an engagement tool for NESP Climate Systems Hub Project 5.9. [Communicating coastal floods](https://nesp2climate.com.au/research/communicating-coastal-floods/).
  
An interactive mapping demonstration for exploring coastal
inundation and flood exposure across Australia, including
(Western Port)[https://julianog.github.io/map_flood_years/FloodYearsDemoWesternPortRamsar.html], Victoria, and (Northern Queensland)[https://julianog.github.io/map_flood_years/FloodYearsDemo.html].

The tool combines high-resolution elevation data with
observed and modelled coastal water levels to visualise
potential inundation and its relationship with coastal
environments and protected areas.

## Repository contents

- `FloodYearsDemo.Rmd` - Interactive mapping demonstration.
- `FloodYearsDemoWesternPort.Rmd` - Western Port demonstration.
- `30_dem/` - Elevation data.
- `FloodYears_tiles/` - Flood mapping raster tiles.
- `Ramsar/` - Ramsar wetland boundaries.

## Data sources and acknowledgements

### Elevation

**Geoscience Australia (2015).**
Digital Elevation Model (DEM) of Australia derived from
LiDAR 5 Metre Grid.
https://doi.org/10.26186/89644

**Torres Strait Regional Authority (2014).**
Torres Strait Coastal Hazard Mapping 2014:
High-resolution coastal digital elevation model from LiDAR.
https://catalogue.eatlas.org.au/geonetwork/srv/api/records/af907492-22f8-4073-90cb-f60f524cce6a

### Coastal water levels

**GESLA - Global Extreme Sea Level Analysis.**

Haigh, I.D., et al. (2023).
GESLA Version 3: A major update to the global
higher-frequency sea-level dataset.
Geoscience Data Journal, 10(3), 293-314.
https://doi.org/10.1002/gdj3.174

**CSIRO Coupled Coastal Hazard Prediction System (CCHaPS).**

Hernaman, V., et al. (2026).
Coupled Coastal Hazard Prediction System (CCHaPS)
Hindcast for Australia.
CSIRO Data Access Portal.
https://data.csiro.au/collection/75227

### Environmental and protected areas

**Australian Government Department of the Environment (2015).**
Ramsar Wetlands of Australia.
https://data.gov.au/data/dataset/ramsar-wetlands-of-australia

**Victorian Department of Energy, Environment and
Climate Action (2023).**
Statewide Marine Habitat Map 2023.
Dataset: VIC_MARINE_HABITAT_MAP_2023.
https://metashare.maps.vic.gov.au/geonetwork/srv/api/records/2b7471bd-523a-5d66-b805-abc8ad650c50

## Usage

Open the R Markdown files in RStudio and run the
demonstrations using the accompanying spatial datasets.

## Disclaimer

This tool is a research and visualisation demonstration.
Inundation mapping depends on the underlying elevation
data, water-level estimates and modelling assumptions.
Outputs should not be used for operational flood warnings
or detailed site-specific risk assessments.

## Author

Julian O'Grady

## Licence

GPL-3.0