# Materials

LuxRender supports a variety of physically based material models. The materials vary in the way incoming light is reflected on the surface (and transmitted through it, with some materials).

Typically, materials can be adjusted by changing their color, assigning textures and bump maps (either bitmap or procedural) and setting roughness and displacement values, but the exact options depend on the material.


# Material Types

This page contains an overview of the material types. Information about specific parameters can be found in the individual material pages, which you can find links to below. In addition to the basic material types, LuxRender features mix and null materials. Their use is explained further down the page.


## Matte

![Material_matte](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/ec685c8b-a876-45af-a3e8-5566541e43a7)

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

![Material_matte_translucent](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/09dc5417-c412-48f7-b01d-a5f6bbc23e75)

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

![New_glossy](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/e5736740-3e06-4756-98ae-108682ad6d38)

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

![Material_matte_translucent](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/3f24e1ce-a282-4cfd-adf3-a7c49a310fad)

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


## Metal2

![Material_metal](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/e6c4b40a-ae58-4f49-b5c7-da6105ca8bcd)

The Metal2 material is an upgraded version of the old metal material. Rather than accepting simply presets or measured data, Metal2 simply has a generic Fresnel input that allows simple loading of both measured and arbitrary NK values. The Fresnel color texture can help by generating an NK profile to give a particular color, allowing simple custom colors and reflection color texturing.


### Fresnel

Defines the NK curve used by the metal. This can be a constant value, although it is more useful to supply one of the Fresnel textures. The Fresnel color texture can be used to give custom colors to the metal. The Fresnel name texture can load presets and measured data files in the Sopra or Luxpop formats. Some exporters have an option to auto-generate a Fresnel color or Fresnel name texture to simplify the configuration of measured data and custom colors.


### Roughness

This determines how shiny the material is by varying the roughness of microfacets. If your exporter uses the exponent to control roughness, higher values are shinier, with 0 being matte. If your exporter uses the direct roughness control, lower values are shinier, with 0 being a perfect reflector and .80 being matte. Values between .80 and 1 are an unrealistic "super-matte" and should be avoided. 


***


Varying roughness values for the metal2 material, using the fresnelname texture's aluminum preset. From left to right, roughness = .01, .05, .20, .40, and .80. Exponent = 19998, 798, 48, 10.5, and 1:

![Metal_rough_line](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/0bcca461-6098-4de0-ad4c-abff34e8eed1)


***


## Shiny Metal

![Material_shiny_metal](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/9bd33c73-10ec-4895-9972-3390a1e08f23)

The Shiny Metal material represents a generic base metal with a polish coat. It is suited to any sort of generic polished metal. It is difficult to use for dull metals since the roughness effect only works on the polish coat.


### Reflection Color

This is the color of the metal base, it will determine the color of direct reflections. Note that this is not affected by the roughness value. 


***


Shiny metal with various reflection colors:

![Shiny_metal_with_various_reflection_colors](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/575c09a9-3d88-4f6b-973f-3f479e24b7cf)


***


### Specular Color

This is the color of the polish coat, it controls the color of the highlights. You can set it to 0 to defeat the polish coat, leaving you with the mirror material. This component IS affected by the roughness value.


***

Shiny metal with various specular colors. Dark grey (default), light grey, red, yellow and black (no polish coat):

![Shiny_metal_with_various_specular_colors](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/6d9d5b22-a24c-467a-8087-3f311dc52048)


***


### Roughness

This determines how shiny the polish coat (specular component only) is by varying the roughness of microfacets. If your exporter uses the exponent to control roughness, higher values are shinier, with 0 being a dull coating. If your exporter uses the direct roughness control, lower values are shinier, with 0 being a perfect reflector and .8 being a dull coating. Values between .8 and 1 are an unrealistic "super-dull-coating" and should be avoided.


***


Shiny metal with roughness values 0.8, 0.4, 0.2, 0.1 and 0.05:

![Shiny_metal_roughness](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/830d8d03-e06b-46b5-8da9-9dea7b4ebd4d)


***


### Thin Film

![Shinymetal_thinfilm](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/34babe9b-e003-4bbf-8d56-3e89ca120f65)

This allows you to define a film coating under the polish. This usually results in a rainbow colored reflection. It has two controls, a depth and IOR. The IOR should match that of your film material (Cleaning solution, which can leave such a film behind, has an IOR of ~1.3-1.35, due to being almost entirely water). You can vary the thickness to achieve the desired effect if you do not know the exact amount. Thickness of several hundred nm will result in the most pronounced effect.


