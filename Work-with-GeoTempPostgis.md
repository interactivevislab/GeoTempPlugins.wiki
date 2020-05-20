## Connection to Database
1. Connection to databse is provided with PostgisReader class located in GeoTempPostgis submodule.
2. Fill in the Host, Port, DatabaseName, User and Pass fields in Config category with databse parameters to make the class work. You can call SaveConfiguration function after that to save the configuration data for usage in other objects of the same class.
2. `InitConnect` function is used for connection initialization. The `false` value in the `Success` field after the function call indicates a critical error on user's machine that prevents connection initialization (the type of an error is printed in logs), for example, an absence of internet connection.
3. The `true` value in the `Success` field after the function call indicates the readyness for connection status check. The `CheckConnectionStatus` function updates the  PostgisReader's `Status` property. 
4. The `Connected` value in the `Status` property indicates the successful connection. The database is ready to receive queries. The `Unconnected` value indicates an error (the type of an error is printed in logs) and that connection initialization required once more time.

The next screenshot demonstrates a blueprint example for database connection.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/Connection.png)

## Getting Polygons from Database
1. Use `ExecuteRawQuery` and `ExecuteIndexedRawQuery` functions to get data. The first one receives query and geometry column index as parameters (geometry must be in Well-Known-Binary (WKB) format - you can use `ST_ASBINARY` PostGIS function) and returns an array of structures. The second one additionaly receives an index of "Key" column and returns a dictionary of "key-value" pairs. Geometry field remains empty if geometry column index equals `-1`.
2. The functions return tuples from database in `PostgisBinaryEntity` structures. These structures contain a `Geometry` byte array that represents a geometry and `Tags` dictionary that represents other fields. Use `CreateContourFromBinary` function to convert received data into polygons. The function parameters are `PostgisBinaryEntity` `Entity`, `Projection` `OriginLon`, `OriginLat`. `Projection` is a type of projection used in original data (currently supported types are WGS84, WGS84 Pseudo Merkator and coordinates in meters without georeference). `OriginLon` and `OriginLat` are the coordinates of origin point in origin data.
3. На выходе `CreateContourFromBinary` мы получаем структуру типа `PostgisContourData`, содержащую информацию о полигоне (или мультиполигоне). Она содержит поля `Outer` — список всех внешних полигонов, `Holes` — список всех вырезаемых полигонов, `ZeroLon` и `ZeroLat`, соответствующие указанным выше координатам нулевой точки и перенесённый словарь `Tags`. Координаты точек в `Outer` и `Holes` обозначены в метрах, и их можно переносить на сцену "как есть".

This screenshot displays an example of getting polygons from database table.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/Obtaining%20Data.png)

The full example of working with database is located in UsageExample blueprint in the root folder of Content plugin catalogue. You should enable Plugin content display and open the hierarchy window (see screenshot). When the blueprint is placed ot a scene and its fields are filled with database parameter (see screenshot), polygon contours will be drawn.