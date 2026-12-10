# Urban Heat Around LA28 Olympic Facilities

!Los Angeles Memorial Coliseum [Source: Locale Magazine](images/la_memorial_coliseum.jpg)
<p align="center">
  <a href="https://localemagazine.com/fun-facts-that-make-the-coliseum-usc-golden-home/">Source: Locale Magazine</a>
</p>


## About

This repository contains an analysis that was completed as part of EDS 220: Working with Environmental Datasets at the Bren School of Environmental Science & Management, UC Santa Barbara. It uses Landsat surface temperature data to calculate the average surface temperatures of the Los Angeles 2028 Summer Olympic and Paralympic Games facilities and compare them to the LA urban area's average.

It answers the following questions:

* How many degrees above or below the urban area’s average is each facility, on the same date?

* Which LA28 facilities sit in areas hotter or cooler than the Los Angeles urban area as a whole on a clear summer day, and by how much?

**Highlights**

* Search the Microsoft Planetary Computer STAC catalog for Landsat Collection 2 Level-2 scenes (`landsat-c2-l2`), filtering by percent cloud cover and checking which scenes cover all 19 Olympic facilities.

* Convert the `lwir11` surface temperature values to degrees Celsius using the scale factor and offset stored in the STAC metadata.

* Reproject vector data to the raster's UTM CRS so facility buffers can be created in meters.

* Calculate zonal statistics by clipping the raster to 500 m buffers with `.rio.clip()`, then calculate and compare the facilities' temperature differences to the urban area's average temperature.


## Repository Structure
```
la28-urban-heat
├── LICENSE
├── README.md
├── data
│   ├── la28-facilities.csv
│   └── tl_2026_us_uac20/
├── images
│   └── la_memorial_coliseum.jpg
└── la28-urban-heat.ipynb
```

## Data Information and Access

This analysis uses three datasets:

**LA28 facilities**

A CSV file with the 19 permanent, on-land LA28 competition facilities in the Los Angeles area, with their approximate coordinates. The list comes from the official LA28 venue list, cross-referenced with the venue statuses on Wikipedia. It includes stadiums and arenas (e.g. SoFi Stadium, Crypto.com Arena, the Rose Bowl, Dodger Stadium) and other permanent sites such as Riviera Country Club, Santa Anita Park and the Fairplex. It leaves out:

* temporary venues (e.g. Venice Beach, Sepulveda Basin), since Landsat can only see what is built today;

* water venues (e.g. the Port of Los Angeles, Long Beach Marine Stadium), since over water Landsat measures the water surface;

* venues outside the Los Angeles area (e.g. Trestles, Oklahoma City, and the football stadiums in other cities).

**The U.S. Census Bureau’s 2026 TIGER/Line shapefiles for LA urban areas**

The Census defines urban areas as densely developed territory, so the average temperature over this polygon represents the city people live in, without the mountains, desert or ocean that a county or city boundary would include. This is the reference area you will compare each facility to. The name for the LA area is Los Angeles–Long Beach–Anaheim, CA.

**Landsat Collection 2 Level-2 surface temperature**

Access the `landsat-c2-l2` collection from the Microsoft Planetary Computer STAC catalog. You will use the surface temperature asset (`lwir11`). Pixels are 30m, resampled from the thermal sensor’s native 100m resolution.

None of the datasets are held in this repository. The facilities data was provided by our instructor. The TIGER/Line shapefiles and the Landsat data from the Microsoft Planetary Computer STAC catalog can be accessed from the links in the References.

## Authors and Contributors

Author: [Karolina Sienko](https://github.com/karolinasienko)

Contributors: [Carmen Galaz García](https://github.com/carmengg), [Fatiq Nadeem](https://github.com/fatiqnadeem)


## References

Galaz García, C. (2025). *EDS 220: Working with environmental datasets* [Course website]. Master of Environmental Data Science, Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

LA28. (2026). Venues. https://la28.org/en/games-plan/venues.html

Locale Editors. (2025, October 4). *5 fun facts that make the Coliseum USC’s golden home (best paired with Modelo Oro)*. Locale Magazine. https://localemagazine.com/fun-facts-that-make-the-coliseum-usc-golden-home/

U.S. Census Bureau. (2026). *TIGER/Line shapefiles, 2026*. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html

U.S. Geological Survey. (2026). *Landsat Collection 2 Level-2*. Microsoft Planetary Computer. https://doi.org/10.5066/P9OGBGM6

Wikipedia contributors. (2024, October 31). *Venues of the 2028 Summer Olympics and Paralympics*. Wikipedia. https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics