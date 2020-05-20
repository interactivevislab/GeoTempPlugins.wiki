GeoTempCore module contains base data structures and functions that are used by other modules in the framework.

## Base Types and Functions
The base types are the following:
* **FContour** — contains information about contours (either closed or unclosed) in the form of an array of points and contour clearing, processing and convertion functions.
* **FPostgisLinesData** — contains an array of contours that represents a multiline.
* **FPostgisContourData** — contains information about a multipolygon that consists of: an array of outer polygon, an array of inner polygons, a map of pairs (string,string) and polygon georeferenced point.
_note that an "F" prefix is used by UE4 Reflection system to determine structures and thus should be skipped_

### FContour Type Description
**FContour** type is a wrapper that contains an array of points (**FVector** type) in the "Points" field. 
The type also contains Также этот тип содержит функции для упрощения работы с замкнутыми контурами. Поскольку структуры в блюпринтах UE4 не могут содержать функции, все функции доступны только из C++-кода.
* Функции **LeftmostIndex**, **RightmostIndex**, **TopmostIndex** и **BottommostIndex** возвращают индексы вершин контура с минимальными (или максимальными) значениями соответствующих координат в контуре. Эти параметры часто используются в различных алгоритмах вычислительной геометрии. _Примечание: результаты вызова этих функций не кешируются и не просчитываются заранее, и вычисляются за линейное время._
* Функция **FixClockwise** проверяет, направлен ли контур по часовой стрелке, и разворачивает его в случае, если нет. Логику функции можно заменить на обратную, запустив её с параметром **reverse** == **true**. В таком случае функция будет приводить контуры к направлению обхода против часовй стрелки. Функция возвращает **true**, если в процессе контур был развёрнут.
* Функция **Cleanup** удаляет совпадающие или слишком близкие (отстоящие друг от друга менее чем на пять сантиметров) точки.
* Функция **RemoveCollinear** удаляет точки, лежащие на одной прямой или близко к таковой на основе векторного произведения. При этом в параметре **threshold** хранится пороговое значение векторного произведения, определяющее, какие точки удалять, а какие нет.

### FPostgisLinesData Type Description
Will be added later
### FPostgisContourData Type Description
PostgisContourData type describes a structure that contains information about polygon (or multipolygon). The type contains the following fields:
* **Outer** — множество контуров внешних многоугольников мультиполигона
* **Holes** — множество контуров внутренних многоугольников мультиполигона
* **Tags** — словарь полей мультиполигона в строковом формате

## Дополнительные типы и функции
Также в модуле **GeoTempCore** содержатся базовые структуры для хранения более семантически сложных данных, описывающих конкретные городские объекты.
Это структуры **FBuildingPart**, **FBuilding**, **FRoadSegment**, **FCrossroad**, **FRoadNetwork**, энумератор **EHighwayType** и вспомогательная структура **FBuildingDates**.
Эти структуры хранятся именно в представленном модуле по причине их полезности при загрузке данных из семантически структурированных форматов, например из OSM xml. Однако, их подробное описание будет вынесено в описания соответствующих модулей визуализации, а именно GeoTempBuilding и GeoTempRoads.

