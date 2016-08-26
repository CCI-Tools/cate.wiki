This wiki page deals with different thoughts with respect to re-gridding of one dataset onto the grid of another. This necessarily touches many topics. The keywords are: resampling, upsampling, downsampling, interpolation, smoothing, aggregation, grids, data representations.

## Re-gridding by interpolation (basemap.interp)

One way to achieve re-gridding is by *simply* interpolating values of the *slave* dataset unto the grid of the *master* dataset. interp utiliy from the basemap package can be used to achieve this:

[EarthPy Basemap Re-gridding](http://earthpy.org/interpolation_between_grids_with_basemap.html)

[Matplotlib basemap interp documentation](http://matplotlib.org/basemap/api/basemap_api.html#mpl_toolkits.basemap.interp)

[Basemap Tutorial on Interp](http://basemaptutorial.readthedocs.io/en/latest/utilities.html#interp)

Basemap interp takes a 2D data point array, with accompanying x and y input grid vectors defining respectively x and y coordinates of the data set, along with two 2D meshgrids that define the new target grid onto which the provided data set should be interpolated to.

This shows nicely what meshgrids are and how they define coordinates:
![Meshgrid](http://www.python-course.eu/images/creating_a_meshgrid.png)

## Grid registration
[NOAA](https://www.ngdc.noaa.gov/mgg/global/gridregistration.html)

![Grid registration](https://www.ngdc.noaa.gov/mgg/image/gridregistrationfigure1.gif)