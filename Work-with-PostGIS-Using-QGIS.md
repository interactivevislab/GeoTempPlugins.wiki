### Instructions for Working with PostGIS Database Using QGis
1. Install QGIS Desktop (LTS version) and PGAdmin (installed alongside with PostgreSQL) in case of server installation. Make sure to select PostGIS module during installation process.
2. Create a new database (of you can use the existing one).
2.1. In Browser window expand Servers and PostgreSQL 11 nodes (in case if these are collapsed).
2.2. In Browser window select Databases line by right clicking and choose Create->Database.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/Create%20Database.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/CreateDatabase%202.png)
2.3. Enable PostGIS support (an offitial guide how to do it — https://postgis.net/install/ — likely, a line about `CREATE EXTENSION postgis_raster;` should be removed)
3. Open QGIS Desktop. Create or load georeferenced multipolygon layer (you can take TestTable.shp layer as an example. It is located in Documents/Instruction folder).
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/CreateLayer.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/CreateLayer2.png)
4. In Browser panel in QGIS right click on PostGIS node, then choose New Connection.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/ConnectDatabase1.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/ConnectDatabase2.png)
5. Drag required layer from Layers panel to an object with your connection inside PostGis node. (Login and Password of a database user can be requested. An example can be a superuser stated during PostgreSQL installation.)

![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/AddLayer.png)

6. Now you can use the layer data when working with database.
