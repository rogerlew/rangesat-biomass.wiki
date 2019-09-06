# rangesat-biomass API Documentation

The rangesat-biomass API provides a backend for querying:
* site-specific biomass estimates
* geographic information (e.g. centroid, area) for sites (ranches, pastures)
* Landsat scene information
* cropped rasters of Landsat layers and biomass estimates
* GRIDMET daily time series of climate variables
* pasture level histogram counts/bins of biomass, NDVI, NBR, and NBR2



## location routes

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

**Get Parameters**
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

**Get Parameters**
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

## raster

## pasturestats

## gridmet

## histogram