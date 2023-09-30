# Materials

LuxRender supports a variety of physically based material models. The materials vary in the way incoming light is reflected on the surface (and transmitted through it, with some materials).

Typically, materials can be adjusted by changing their color, assigning textures and bump maps (either bitmap or procedural) and setting roughness and displacement values, but the exact options depend on the material.


# Material Types

This page contains an overview of the material types. Information about specific parameters can be found in the individual material pages, which you can find links to below. In addition to the basic material types, LuxRender features mix and null materials. Their use is explained further down the page.


## Matte

Matte is LuxRender's most basic material. It represents a dull, diffuse surface. It is very quick and efficient to render, so it works well for background objects such as walls. It can represent dull surfaces such as matte plastic, clay, concrete, unpolished stone, and drywall. 


### Diffuse

This is the only color for matte, it determines the color of light scattered off the surface. Any light not scattered off the surface is absorbed (lost). 


***


Examples of diffuse color for matte. RGB values for each image, from left to right: (.64 .64 .64) (.64 .10 .10) (.10 .64 .10) (.10 .10 .64) (.10 .10 .10):

![Matte_kd](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/18b70f53-fb69-4039-b7e1-064c03cac023)


***


### Sigma

The sigma parameter determines how rough the surface appears, with zero being perfectly smooth. The maximum value is 90 degrees, however very rough materials will have a sigma of no more than 30 degrees in the real world. The rougher the surface the more light is reflected back at grazing angles, giving it a flatter look. When sigma is zero the Lambertian reflectance model is used. When sigma is non-zero the Oren-Nayar reflectance model is used.


***


Sigma, from left to right: 0, 10, 20, 30, 60 ,90:

![Matte-sigma](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/2535f1e0-f9ac-49c8-a09a-5458471f730b)


***


The Lambertian reflectance model represents a perfectly smooth surface. This model assumes that the light is reflected equally in all directions, and that the object is thick enough that no light is transmitted through the object. It also assumes that the light exits the material very close to the point of entry, such that the error of pretending the light exits exactly at the point of entry is small.

The Lambertian model does not consider the roughness of the surface. This makes it inaccurate for many materials such as clay, concrete, sand and cloth, where a plain Lambertian material would appear too dark at grazing angles. The Oren-Nayar reflectance model was developed to correct this. It is a microfacet-based model, where each facet is assumed to be a Lambertian reflector. The model takes into account the interplay between neighboring facets, such as shadowing and inter-reflection. This model is used for rough surfaces. The sigma parameter is the standard deviation of the angle of the microfacet grooves.