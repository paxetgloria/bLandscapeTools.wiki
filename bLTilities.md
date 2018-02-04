**bLTilities** is a set of handy utilities which are accessible at any time, in other words, user doesn't need to create a bLT project(or load existing one) to access and run them. Currently available are:

### **Generate flat terrain**
Generates a [ESRI ASCII](http://resources.esri.com/help/9.3/arcgisdesktop/com/gp_toolref/spatial_analyst_tools/esri_ascii_raster_format.htm) based on the following parameters:
* Cell size(in meters) - distance between two neighboring terrain vertices
* Grid resolution(in pixels) - width&height of the final raster
* Default elevation(in meters) - default height of terrain

Resulting elevation file is written to **Output path** defined in the addon's preferences
### **Generate empty surface mask**
Generates a empty(RGB) surface mask in PNG format based on the following parameters:
* Image resolution(in pixels) - width&height of the final raster
* Default color - a color to fill the image

Resulting elevation file is written to **Output path** defined in the addon's preferences
### **Check surface mask**
Checks errors in a surface mask. User has to provide surface mask and layer.cfg file and set the following parameters:
* Cell size(in meters) - distance between two neighboring terrain vertices
* Terrain grid resolution(in pixels) - count of terrain vertices in a row(column)
* Tile size(in pixels) - width of a single terrain tile's texture