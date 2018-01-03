# Problem Description

We need to ingest ESRI Shapefiles into Cate Desktop so that geometries can be displayed and user can interact with them on the 3D globe.

While the Cate WebAPI can easily read and process shape files through *geopandas* and/or *fiona*, the challenge is to efficiently stream also very large Shapefiles into the display components of Cate Desktop. Note that e.g. the Glaciers CCI products contain ~80 MB of binary geometry coordinates.

The following facts have a major impact on the streaming and display performance and need to be addressed either in the back-end or front-end:

* geometry data must be converted from binary Shapefile format into memory representation used by some Python library (e.g. geopandas, shapely), from there to some textual representation which can be interpreted by JavaScript libraries (e.g. GeoJSON, GML, KML, CZML), and finally into memory representation used by some JavaScript library (e.g. Cesium, OpenLayers, D3).
* geometry data must be transformed from its source CRS to some target CRS used in the display. For example, source coordinates may be in UTM, but GeoJSON only supports EPSG-4326, and the display may be set to Polar Stereographic.
* geometry data should be loaded only for the visible portion of the Earth and only for an adequate level of detail, i.e. hide all details that are not perceivable at the display's current zoom level.

# Current solution

## Python back-end:

We've implemented a RESTful method in Cate's WebAPI which allows streaming GeoJSON from resources of type `fiona.Collection` at a given simplification level (`/res/geojson/<resource_name>/<zoom>`):

* Simplification is performed on source CRS coordinates using an own implementation of the [Visvalingam’s algorithm](https://bost.ocks.org/mike/simplify/) powered by `numba` JIT compilation. But it still uses the pure Python `heapq` implementation of a min-heap, which makes it slow. We remove *P* percent of the polygon points where *P* = `100 * (2**-zoom)`
* Transformation from the CRS used by the `fiona.Collection` object to EPSG-4326 as required by GeoJSON is done by `proj4` package.
* Streaming is done by a Tornado request handler implemented as an asynchronous "co-routine" (we still have issues here with concurrent invocations!). 

**Important note:** we'll use [Fiona](http://toblerity.org/fiona/) instead of [GeoPandas](http://geopandas.org/) because reading Shapefiles by means of a `fiona.Collection` is way faster (several 10x) than using a `pd.GeoDataFrame`. This means, Cate users must read Shapefiles using the `read_geo_data_collection()` operation rather than `read_geo_data_frame()`.

In the Python back-end geo-data resource is either represented 
* by the `gpd.GeoDataFrame`, the variable is represented by a `gpd.GeoSeries` or 
* by the `fiona.Collection`, the variable is represented by a property within each collection record, which are [GeoJSON Feature](https://tools.ietf.org/html/rfc7946#section-3.2) objects.

## JavaScript front-end:

Plan: Invoke that REST method for a given resource-variable pair if the resource's type is `fiona.Collection` or `gpd.GeoDataFrame`. Within a display, any polygons are then filled by the selected variable's value between a display min/max range using a given color bar (similar to raster data). 

State: We stream GeoJSON into 3D globe and 2D map using custom data sources for the respective Cesium and OpenLayers APIs and display polygons at a constant simplification level using the default style settings (no styling by color mapping implemented yet). Loading of GeoJSON stream is done in a separate [Web Worker](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers) process. 

The current (not really award-winning) solution for displaying large Shapefiles (or any large geo-data sources) is to shrink them beforehand using some external tool, e.g. the GDAL command-line tool `ogr2ogr`: 
    
    $ ogr2ogr output.shp input.shp -simplify 0.0001

There is still **a lot of work to be done** to let users efficiently work with vector layers in `cate-desktop`:

* Implement loading of GeoJSON data only for visible area and the required level of detail (this may be the hardest part!)
* Cancel a streaming process if no longer required (e.g. view closed, selected variable changed).
* Implement a mapping from the selected variable used for the current vector layer to some geometry style. Provide GUI for the mapping and the style settings (e.g. details section of LAYERS panel if vector layer is selected)
   * For polygon data there must be a mapping from the values of the selected variable to polygon fill colors
   * For point data there must be a mapping from the values of the selected variable to symbols of varying shape, icon, size, color.
* Implement the default style settings for geometry of a selected vector layer if no variables exist or no variable is selected. Provide GUI for the default style settings (e.g. details section of LAYERS panel if vector layer is selected and/or user preferences dialog)
   * For polygon data set the default stroke and fill
   * For line data set the default stroke
   * For point data set the default symbol
   * How a selected geometry shall appear
* We must allow users to interact with geometry, e.g. select a point or polygon, and then to use a selected geometry as an input for operations that accept geometry objects (`subset_spatial`, `tseries_point`, etc).  


# References and Resources

## OpenLayers 2D Map 

* http://openlayers.org/en/master/examples/geojson.html
* http://openlayersbook.github.io/ch11-creating-web-map-apps/example-03.html

## Cesium 3D Globe

* https://github.com/AnalyticalGraphicsInc/czml-writer/issues/3

## Related JS Technology

* [Oboe.js](http://oboejs.com/) + [D3.js](https://d3js.org/): http://bl.ocks.org/lightviz/8938240
* [Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
* [Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) and [WorkerGlobalScope](https://developer.mozilla.org/en-US/docs/Web/API/WorkerGlobalScope)
* Web Workers from Code URLs: https://gist.github.com/SunboX/5849664

## Related Python Technology

* [Fiona](http://toblerity.org/fiona/manual.html)
* http://stackoverflow.com/questions/20018684/tornado-streaming-http-response-as-asynchttpclient-receives-chunks

## Vector Tiles

* [Specification](https://www.mapbox.com/vector-tiles/specification/)
* [Implementations](https://github.com/mapbox/awesome-vector-tiles)

### Algorithms

* [Line Simplification #1](https://bost.ocks.org/mike/simplify/)
* [Line Simplification #2](https://www.jasondavies.com/simplify/)
* [Visvalingam-Whyatt](https://hydra.hull.ac.uk/resources/hull:8338)
* [Ramer–Douglas–Peucker](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm)

## GeoJSON

* [GeoJSON](https://en.wikipedia.org/wiki/GeoJSON)
* [Specification](http://geojson.org/)
