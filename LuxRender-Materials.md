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


## Matte Transluscent

Matte Translucent is an extension of the matte material that also allows for transmission of light through the material. As its name implies, it is not shiny and transmitted light will obscure details. It is somewhat slower to render than plain matte due to the added calculations. It is well suited to plastic lamp covers, where glossy translucent would simply add calculation time, as well as dull polymers, some dull organic materials (such as cheese or banana peels) and some kinds of textiles (those that are not sheer or shiny).


### Energy Conserving

This switch enables the newer energy-conserving mode of calculating the transmission and reflection colors, rather than the traditional mode. It is recommended that you always enable it. The descriptions of color parameters below assume that this mode is enabled.


***


![Matte_translucent_energyconserving](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/6df10318-7bda-4be7-b6b7-b9c169736aa3)

Energy conserving enabled(left) and disabled(right). The red color amount is 0.6 for both reflection and transmission resulting in a total of 1.2 which is not physically possible. Energy conserving reduces the transmission color amount so the total will not go above 1.0. Without energy conserving the render time was also 15x longer in order to get the image clean from fireflies.


***


In traditional mode, separate color values are taken for reflection and transmission, and simply used as is. This means it is possible to specify that the material both reflects a ray at full power AND transmits it at full power, resulting in twice as much light energy as what actually hit the material to begin with. This is physically impossible, and can result in fireflies, and the material appearing to glow. To avoid this, you must make sure your reflection and transmission RGB values do not add up to more than 1. Energy-conserving mode causes the transmission color to be multiplied by 1-R (R being the specified reflection color). This effectively results in transmission being calculated on the light left over after reflection is taken into account. When using this option, remember that you need to specify a low reflection color to get the transmission effect.


### Reflection Color

This is matte translucent's main color, it specifies the color of light that is scattered off the surface of the material. Any leftover light is considered to be transmitted. That means you will need to specify a darker color to get a highly translucent material. For a dark material, select a low reflection color and a low transmission/volume color.


### Transmission Color

This determines the color of light that transmits through the material. For best results, you should leave this as 1.0 (full white) and use the object's volume to give the material its internal color. This allows for volumetric color absorption and, optionally, subsurface scattering. Color from the transmission setting is applied uniformly to transmitted light, and can make your object look unnaturally uniform in color, so using a volume is recommended. 


### Sigma

The sigma parameter determines how rough the surface appears, with zero being perfectly smooth. The maximum value is 90 degrees, however very rough materials will have a sigma of no more than 30 degrees in the real world. The rougher the surface the more light is reflected back at grazing angles, giving it a flatter look. When sigma is zero the Lambertian reflectance model is used. When sigma is non-zero the Oren-Nayar reflectance model is used.

The Lambertian reflectance model represents a perfectly smooth surface This model assumes that the light is reflected equally in all directions, and that the object is thick enough that no light is transmitted through the object. It also assumes that the light exits the material very close to the point of entry, such that the error of pretending the light exits exactly at the point of entry is small.


***


Sigma 0 to 90. Top left sigma 0, bottom right sigma 90:

![Matte_translucent_sigma_0to90](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/af9240d6-b536-4947-8513-f162b366ca73)


***


The Lambertian model does not consider the roughness of the surface. This makes it inaccurate for many materials such as clay, concrete, sand and cloth, where a plain Lambertian material would appear too dark at grazing angles. The Oren-Nayar reflectance model was developed to correct this. It is a microfacet-based model, where each facet is assumed to be a Lambertian reflector. The model takes into account the interplay between neighboring facets, such as shadowing and interreflection. This model is used for rough surfaces. The sigma parameter is the standard deviation of the angle of the microfacet grooves.


## Glossy

The Glossy material represents a diffuse surface with a varnish coat. It is well suited to most plastics, lacquered wood, glazed ceramics (porcelain/tile), and wet surfaces. With the "multibounce" option enabled, the material will have a soft appearance, mimicking the scattering by fuzz or hair, making it well suited to rendering many types of cloth. It is slower to render than matte however, and can impact render times if used for a large surface such as a floor.

### Diffuse Color

This is the color of the matte base layer, and will be the main color of the material.


***


Examples of diffuse color for glossy. RGB values for each image, from left to right: (.64 .64 .64) (.64 .10 .10) (.10 .64 .10) (.10 .10 .64) (.10 .10 .10):

![Glossy_kd](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/be557659-e38e-4064-97fe-fa307b3205f2)


***


### Specular Color and IOR

This is the color of the varnish coat. In many real world materials, all color is in the base rather than the gloss, so this color should often be left as gray. (For example, the paint on porcelain is applied before the glaze, so your paint texture should only be on the diffuse channel). Darker colors will make the material less shiny, especially at shallow angles. Optionally, you can specify an index of refraction for the coating material, however this will prevent you from coloring the coating, it will always be gray. This can be useful if you want to specify a specific material making up the coating. For example, a wet floor would have IOR = 1.333, the IOR of water.


***


A matte grey material and a glossy grey material with black, dark gray, light gray and white specular colors:

![Matte_50glossy_0_033_066_1](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/e42dd357-9000-47d1-be20-00d1206d50c4)


***


