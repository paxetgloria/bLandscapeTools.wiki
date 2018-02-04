**bLTilities** is a set of handy utilities which are accessible at any time, in other words, user doesn't need to create a bLT project(or load existing one) to access and run them. Currently available are:

### **Generate flat terrain**
Generates a [ESRI ASCII](http://resources.esri.com/help/9.3/arcgisdesktop/com/gp_toolref/spatial_analyst_tools/esri_ascii_raster_format.htm) based on the following parameters:
* Cell size - distance between two neighboring terrain vertices
* Grid resolution - width&height of the final raster
* Default elevation - default height of terrain

Resulting elevation file is written to **Output path** defined in the addon's preferences
### **Generate empty surface mask**
Generates a empty(RGB) surface mask in PNG format based on the following parameters:
* Image resolution - width&height of the final raster
* Default color - a color to fill the image

Resulting elevation file is written to **Output path** defined in the addon's preferences
### **Check surface mask**