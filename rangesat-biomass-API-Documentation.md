# rangesat-biomass API Documentation

The rangesat-biomass API provides a backend for querying:
* site-specific biomass estimates
* geographic information (e.g. centroid, area) for sites (ranches, pastures)
* Landsat scene information
* cropped rasters of Landsat layers and biomass estimates
* GRIDMET daily time series of climate variables
* pasture level histogram counts/bins of biomass, NDVI, NBR, and NBR2



## location

The API has a spatial hierarchy for site locations (e.g. The Zumwalt Prairie), ranches (e.g. The Nature Conservancy), and pastures. Locations are comprised of one or more ranches, ranches are comprised of one or more sites.

### `location`

https://rangesat.nkn.uidaho.edu/api/location

Provides a list of locations available in the database.


### `location/<location>`

https://rangesat.nkn.uidaho.edu/api/location/Zumwalt/

Provides data for a particular location.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**Returns**
<dl>
  <dt>area_ha</dt>
  <dd>The area of the location in hectares</dd>

  <dt>bbox</dt>
  <dd>Bounding box of the location as (left, top, right, bottom)</dd>

  <dt>location</dt>
  <dd>Location name</dd>

  <dt>models</dt>
  <dd>Biomass models and the coefficients for each satellite</dd>

  <dt>ranches</dt>
  <dd>a list of ranches within the location</dd>
</dl>

### `location/<location>/<ranch>`

https://rangesat.nkn.uidaho.edu/api/location/Zumwalt/TNC

Provides data for a particular location.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Non-case-sensitive name of the ranch, replace spaces with _</dd>
</dl>

**Returns**
<dl>
  <dt>area_ha</dt>
  <dd>The area of the location in hectares</dd>

  <dt>bbox</dt>
  <dd>Bounding box of the location as (left, top, right, bottom)</dd>

  <dt>location</dt>
  <dd>Location name</dd>

  <dt>models</dt>
  <dd>Biomass models and the coefficients for each satellite</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>pastures</dt>
  <dd>A list of pastures contained within the ranch</dd>
</dl>

### `location/<location>/<ranch>/<pasture>`

https://rangesat.nkn.uidaho.edu/api/location/Zumwalt/TNC/Big_East

Provides data for a particular location.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Non-case-sensitive name of the ranch, replace spaces with _</dd>

  <dt>pasture</dt>
  <dd>Non-case-sensitive name of the pasture, replace spaces with _</dd>
</dl>

**Returns**
<dl>
  <dt>area_ha</dt>
  <dd>The area of the location in hectares</dd>

  <dt>centroid</dt>
  <dd>Longitude and Latitude of the pasture's centroid</dd>

  <dt>location</dt>
  <dd>Location name</dd>

  <dt>models</dt>
  <dd>Biomass models and the coefficients for each satellite</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>pasture</dt>
  <dd>Pasture name</dd>
</dl>

## geojson

### `geojson/<location>/`

https://rangesat.nkn.uidaho.edu/api/geojson/Zumwalt/

Provides data for a particular location.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**Returns**

GeoJSON in Geographic Coordinate System EPSG:4326

### `geojson/<location>/<ranch>`

https://rangesat.nkn.uidaho.edu/api/geojson/Zumwalt/TNC

Provides data for a particular location.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Non-case-sensitive name of the ranch, replace spaces with _</dd>
</dl>

**Returns**

GeoJSON in Geographic Coordinate System EPSG:4326

### `geojson/<location>/<ranch>/<pasture>`

https://rangesat.nkn.uidaho.edu/api/geojson/Zumwalt/TNC/Big_East

Provides data for a particular location.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Non-case-sensitive name of the ranch, replace spaces with _</dd>

  <dt>pasture</dt>
  <dd>Non-case-sensitive name of the pasture, replace spaces with _</dd>
</dl>

**Returns**

GeoJSON in Geographic Coordinate System EPSG:4326

## scenemeta

