# Urban heat around LA28 Olympic facilities

![Source: Locale Magazine](images/la_memorial_coliseum.jpg)
<p align="center">
  <a href="https://localemagazine.com/fun-facts-that-make-the-coliseum-usc-golden-home/">Source: Locale Magazine</a>
</p>


## About

This repository contains an analysis of that uses Landsat surface temperature data to determine which LA28 facilities sit in areas hotter or cooler than the Los Angeles urban area as a whole on a clear summer day, and by how much. It answers this question in relative terms: how many degrees above or below the urban area’s average each facility is, on the same date.


**Highlights**

* 


This project was completed as part of EDS 220: Working with Environmental Datasets at the Bren School of Environmental Science & Management, UC Santa Barbara.

## Repository Structure
```
la28-urban-heat
│
├── LICENSE
├── README.md
├── data/
├── images
│   └── la_memorial_coliseum.jpg
└── la28-urban-heat.ipynb
```

## Data Information and Access

This analysis uses three datasets:

**LA28 facilities**

A CSV file with the 19 permanent, on-land LA28 competition facilities in the Los Angeles area, with their approximate coordinates. The list comes from the official LA28 venue list (LINK), cross-referenced with the venue statuses on Wikipedia (LINK). It includes stadiums and arenas (e.g. SoFi Stadium, Crypto.com Arena, the Rose Bowl, Dodger Stadium) and other permanent sites such as Riviera Country Club, Santa Anita Park and the Fairplex. It leaves out:

* temporary venues (e.g. Venice Beach, Sepulveda Basin), since Landsat can only see what is built today;

* water venues (e.g. the Port of Los Angeles, Long Beach Marine Stadium), since over water Landsat measures the water surface;

* venues outside the Los Angeles area (e.g. Trestles, Oklahoma City, and the football stadiums in other cities).

**The U.S. Census Bureau’s 2026 TIGER/Line shapefiles for LA urban areas**

The Census defines urban areas as densely developed territory, so the average temperature over this polygon represents the city people live in, without the mountains, desert or ocean that a county or city boundary would include. This is the reference area you will compare each facility to. The name for the LA area is Los Angeles–Long Beach–Anaheim, CA.

**Landsat Collection 2 Level-2 surface temperature**

Access the landsat-c2-l2 collection from the Microsoft Planetary Computer STAC catalog [2]. You will use the surface temperature asset (lwir11). Pixels are 30 m, resampled from the thermal sensor’s native 100 m resolution.

None of the datasets are held in this repository. The facilities data was given by our instructor. The TIGER/Line shapefiles and the Landsat data from the Microsoft Planetary Computer STAC catalog can be accessed from the links in the References.

## Package Dependencies

The analysis requires the following packages:



## References

Galaz García, C. (2025). EDS 220: Working with Environmental Datasets [Course website]. Master of Environmental Data Science, Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

Microsoft. (n.d.). Landsat Collection 2 Level-2. *Microsoft Planetary Computer*. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

U.S. Census Bureau. (2026). TIGER/Line shapefiles, 2026. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html