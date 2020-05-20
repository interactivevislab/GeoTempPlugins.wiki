## Установка необходимого ПО
1. Установите Unreal Engine 4.24 и Visual Studio 2019.
2. Установите СЕРВЕР PostgreSQL базы данных на локальную машину. (на данный момент установка именно сервера нужна для получения библиотек работы с базой данных, верояно, это требование будет убрано в ближайших обновлениях)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/PostgreSQL%20setup.png)
3. Добавьте в переменную среды Path путь к папке PostgreSQL
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/PATH%20var.png)

### Установка плагинов
1. Создайте новый проект в Unreal Engine. Убедитесь, что это C++ проект (для этого нужно создать C++ проект на старте, либо добавить в Blueprint-проект хотя бы один C++-файл)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/blank%20proj.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/CPP%20project.png)
2. Скопируйте содержимое репозитория в папку Plugins в корне проекта (создайте её, если её нет)
3. Нажмите правой кнопкой мыши на файл [название проекта].uproject, выберите пункт "Generate Visual Studio Project Files"
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/Generate%20VS%20proj%20files.png)
4. Откройте файл [название проекта].sln в Visual Studio, назначьте [название проекта] запускаемым проектом
5. Запустите сборку решения
6. Запустите проект