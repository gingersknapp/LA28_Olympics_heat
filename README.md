# LA28 Olympics Urban Heat

![Images of the Los Angeles Memorial Coliseum and an Olympic-sized swimming venue overlaid with the LA28 logo](https://img.olympics.com/images/image/private/t_s_16_9_g_auto/t_s_w960/f_auto/primary/uvfius7wakehzvcqcvxq)
*LA28 Opening and Closing Ceremony Venues from [Olympics.com](https://www.olympics.com/ioc/news/la28-confirms-opening-and-closing-ceremony-venues-for-olympic-and-paralympic-games)*

Los Angeles will host the 2028 Summer Olympic and Paralympic Games (LA28) during peak summer heat, requiring the county and LA28 planners to consider heat mitigation for the safety of athletes, workers, and spectators. This repository houses an analysis that seeks to identify differences in urban heat near LA28 facilities relative to the general LA urban area. It will identify by how much heat around select Olympic facilities differs from the general urban area, and map their locations to provide initial recommendations for heat mitigation priorities.  

This analysis is based on the assignment [Final Project Task 2](https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/final-project.html#ref-wikipedia_la28_venues_2026): Urban heat around LA28 Olympic facilities for EDS-220 Working with Environmental Datasets for UCSB's Bren School of Environmental Science and Management, taught by [Carmen Galaz García](https://bren.ucsb.edu/people/carmen-galaz-garcia).

## Repository layout

| Path | Contents |
|------|----------|
|`README.md` | README for this repository| 
|`la28-olympic-heat.ipynb` | Analysis document of heat differences near LA28 Olympic facilities |
|`la28-olympic-heat.pdf` | Exportable analysis document|
|`.gitignore` | Untracked files |
|`LICENSE` | MIT Use License for contents of this repository|

## Data Access

- **Landsat Collection 2 Level-2 surface temperature:**  Hosted by the [Microsoft Planetary Computer (MPC)](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) STAC catalog, this dataset provides surface temperature measurements at a resolution of 30 meters, resampled from the satellite thermal sensor's resolution of 100 meters.  It is accessed and searched in the analysis code.
- **Los Angeles Urban Area:** Los Angeles Urban area polygons are obtained from the [Census Bureau's 2026 TIGER/Line shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html).  This analysis uses data from 2020, the most recent available year. 
- **LA28 Olympic Facilities:** A CSV file of approximate coordinates of the 19 permanent, on-land LA28 competition areas within the focal area obtained from the course data repository for [EDS-220 Working with Environmental Datasets](https://meds-eds-220.github.io/MEDS-eds-220-course/) for UCSB's [Bren School of Environmental Science and Management](https://bren.ucsb.edu/about). The list was generated from the [official LA28 venue list](https://la28.org/en/games-plan/venues.htm), including venues whose status has been cross-referenced with [statuses reported on Wikipedia](https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics).  It includes stadiums and arenas in the LA area, but excludes temporary venues, water venues, and venues for LA28 outside the LA area.

## References

- U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2.
- U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. 
- LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Nov. 24, 2026]
- Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Nov. 24, 2026]
- International Olympic Committee, "LA28 confirms Opening and Closing Ceremonty venues for Olympic and Paralympic Games" International Olympic Committee. 2025. Available: https://www.olympics.com/ioc/news/la28-confirms-opening-and-closing-ceremony-venues-for-olympic-and-paralympic-games

## Authors

The assignment and LA28 Olympic Facilities dataset were developed by [Carmen Galaz García](https://github.com/carmengg).

The included code and markdown documents were created by Olivia Knapp.


## License

The code in this repository is licensed under the [MIT License](LICENSE).