### Shiny Metal vs. Glossy

The Shiny Metal and Glossy materials both simulate a base material with a glassy coating on top of it. (in technical terms, a base reflector with a dielectric coat). The difference is that Glossy has a matte base, while Shiny Metal has a mirror-like metallic base. One can think of it in this sense: 

* Glossy = coated Matte material

* Glossy Translucent = coated Matte Translucent material

* Shiny Metal = coated Mirror material. 

(That is not entirely how it works in the LuxRender core, but it is close enough for most material configuration needs)


## Mirror

![Material_mirror](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/366b1e11-2f0a-4ebb-b34e-29b06eee766c)

The Mirror material represents a perfectly specular mirror. It's a handy shortcut for adding a mirror to your scene. It is simply Shiny Metal without the microfacet-polish coat.

### Reflection Color

This is the color of the mirror. Adjusting it will control the apparent "brightness" of the "mirror world." A value of around .55-.65 is a good starting point. 


### Thin Film

This allows you to define a film coating on top of the polish. This usually results in a rainbow colored reflection. It has two controls, a depth and IOR. The IOR should match that of your film material (Cleaning solution, which can leave such a film behind, has an IOR of ~1.3-1.35, due to being almost entirely water). You can vary the thickness to achieve the desired effect if you do not know the exact amount. Thickness of several hundred nm will result in the most pronounced effect.


***


Mirror material with a thin film coating starting at a thickness of 10nm and continuing until 2500 nm. Notice that as the film thickness exceeds 700 nm greater thickness are required to see any noticeable change. The IOR is 1.333 (water):

![Mirror_ThinFilm_10-2500nm](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/881d46a8-0cb4-4d65-b40f-59a87d152287)


***


## Glass

![Glass_header-360x360](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/12b2e8f8-efe9-4e21-a4b3-faba9ed5852d)

The glass material represents a smooth dielectric substance. It works well for materials such glass, crystals, clear liquid, transparent plastic, and gemstones.


### IOR

The index of refraction for the material. This value determines the overall appearance of the material, and should be set according to the material you are trying to simulate.


***

Index of refraction examples. From left to right, hydrogen gas (1.000132), ice (1.31), common crown glass (1.519), heavy flint glass (1.805), and diamond (2.41):

![Ior_param_line](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/38ca8ac0-308d-4fae-bbf2-d87cce087f0a)


***


### Reflection Color

This is the color of light reflected from the surface.


### Transmission Color

This is the color that light will be filtered to after being transmitted. For perfectly clear glass, set both reflection and transmission colors to 1.0. The color given here will be applied to the material uniformly, you may wish to derive the color from the objects volume instead. (or use the glass2 material, which uses the volume for nearly everything).

### Cauchy B

This is the B value to Cauchy's equation. (The value specified under IOR will be used for n) Setting this to anything other than 0 will enable chromatic dispersion, aka splitting the spectrum into a rainbow of colors. Be warned this is an intensive effect that will greatly increase the number of samples (and photons, if applicable) that are needed!


***


Glass prism. IOR: 1.52, Cauchy B: 0.01;

![Dispersion_prism](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/9d0fe5d3-2e15-4815-8257-2624a59e39cc)


***


### Architectural

This option disables refraction during transmission. The effective result is that transmission will appear as though the glass had an IOR of 1.0, while reflections will use the specified IOR. The resulting glass will show only the transmission/reflection colors, volumes effects, and reflections, and is not terribly realistic. However, it won't look much different for a thin sheet of glass such as a window, and it will render much faster, as there is less to compute.

There are several other important features to architectural mode, besides reducing the necessary calculations of the material. Because there is no refraction during transmission, architectural glass is transparent to shadow rays and alpha, neither of which is the case in non-architectural mode. This is especially important for window glass. Because it is transparent to shadow rays, it is possible to perform direct light sampling through the window to outside light sources, greatly improving the render efficiency. And because it reflects but still propagates alpha, it allows you to have realistic interior reflections and absorption on the windows, while still being able to composite in a backdrop for the view outside of the window. 


***


Glass with architectural option disabled(left) and enabled(right). IOR: 1.52:

![Glass_architectural](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/47d372d9-e768-452a-9c04-d41b0332f6e4)


***


Glass sheet with architectural option disabled (two left) and enabled (two right);

![Glass_sheet_architectural](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/b35a1a05-7f7b-41ed-bbe8-abf987cb833c)


***


### Thin Film

