# Loopsubdivision

Compared to Microdisplacement, Loopsubdivision does its thing before any actual rendering has begun. Loop can be used to subdivide a mesh, apply displacement to a mesh or both.

## Settings

* Subdivision Levels. This setting controls the number of subdivisions that LuxRender will perform on the mesh before rendering. Loop is memory intensive so start with a low subdivision level and increase it if it doesn't give enough details. This depends on how low poly mesh you are subdividing. 

* Normal smoothing. This setting controls whether the normals should be set to smooth shading after subdivision or not. Note that pre-existing normals on the mesh will be discarded, so if you want a smooth-shaded mesh, use this option to re-smooth the subdivided mesh. Otherwise there will be no interpolated normals for the final mesh, resulting in it being completely flat shaded. 

* Sharpen bounds. This setting controls whether sharp corners should be kept sharp after subdivision or not. 

* Normal split (preserve sharp edges). Splits edges at breaks in the shading normal. Used to preserve the sharp edges produced from the "split edge" command in some modelers. 

* Displacement. This setting allows you to select a grey scale image to be used as displacement map. Black is no displacement and white is full displacement as set by the Scale amount. 

* Scale. This setting allows you to select the amount of displacement. A positive scale value results in displacement in same direction as the normals. Use a negative scale value to displace against the normals (into the mesh). Prior to LuxRender 1.2, displacement directions were reversed. 

* Offset. This setting acts like a shrink/fatten modifier.

## Examples

![Loop_displacement_map](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/066bdd0b-5445-4ce1-a641-dbdb21133064)

_Image map used for displacement._

![Loop_no_displacement](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/be3ac99c-2f70-45cd-9647-ae04d675731a)

_Base mesh, no subdivision, no displacement. 96 triangles._

![Loop_with_displacement](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/1e2f367b-a138-4c2f-9ae4-148d469d2627)

_With subdivision, with displacement. 393,216 triangles._
