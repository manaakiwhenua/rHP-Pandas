# rHP-Pandas
Package `rhppandas` intends to recreate for rHEALPix what `h3pandas`, developed by Daniel Jahn (https://github.com/DahnJ/H3-Pandas), does for `h3-py`, the Python binding for Uber's H3 DGGS. It provides a bridge between package `rhealpixdggs` and the dataframes used by `pandas` and `geopandas`.

Comments, bug reports and suggestions are all welcome.

> [!IMPORTANT]
> This a work in progress. Most of the API outlined by `h3pandas` has been implemented but its use in production remains limited. The package comes with some tests but we make no claims of completeness regarding those.

In other words: the package in its current form is mostly meant for developers, or maybe for experienced end users.

## Conda Environment
Use yaml file `environment.yml` to create a conda environment for basic use if you'd like to give the package a spin.

Adding yaml file `environment-dev.yml` to your conda environment will add the packages you need to run the automated tests.

> [!NOTE]
> `rhppandas` requires `rhealpixdggs` 1.0 or later. `geo_to_rhp`, `rhp_to_geo` and `rhp_to_geo_boundary` use the `rhealpixdggs` array methods to convert a whole dataframe in a few array calls instead of one call per row, and `polyfill` and `linetrace` wrap the `rhealpixdggs.conversion` functions. Cell boundaries that lie on the antimeridian are reported on the side that keeps each ring's span under half a turn: a cell west of the antimeridian reports its east edge as +180 and a cell east of it reports its west edge as -180. Line segments are traced as straight lines in longitude-latitude space and do not wrap around the antimeridian unless `linetrace` is called with `wrap_antimeridian=True`. Development of the wrapper API within `rhealpixdggs` happened in tandem with `rhppandas` and currently matches what `h3pandas` uses from `h3-py`.

## Usage Examples
Using a basic dataframe with lat/lng coordinates:
```
> from rhppandas import rhppandas
> import pandas as pd
>
> basic_dataframe = pd.DataFrame({"lat": [50, 51], "lng": [14, 15]})
> basic_dataframe
       lat  lng
    0   50   14
    1   51   15
```
* Add `rhealpixdggs` cell indices as the first column in the dataframe:
```
> geo2rhp = basic_dataframe.rhp.geo_to_rhp(9)
> geo2rhp
               lat  lng
    rhp_09              
    N216055147   50   14
    N208518546   51   15
```
* Turn DGGS cell indices into points and add them in the `geometry` column:
```
> rhp2geo = geo2rhp.rhp.rhp_to_geo()
> rhp2geo
                lat  lng                   geometry
    rhp_09                                         
    N216055147   50   14    POINT (14.0006 49.9997)
    N208518546   51   15  POINT (15.00186 50.99928)
```
* Add cell boundaries as the `geometry` column:
```
> rhp2geoboundary = geo2rhp.rhp.rhp_to_geo_boundary()
> rhp2geoboundary
                lat  lng                                           geometry
    rhp_09                                                                 
    N216055147   50   14  POLYGON ((13.99601 50.00223, 14.00145 50.00223...
    N208518546   51   15  POLYGON ((14.99721 51.0018, 15.00279 51.0018, ...
```
* Add a colum with cell resolutions to the dataframe:
```
> withresolution = geo2rhp.rhp.rhp_get_resolution()
> withresolution
                lat  lng  rhp_resolution
    rhp_09                              
    N216055147   50   14               9
    N208518546   51   15               9
```
* Add a column with the parent cell at resolution 0:
```
> withbasecell = geo2rhp.rhp.rhp_get_base_cell()
> withbasecell
                lat  lng rhp_base_cell
    rhp_09                            
    N216055147   50   14             N
    N208518546   51   15             N
```
* Add a column with the parent cell indices at resolution 5:
```
> withparent = geo2rhp.rhp.rhp_to_parent(5)
> withparent
                lat  lng  rhp_05
    rhp_09                      
    N216055147   50   14  N21605
    N208518546   51   15  N20851
```
* Add a column with the cell area:
```
> withcellarea = geo2rhp.rhp.cell_area()
> withcellarea
                lat  lng  rhp_cell_area
    rhp_09                             
    N216055147   50   14       0.219428
    N208518546   51   15       0.219428
```

Using a geodataframe with polygon geometry:
```
> import geopandas as gpd
> from shapely.geometry import box, LineString
>
> polygons = gpd.GeoDataFrame(geometry=[box(0, 0, 1, 1)], crs="epsg:4326")
```
* Fill each polygon with the resolution 4 cells whose centroid it contains, one row per cell:
```
> polygons.rhp.polyfill(4, explode=True)
                                  geometry rhp_polyfill
    0  POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))        Q3330
```
* Cover each polygon instead, keeping every cell that meets it. `containment` is `"center"` by default; `"full"` keeps only the cells that lie wholly within the polygon and `"overlapping"` keeps every cell that meets it:
```
> polygons.rhp.polyfill(4, explode=True, containment="overlapping")
                                  geometry rhp_polyfill
    0  POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))        Q3330
    0  POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))        P5555
    0  POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))        Q3333
    0  POLYGON ((1 0, 1 1, 0 1, 0 0, 1 0))        P5552
```
* With `compress=True`, complete groups of sibling cells are replaced by their parent, as far up as they go. `min_res` stops that at a chosen resolution: `polygons.rhp.polyfill(7, compress=True)` returns cells at resolutions 5 to 7 here, and `polygons.rhp.polyfill(7, compress=True, min_res=6)` returns none coarser than resolution 6.

`polyfill_resample` takes the same `containment` and `min_res` arguments.

Using a geodataframe with line geometry:
```
> lines = gpd.GeoDataFrame(geometry=[LineString([(-20, 35), (60, 52)])], crs="epsg:4326")
```
* List the resolution 1 cells each line passes through, in order. Segments are straight in longitude-latitude space by default:
```
> lines.rhp.linetrace(1)
                         geometry     rhp_linetrace
    0  LINESTRING (-20 35, 60 52)  [P2, Q0, N2, N1]
```
* Trace the shortest path on the ellipsoid between each pair of vertices instead, with `line="geodesic"`. The other values are `"plate_carree"`, the default behaviour, and `"plane"`, which reads the coordinates as planar rHEALPix x and y:
```
> lines.rhp.linetrace(1, line="geodesic")
                         geometry rhp_linetrace
    0  LINESTRING (-20 35, 60 52)  [P2, N2, N1]
```

## Running Tests
rhppandas uses pytest as its test framework. Make sure that your environment includes both `environment.yml` and `environment-dev.yml` and is activated. Then type `pytest` in a shell with the active conda environment.

Typing `pytest --cov` will run the tests and print some info on test coverage of the code base.

## Deployment
Releases go to PyPI, then to conda-forge via the [rhppandas-feedstock](https://github.com/conda-forge/rhppandas-feedstock).

From a clean, pushed `develop`:
```
scripts/release.sh --bump patch|minor|major
```
This runs the tests, bumps the version, pushes a `vX.Y.Z` tag and opens a draft GitHub release. Edit the notes and publish it; that triggers `.github/workflows/publish.yml`, which uploads to PyPI using trusted publishing (no tokens). `scripts/release.sh --help` lists the other options, including a TestPyPI rehearsal. The conda-forge bot then opens a feedstock PR; check its run requirements against `pyproject.toml` before merging.