This allows you to define a film coating on top of the glass. This usually results in a rainbow colored reflection. It has two controls, a depth and IOR. The IOR should match that of your film material (Cleaning solution, which can leave such a film behind, has an IOR of ~1.3-1.35, due to being almost entirely water). Refer to the image below to gain the desired effect. 


***

Glass material with a thin film coating starting at a thickness of 10nm and continuing until 2500 nm. Notice that as the film thickness exceeds 500 nm greater and greater thicknesses are required to see any noticeable change. The IOR is 1.333 (water):

![Glass_ThinFilm_10-2500nm](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/e18e793f-7304-4ebb-9815-19e96b079ee4)



***


### Glass vs. Glass2

LuxRender also contains as "Glass2" material which functions essentially as an "empty shell" for a volume. This volume then gives the material its IOR, as well colors in the form of absorption and scattering. It is important to remember that the Glass material can use volumes for absorption and scattering as well, it will simply use its own IOR value, and the reflection and transmission colors will still be used. This is the same way you would use volumes with the other transparent/translucent materials.

In most cases, Glass and Glass2 will be similar in appearance, given the same volume, and IOR settings on the Glass material and the volume being similar. However, Glass2 can accurately calculate the relative index of refraction between two surfaces (such as water in a glass), which Glass requires to be done manually with a 3rd mesh and the user calculating the relative IOR value by hand. The volume system allows for its mediums to be given more specific and technical IOR data than the Glass material, such as using the Sellmeier equation, so Glass2 technically can handle light more accurately than Glass.

On the other hand, since the Glass2 material does not define its own surface, it lacks the Glass material's option for things such as a separate reflection color (for painted surfaces) or using a thin film coating. Depending on your exporter, it may also be more work to set up Glass2 when you just want some generic glassy surface for an object off to the side of the frame.

### Examples

![Glass_with_various_colors_non_volumetric](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/3b05df8c-5495-4f91-bf6b-e34ff5ea160c)

Glass with various colors using reflection and transmission color and no volumes. IOR: 1.52

1. Clear glass. Reflection and transmission is both set to full white.

2. Red glass. Reflection and transmission use same color.

3. Green glass. Reflection and transmission use same color.

4. Blue glass. Reflection and transmission use same color.

5. White-red glass. Reflection is full white and transmission is using a white-red procedural texture. Note that the red color is for the most part at the back side of the glass, i.e where the light ray exits the glass, since the texture is set at the transmission channel.

![Glass_with_various_colors_volumetric](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/13b7df1b-c7b5-4b6d-972c-c4ebb672d5d5)

Glass with various colors using volumes. IOR: 1.52

1. Red volume. Reflection and transmission colors are set to full white.

2. Yellow volume. Reflection and transmission colors are set to full white.

3. Green volume. Reflection and transmission colors are set to full white.

4. Reflection color is blue and transmission color is full white, using a green volume.

5. Reflection color is full white. Transmission color and volume are blueish-pink.

![Glass_with_decreasing_reflection_color](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/80bf063f-53d3-414f-be18-68cb00f4cb24)

Glass with decreasing reflection color. Transmission color remains constant at 0.9. IOR: 1.52. Reflection colors used: 0.9, 0.7, 0.5 and 0.2.

![Glass_with_decreasing_transmission_color](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/e2545f2c-9e5e-4a7b-a2c4-cc3491743abf)

Glass with decreasing transmission color. Reflection color remains constant at 0.9. IOR: 1.52. Transmission colors used: 0.9, 0.7, 0.5 and 0.2.


## Glass2

![Glass2_header_360x360](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/426d9e80-ec76-4dbc-8e26-13fe14746f48)

Glass2 is an updated version of the basic glass material. It is the recommended material for glass, crystals, gemstones, transparent plastics and clear liquids.

It takes its properties almost entirely from the volume assigned to the object using it. It does not even have its own color or index of refraction. Since it takes its IOR from the object's volume properties, it is able to understand the IOR between surfaces to some degree, and due to the nature of the volume system this allows for more specific and technical optical properties than are possible with the older glass material. 

### Architectural

![Glass2_architectural_180x180](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/2a94215a-8429-4ac1-a2fb-31285309b2c6)

This option disables refraction during transmission. The effective result is that transmission will appear as though the glass had an IOR of 1.0, while reflections will use the specified IOR. The resulting glass will show only the transmission/reflection colors, volumes effects, and reflections, and is not terribly realistic. However, it won't look much different for a thin sheet of glass such as a window, and it will render much faster, as there is less to compute.