The scenemeta routes provide querying functionality for identifying Landsat scenes associated with a location and for obtaining metadata for particular scenes. Each Landsat scene has a "product_id" that uniquely distinguishes it. 


### `scenemeta/<location>`

https://rangesat.nkn.uidaho.edu/api/scenemeta/Zumwalt/

Provides data for a particular location.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**Returns**

List of product_ids associated with the location


### `scenemeta/<location>?filter=latest`

https://rangesat.nkn.uidaho.edu/api/scenemeta/Zumwalt/?filter=latest

Obtain the chronologically most recent scene

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**Returns**

product_id of most recent scene


### `scenemeta/<location>?filter=intra-year&year=<year>&start_date=<start_date>&end_date=<end_date>`

https://rangesat.nkn.uidaho.edu/api/scenemeta/Zumwalt/?filter=intra-year?year=2017&start_date=5-1&end_date=8-31

Filter scenes within the range of a specified year.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**GET Parameters**
<dl>
  <dt>year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>start_date</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>end_date</dt>
  <dd>Formatted as 'month-day'</dd>
</dl>

**Returns**

product_ids of scenes in the year specified by year between the dates specified by start_date and end_date


### `scenemeta/<location>?filter=inter-year&start_year=<start_year>&end_year=<end_year>&start_date=<start_date>&end_date=<end_date>`

https://rangesat.nkn.uidaho.edu/api/scenemeta/Zumwalt/?filter=inter-year?start_year=2016&end_year=2018

https://rangesat.nkn.uidaho.edu/api/scenemeta/Zumwalt/?filter=inter-year?start_year=2016&end_year=2018&start_date=5-1&end_date=8-31

Filter scenes within the range of a specified year.

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**GET Parameters**
<dl>
  <dt>start_year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>end_year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>start_date (optional)</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>end_date (optional)</dt>
  <dd>Formatted as 'month-day'</dd>
</dl>

**Returns**

product_ids of scenes between start_year and end_year between the dates specified by start_date and end_date for each year.

### `scenemeta/<location>/<product_id>`

https://rangesat.nkn.uidaho.edu/api/scenemeta/Zumwalt/LE07_L1TP_043028_20090422_20160917_01_T1

Returns meta data for the Landsat scene

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
  <dt>product_id</dt>
  <dd>product_id for the Landsat Scene</dd>
</dl>

**Returns**
<dl>
  <dt>acquisition_date</dt>
  <dd>Date the satellite captured the area</dd>
  <dt>bounds</dt>
  <dd>UTM bounding box ordered as left, top, right, bottom</dd>
  <dt>product_id</dt>
  <dd>The product id of the scene</dd>
  <dt>satellite</dt>
  <dd>Landsat satellite number</dd>
  <dt>wrs</dt>
  <dd>The row and path of the scene</dd>
</dl>

## raster

### `raster/<location>/<product_id>/<product>?ranches=<ranches:optional>`

https://rangesat.nkn.uidaho.edu/api/raster/Zumwalt/LE07_L1TP_043028_20090422_20160917_01_T1/biomass

https://rangesat.nkn.uidaho.edu/api/raster/Zumwalt/LC08_L1TP_043028_20180728_20180813_01_T1/biomass/?ranches=[%276_Ranch%27,%27Krebs%27]

Returns meta data for the Landsat scene

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
  <dt>product_id</dt>
  <dd>product_id for the Landsat Scene</dd>
  <dt>product</dt>
  <dd>The requested layer {ndvi, nbr, nbr2, biomass, fall_vi, summer_vi}</dd>
</dl>

**GET Parameters**
<dl>
  <dt>ranches</dt>
  <dd>list of ranches to mask the raster</dd>
</dl>
**Returns**

GeoTiff of the requested product in EPSG:4326


## pasturestats

The biomass model calculates biomass estimates for each pasture for every scene. These routes provide querying of these pasture level statistics.

### `pasturestats/<location>`

https://rangesat.nkn.uidaho.edu/api/pasturestats/Zumwalt/

