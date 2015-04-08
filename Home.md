# Lua CAD

## Information

Lua CAD is a scriping library written in pure Lua that allows you to create 2D and 3D objects in combination with OpenSCAD. Supported formats are dxf, svg, stl, obj, wrl.
OpenSCAD is a useful CAD program but it's scripting language is not very user friendly. Lua CAD uses the easy to use Lua scripting language and then creates OpenSCAD code in the background, OpenSCAD is then used to create the 2D and 3D output. OpenSCAD does not support obj or wrl output, this is done by parsing the stl file which was created using OpenSCAD and then converting it into obj or wrl with the option to add a color to your object.

Lua CAD has some basic native dxf support which you can find using the lib_dxf.

Lua CAD has no UI and is inteded for people with a programming background. 