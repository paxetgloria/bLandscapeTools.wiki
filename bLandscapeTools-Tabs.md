## Project Settings
#### Project Folder
Let you set up a folder where your project will saved. Project file is simply a Blender file(*.blend), named by project folder. If your folder is called for example TestMap then the project file is called **Project_TestMap.blend**
#### Engine
Let you select a final engine your landscape will be exported to. Currently supported one is:
* RV engine
    * Bohemia Interactive's Arma series, DayZ, TakeOnHelicopters
    * Bohemia Interactive Simulation's VBS 1, VBS 2, VBS 3

Every engine has its own way of handling(rendering) its terrain components, therefore bLT has to know in advance what kind of terrain structure it will has to create.
#### Create Button
Once **Project folder** is defined bLT enables the button.
Pressing this button bLT creates a project file as well as the **Output** and **ProjectData** folders in **Project folder**.

For example:
- TestMap\
    - Output\
    - ProjectData\
      - Textures\
- Project_TestMap.blend


## Data Source
In this tab user sets up sources necessary for the following work. Both terrain's texture and terrain's heightmap can be stored anywhere on your HD.
#### Terrain Texture
This texture will be mapped on terrain mesh.

When user clicks the **Accept** button in file browser, bLT checks texture's resolution and if it is:
- < 5000x5000px - texture is just copied over to **ProjectData\Texture\** folder
- > 5000x5000px - 
[Supported formats](http://www.gdal.org/formats_list.html)
Height and width of a texture **must be** the same(eg. 12000x12000 px). Currently there's no check in code for that.
#### Terrain Heightmap
Currently supported is only the [ARC/INFO ASCII GRID](https://en.wikipedia.org/wiki/Esri_grid)(*.asc)


## Locations Manager

## Location/Object(s) Appearance

## Create



