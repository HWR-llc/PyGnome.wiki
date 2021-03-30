### Rasterer 
[conceptual explanation](#conceptual-explanation)


#### Documentation
For contoured oil thickness (kg/m<sup>2</sup>) output as an [ASCII raster](https://desktop.arcgis.com/en/arcmap/10.3/manage-data/raster-and-images/esri-ascii-raster-format.htm) we add a Rasterer:

    import gnome.scripting as gs
    
    model = gs.Model()
    rasterer = gs.Rasterer(mapfile="the_map_file",
                           output_dir="rasters",
                           centers = ras_centers,
                           epsg_out = 'epsg:26986',
                           diagnostic = True,
                           diagnostic_show = True,
                           diagnostic_extent = [[240000, 280000],[880000, 920000]],
                           output_start_time = "2013-03-12T16:00",
                           output_timestep = gs.hours(9))
     model.outputters += rasterer
 
 See `gnome.outputter.Rasterer` for some additional parameters than can be passed to the rasterer.
 ***

     class gnome.outputters.Rasterer(map_filename=None, output_dir='./', projection=None,
      land_polygons=None, epsg_out=None, epsg_in=None, model_domain=None, diagnostic=None, 
      diagnostic_show=None, diagnostic_extent=None, centers=None, cache=None, 
      output_timestep=None, output_zero_step=True, output_last_step=True,
      output_start_time=None, on=True, timestamp_attrib={}, **kwargs)

Base: `gnome.outputters.outputter.Outputter`
class that interpolates splot thickness, as calculated from Voronoi polygons, to grid for contouring as raster.
Parameters: 

 - **map_filename**=None (_str_) - name offile for basemap (BNA)
 - **output_dir**='./' (_str_) - directory to output rasters
 - **projection**=None () - kept from renderer for more GNOME-like implementation of epsg_in, epsg_out
 - **land_polygons**=None - ???
 - **epsg_out**=None (_str_) - [EPSG](https://spatialreference.org/ref/epsg/) coordinate system identifier in format 'epsg:4326',
 - **epsg_in**=None (_str_) - see epsg_out, note for GNOME results will be lat lon EPSG
 - **model_domain**=None (_shapely.geometry.polygon.Polygon_) - single polygon representing the water body
 - **diagnostic**=None (_boolean_) - T/F for saving Voronoi diagrams
 - **diagnostic_show**=None (_boolean_) - T/F for showing Voronoi diagrams during model run
 - **diagnostic_extent**=None (_2x2 array_) - predefined extent window for viewing Voronoi diagrams in format [[x<sub>1</sub>, x<sub>2</sub>],[y<sub>1</sub>, y<sub>2</sub>]]
 - **centers**=None (_list_) - dict that defines start/end times for use of centers in subdividing splots prior to generation of Voronoi polygons

The following args are passed to base class Outputter's init:

 - **cache**  – sets the cache object from which to read prop. The model will automatically set this param
 - **output_timestep**  (_timedelta object_) – default is None in which case everytime the write_output is called, output is written. If set, then output is written every output_timestep starting from model_start_time.
 - **output_zero_step**  (_boolean_) – default is True. If True then output for initial step (showing initial release conditions) is written regardless of output_timestep
 - **output_last_step**  (_boolean_) – default is True. If True then output for final step is written regardless of output_timestep

#### Methods/Functions
    prepare_for_model_run(self, *args, **kwargs)
prepares the rasterer for a model run.
Parameters passed to base class (use super): model_start_time, cache
Does not take any other input arguments; however, to keep the interface the same for all outputters, define ``**kwargs`` and pass into the base class
        
 generates model_domain

     post_model_run(self)
any post-processing of rasters after run is complete.

Nothing included in method at this time.

    diagnostic_plot(self, vor_polys, step_num, **kwargs)
generates plot of Voronoi polygions for review.
vor_polys - Voronoi polygons returned from Voronoi (ScipPy.spatial)
step_num - GNOME model run step number for saving plot to file
kwargs:
 - point - to plot an individual point (i.e., highlight) by id from the Voronoi diagram, passed as integer/id
 - extent - to specify plot window extents, passed as numpy array [[x<sub>min</sub>, x<sub>max</sub>], [y<sub>min</sub>, y<sub>max</sub>]]

saves to .png and can display during model run.

    get_unit_vector(self, pt_1, pt_2)
Return unit vector along line defined by 2 points

    get_new_external_xy(self, point, origin_vert, act_region_index, vor_polys, first)
Addresses open polygons returned by Voronoi.
Determines open side of polygon and creates new closed polygon.
See conceptual explanation(internal link)

    get_thick(self, splots_xyms, **kwargs)

Determine thickness of oil in units of kg/m^2 based on mass of splots from GNOME and area of related Voronoi polygon.
Parameter is numpy structured array splots_xyms where structure is:
    'x' (x-coordinate), 'y' (y-coordinate), 'm' (mass), 's' (particle state) 

Returns numpy structured array of splots where structure is:
    'x' (x-coordinate), 'y' (y-coordinate), 'kg_m2' (thickness)
    
And optional return of Voronoi polygons if self.diagnostic equals True.

    reproj_points(self, xs, ys)
Converts list of lon, list of lat to epgs_out x,y pairs, 
required for Voronoi

    get_spillable(self)

Returns spillable area definition from self.land_polygons, throws error if spillable area not in self.land_polygons

    get_model_domain_geo_poly(self)

Convert polygons in self.land_polygons to a closed model domain (i.e., area of open water) polygon. Begins with spillable area, and trims spillable area based on other land boundaries included in self.land_polygons.

Returns shapely.geometry.polygon.Polygon instance

    get_xyms(self, timestep)

Extracts lon, lat, mass and state of splots from GNOME model result timestep.
Converts (lon, lat) for given self.epsg_out
 
Returns numpy structured array with structure:
'x' (x-coordinate), 'y' (y-coordinate), 'm' (mass), 's' (particle state) 

    get_centers(self, ts_datetime)
compares timestamp for current GNOME timestep to parameter for rasterer to determine whether a center or multiple centers have been specified for rasterer.

If no center is provided, only one Voronoi diagram is developed. If multiple centers are provided, multiple Voronoi diagrams developed based on sub-divided sets of splots.

Returns numpy array of centers in lon, lat

    subspill(self, splots_xyms, centers_xy)

divides splots into sub groups based on proximity to multiple (i.e., 
more than one center).

Returns list of numpy structured arrays of xymys (see get_xmys)

    create_raster_ascii(self, file_name, splots_xyth)
    save_2_asc(self, file_name, grid_thick, min_x, min_y, csize)

interpolates splot locations and thickness to two-dimensional grid using scipy.interpolate.griddata.

After interpolation, writes to ascii file format with save_2_asc

    write_output(self, step_num, islast_step=False)

generate ascii raster file, according to given parameters (e.g., spill centers).
:param step_num: the model step number you want rendered.
:type step_num: int
use super to call base class write_output method

Returns nothing
 ***
### Conceptual Explanation

PyGnome generates model time steps that consist of splots. Splots are Lagrangian particles that represent the oil spill. This approach is technically sound, but most lay-people visualize an oil spill as a continuous surface. The purpose of the rasterer outputter is to provide a visual presentation of PyGnome results that matches the expected appearance (and conceptual understanding) of an oil spill. 

#### Interpolation and Smoothing
*Method*
In order to create a continuous surface, the non-uniformly distributed estimates of oil thickness must be interpolated to a uniform grid. Rasterer determines the required dimensions of a rectangular grid that encompasses all splots and buffers those dimensions by 5%. Rasterer then subdivides the outer rectangle into equal sized cells that are 1% of the smaller dimension (i.e., length or width) of the rectangle. Rasterer estimates oil spill thickness in each cell based on the calculated oil spill thickness for each splot.  Rasterer uses [SciPy.interpolate.griddata](https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.interpolate.griddata.html) to complete the linear interpolation.

*Special Cases*
The rectangle that encompasses the oil spill can extend beyond the limits of the model domain. Interpolation may lead to estimated spill thicknesses greater than 0 beyond the limits of the model domain. Rasterer checks each cell in the grid and if the cell center is outside of the model domain, the interpolated spill thickness is set to 0. 

*Continuous Characteristic of Oil Spill*
Representing a spill as a surface requires the evaluation of a continuous characteristic (e.g., thickness), but there is only one continuous characteristic evaluated in GNOME: concentration. Concentration does not appear to be fully developed in PyGnome at this time. In place of concentration, Rasterer estimates oil spill thickness (as kg/m<sup>2</sup>) based on Voronoi diagrams and information about the ambient conditions (e.g., land boundaries) to create a surface representation of an oil spill. This functionality may not be useful in PyGnome, but it is discussed here first in the case that it can be useful in PyGnome in the future. The generation of a surface raster is explained after explaining the estimation of oil spill thickness.
#### Estimating Oil Thickness
Rasterer uses a [Voronoi diagram](https://en.wikipedia.org/wiki/Voronoi_diagram) to associate a surface area with each splot. Rasterer then uses the mass associated with the splot and the area of the Voronoi polygon to estimate oil thickness.
A Voronoi diagrams is a partitioning of a plane into regions based on distance to points in a specific subset of the plane. The use of a Voronoi diagram to evaluated splot density is an approach that was suggested by NOAA in the [Digital Distribution Standard for NOAA Trajectory Analysis Information](https://github.com/HWR-llc/GnomeVerter/blob/master/reference/GNOME_Analyst_Theory_1996.pdf) (see pages 13-14). The Voronoi diagram subdivides the region covered by the oil spill so that each splot has a polygon assigned to it. The polygons are relatively small where the splots are close together and relatively large where they are far apart.  Figure 1 shows an example time step from PyGnome with the Voronoi diagram shown in dark blue, the splots shown in light blue, and the model domain shown in green. Rasterer uses [SciPy.spatial.Voronoi](https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.spatial.Voronoi.html) to create the Voronoi diagram.

**Figure 1: Example Voronoi Diagram**

![Figure 01: Example Voronoi Diagram](https://yaozdw.dm.files.1drv.com/y4m7WZzMML3AdkLPVBNeigdm6VaqpK5dOMt9MGHk5bp2xqXpKpHeXz3Opy9ALpah5Z9yzJmgnaHR4pK9uznS4R5pGPY5QkfLw3y5MDbGB9sCW3ZEQsTmGvdxcc8lo5EuYEV1DgVdXVFrEtafDPekUWa2UJqg4VmTxN27KO6F-kUIDHw8JgojN2kqmU2vqXEDue4xvAOVmXp3YuMOq_79OQW7A?width=660&height=477&cropmode=none)

**Special Cases**
The typical condition of each Voronoi polygon is that it is a closed polygon that lies completely within the model domain. The normal condition is not guaranteed to exist for all Voronoi polygons. Non-normal conditions are likely to occur at the edges of the oil spill and at the edges of the model domain. 

*Open Polygons*
The polygons defined by SciPy come in two forms. The polygon can be closed (where the set of vertices that define the polygon create a closed region) or open (where the set of vertices that define the polygon are incomplete and do not create a closed region). Figure 1 shows open polygons with dashed lines. Open polygons in SciPy include the vertex index -1. Rasterer addresses open polygons based on the status of the splot for the polygon. 
 
*Open Polygon & Splot Active in Open Water*
If an open polygon is associated with a splot that is active in open water (note: status_code = 1 for active), then Rasterer assumes that this polygon/splot represents the edge of the oil spill. Rasterer sets the thickness for this splot equal to 0.

*Open Polygon & Splot Inactive on Shoreline*
If an open polygon is associated with a splot that is inactive or "beached" on the shoreline (note: status_code = 3 for beached), then the open polygon intersects the model domain boundary. This condition does represent the limit of the oil spill, but it is not appropriate to assume a spill thickness of 0 for the splot.  Rasterer uses information about the open polygon to add a new vertex to the polygon, creating a closed polygon. 
The new vertex lies along a line that intersects either the first or last node of the polyline (depending on whether the first and last vertices are within the model domain) and is perpendicular to a line that connects the current splot and an adjacent splot (in a neighboring polygon). The new vertex is placed a distance of 2 times the distance between the polyline vertex and the model boundary. Figure 2 and Figure 3 show visual demonstrations of the 2 cases that can occur.

Figure 02: Case 1 - polyline does not extend beyond model domain

![Figure 02: Case 1 polyine does not extend beyond model domain](https://yqohdw.dm.files.1drv.com/y4mkiwSmsRbDeprLqd1rzwmPEZsisyLPEnynoCCDq1anrOwroz3g_-aprD6vhq8-bNnjoaCOrifpbvsnr-rcj4mzjkLNsylX186EUGZF4e3rKjsWlPHFdiJE97mUL_Temxmjd0wKSaL_mMqogvi_VVMjEiKqVrw6qH_3R2FKolwmy66HGP_yceGdcnepkAbxDqU-mN5FH-4ZHuxvslMVOhOqw?width=256&height=177&cropmode=none)

Figure 03: Case 2 - one side of polyline beyond model domain

![Figure 03: Case 2 polyline extends partially beyond model domain](https://yqoidw.dm.files.1drv.com/y4mtrv1ioZIZX1jODgzbDycuO-zo8B1e6g7xluvxZpOtwdR-ofgbevKyMMAmagRWcUYrHZKzsZ4a4lT49k4GKd_khOo-_J5SNyzQeRZAGmFZYEI6nhwykHFe0PldTAjYwSK2_qEUFu4jAp9S4WfHxefaAJT9ljo8u0trmkp2PEvfdhp0rUoyXTJxwCxOABmpuakeJ0_nj923NVLvkH09IongQ?width=256&height=183&cropmode=none)

The newly created polygon is now a closed polygon that is treated like all closed polygons within the Voronoi diagram for subsequent calculations.

*Polygons Intersecting Model Domain Boundary*
Rasterer uses only the intersection of the Voronoi diagram polygons and the model domain.

After Rasterer addresses all open polygons (either by adding a vertex or by assigning oil thickness to 0) and clips all polygons based on the model domain, it then has an area assigned to each splot. The area is used in conjunction with model results (spill mass) and oil properties (density) to calculate an estimate of spill thickness.