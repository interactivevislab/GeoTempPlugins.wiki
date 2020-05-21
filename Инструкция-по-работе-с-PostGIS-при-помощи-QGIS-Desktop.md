### Инструкции по работе с базой PostGIS при помощи QGis
1. Установите QGIS Desktop (LTS-версию) и PGAdmin (устанавливается вместе с PostgreSQL) в случае установки сервера, проверьте, что при установке выбран модуль PostGIS.
2. Создайте новую базу данных (или можете использовать существующую)
2.1. В окне Browser раскройте пункты Servers и PostgreSQL 11 (если они свёрнуты)
2.2. В окне Browser выберите правой кнопкой строку Databases и нажите Create->Database
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/Create%20Database.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/CreateDatabase%202.png)
2.3. Включите поддержку PostGIS (как это сделать, можно прочитать в официальном гайде — https://postgis.net/install/ — возможно, потребуется убрать строчку про `CREATE EXTENSION postgis_raster;`)
3. Откройте QGIS Desktop. Создайте или загрузите геопривязанный слой мультиполигонов (для примера можно взять слой TestTable.shp, лежащий в папке Documents/Instruction).
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/CreateLayer.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/CreateLayer2.png)
4. В панели Browser в QGIS нажмите правой кнопкой на пункт PostGIS, выберите New Connection.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/ConnectDatabase1.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/ConnectDatabase2.png)
5. Перетащите необходимый слой из панели Layers на появившийся внутри свитка PostGis объект с вашим подключением. (может потребоваться ввести логин и пароль пользователя от базы, например, логин и пароль суперпользователя, которые вы указали при установке PostgreSQL)

![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/AddLayer.png)
***


6. Теперь можно использовать данные из этого слоя при работе с базой данных.
