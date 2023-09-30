LuxRender supports a variety of light types: point lights, spot lights, area lights (also known as emitters) and environment lights. A scene needs to contain at least one light source. Multiple light types can be combined in a scene.


# Light Types


## Area Lights and Mesh lights

Area lights are objects that emit light. They can be used to create all kinds of lights and other glowing objects of various colors. For example, modelling a light bulb and assigning an emissive material to the tungsten wire will result in a realistic light bulb.

Objects only emit light in the direction that the normals of the object's faces are pointing. For rendering speed it is best to use as few faces as possible on emissive objects.

Many 3D packages feature an "area lamp" object. This is generally exported as a mesh light of the area lamp's dimensions.

In most cases, it is recommended to use only mesh lights/area lights and environmental lighting for your scene, rather than point or spot lights. This is because the point and spot lights are not physical and have no real world equivalent. As a result, they tend to produce unnaturally hard lighting and sharp shadows. Avoiding the point and spot lights will help improve the realism of your scene.


## Point Lights

Point lights are infinitely small light sources that emit light in all directions. Apart from their location, the only available setting is color, which can also be used to regulate intensity. 


## Spot lights

Spot lights are infinitely small lights that emit light in a cone shape. Apart from color and location, the width of the cone can be set (as the number of degrees of the center line it will extend), and there is a setting to feather the intensity towards the edge. 


### Projector

A room lit by a single projector:

![Projector](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/37a1240f-5635-4489-a843-44bfe629b652)

An example of point (left) spot (center) and area (right) light types:

![Lights-01](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/989791d5-858c-4821-b44b-89bf28163b34)

Both point lights and spot lights can distribute their light and color according to an image. With spot lights, this results in an effect like something being projected from a diapositive projector or beamer. With point lights, the image map is spherically mapped.


## Environment Lights

Lighting using HDRI maps (left two images), a physical sky and an infinite environment (right): 

![Lightingtypes](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/02ef2a6f-157d-4295-acae-bf2fbc86586e)

HDRI maps by Doug Hammond.


### Sun and Sky

The sun and sky light creates a lighting setup that simulates the light of the sun and atmosphere, based on the direction of a sun light in the scene and a parameter named turbidity which defines the clearness of the sky. Both the sun angle and the sky clearness influence the color of the light. 

Various sun angles result in different sky and light colors:

![Sunsky](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/b544c37f-8073-483f-b2a1-dea1b690e644)

Turbidity settings of 2, 4, 8 and 16, influencing both sky clarity and color:

![Turbiditysettings](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/26a123ee-3beb-423a-b8d9-5f149e86cf57)

The intensity of the light can be set with the gain parameter. This can be useful in scenes where a physical sky is combined with emitter lights. If you want softer shadows try adjusting the relative sun size parameter.

It is possible to use this light with only the sky, or only the sun. The former can be useful to light a scene at night. (Note that the night sky itself will not be very realistic looking, as it will lack both clouds and stars, but it should give convincing illumination to the scene) Sun only is useful for some science fiction scenes which may not take place on planet Earth, although often the distant light is preferable in this case.


### Infinite (Environment Maps)

The infinite light encloses the scene entirely, lighting it all angles. It is normally used for environment mapping, although it can also be used to add a solid color environment.

Environment maps are high dynamic range images that function as a light source. The maps are projected around the scene and emit light; the color and intensity of the light depend on the local color of the map. LuxRender accepts both lat-long and angular (light probe) environment maps.

When using environment maps, using a gamma value of 1.0 (instead of the usual 2.2) is recommended. The exception to this is if you want the environment to look exactly like the map itself did in your image editor. This is probably not the case if you are using an actual HDR map.

It is possible to use low dynamic range images (like JPG or PNG) as environment maps, but in this case you may want to add some additional lighting to your scene to avoid getting a poorly contrast render. This is not necessary with HDR environment maps, which can be used as the only source of light to create a realistic lighting.

For more information on environment mapping, see the Environment Map page.

It is also possible to use the infinite light without any sort of environment map to achieve an even-colored world. If you do not have a fully enclosed scene, and don't plan to use sunsky, it is generally a good idea to add a blank infinite light so that there is something to see in reflections.

If you are using the distant light or sun without sky, the infinite light can be useful for adding in a sky, with or without an environment map.


### Distant

The distant light acts as a point light source beyond all the scene geometry, similar to the sun. You can think of this as a generic version of the sun light (and the infinite light as a generic version of the sky light).