There are several other important features to architectural mode, besides reducing the necessary calculations of the material. Because there is no refraction during transmission, architectural glass is transparent to shadow rays and alpha, neither of which is the case in non-architectural mode. This is especially important for window glass. Because it is transparent to shadow rays, it is possible to perform direct light sampling through the window to outside light sources, greatly improving the render efficiency. And because it reflects but still propagates alpha, it allows you to have realistic interior reflections and absorption on the windows, while still being able to composite in a backdrop for the view outside of the window.


### Dispersion


***


Glass prism using the Cauchy Fresnel texture. IOR: 1.52, Cauchy B: 0.01:

![Dispersion_prism](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/b830d681-2ea0-4b8a-827b-e85626846739)


***


This enables chromatic dispersion, which is ignored otherwise. Chromatic dispersion is the splitting of the spectrum into a rainbow of colors, such as from a prism. Be warned this is an intensive effect that will greatly increase the number of samples (and photons, if applicable) that are needed! When using dispersion, it is recommended that the volume have a Fresnel texture type other than "constant" as constant does not supply enough information to calculate dispersion accurately. 


### Glass vs. Glass2

LuxRender also contains a "Glass" material which has its own color and IOR values that it will use. Glass can be used with volumes as well, however it will ignore the IOR, and will still add its own transmission color unless this was set to 1.0 (full white).

In most cases, Glass and Glass2 will be similar in appearance, given the same volume, and IOR settings on the Glass material and the volume being similar. However, Glass2 can accurately calculate the relative index of refraction between two surfaces (such as water in a glass), which Glass requires to be done manually with a 3rd mesh and the user calculating the relative IOR value by hand. The volume system allows for its mediums to be given more specific and technical IOR data than the Glass material, such as using the Sellmeier equation, so Glass2 technically can handle light more accurately than Glass.

On the other hand, since the Glass2 material does not define its own surface, it lacks the Glass material's option for things such as a separate reflection color (for painted surfaces) or using a thin film coating. Depending on your exporter, it may also be more work to set up Glass2 when you just want some generic glassy surface for an object off to the side of the frame.


### Example of Glass2 IOR Handling

![Luxball_in_waterglass](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/623bf2dd-7c3c-4549-b7b7-37598653ca31)

This image demonstrates the glass2 IOR handling. There are mainly four different interfaces in this scene (air/glass, glass/water, air/water, and water/LuxBall). You only have to define the volumes (air, water, glass, LuxBall) with the specified IOR. Assign them to the interior, exterior slot respectively in the material for the interfaces. The IOR handling of the glass2 material calculates the right relative IOR.


## Rough Glass

![Roughglass_header-360x360](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/4d744c3e-533f-418f-a0d8-b3c4da7f6aa2)

The Rough Glass material represents a rough dielectric surface. It works well for frosted glass and some kinds of ice.

### IOR

The index of refraction for the material. This value determines the overall appearance of the material, and should be set according to the material you are trying to simulate.


***

Index of refraction examples. From left to right, hydrogen gas (1.000132), ice (1.31), common crown glass (1.519), heavy flint glass (1.805), and diamond (2.41):

![Ior_param_line](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/38ca8ac0-308d-4fae-bbf2-d87cce087f0a)


***


### Reflection Color

This is the color of light reflected from the surface.


***

Rough glass material with RGB all set to 0.0, 0.3, 0.7 and 1.0 for all transmission and reflection combinations. Roughness is 0.075 for all of the images. Note that the bottom left image is an impossibly black material:

![RoughGlassSamples](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/fb297d91-44a3-4d60-ac00-1f18a69fef2b)


***


### Dispersion

Enables chromatic dispersion to be calculated from the Cauchy B value (see below). Setting this to true will enable chromatic dispersion, aka splitting the spectrum into a rainbow of colors. Be warned this is an intensive effect that will greatly increase the number of samples (and photons, if applicable) that are needed! 


### Cauchy B

This is the B value to Cauchy's equation. (The value specified under IOR will be used for n).


### Roughness

This determines how clear the material is by varying the roughness of microfacets. If your exporter uses the exponent to control roughness, higher values are more transparent, with 0 being a matte glass surface. If your exporter uses the direct roughness control, lower values are clearer, with 0 being a perfectly reflective and transmissive surface like the glass and glass2 materials, and .8 being matte. Values between .8 and 1 are an unrealistic "super-matte" and should be avoided.


***

Rough glass with roughness values 0.8, 0.4, 0.1, 0.05 and 0.01:

![Rough_glass_roughness](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/dafb1cf3-5acd-4633-ad17-b90e3894856c)


***
