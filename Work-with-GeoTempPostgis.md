## Connection to Database
1. Connection to databse is provided with PostgisReader class located in GeoTempPostgis submodule.
2. Fill in the Host, Port, DatabaseName, User and Pass fields in Config category with databse parameters to make the class work. You can call SaveConfiguration function after that to save the configuration data for usage in other objects of the same class.
2. `InitConnect` function is used for connection initialization. The `false` value in the `Success` field after the function call indicates a critical error on user's machine that prevents connection initialization (the type of an error is printed in logs), for example, an absence of internet connection.
3. The `true` value in the `Success` field after the function call indicates the readyness for connection status check. The `CheckConnectionStatus` function updates the  PostgisReader's `Status` property. 
4. The `Connected` value in the `Status` property indicates the successful connection. The database is ready to receive queries. The `Unconnected` value indicates an error (the type of an error is printed in logs) and that connection initialization required once more time.

The next screenshot demonstrates a blueprint example for database connection.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/Connection.png)

## Getting Polygons from Database
1. Use `ExecuteRawQuery` and `ExecuteIndexedRawQuery` functions to get data. The first one receives query and geometry column index as parameters (geometry must be in Well-Known-Binary (WKB) format - you can use `ST_ASBINARY` PostGIS function) and returns an array of structures. Вторая так же принимает индекс столбца-"Ключа" и возвращает словарь из пар "ключ-значение". В случае, если индекс колонны с геометрией равен `-1`, поле геометрии остаётся пустым.
2. Функции возвращают кортежи из базы в структурах `PostgisBinaryEntity`, содержащих байтовый массив `Geometry` с геометрией и словарь `Tags` с остальными полями. Чтобы преобразовать эти данные в полигоны, используется функция `CreateContourFromBinary` эта функция принимает на вход `PostgisBinaryEntity` `Entity`, `Projection` — тип проекции, использующийся в исходных данных (на данный момент поддерживаются WGS84, WGS84 Pseudo Merkator и кординаты в метрах без геопривязки) , и координаты нулевой точки в исходных данных (`OriginLon`, `OriginLat`).
3. На выходе `CreateContourFromBinary` мы получаем структуру типа `PostgisContourData`, содержащую информацию о полигоне (или мультиполигоне). Она содержит поля `Outer` — список всех внешних полигонов, `Holes` — список всех вырезаемых полигонов, `ZeroLon` и `ZeroLat`, соответствующие указанным выше координатам нулевой точки и перенесённый словарь `Tags`. Координаты точек в `Outer` и `Holes` обозначены в метрах, и их можно переносить на сцену "как есть".

На рисунке представлен пример, позволяющий выполнить запрос по получению многоугольников из таблицы.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/Obtaining%20Data.png)

Полный пример работы с базой данных находится в блюпринте UsageExample, лежащем в корне каталога Content плагина. Если контент плагинов не отображается, нужно включить отображение контента плагинов и открыть окно иерархии (см. рисунок). При размещении данного блюпринта на сцене и заполнении полей, содержащих информацию о подключении к базе (см. рисунок), будут отрисованы контуры полигонов.