# Lens Effects

LuxRender supports several post-processing effects that simulate camera artifacts and imperfections. We tend to perceive a computer generated image as being fake if it looks perfect, or even like something our eyes would see, rather than the more distorted images cameras take.

![lens-effects](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/a396a5d1-10fd-4663-9908-973f664c3a8e)

LuxRender has four built in lens effects: bloom, vignetting, chromatic aberration and glare. The bloom and glare are performed on more “raw” data than would be saved in most image file formats, improving the quality of the effect.

Lens effects that have you "compute a layer" (bloom and glare) are baked to their own layers, this layer will simply be re-composited on each refresh of the GUI. The effects that do not bake (vignetting and chromatic aberration) are re-computed from scratch on each refresh, these can slow down rendering when the GUI is open and they are active. It is best to disable lens effects during rendering unless you are actively working with them.

Refreshing consumes CPU cycles, so it is always best to minimize the LuxRender GUI during a render. This will cause it to stop refreshing the image until it is un-minimized. It will simply render and write to disk at regular intervals.

## Bloom

###### _No bloom._

![No_effects](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/3f7256d2-dfeb-4804-9031-a40fdb659056)

###### _Too much bloom._

![Too_much_bloom](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/cb71a483-5b96-478a-b942-3393a9621cad)

###### _A nice amount of bloom._

![Good_bloom](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/e0a69ac1-f983-4075-9793-7d3482752197)

Bloom simulates the fuzzy fringe of light that surrounds bright objects in photos, which makes bright spots in the image appear even brighter. It is a fairly simple filter, consisting of just two options: Amount and radius. Amount controls the brightness of the bloom effect, while radius controls how far from the light source the bloom extends. (To be more exact, "amount" adjusts the opacity of the bloom layer, "radius" is the blur radius used when the bloom layer is first computed)

* To add a bloom effect, select a radius and click the “compute layer”. Note that computing the effect may take some time. Once the layer is calculated, you can adjust the intensity. Changes to the “amount” slider will update in near-real time, but if you change radius, you must re-compute the layer.

* Note that in most cases, bloom is best used subtly. Too much bloom often gives a bizarre, glowing, foggy look that is often used to simulate the vision of someone who is dazed or suffering from impaired vision.

The bloom effect in LuxRender does not have any sort of "mask" or "threshold". The entire image is duplicated, blurred, and mixed back into the original. This is all performed on the raw HDR data, prior to tone mapping, so it may appear to be masked at times if some objects are extremely bright. As a result of being performed on the HDR data, bloom can also simulate the colored blooming around a light source that has itself clipped to white in the final output image. 

## Vignetting

###### _No vignetting._

![No_effects](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/db91aee6-7aa2-4cd2-afe7-95f1621ed40e)

###### _Vignetting at +0.5._

![Vig5](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/f2d40c72-e593-4e71-906e-ab270c10e0e3)

###### _Vignetting at -0.5._

![Vig-5](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/904b0e5b-8b4b-476a-81d2-1627cfd01075)

Vignetting is used to darken or lighten a “ring” around the outside edge of the image. In real life, this often occurs as an undesired imperfection in lens design. Vignetting can also draw focus into the center of the image and is therefore sometimes applied intentionally.

LuxRender’s vignette effect is calculated on the visible image data. It updates in real time, or near real time on higher resolutions. To use it, simply enable it with the checkbox, then use the slider to adjust the effect. 0 is no vignetting, +1 is a very dark vignette, and -1 is a very light vignette. 

## Chromatic Aberration

###### _No chromatic aberration._

![No_effects](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/8a0d0941-5b57-4e89-a7c4-f6c1fbee96a9)

###### _Chromatic aberration at .3._

![C-aberration03](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/a36b5628-2b9c-4692-9180-fbf6ff97249f)

###### _Chromatic aberration at 1. Pay attention to the edge of the back left (platinum) sphere, and the edge and shadow of the front-right sphere._

![C-aberration1](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/0a1316df-b8ac-42d2-a003-8300fd23042c)

Chromatic Aberration is a lens distortion that is caused when a camera lens focuses different wavelengths of light onto different parts of the sensor. It results in a blurring of objects, and colored edges.

Like vignetting, chromatic aberration works on the visible data; you simply enable it and select an amount. Be careful, as a little goes a long way and this is generally not an attractive effect! It is for “dirtying-up” your render for the sake of realism.

## Glare

###### _The glare effect in action._

![Glare](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/a3a0fe27-4db4-41ea-bdc6-c2147fb99d6b)

LuxRender's glare effect adds “stars” to bright objects, which in a real camera is caused by reflection on the lens diaphragm. This effect works on HDR data, and requires you to compute an effect layer first. This usually takes a long time. The effect has an assortment of controls:

* Amount - This controls how quickly the brightness of the "star arms" falls off along their length
* Blades - number of spikes each star has. if this is an odd number, it will be multiplied by 2. Also, all values 3 and below appear the same, as 6 spikes (3x2).
* Radius - the size of each star
* Threshold - the minimum brightness a pixel must have to be used for the effect. Lowering this will increase processing time, and setting it much lower than .85 or .9 often ends up looking pretty silly anyhow. However, dimmer scenes may need a lower threshold, so start with a high threshold such as .8, and lower it if the you want the effect from dimmer areas.

As with bloom, changing any settings other than amount will require you to recompute the layer, so set them first, then hit compute.