Returns pasture statistics for all the ranches and pastures in the location for all the available scenes.
__**Warning**: This could be a substantial amount of data (e.g. > 20 MB).__
**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>


**Returns**

A list of records is returned. Each record contains the following attributes:

<dl>
  <dt>acquisition_date</dt>
  <dd>Date the satellite captured the area</dd>

  <dt>aerosol_px</dt>
  <dd>The number of pixels with aerosol coverage (clouds)</dd>

  <dt>biomass_10pct_gpm</dt>
  <dd>10th percentile grams per meter for the distribution of pixels within the pasture</dd>

  <dt>biomass_75pct_gpm</dt>
  <dd>75th percentile grams per meter for the distribution of pixels within the pasture</dd>

  <dt>biomass_90pct_gpm</dt>
  <dd>90th percentile grams per meter for the distribution of pixels within the pasture</dd>

  <dt>biomass_ci90_gpm</dt>
  <dd>90% confidence interval for the mean estimate</dd>

  <dt>biomass_mean_gpm</dt>
  <dd>Mean grams per meter across pixels within the pasture</dd>

  <dt>biomass_sd_gpm</dt>
  <dd>Standard deviation grams per meter across pixels within the pasture</dd>

  <dt>biomass_total_kg</dt>
  <dd>Estimated biomass in kg within the pasture</dd>

  <dt>coverage</dt>
  <dd>Fraction of valid pixels within the pasture</dd>

  <dt>fall_vi_mean_gpm</dt>
  <dd>Fall model estimated biomass in kg within the pasture</dd>

  <dt>fraction_summer</dt>
  <dd>percentage of the scene where the summer model is used to calculate the biomass estimate</dd>

  <dt>nbr_10pct_gpm</dt>
  <dd>10th percentile nbr for the distribution of pixels within the pasture</dd>

  <dt>nbr_75pct_gpm</dt>
  <dd>75th percentile nbr for the distribution of pixels within the pasture</dd>

  <dt>nbr_90pct_gpm</dt>
  <dd>90th percentile nbr for the distribution of pixels within the pasture</dd>

  <dt>nbr_ci90_gpm</dt>
  <dd>90% confidence interval for the mean estimate</dd>

  <dt>nbr_mean_gpm</dt>
  <dd>Mean nbr across pixels within the pasture</dd>

  <dt>nbr_sd_gpm</dt>
  <dd>Standard deviation nbr across pixels within the pasture</dd>

  <dt>nbr_10pct_gpm</dt>
  <dd>10th percentile nbr for the distribution of pixels within the pasture</dd>

  <dt>nbr_75pct_gpm</dt>
  <dd>75th percentile nbr for the distribution of pixels within the pasture</dd>

  <dt>nbr_90pct_gpm</dt>
  <dd>90th percentile nbr for the distribution of pixels within the pasture</dd>

  <dt>nbr_ci90_gpm</dt>
  <dd>90% confidence interval for the mean estimate</dd>

  <dt>nbr_mean_gpm</dt>
  <dd>Mean nbr across pixels within the pasture</dd>

  <dt>nbr_sd_gpm</dt>
  <dd>Standard deviation nbr across pixels within the pasture</dd>

  <dt>nbr2_10pct_gpm</dt>
  <dd>10th percentile nbr2 for the distribution of pixels within the pasture</dd>

  <dt>nbr2_75pct_gpm</dt>
  <dd>75th percentile nbr2 for the distribution of pixels within the pasture</dd>

  <dt>nbr2_90pct_gpm</dt>
  <dd>90th percentile nbr2 for the distribution of pixels within the pasture</dd>

  <dt>nbr2_ci90_gpm</dt>
  <dd>90% confidence interval for the mean estimate</dd>

  <dt>nbr2_mean_gpm</dt>
  <dd>Mean nbr2 across pixels within the pasture</dd>

  <dt>nbr2_sd_gpm</dt>
  <dd>Standard deviation nbr2 across pixels within the pasture</dd>

  <dt>key</dt>
  <dd>key from the shape file used to distinguish the pasture</dd>

  <dt>pasture</dt>
  <dd>Pasture name</dd>

  <dt>product_id</dt>
  <dd>product_id of the scene</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>satellite</dt>
  <dd>Landsat satellite (e.g. 5,7,8)</dd>

  <dt>snow_px</dt>
  <dd>Number of pixels where snow is present</dd>

  <dt>summer_vi_mean_gpm</dt>
  <dd>Summer model estimated biomass in kg within the pasture</dd>

  <dt>total_px</dt>
  <dd>total number of pixels within the pasture</dd>

  <dt>valid_px</dt>
  <dd>Valid number of pixels within the pasture</dd>

  <dt>water_px</dt>
  <dd>Number of water pixels in the pasture</dd>
