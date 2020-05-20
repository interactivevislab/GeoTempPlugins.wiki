## Installing Necessary Programs
1. Install Unreal Engine 4.24 and Visual Studio 2019.
2. Install PostgreSQL database SERVER on your local machine. (Currently, this step is required to get libraries for working with database. Can be removed in later updates.)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/PostgreSQL%20setup.png)
3. Add a new path to PostgreSQL folder in Environment Variables.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/PATH%20var.png)

### Installing Plugins
1. Create a new project in Unreal Engine. Make sure for the project to be a "C++ Project" (Either by creating it from scratch or by adding a C++ file into Blueprint Project).
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/blank%20proj.png)
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/CPP%20project.png)
2. Copy repository contents into Plugins folder in the project's root folder (Create the Plugins folder in case it is not present).
3. Right click on [ProjectName].uproject file and choose "Generate Visual Studio project Files" option.
![](https://raw.githubusercontent.com/interactivevislab/GeoTempPlugins/master/Documents/Instruction/Images/Generate%20VS%20proj%20files.png)
4. Open [ProjectName].sln file using Visual Studio and set [ProjectName] as a StartUp Project 
5. Build the solution.
6. Run the project.