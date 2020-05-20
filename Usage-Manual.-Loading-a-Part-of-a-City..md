# Loading a Part of a City
After the last step of the [Getting Started](https://github.com/interactivevislab/GeoTempPlugins/wiki/Getting-Started) manual is completed, a new empty level will open in the editor.
1. Open the "GeoTempVis_Content/OsmExampleLevel" folder in Content Browser.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_1.png)
2. Find the "OsmCase" blueprint and drag it to the scene view. Find the "Transform" category in the "Details" panel an set an object's "Location" property to the default value (0,0,0).
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_2.png)
3. Find the "Default" category in the "Details" panel and expand the "GeoCoords" property. Use Longitude and Latitude values to specify an area for loading. Enter the Longitude and the Latitude values in "originLon" and "originLat" fields respectively.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_3.png)
4. Press the "Toggle Tiles" button in the "Default" category. Move the scene camera a little. A tiled map will appear on the scene. The center of the map is the location specified in step 3.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_4.png)
5. Move the scene camera until the green grid, "Area Center" point and "Area Corner Point" point are fully seen. The grid represents the size and shape of an area for loading.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_5.png)
6. Select the "Area Corner Point" through the scene view and move it (either using the central gizmo, green and red axis-arrows or by changing "Area Corner Point" property in the "Default" category) to change the size and shape of an area. Move the "Area Center" point in similar way if needed. 
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_6.png)
7. Press the "Build All" in the "Default" category to load and visualize building, road and foliage data for the specified area. Move the scene camera a little after a few seconds to make objects appear on the tiled map.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_7.png)
8. To load some other area, first, you need to press the "Clear All" button in the "Default" category to clear the scene of the visualized objects (buildings, roads and trees). Then, move the scene camera a little after a few seconds to make the objects disappear. Repeat step 3 and press the "Update Tiles" button in the "Default" category. Move the scene camera a little to see the updated tiled map. Repeat steps 6 and 7.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_8_1.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_8_2.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_8_3.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_8_4.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_8_5.png)

# Visualization Configuration
The "OsmCase" blueprint contains a few componetnts that are used for data loading and visualization. These are:
* **BoundingBox** - used for area selection on a tiled map. Represented by a green grid with "Area Center" and "Area Corner Point" points. Does not require tuning.
* **TilesController** - used for tiled map visualization. Does not require tuning.
* **CustomFoliageInstancer** - used for foliage visualization. Can be tuned by user.
* **RoadBuilder** - used for road network visualization. Can be tuned by user.
* **MaskLoaderInitial** - used for texture mask creation. In this case, it is used in foliage creation. Does not require tuning.
* **BuildingSpawner**  - used for buildings visualization. Does not require tuning.
* **MapDataLoaderOsm**  - used for OSM data loading. Does not require tuning.

![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_9.png)

## RoadBuilder Tuning
Select the **RoadBuilder** component and see object's details.

In "RoadBuilder" category:
* _Road Material_ - a material that is assigned to a road mesh;
* _Auto Road Z_ - a height at which a road mesh is built;
* _Rail Road Z_ - a height at which a railroad mesh is built;
* _Road Height_ - a height of a road embankment;
* _Curtains Width_ - a width of a road embankment;
* _Stretch_ - texture stretch coefficient along the road.

![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_10.png)

## CustomFoliageInstancer Tuning
Select the **CustomFoliageInstancer** component and see object's details.

In "InstancerSettings" category:
* _Width_ - a width of a planting zone (along X-axis, in centimeters), in this case, determined by a foliage texture mask;
* _Height_ - a length of a planting zone (along Y-axis, in centimeters), in this case, determined by a foliage texture mask;
* _Cell Size_ - a cell's size for planting (in centimeters), determines the density of a planting grid for foliage;
* _Spawn Angle_ - a planting grid rotation angle (in degrees);
* _Spawn Translate_ - a planting grid shift (in centimeter);
* _Instancer Seed_ - a seed for planting points generation;
* _Mesh Layers Oprion_ - whether to place _Mesh_ meshes from a _Foliage Meshes_ array as one layer (MonoLayered) or as many layers (PolyLayered);
* _Start Target_ - a render target for previous foliage state texture mask (not used in this case);
* _End Target_ - a render target for next foliage state texture mask (not used in this case);
* _Types Target_ - a render target for foliage zones texture mask (not used in this case);
* _Initial Target_ - a render target for initial foliage state texture mask. Shows foliage areas and areas that suppress it (such as buildings and water objects).

![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_11.png)

In "FoliageSettings" category:
* _Foliage Meshes_ - an array of "FoliageMeshInfo" structures and their placement options.

![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_12.png)

In "FoliageMeshInfo" structure:
* _Mesh_ - a mesh to place;
* _Min Scale_ - a minimal scale value tha can be applied to _Mesh_;
* _Max Scale_ - a maximal scale value tha can be applied to _Mesh_;
* _Rotation Origin_ - a default rotation angle (in degrees) for _Mesh_;
* _Max Rotation_ - a maximal angle value (in degrees) relative to the _Rotation Origin_ that can be applied (either clockwize or counter-clockwise), used only if _Use Rotation Presets = false_;
* _Use Rotation Presets_ - whether to use _Rotation Presets_;
* _Rotation Presets_ -  an array of angle values (in degrees), used only if _Use Rotation Presets = true_;
* _Density_ - a number of _Mesh_'es in one cell;
* _Scatter_ - planting point scatter inside a cell: 1 - to place a _Mesh_ anywhere in the cell, 0 - to place a _Mesh_ strictly in the center of the cell;
* _Z Axis Correction_ - the Z-axis _Mesh_ location;
* _Min Height_ - a minimal value on Z-axis when a _Mesh_ can be placed (not used in this case);
* _Max Height_ - a maximal value on Z-axis when a _Mesh_ can be placed (not used in this case);
* _Min Vertical_ - a minimal "Vertical" value when a _Mesh_ can be placed (not used in this case);
* _Use Normals_ - should a _Mesh_ be placed according to a normal (not used in this case).

![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/UseCase1_13.png)