</dl>


### `/pasturestats/single-year/<location>/?ranch=<ranch:optional>&pasture=<pasture:optional>&year=<year>&start_date=<start_date>&end_date=<end_date>`

https://rangesat.nkn.uidaho.edu/api/pasturestats/single-year/Zumwalt/?year=2017&start_date=4-1&end_date=7-31

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**GET Parameters**
<dl>
  <dt>ranch (optional)</dt>
  <dd>select a pastures by ranch</dd>
  <dt>pasture (optional)</dt>
  <dd>select a pastures by name</dd>
  <dt>year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>start_date</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>end_date</dt>
  <dd>Formatted as 'month-day'</dd>
</dl>

**Returns**

A list of records is returned in chronological order. The records are described in `/pasturestats/<location>/`

### `/pasturestats/intra-year/<location>/?ranch=<ranch:optional>&pasture=<pasture:optional>&year=<year>&start_date=<start_date>&end_date=<end_date>`

https://rangesat.nkn.uidaho.edu/api/pasturestats/intra-year/Zumwalt/?year=2017&start_date=4-1&end_date=7-31

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**GET Parameters**
<dl>
  <dt>ranch (optional)</dt>
  <dd>select a pastures by ranch</dd>
  <dt>pasture (optional)</dt>
  <dd>select a pastures by name</dd>
  <dt>year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>start_date</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>end_date</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>agg_func</dt>
  <dd>Aggregator function to apply to the pasturestats for each pasture. Valid aggregators are:
  'mean', 'median', 'sum', 'count', 'max', 'min', 'std'</dd>
</dl>

**Returns**

A list of records is returned. The records are described in `/pasturestats/<location>/`


### `/pasturestats/inter-year/<location>/?ranch=<ranch:optional>&pasture=<pasture:optional>&start_year=<start_year>&end_year=<end_year>&start_date=<start_date>&end_date=<end_date>`

Applies the aggregation across scenes across multiple years.

https://rangesat.nkn.uidaho.edu/api/pasturestats/inter-year/Zumwalt/?start_year=2017&end_year=2019&start_date=4-1&end_date=7-31

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**GET Parameters**
<dl>
  <dt>ranch (optional)</dt>
  <dd>select a pastures by ranch</dd>
  <dt>pasture (optional)</dt>
  <dd>select a pastures by name</dd>
  <dt>start_year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>end_year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>start_date</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>end_date</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>agg_func</dt>
  <dd>Aggregator function to apply to the pasturestats for each pasture. Valid aggregators are:
  'mean', 'median', 'sum', 'count', 'max', 'min', 'std'</dd>
</dl>

**Returns**

A list of records is returned. The records are described in `/pasturestats/<location>/`


### `/pasturestats/multi-year/<location>/?ranch=<ranch:optional>&pasture=<pasture:optional>&start_year=<start_year>&end_year=<end_year>&start_date=<start_date>&end_date=<end_date>`

Applies the aggregation for every year between start_year and end_year.

https://rangesat.nkn.uidaho.edu/api/pasturestats/multi-year/Zumwalt/?start_year=2017&end_year=2018&start_date=4-1&end_date=7-31

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>
</dl>

