# Cameras

LuxRender supports three different camera types. The differences between the camera types and the available settings are explained below.

Perspective, orthographic and environment camera:

![CameraTypes](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/af4a1611-dded-4fe2-8e4b-04ec6352d3f1)


## Perspective Camera

The perspective camera is a camera type that is similar to cameras in most 3d packages: it does create a perspective image out of a three dimensional scene, but it does not aim to represent the imperfections and distortions that lenses of photo cameras typically create.


### Field of View

View angles of 70, 40 and 20 degrees:

![Fov](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/7dae2fbc-266b-43e2-a20f-b19350439e5d)

The value for field of view indicates the angle between the camera and the leftmost and rightmost visible points in the scene (or the top- and bottom-most points, if the image is vertical). The exporter normally gets this information from the selected camera in the scene, but the value can be overridden.


### Depth of Field: Lens Radius, F-Stop, Focus Distance, and Light Distribution

Depth of field indicates how sharp (infinite depth of field) or blurred (shallow depth of field) objects that are not in focus appear. For the perspective camera in LuxBlend, this is defined by the "lens radius" which calculates aperture diameter, or the f-stop value, f-stop being 1/focal length, thus larger f-values will result in a smaller aperture diameter and thus deeper depth of filed. The default lens radius value (0) calculates at infinite f-stop, and thus an image where everything is in focus. Larger lens radius values result in a more shallow depth of field.

The alternative method (and only one available in LuxBlend25) is to define an f-stop value in the camera tab (This is the method used on real cameras). With f-stop, smaller numbers create a more shallow depth of field.

Focus distance is the distance between the imaginary plane in the scene that will be in focus and the camera imaging plane. You can either use an object or a distance to set the focus distance. An easy way to use this feature in Blender is to create an Empty object, place it where you want the camera to focus and select it in Depth of Field box. 


***


Various lens radius settings, from left to right: 0, .05, .1:

![Lens_radius_demo](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/dfa30de6-6035-45e1-876e-597111a25d99)

Note that for the different examples, the focus distance is the green sphere in the front. As the lens radius increases, the background becomes more blurry. Lens radius setting is not currently available in LuxBlend25.


***


Various f-stop settings, from left to right: .5, 1.5, and 4:

![DOF_demo](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/d3b8e9da-0f50-44e3-abbe-52ef2acb8d92)

Note that for the different examples, the focus distance is the green sphere in the front. As the F-stop is increased the background objects become more in focus.


***


Uniform depth of field light distribution across the bokeh disk at power settings of 0, 10, and 100, with a six bladed iris:

![Camera_Uniform_Bokeh_Power_0_10_100](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/ce1bd880-c5ba-4cae-88b8-035c1b01780e)

Note that the power setting has little or no effect on the uniform distribution parameter, remaining uniform.


***


Exponential depth of field light distribution across the bokeh disk at power settings of 0, 1, and 10, with a six bladed iris:

![Camera_Exponential_Bokeh_Power_0_1_10](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/7ee22240-cc53-4230-bb8e-ba824195f87f)

Note that at the power setting of 0 the lens closely mimics the light distribution of a catadioptric lens.


***


Inverse Exponential depth of field light distribution across the bokeh disk at power settings of 0, 1, and 10, with a six bladed iris.

![Camera_Inverse_Exponential_Bokeh_Power_0_1_10](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/f09fe1f6-70c8-407d-a19f-74e963d50a73)

Note that this is simply the inverse of the exponential setting, and that higher power settings closely mimic a catadioptric lens.


***


Gaussian depth of field light distribution across the bokeh disk at power settings of 0, 1, and 10, with a six bladed iris.

![Camera_Gaussian_Bokeh_Power_0_1_10](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/25777c64-f60e-43ea-a86d-75f9be1a0ff1)

Note that the power setting has little or no effect on the non-uniform distribution of light across the bokeh disk.


***


Inverse Gaussian depth of field light distribution across the bokeh disk at power settings of 0, 1, and 10, with a six bladed iris.

![Camera_Inverse_Gaussian_Bokeh_Power_0_1_10](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/b3eb5cd9-338b-4c3a-86c7-9af0f5ab0ab4)

Note that the power setting has little or no effect on this no-uniform distribution of light across the bokeh disk.


***


### Shutter

The shutter open and shutter close entries in the .lxs file are typically used for Motion Blur. Check the Motion Blur page for more details.


### Lens Shift

A shift lens is a lens that can move the position of the horizon up or down without introducing perspective distortion in the vertical direction. Amongst others, this can be useful for architectural perspectives where most of the subject is above the horizon.

The unit of measurement for lens shift is the size (either horizontal or vertical, depending which of the two is biggest) of the image. For example, using a horizontal value of 0.5 will result in an image whose left edge is straight in front of the camera.


***


A normal perspective view from a horizontal camera; the same view with the camera tilted vertically; the same view using lens shift instead of camera tilt

![ShiftLens](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/1443b15b-f79e-450c-b4dd-a1e367931be8)


***


### Clipping

Camera clipping hides part of the scene, based on the distance to the camera plane. There are two settings, Start and End. When Start is set to 0 and End to a value bigger than the size of the model, everything will be visible. The geometry that is hidden by the camera clipping is still taken into account for the lighting calculations. 


***


No camera clipping; start set to 30; end set to 50:

![CameraClipping](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/7f1ec871-f1ba-4d5a-adf8-b6bf004eb7ed)


***


## Orthographic Camera

The orthographic camera creates an orthographic projection of the scene. This can be used to create straight projections (like a top view or a frontal view) and axonometric projections.


***


A camera that is looking in a horizontal or vertical direction creates a projection, a tilted camera creates an axonometric view:

![OrthographicCamera](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/27759b17-b7dc-4d64-b670-5a829be3baff)


***


### Scale

The scale value sets the scale of the view. The scale number indicates how many model units fit in image. For example, at a scale of one, one model unit will fit exactly in the width of the image (or the height, in case the height is bigger than the width) and at a scale of one hundred, one hundred model units will fit in the image. 


### Clipping / Depth of Field / Focus Distance / Shutter / Lens Shift

These settings work the same way as the perspective camera settings. 


## Environment Camera

The environment camera creates a 360 degree image from the current camera position. If the camera is completely horizontal, this results in a panoramic image. Amongst others, this can be used to create high dynamic range environment images for image based lighting.


***


Rendering generated with an environment camera:

![Environmentcamera](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/456e8295-98c4-4141-9872-cc34f1bae810)


***


### Clipping / Focus Distance / Shutter

These settings work the same way as the perspective camera settings.

