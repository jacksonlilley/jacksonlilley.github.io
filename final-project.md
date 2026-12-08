# Ocean Warming and Whale Shark Distribution in the Coral Sea

## Introduction

Climate change is affecting ocean temperatures around the world, which can influence where marine animals live and migrate. As ocean temperatures increase, some species may move to different areas to find suitable conditions and food. Understanding these changes is important for protecting marine ecosystems.

Whale sharks (Rhincodon typus) are the largest living fish and are commonly found in warm tropical and subtropical waters. They are filter feeders that mainly eat plankton and other small organisms. Whale sharks can travel long distances, and their movements are influenced by environmental conditions such as water temperature and food availability.

The Coral Sea, located northeast of Australia, provides habitat for whale sharks and many other marine species. Changes in sea surface temperature could affect where whale sharks are observed in this region. However, whale shark movements are also influenced by other environmental factors.

For this project, I used sea surface temperature data from NOAA and whale shark observation records from the Ocean Biodiversity Information System (OBIS). I compared changes in ocean temperature with whale shark observations across the Coral Sea.

Research Question: How are changes in sea surface temperature associated with whale shark distribution in the Coral Sea?


## Data and Methods

### Whale Shark Observation Data

I collected whale shark observation data from the Ocean Biodiversity Information System (OBIS). The dataset, "Sightings and tracking of Whale Sharks in the Coral Sea," contained 2,391 records. The observations with usable dates covered 2018 through 2024.

I loaded the data into Python using Pandas and used GeoPandas to turn the latitude and longitude coordinates into geographic points. I also converted the observation dates into years so I could compare whale shark locations over time.

I created interactive maps using hvPlot and Panel to show where whale sharks were observed each year. OpenStreetMap was used as the background map.

### Sea Surface Temperature Data

I downloaded sea surface temperature data from the National Oceanic and Atmospheric Administration (NOAA). I used NOAA's Optimum Interpolation Sea Surface Temperature (OISST) dataset, which provides temperature measurements on a 0.25-degree grid.

My study area covered the Coral Sea and surrounding waters between 142°E and 162°E longitude and 29°S and 5°S latitude. I used monthly temperature data from January 2007 through December 2024.

I opened the NetCDF temperature file using xarray in Python. I calculated the average temperature across the study area for each month and then calculated annual averages. This allowed me to compare ocean temperatures between 2007 and 2024.

### Comparing Temperature and Whale Shark Observations

To compare the two datasets, I created a line graph showing annual sea surface temperatures from 2007 through 2024. I also mapped whale shark observations for individual years between 2018 and 2024.

Finally, I combined the annual sea surface temperature maps with the whale shark observation points. This allowed me to visually compare where whale sharks were recorded and the surrounding ocean temperatures.


## Results

### Changes in Sea Surface Temperature

The average annual sea surface temperature in my Coral Sea study area increased between 2007 and 2024. In 2007, the average temperature was 26.87°C, compared to 27.54°C in 2024. This was an increase of 0.67°C (1.21°F).

Although temperatures changed from year to year, the results showed that ocean temperatures were higher at the end of the study period.

<img src="https://raw.githubusercontent.com/jacksonlilley/jacksonlilley.github.io/main/temperature_line_graph.png" width="850" alt="Average Annual Sea Surface Temperature">

*Figure 1. Average annual sea surface temperature in the Coral Sea study area from 2007 to 2024.*

<iframe src="sea_surface_temperature.html"
        width="100%"
        height="650"
        style="border:none;">
</iframe>

*Figure 2. Map showing annual sea surface temperatures in the Coral Sea study area from 2007 to 2024. 

### Whale Shark Observations

The whale shark observation records showed differences in the number and location of observations between 2018 and 2024.

In 2018, there were 86 recorded observations, compared to 645 in 2024. The maps showed that whale shark observations were concentrated around northeastern Australia, although some records were located farther offshore.

The increase in observation records did not necessarily mean that the whale shark population increased. Differences in tracking and reporting efforts could have affected the number of observations.

<iframe src="whale_shark_observations.html"
        width="100%"
        height="650"
        style="border:none;">
</iframe>

*Figure 2. Whale shark observation locations between 2018 and 2024 using OBIS records.*

### Sea Surface Temperature and Whale Shark Distribution

I combined the annual sea surface temperature maps with whale shark observation locations to compare the two datasets.

The temperature maps showed warmer waters toward the northern part of the study area and cooler waters farther south. Whale shark observations were found across different temperature conditions, with many records concentrated near northeastern Australia.

Although the observation locations varied between years, there was no clear or consistent directional shift that could be directly linked to increasing sea surface temperatures.

<iframe src="whale_shark_temperature_map.html"
        width="100%"
        height="700"
        style="border:none;">
</iframe>

*Figure 3. Annual sea surface temperature and whale shark observations in the Coral Sea.*


