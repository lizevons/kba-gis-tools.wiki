## Processing IUCN range maps according to Key Biodiversity Area guidelines

Most of the species criteria for KBA identification requires the consideration of species' range. It is a parameter that can be used to estimate the percentage of a species' population within a site, and range data is required to determine whether a species is range-restricted (for consideration in criterion B2).

[KBA guidelines](https://portals.iucn.org/library/node/49979) also indicate that if a species has a range map documented on the [IUCN Red List of Species](https://www.iucnredlist.org/), this range map should be used for KBA identification. These range maps can be downloaded from the Red List website. See instructions in the [GIS tutorial provided with KBA training](https://www.keybiodiversityareas.org/working-with-kbas/proposing-updating/training).

However, IUCN range maps cannot be used 'as is' for KBA identification. According to the guidelines:

> With the exception of species listed as CR (PE) or CR (PEW), KBA Proposers should use the range map in the IUCN Red List assessment coded as follows:
>
> -   Presence = 1 (Extant) and 2 (Probably Extant);
>
> -   Origin = 1 (Native) and 2 (Reintroduced) and 6 (Assisted Colonisation); and
>
> -   any Season code (see below for migratory species).

In addition, range maps for migratory species should also be processed to produce separate maps for breeding and non-breeding ranges:

> Proposers should use the area of the range coded as follows for the **breeding range**:
>
> -   Presence = 1 (Extant) and 2 (Probably Extant)24;
>
> -   Origin = 1 (Native) and 2 (Reintroduced) and 6 (Assisted Colonisation); and
>
> -   Seasonality = 1 (Resident) and 2 (Breeding Season) and 5 (Seasonal Occurrence Uncertain).
>
> Proposers should use the area of the range coded as follows for the **non-breeding range**:
>
> -   Presence = 1 (Extant) and 2 (Probably Extant)25;
>
> -   Origin = 1 (Native) and 2 (Reintroduced) and 6 (Assisted Colonisation); and
>
> -   Seasonality = 1 (Resident) and 3 (Non-breeding Season) and 5 (Seasonal Occurrence Uncertain).

### kba_process_iucn_range_maps_seasonality.model3

This QGIS model uses polygon data downloaded from the IUCN Red List and processes it according to the specifications in the guidelines. When you open/run the model from your QGIS toolbox, you need to provide the following information:

![](imgs/range-map-input-parameters.PNG)

**IUCN Range maps**: specify the name of the shapefile you downloaded from the IUCN website. If it is loaded in your QGIS project, it should be available in the drop down list.

**Species ID**: indicate which field (column) in the attribute table contains the unique identifier for each species (it should be a numeric value).

**Species Scientific Name**: indicate which field (column) in the attribute table contains the species' scientific name.

#### Model assumptions

This model assumes that your input data contains the columns `PRESENCE`, `ORIGIN` and `SEASONAL`. If these are not present, or the data is stored under different headers, you will get an error.

#### Model output

The model output is a vector dataset with the applicable range map for each species in the input data. You will see the following columns in the output:

**sis_species_id**: This contains the data from the column indicated under **Species ID** in the input form, converted to integer. This makes joining the output data to other IUCN Red List files such as `assessments.csv` easier.

**scientific_name**: The species' scientific name as provided under **Species Scientific Name** in the input.

**season**: indicates whether the map is for the breeding range or non-breeding range for migratory species. For non-migratory species, season is indicated as resident. This data can be used to fill in the `season` field when you submit trigger data to the World Database of KBAs (WDKBA).

**global_range_size**: The size of the range map polygon in square kilometres. Area is calculated using the standard KBA projection (ESRI: 54034 World_Cylindrical_Equal_Area).

![](imgs/range-map-output.PNG)

#### Recommendation

Saving the output as a shapefile will truncate the column headers. If you save as geopackage this can be avoided.

## Using species occurrence records to identify distinct localities for the 'number of localities' population parameter

Not all species included in the IUCN Red List have range maps associated with their assessments. Sometimes, assessments do have occurrence records associated with them. Occurrence records are point data (defined by latitude and longitude) indicating points on a map where a species has been observed.

[![](imgs/abantis-bicolor-occurrences.PNG)](https://www.iucnredlist.org/species/161277582/168312437)

Occurrence records for the Bicoloured Paradise Skipper (*Abantis bicolor*) associated with the species' IUCN Red List assessment.

Occurrence records for species can also be obtained from sources such as [GBIF](https://www.gbif.org/), [iNaturalist](https://inaturalist.org/) or [eBird](https://ebird.org/home). Species occurrence databases often include multiple observations from the same locality, therefore counting the number of occurrence records cannot give a reliable estimate of the number of localities for a species. According to the KBA guidelines:

> Each locality should represent a discrete population, to the extent this can be inferred, given the degree of habitat fragmentation and what is known about the dispersal capabilities of the species. Records that clearly represent multiple replicates of the same population should be treated as a single locality.

This tool can spatially process occurrence records for multiple species to determine whether they represent discrete localities or not. It considers whether or not point occurrence records are within a specified distance of each other. All records that fall within this distance threshold are considered to be part of the same locality.

![](imgs/discrete-localities.png)

Occurrence records are buffered by the distance provided by the user. Where buffers overlap (pink circles in the picture above) records (orange dots) are considered to be part of the same locality. The buffer distance should be half the minimum distance beyond which occurrence records are considered to be part of the same locality.

### kba_determine_distinct_localities_from_occurrences.model3

This model can process point occurrence records from any source. It only requires that the attribute table contains a text field identifying the species (such as scientific name).

![](imgs/locality-processing-input.PNG)

**Discrete locality distance in meters**: Enter half the minimum distance (in meters) considered to define discrete localities for the species. Default is 2000 m.

**Occurrence records**: The spatial file with point occurrence records for species - it can contain only one or multiple species.

**CRS for output**: specify what spatial projection you want the output data to be in. Default is EPSG 4326.

**Species identifier**: The column in the occurence records dataset that identifies the species. Note that this has to be a text (string), such as scientific name.

#### Model assumptions

The model assumes that unsuitable records have been filtered out of the dataset, such as old observations where the species are unlikely to still be present (such as the Extinct records in the example above), as well as records with high uncertainty regarding the observation locality.

#### Model output

The model returns all the columns of the input dataset, with a new column **locality_id**.

![](imgs/locality-processing-output.PNG)

Occurrence records with the same locality ID are close enough together to be considered part of the same locality.
