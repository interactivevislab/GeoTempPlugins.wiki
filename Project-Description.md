# Common Description
The presented framework is determined to inmprove urban data complex visualization. The framework has a modular structure. This provides an way for effective data loading from multiple sources and in different formats and data combining in layers for visualization. Modular structure gives an opportunity to create a complex demonstrator to show urban territory dynamics during selected time period. A new microdistrict development or city retrostection can be examples of such dynamics.
The framework supports visualization and real-time update of the next types of objects:
* buildings; 
* road network; 
* common landscape contours (water bodies contours);
* functional zones; 
* foliage (forests and parks) and other small objects.

Moreover, base modules extentions allows to create detailed static scenes with 3D-models of key objects and generated detailed buildings based on sets of models provided by a user. 

# Project Structure
The framework consists of several modules that are combined into two independent plugins for Unreal Engine 4. 

**BuildingLoader**, **Foliage**, **Roads**, **Landscape** и **Tiles** modules are presented in **GeoTempVis** plugin and provide ready-to-use components for visualization of different layers of data:

**BuildingLoader** module accepts building contours represented by polygons and converts them into volumetric textured buildings. Additional options allow to input roof edges geometry (for old buildings) and enable detailed buildings generation that uses a preset of models for building parts.

**Foliage** module allows loading georeferenced polygons that represents foliage generation zones such as trees, bushes and other objects that can cover large areas in multiple instances. These polygon can contain information about zone time existence that can be used for real-time updates of zones on a scene.

**Roads** modules provides visualization of road network including the number of lines and road coverage material.

**Tiles** и **Landscape** modules provide two alternatime methods for landscape representation. **Tiles** module loads cartographic substrate from OpenStreetMap or other source of tiled data. **Landscape** module displays water and functional zone polygons on a volumetric landscape.

**Core**, **MaskGenerator**, **JSON**, **OSM** и **Postgis** modules in **GeoTempCore** plugin provide instruments for loading, convertion and preparation of data that can be used in base layers or creation of new data.

**JSON**, **OSM** и **Postgis** modules serve for lodaing data from _.json_, _OSM xml_ and _PostGIS_- databse respectively 
 and following data convertion. Converted data is then used by core modules. Модуль Core module contains common data types and geoprocession functions. Finally, MaskGenerator module allow creation of raster maps based on polygons. These maps are used by **Landscape** module in landscape visualization and functional zoning.

# Usage Example
Current framework was used in development of an interactive demonstration application - [TimeMachine](https://github.com/interactivevislab/GeoTempPlugins/wiki/TimeMachine).

# Publications
[List of Publications](https://github.com/interactivevislab/GeoTempPlugins/wiki/Publications)