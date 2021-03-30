Conversion of PyGnome Splots to Surface provides a conceptual explanation of how the points that are modeled in PyGnome are converted to a continuous surface/raster of a spill.
## Introduction
PyGnome generates model time steps that consist of splots. Splots are Lagrangian particles that represent the oil spill. One of the primary purposes of GnomeVerter is to convert the splots into a continuous surface of oil spill thickness. The continuous surface better represents the visual appearance (and conceptual understanding) of an oil spill. Each splot has a set of properties that include its position (in latitude and longitude) and its mass. GnomeVerter uses this information of the splots to estimate oil spill thickness. GnomeVerter uses Voronoi diagrams, information about the ambient conditions (e.g., land boundaries), and the PyGnome model results to create the surface.
## Estimating Oil Thickness

GnomeVerter uses a [Voronoi diagram](https://en.wikipedia.org/wiki/Voronoi_diagram) to associate a surface area with each splot. GnomeVerter then uses the mass associated with the splot, the oil density, and the Voronoi polygon to estimate oil thickness.
### Voronoi Diagrams
#### Method
> In mathematics, a Voronoi diagram is a partitioning of a plane into regions based on distance to points in a specific subset of the plane. - [Wikipedia](https://en.wikipedia.org/wiki/Voronoi_diagram)

The use of a Voronoi diagram to evaluated splot density is an approach that was suggested by NOAA in the [Digital Distribution Standard for NOAA Trajectory Analysis Information](https://github.com/HWR-llc/GnomeVerter/blob/master/reference/GNOME_Analyst_Theory_1996.pdf) (see pages 13-14). The Voronoi diagram subdivides the region covered by the oil spill so that each splot has a polygon assigned to it. The polygons are relatively small where the splots are close together and relatively large where they are far apart.  Figure 1 shows an example time step from PyGnome with the Voronoi diagram shown in dark blue, the splots shown in light blue, and the model domain shown in green. 

__Figure 01: Example Voronoi Diagram__

![Figure 01: Example Voronoi Diagram](https://yaozdw.dm.files.1drv.com/y4m7WZzMML3AdkLPVBNeigdm6VaqpK5dOMt9MGHk5bp2xqXpKpHeXz3Opy9ALpah5Z9yzJmgnaHR4pK9uznS4R5pGPY5QkfLw3y5MDbGB9sCW3ZEQsTmGvdxcc8lo5EuYEV1DgVdXVFrEtafDPekUWa2UJqg4VmTxN27KO6F-kUIDHw8JgojN2kqmU2vqXEDue4xvAOVmXp3YuMOq_79OQW7A?width=660&height=477&cropmode=none)

GnomeVerter uses [SciPy.spatial.Voronoi](https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.spatial.Voronoi.html) to create the Voronoi diagram. _more text here?_
#### Special Cases
The normal condition of each Voronoi polygon is that it is a closed polygon that lies completely within the model domain. The normal condition is not guaranteed to exist for all Voronoi polygons. Non-normal conditions are likely to occur at the edges of the oil spill and at the edges of the model domain. 

__Open Polygons__

The polygons defined by SciPy come in two forms. The polygon can be closed (where the set of vertices that define the polygon create a closed region) or open (where the set of vertices that define the polygon are incomplete and do not create a closed region). Figure 1 shows open polygons with dashed lines. Open polygons in SciPy include the vertex index -1. GnomeVerter addresses open polygons based on the status of the splot for the polygon.  
_Open Polygon & Splot Active in Open Water_

If an open polygon is associated with a splot that is active in open water (note: status_code = 1 for active), then GnomeVerter assumes that this polygon/splot represents the edge of the oil spill. GnomeVerter sets the thickness for this splot equal to 0.

_Open Polygon & Splot Inactive on Shoreline_

If an open polygon is associated with a splot that is inactive or "beached" on the shoreline (note: status_code = 3 for beached), then the open polygon intersects the model domain boundary. This condition does represent the limit of the oil spill, but it is not appropriate to assume a spill thickness of 0 for the splot.  GnomeVerter uses information about the open polygon to add a new vertex to the polygon, creating a closed polygon. 
The new vertex lies along a line that intersects either the first or last node of the polyline (depending on whether the first and last vertices are within the model domain) and is perpendicular to a line that connects the current splot and an adjacent splot (in a neighboring polygon). The new vertex is placed a distance of 2 times the distance between the polyline vertex and the model boundary. Figure 2 and Figure 3 show visual demonstrations of the 2 cases that can occur.

Figure 02: Case 1 - polyline does not extend beyond model domain

![Figure 02: Case 1 polyine does not extend beyond model domain](https://yqohdw.dm.files.1drv.com/y4mkiwSmsRbDeprLqd1rzwmPEZsisyLPEnynoCCDq1anrOwroz3g_-aprD6vhq8-bNnjoaCOrifpbvsnr-rcj4mzjkLNsylX186EUGZF4e3rKjsWlPHFdiJE97mUL_Temxmjd0wKSaL_mMqogvi_VVMjEiKqVrw6qH_3R2FKolwmy66HGP_yceGdcnepkAbxDqU-mN5FH-4ZHuxvslMVOhOqw?width=256&height=177&cropmode=none)

Figure 03: Case 2 - one side of polyline beyond model domain

![Figure 03: Case 2 polyline extends partially beyond model domain](https://yqoidw.dm.files.1drv.com/y4mtrv1ioZIZX1jODgzbDycuO-zo8B1e6g7xluvxZpOtwdR-ofgbevKyMMAmagRWcUYrHZKzsZ4a4lT49k4GKd_khOo-_J5SNyzQeRZAGmFZYEI6nhwykHFe0PldTAjYwSK2_qEUFu4jAp9S4WfHxefaAJT9ljo8u0trmkp2PEvfdhp0rUoyXTJxwCxOABmpuakeJ0_nj923NVLvkH09IongQ?width=256&height=183&cropmode=none)

The newly created polygon is now a closed polygon that is treated like all closed polygons within the Voronoi diagram for subsequent calculations.

__Polygons Intersecting Model Domain Boundary__

GnomeVerter uses only the intersection of the Voronoi diagram polygons and the model domain.

After GnomeVerter addresses all open polygons (either by adding a vertex or by assigning oil thickness to 0) and clips all polygons based on the model domain, it then has an area assigned to each splot. The area is used in conjunction with model results (spill mass) and oil properties (density) to calculate an estimate of spill thickness.
### Thickness Calculation
GnomeVerter approximates the thickness of the oil spill as:

_thickness = splot mass * oil density / polygon area_

This calculation was also suggested by NOAA in the Digital Distribution Standard. The calculated thickness is assigned to each splot resulting in a non-uniform distribution of coordinates with oil spill thickness estimates. 
### Interpolation and Smoothing
#### Method
In order to create a continuous surface, the non-uniformly distributed estimates of oil thickness must be interpolated to a uniform grid. GnomeVerter determines the required dimensions of a rectangular grid that encompasses all splots and buffers those dimensions by 5%. GnomeVerter then subdivides the outer rectangle into equal sized cells that are 1% of the smaller dimension (i.e., length or width) of the rectangle. GnomeVerter estimates oil spill thickness in each cell based on the calculated oil spill thickness for each splot. 
GnomeVerter uses [SciPy.interpolate.griddata](https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.interpolate.griddata.html) to complete the linear interpolation. _more text here?_
#### Special Cases
The rectangle that encompasses the oil spill can extend beyond the limits of the model domain. Interpolation may lead to estimated spill thicknesses greater than 0 beyond the limits of the model domain. GnomeVerter checks each cell in the grid and if the cell center is outside of the model domain, the interpolated spill thickness is set to 0. 