**GET Parameters**
<dl>
  <dt>ranch (optional)</dt>
  <dd>select a pastures by ranch</dd>
  <dt>pasture (optional)</dt>
  <dd>select a pastures by name</dd>
  <dt>start_year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>end_year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>
  <dt>start_date</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>end_date</dt>
  <dd>Formatted as 'month-day'</dd>
  <dt>agg_func</dt>
  <dd>Aggregator function to apply to the pasturestats for each pasture. Valid aggregators are:
  'mean', 'median', 'sum', 'count', 'max', 'min', 'std'</dd>
</dl>

**Returns**

A list of records is returned. The records are described in `/pasturestats/<location>/`


## gridmet

GRIDMET has daily meteorological data from 1979 to present. The GRIDMET products are preprocessed to provide quick access to daily time series on a yearly basis by pasture.


### `/gridmet/single-year/<location>/<ranch>/<pasture>?year=<year:optional>`

Returns daily time series of gridmet variables for a single calendar year

https://rangesat.nkn.uidaho.edu/api/gridmet/single-year/Zumwalt/TNC/Big_East

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>pasture</dt>
  <dd>Pasture name</dd>
</dl>

**GET Parameters**
<dl>
  <dt>year (optional)</dt>
  <dd>Gregorian year (e.g. 2001), defaults to current year</dd>
</dl>

**Returns**

A JSON object the following variables is returned:

<dl>
  <dt>bi</dt>
  <dd>Burn Index</dd>

  <dt>dates</dt>
  <dd>formated as 'Year-Month-Day'</dd>

  <dt>pdsi</dt>
  <dd>Palmar's Drought Severity Index</dd>

  <dt>pet</dt>
  <dd>Potential Evapotranspiration</dd>

  <dt>pr</dt>
  <dd>Precipitation</dd>

  <dt>srad</dt>
  <dd>Surface Downwelling Shortwave Flux in Air</dd>

  <dt>tmmn</dt>
  <dd>Air Temperature Minimum</dd>

  <dt>tmmx</dt>
  <dd>Air Temperature Maximum</dd>
</dl>


### `/gridmet/multi-year/<location>/<ranch>/<pasture>?start_year=<start_year:optional>&end_year=<end_year:optional>`

Returns daily time series of gridmet variables from start_year and end_year (inclusive)

https://rangesat.nkn.uidaho.edu/api/gridmet/multi-year/Zumwalt/TNC/Big_East

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>pasture</dt>
  <dd>Pasture name</dd>
</dl>

**GET Parameters**
<dl>
  <dt>start_year (optional)</dt>
  <dd>Gregorian year (e.g. 2001), defaults to 1979</dd>
  <dt>end_year (optional)</dt>
  <dd>Gregorian year (e.g. 2001), defaults to current year</dd>
</dl>

**Returns**

A JSON object with year keys and objects containing GRIDMET daily time series is returned. Each year contains the object previously described in the gridmet/single-year route.


### `/gridmet/multi-year/<location>/<ranch>/<pasture>?start_year=<start_year:optional>&end_year=<end_year:optional>`

Calculates and returns the annual progression (mean, 90% confidence interval, standard deviation) from start_yar to end_year 

https://rangesat.nkn.uidaho.edu/api/gridmet/multi-year/Zumwalt/TNC/Big_East

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>pasture</dt>
  <dd>Pasture name</dd>
</dl>

**GET Parameters**
<dl>
  <dt>start_year (optional)</dt>
  <dd>Gregorian year (e.g. 2001), defaults to 1979</dd>
  <dt>end_year (optional)</dt>
  <dd>Gregorian year (e.g. 2001), defaults to current year</dd>
</dl>

**Returns**

A JSON object the following variables is returned:

* bi_mean
* bi_ci90
* bi_std
* pdsi_mean
* pdsi_ci90
* pdsi_std
* pet_mean
* pet_ci90
* pet_std
* pr_mean
* pr_ci90
* pr_std
* srad_mean
* srad_ci90
* srad_std
* tmmn_mean
* tmmn_ci90
* tmmn_std
* tmmx_mean
* tmmx_ci90
* tmmx_std