The specular color should not be set higher than about .25, and many everyday materials will have much lower values, such as .03-.05. The IOR and specular color are related via the formula IOR = (sqrt(Ks)+1)/(1-sqrt(Ks)) (Ks is the proper term for specular color). This translates a specular color of .25 to an index of refraction of ~3. A specular color of .05 results in an IOR of approximately 1.6, which is still a bit on the high side. A specular color of 1.0 (full white) results in an IOR of infinity, which is impossible. Even the most extreme meta-materials would only have a specular color of approximately 0.9 (IOR = 40) 


### Roughness

This determines how shiny the material is by varying the roughness of microfacets. If your exporter uses the exponent to control roughness, higher values are shinier, with 0 being matte. If your exporter uses the direct roughness control, lower values are shinier, with 0 being a perfect reflector and .8 being matte. Values between .8 and 1 are an unrealistic "super-matte" and should be avoided. To convert exponent to roughness use the following formula: ROUGH = SQRT(2 / (EXPONENT + 2)).


***


A glossy grey material with exponent 1, 10, 100, 1000 and 10000 (roughness: 0.816, 0.408, 0.140, 0.045, 0.014):

![Exponent](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/13fecb99-d7a4-4a67-ae97-b005d7261a50)


***

### Absorption Color and Depth

These allow you to specify the color and depth of light absorption by the varnish. Note that since this is an absorption color, it will seem to work "backwards". Setting it to blue will cause blue light to be absorbed, leaving you with a yellow-orange appearance. To defeat this option, set the color to full black (0.0).


***


Examples of various absorption settings:

![Absorption-example](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/840e2fb0-4351-481a-9f28-5b6b38715a2a)



***


### Multibounce

The option will simulate light being scattered at the surface by things such as fuzz or fine hair. It is useful when using glossy for a skin or cloth material, and will give a soft, fuzzy appearance.


***


A multibounce LuxBall:

![Multibounce](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/a3ba3004-d12b-4f90-94d7-3cb9adcbf4b0)


***


## Glossy Translucent

Glossy Translucent represents a diffuse surface with both a transmission component AND a varnish coat. It is effectively a combination of glossy and matte translucent. Remember that as a result of this, it is the slowest to render of the four "basic" materials, you should use it only when you need both transmission and glossiness. This material is well suited to most organic materials, including skin, internal organs, leaves, eyes, milk, ketchup, alien slime, etc. It can also work well for soap, and certain plastics.

Note: Glossy translucent does not have matte translucent's "energy conserving" option, it acts as though it was always on. So transmission will always be calculated based on the leftover light from the reflection steps.

### Diffuse Color

This is the color of the matte base layer, and will be the main color of the material, assuming it is set above .4-.5 or so. Any light not reflected is transmitted, so lower than that it will be mainly the transmission/volume color 


### Transmission Color

This determines the color of light that transmits through the material. For best results, you should leave this as 1.0 (full white) and use the object's volume to give the material its internal color. This allows for volumetric color absorption and, optionally, subsurface scattering. Color from the transmission setting is applied uniformly to transmitted light, and can make your object look unnaturally uniform in color, so using a volume is recommended. 


### Specular Color and IOR

This is the color of the varnish coat. In many real world materials, all color is in the base rather than the gloss, so this color should often be left as gray. (For example, the paint on porcelain is applied before the glaze, so your paint texture should only be on the diffuse channel). Darker colors will make the material less shiny, especially at shallow angles. Optionally, you can specify an index of refraction for the coating material, however this will prevent you from coloring the coating, it will always be gray. This can be useful if you want to specify a specific material making up the coating. For example, a wet floor would have IOR = 1.333, the IOR of water.

The specular color should not be set higher than about .25, and many everyday materials will have much lower values, such as .03-.05. The IOR and specular color are related via the formula IOR = (sqrt(Ks)+1)/(1-sqrt(Ks)) (Ks is the proper term for specular color). This translates a specular color of .25 to an index of refraction of ~3. A specular color of .05 results in an IOR of approximately 1.6, which is still a bit on the high side. A specular color of 1.0 (full white) results in an IOR of infinity, which is impossible. Even the most extreme meta-materials would only have a specular color of approximately 0.9 (IOR = 40) 


### Roughness

This determines how shiny the material is by varying the roughness of microfacets. If your exporter uses the exponent to control roughness, higher values are shinier, with 0 being matte. If your exporter uses the direct roughness control, lower values are shinier, with 0 being a perfect reflector and .8 being matte. Values between .8 and 1 are an unrealistic "super-matte" and should be avoided.


### Absorption Color and Depth

These allow you to specify the color and depth of light absorption by the surface coating. Note that since this is an absorption color, it will seem to work "backwards". Setting it to blue will cause blue light to be absorbed, leaving you with a yellow-orange appearance. To defeat this option, set the color to full black (0.0). This parameter is not related to volume absorption.


***


Examples of various absorption settings:

![Absorption-example](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/db25b939-fc78-473e-99a5-9e3a077a3d22)



***


### Multibounce

The option will simulate light being scattered at the surface by things such as fuzz or fine hair. It is useful when using glossy translucent for a skin or cloth material, and will give a soft, fuzzy appearance.


***


A multibounce luxball, using the basic glossy material:

![Multibounce](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/a62083c1-1af1-4f44-9949-c95e5fb28dbd)


***


### Two-Sided

This option will enable a second set of specular color, absorption, and roughness controls for the back face of the material, that is, the side opposite the normal. This is useful for planar surfaces and open meshes, such as leaves or textiles. Many of these items are much less glossy on the back, this option allows for that. If this option is left off, the back face will use the same settings as the front face. 