This light is often useful in abstract scenes or in scenes that do not take place on planet Earth. LuxRender's sun light tries to mimic our own Sun's emission spectrum and the color interference of our atmosphere, which would not be correct or desirable in these types of scenes. For scenes that do take place on Earth, it is normally preferable to avoid the distant light and instead use the sun light for the environment, and area lights and mesh lights as support lighting. This is because the Sun is the only light source "on Earth" that would behave the way the distant light does.


## IES Data

IES files contain information about the light distribution of a lighting fixture. These files are typically provided by lighting fixture manufacturers.

A number of IES data files:

![IES_examples](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/5863adfa-5486-4494-a5fe-047c50e0f978)

The main use of IES is measuring real world lamp models, many manufacturers sites offer their IES library for free. Generic IES can also be made with applications like "IES generator". Since IES profiles can be applied to mesh lights and area lights, they can be used to control the light spread angle, much like a spotlight cone. Area lights with the IES profile of a spot will illuminate like a spot but will have a physical size. This will make them easier to balance in intensity with other physical lights. However, to have the physical intensity of a specific IES scaled correctly the IES must be used with point lights (mesh and planes will still make the correct 'shape' , but the intensity will be altered by their power, efficiency and size).

On the left: a single quad mesh light using a "narrow cone" IES : resulting light (from a cylinder) makes "petals" as if the sides were separate spotlights, on the right: a "wide cone" IES makes almost a uniform ring shape. 

![Lightcones2](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/0f472a0e-d2f2-47db-8f08-c2983cf1b5c9)

And these are the corresponding IES diagrams: 

![Iescones](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/1fc503cd-86f6-4bcf-a78c-8d946ce0c6a7)

These simple shapes make light "cones", complex shape make various effects (wall washers , multiple beams..) The diagram: what you see in IES viewers or iesgen4 reads like this: in the center there is the light source. Around it, infinite rays going in every direction (generally represented in 2d, the 3d shape is obtained by visualizing the spinning of the 2D graph around a line in the plane)

Each ray represents the light going out of the lamp in a particular direction (towards the floor, walls, ceiling). The length of the ray is the intensity of light in that direction. The shape you see is made by the tips of all rays.

A circle means intensity is the same in all directions, a thin and tall ellipse means a narrow light cone going downwards (or up). Intensity scale (units): the intensity at all directions affects the overall brightness of the lamp; a light sending rays of maximum intensity (1.0) on a small angle (like a ellipse diagram) will be dimmer than a light with intensity 1.0 in all directions (a circle diagram). Most IES files have a 2D diagram meaning that the light distribution is symmetric all around the lamp axis. Some files have 3d diagram, made by two sections (the 2nd also made on the lamp axis but rotated 90°) they're visible in IESviewer in red and pink. For placing these asymmetric lights in your scene, rotation on vertical axis counts.


There is unfortunately no standard for intensity. It can mean that of a specific bulb (i.e. 40W), a generic power (i.e. 100W and you have to use "gain" in the exporter as multiplier to adjust it). Or in generic IES files can have intensity 1.0 and "gain" is used to specify their power (IES suppliers specify what rule they used on their site or documentation).

Diagram types: that above is a "polar" visualization of the IES with the rays drawn around the center (used in IESviewer and iesgen4) it's the easier to read as it resembles the actual shape of the light. The other possible visualization is a Cartesian (XY) diagram, as used by iesgen3, shows ray intensity on Y and the direction on the X axis (on the left it's intensity in the center of the cone (the light axis), on the right the intensity perpendicular to that ) this is less intuitive but makes easier to draw simpler curves for generic IES. 

Top: the same "narrow cone" IES as before seen in IESgen 3 (xy diagram) Bottom: an IES with similar cone angle but "sharper" (smaller penumbra angle):

![Iesgen3penumbra](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/87eb5c62-0ba3-4abb-8570-945c8e720b93)

LuxRender can also use IES files with both vertical and horizontal angle data:

![3D_IES_13Oct2013](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/b3d9b509-17ca-4345-8cef-e96b00314170)


IES files can also be generated by hand, as the 3D IES file used in the image above was generated by hand. A good place to start is to open an existing IES file and start modifying it. You can find standard IES file format specifications by doing a quick internet search. 

## Color and Spectrum

LuxRender calculates light colors using actual spectral data. When using an RGB color as input, LuxRender will generate a physically plausible spectrum based on the desired color. The implementation is based on a paper by Brian Smits.

However, you can also define a spectrum for the light source in a variety of ways, using spectrum textures. For more information, see the LuxRender Textures page.