## histogram

The histogram routes are intended to provide information regarding the distribution of the spatial variability within a pasture for a particular Landsat scene or aggregated over several scenes (e.g. spring months for a single year, spring months for a set of years.

### `histogram/single-scene/<location>/<ranch>/<pasture>`

https://rangesat.nkn.uidaho.edu/api/histogram/single-scene/Zumwalt/TNC/Big_East

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>pasture</dt>
  <dd>Pasture name</dd>
</dl>

**GET Parameters**
<dl>
  <dt>product_id (optional)</dt>
  <dd>product_id for the Landsat Scene, defaults to latest scene</dd>
  <dt>product (optional)</dt>
  <dd>The requested layer {ndvi, nbr, nbr2, biomass (default, fall_vi, summer_vi}</dd>
</dl>

**Returns**
<dl>
  <dt>bins</dt>
  <dd>array of histogram bins</dd>

  <dt>counts</dt>
  <dd>array of counts</dd>

  <dt>product</dt>
  <dd>Name of product</dd>

  <dt>product_id</dt>
  <dd>product_id of Landsat scene</dd>
</dl>

### `histogram/intra-year/<location>/<ranch>/<pasture>`

https://rangesat.nkn.uidaho.edu/api/histogram/intra-year/Zumwalt/TNC/Big_East?year=2017&start_date=5-1&end_date=8-31

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>pasture</dt>
  <dd>Pasture name</dd>
</dl>

**GET Parameters**
<dl>
  <dt>year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>

  <dt>start_date</dt>
  <dd>Formatted as 'month-day'</dd>

  <dt>end_date</dt>
  <dd>Formatted as 'month-day'</dd>

  <dt>product_id (optional)</dt>
  <dd>product_id for the Landsat Scene, defaults to latest scene</dd>

  <dt>product (optional)</dt>
  <dd>The requested layer {ndvi, nbr, nbr2, biomass (default, fall_vi, summer_vi}</dd>
</dl>

**Returns**
<dl>
  <dt>bins</dt>
  <dd>array of histogram bins</dd>

  <dt>counts</dt>
  <dd>array of counts</dd>

  <dt>product</dt>
  <dd>Name of product</dd>

  <dt>product_id</dt>
  <dd>product_id of Landsat scene</dd>
</dl>


### `histogram/inter-year/<location>/<ranch>/<pasture>`

https://rangesat.nkn.uidaho.edu/api/histogram/inter-year/Zumwalt/TNC/Big_East?start_year=2016&end_year=2018&start_date=5-1&end_date=8-31

**URL Parameters**
<dl>
  <dt>location</dt>
  <dd>Case-sensitive name of the location</dd>

  <dt>ranch</dt>
  <dd>Ranch name</dd>

  <dt>pasture</dt>
  <dd>Pasture name</dd>
</dl>

**GET Parameters**
<dl>
  <dt>start_year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>

  <dt>end_year</dt>
  <dd>Gregorian year (e.g. 2001)</dd>

  <dt>start_date</dt>
  <dd>Formatted as 'month-day'</dd>

  <dt>end_date</dt>
  <dd>Formatted as 'month-day'</dd>

  <dt>product_id (optional)</dt>
  <dd>product_id for the Landsat Scene, defaults to latest scene</dd>

  <dt>product (optional)</dt>
  <dd>The requested layer {ndvi, nbr, nbr2, biomass (default, fall_vi, summer_vi}</dd>
</dl>

**Returns**
<dl>
  <dt>bins</dt>
  <dd>array of histogram bins</dd>

  <dt>counts</dt>
  <dd>array of counts</dd>

  <dt>product</dt>
  <dd>Name of product</dd>

  <dt>product_id</dt>
  <dd>product_id of Landsat scene</dd>
</dl>