## Discussion and Interpretation

### Ocean Warming and Whale Shark Distribution

The results of this project showed that average sea surface temperature in the Coral Sea study area increased by 0.67°C between 2007 and 2024. Although temperatures changed from year to year, the ocean was warmer in 2024 than it was in 2007. This could affect the environmental conditions that whale sharks experience in the region.

Previous research has shown that water temperature is an important factor influencing whale shark movement. Arrowsmith et al. (2021) found that whale shark movements were related to water temperature, showing that changes in ocean conditions could influence where these animals travel. Womersley et al. (2024) also predicted that climate change could shift suitable whale shark habitats around the world.

My results showed differences in whale shark observation locations between 2018 and 2024. However, the maps did not show a consistent movement toward warmer or cooler waters aside from a few outliers. This means that while ocean temperatures increased, my maps did not provide enough evidence to determine whether temperature changes directly influenced whale shark migration.

### Other Factors Affecting Whale Shark Movement

Sea surface temperature is not the only factor that influences whale shark distribution. Whale sharks travel long distances to find suitable feeding areas, and their movements can depend on food availability and other environmental conditions.

D'Antonio et al. (2024) examined whale shark movements in relation to environmental conditions near a coral reef. Their research showed that whale shark movement patterns were connected to the surrounding marine environment.

Miller et al. (2025) also documented whale shark aggregation in the Coral Sea, showing the importance of this region as whale shark habitat. These studies suggest that factors such as feeding opportunities and local habitat conditions may help explain why whale sharks were observed in different locations throughout my study period.

### Limitations

One limitation of this project was the difference in the number of whale shark observations between years. For example, there were 86 observations in 2018 compared to 645 in 2024. This does not necessarily mean that the whale shark population increased because some years may have had more tracking or reporting activity.

Another limitation was that some observations came from repeated tracking records. This means multiple locations could represent the same whale shark rather than different individuals.

I also used annual average sea surface temperatures instead of the exact ocean temperatures when each whale shark was observed. Because whale sharks can move throughout the year, monthly or seasonal temperature data might provide a better understanding of their movements.

Finally, my analysis focused mainly on temperature and observation locations. It did not directly examine other environmental factors such as plankton availability or ocean currents, which could also influence whale shark distribution.

### Future Research

Future research could compare monthly sea surface temperatures with seasonal whale shark observations. This would make it easier to identify whether whale sharks were observed in different locations during warmer or cooler periods.

It would also be useful to include information about plankton availability and ocean currents. Comparing these factors could help explain changes in whale shark distribution and provide a better understanding of how climate change might affect their habitat.


## Conclusion

This project looked at how changes in sea surface temperature were related to whale shark distribution in the Coral Sea. The results showed that average sea surface temperature increased by 0.67°C between 2007 and 2024. Whale shark observation locations also varied between 2018 and 2024, but there was no clear pattern showing that whale sharks consistently moved toward warmer or cooler waters.

Although previous research has shown that temperature can influence whale shark movement, my results did not establish a direct relationship between ocean warming and whale shark migration. Other factors, including food availability and differences in observation effort, could have influenced the patterns.

Overall, this project showed how Python and geographic data can be used to study changes in marine environments. More detailed seasonal data would be useful for better understanding how whale sharks respond to changing ocean conditions.


## References

Arrowsmith, L. M., Sequeira, A. M. M., Pattiaratchi, C. B., & Meekan, M. G. (2021). Water temperature is a key driver of horizontal and vertical movements of an ocean giant, the whale shark (*Rhincodon typus*). *Marine Ecology Progress Series, 679*, 101–114. https://doi.org/10.3354/meps13899

Womersley, F. C., et al. (2024). Climate-driven global redistribution of an ocean giant predicts increased threat from shipping. *Nature Climate Change, 14*, 1282–1291. https://doi.org/10.1038/s41558-024-02129-5

D'Antonio, B., et al. (2024). Links between the three-dimensional movements of whale sharks (*Rhincodon typus*) and the bio-physical environment off a coral reef. *Movement Ecology, 12*, Article 10. https://doi.org/10.1186/s40462-024-00452-2

Miller, I. B., et al. (2025). The needle in the haystack: Uncovering the first whale shark (*Rhincodon typus*) aggregation in the Coral Sea. *Ecology and Evolution, 15*(6), e71552. https://doi.org/10.1002/ece3.71552


### Data Sources

Ocean Biodiversity Information System (OBIS). Sightings and tracking of Whale Sharks in the Coral Sea (2007–2024). https://obis.org/dataset/538763eb-b436-414b-b353-df94b40187a1

NOAA National Centers for Environmental Information. Optimum Interpolation Sea Surface Temperature (OISST), Version 2.1. https://www.ncei.noaa.gov/products/optimum-interpolation-sst



