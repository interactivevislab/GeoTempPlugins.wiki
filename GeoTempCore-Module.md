GeoTempCore module contains base data structures and functions that are used by other modules in the framework.

## Base Types and Functions
The base types are the following:
* **FContour** — contains information about contours (either closed or unclosed) in the form of an array of points and contour clearing, processing and convertion functions.
* **FPostgisLinesData** — contains an array of contours that represents a multiline.
* **FPostgisContourData** — contains information about a multipolygon that consists of: an array of outer polygon, an array of inner polygons, a map of pairs (string,string) and polygon georeferenced point.

_note that an "F" prefix is used by UE4 Reflection system to determine structures and thus should be skipped_

### FContour Type Description
**FContour** type is a wrapper that contains an array of points (**FVector** type) in the "Points" field. 
The type also contains functions for easy work with closed contours. These functions available in C++ side only because
blueprint structures in UE4 aren't allowed to contain functions.
* **LeftmostIndex**, **RightmostIndex**, **TopmostIndex** и **BottommostIndex** functions return indexes of contour points with minimal (or maximal) values in respective axis. These parameter are often used in geometry computation algorithms. _Note: the functions results are not precomputed or cached thus are computed in linear time._
* **FixClockwise** function checks a contour's clockwise direction and reverse it in the case of false. The function's logic can be altered by running it with parameter **reverse** == **true**. In this case, the function will check the counter-clockwise direction. The function results in **true** if a contour's direction was changed by the function.
* **Cleanup** function removes similar or very close-distant points (less than 5 centimeters between the points).
* **RemoveCollinear** funtion removes points that are placed in a line or close to such position based on vector product.  **threshold** parameter keeps the treshold value for vector product to determine point removal.

### FPostgisLinesData Type Description
Will be added later
### FPostgisContourData Type Description
PostgisContourData type describes a structure that contains information about polygon (or multipolygon). The type contains the following fields:
* **Outer** — an array of contours for outer polygons in multipolygon 
* **Holes** — an array of contours for inner polygons in multipolygon 
* **Tags** — a dictionary of a multipolygon fields in string format

## Additional types and functions
**GeoTempCore** module also contain base structures for storing more semantically complicated data that describe urban objects.
These are **FBuildingPart**, **FBuilding**, **FRoadSegment**, **FCrossroad**, **FRoadNetwork**, **EHighwayType** enumerator and **FBuildingDates** helper structure.
The reason these structures are stored in current module is their usefulness in loading data from semantically structured data like OSM xml. More detailed information will be added in GeoTempBuilding modle and GeoTempRoads module sections.

