# Light Groups

Light Groups is a feature that can greatly help you composite and evaluate the lighting in your scene. It allows you to bundle one or more light sources in groups and change their intensity and color temperature during the rendering process.

LuxRender actually renders the scene using each light group and produces different images. LuxRender then provides controls for how much these images are mixed together.

Light groups are intended to help setting up the right mix of lights, but for any final renderings it is advisable to adjust the light intensity values correctly before starting the rendering. The reason for this is that LuxRender bases the importance of the various light sources on their initial brightness. If a light source is boosted a lot, this will increase the noise level in the image. Also adjustments to the color temperature are an approximation and setting the color temperature right from the beginning will result in a more accurate rendering.

## Usage

The normal procedure for creating light groups is to select each light object (or mesh emitter) and assign it to a group. In the example shown below, we have a scene with lights from the sun, TV and some incandescent lamps, assigned to the groups "sun", "tv" and "spots". When exported and rendered, the light groups interface can be accessed by clicking the "LightGroups" tab. 

## The Interface

* When viewing the "LightGroups" tab in LuxGUI, you should see a panel for each light group in the scene.

* Group: Each panel has a title bar. The Group field shows the name of the light group that you're working with.

* On/Off Button: On the right of the title bar is the On/Off button, which turns the group on or off.

* Minimize: This button minimizes the controls of the light groups to make the interface tidier.

* Gain: The Gain slider controls the intensity of the lights in the current light group. Note of course that the image will be tone-mapped to accommodate the new Gain value. Also note that the Gain value does not control the actual light intensities in the scene file; it simply controls how much of the image containing the light group is mixed with the other images.

* RGB: This check box allows you to change the color of the overall lights in the light group; click the white square box to choose a different color.

* Black Body Temperature: This check box and slider also allow you to modify the color of the light group, this time with a temperature setting. Note that this slider is not the same as the one in the exporter; it adds to the effect. Think of it as a fine tuner for the lights' temperature.

### Light Groups Interface

Light groups interface.

![Light_groups](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/6d1294dc-bd84-48ff-8456-3e6240aea901)

Lamps light source.

![Lightgroups_combined](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/4dcb6af0-0117-47de-bd6e-b797df1356c7)

Light groups interface.

![Lightgroups_lamps](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/a4b914e8-7b98-46a2-8f17-7203018203d5)

Sun light source.

![Lightgroups_sun](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/bc2b7148-26ac-47ce-9146-4fab9e7ddf25)

Sun light source, adjusted color temperature.

![Lightgroups_sun2](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/04b11749-fa1c-48ea-9e76-542d1b44270a)

Combined image.

![Lightgroups_tv](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/30d88e61-fb10-4c40-bf0d-f8112af836f7)
