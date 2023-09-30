![tabbed-interface](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/0bf42ad8-1bbc-4fb1-8ed6-9212591e2d1c)


Welcome to the Flatpak-LuxRender User's Manual! These pages are intended to supersede the now-defunct LuxRender Wiki, which has been offline since 2018.

Much of the content contained herein has been copied from that resource with only minor changes, such as to reflect new features and functionality.

# Introduction to LuxRender

LuxRender is a physically based and unbiased rendering engine. Based on state of the art algorithms, LuxRender simulates the flow of light according to physical equations, thus producing realistic images of photographic quality.

The program is based on the PBRT project, but differs from that program by focusing on production rendering and artistic efficiency instead of scientific purposes. LuxRender is free software - both for personal and commercial use - and is licensed under the GPL.

LuxRender comprises an interactive user interface and exporters for various 3D programs, including Blender, 3ds Max and XSI. Additionally, a command line tool is available. For developers we provide a C/C++ API that allows embedding LuxRender into third-party applications.

# Goals and Philosophy

1. LuxRender is a physically correct, unbiased rendering engine. This means that LuxRender does not use tricks to imitate real world behaviour: all calculations are done according to mathematical models based on physical phenomena. Unbiased rendering engines have both advantages and disadvantages - generated images are very realistic but take a long time to produce; physical correctness limits artistic freedom. In LuxRender we will always make the 'unbiased' design choices.

2. More than just a toy or an experimental sandbox, we want to create a robust high-end production renderer, directly usable by artists, with the tools and features they need.

3. LuxRender is and will remain free software. This is a matter of freedom: we believe people should be free to use LuxRender in all ways that are socially useful.

4. Users are the center of the project: software without a community is an empty seashell. People who are using, testing, reporting bugs, proposing features or even simply commenting results are committing their time doing it. Participation is essential as it forms the living heart of a project.

5. An undertaking like LuxRender is the sum of hundreds of people sharing their knowledge in computer graphics papers, books, websites, university courses etc. Here we are just playing with their ideas, not seeking personal fame. Among all these people, LuxRender started particularly thanks to Matt Pharr and Greg Humphreys and their excellent book and project. We are PBRT's child.

6. We hope LuxRender will be more than just a piece of software, but also a human adventure in creating positive scientific, artistic and friendship exchanges.

# Features

* Fully spectral, physically-based core.

* Multiple rendering algorithms, including Kelemen-style metropolis light transport, photon mapping, and direct lighting.

* Physically-based materials, including realistic simulations of metal, glass and car paint as well as traditional matte and glossy materials.

* Spectral lighting system, including Gaussian and blackbody color definitions as well as RGB.

* Light Groups allow for instantaneous preview and calibration of scene lighting.

* Object-based participating media, for absorption, atmospheric effects, and unbiased multiple scattering (SSS).

* Perspective, orthographic, and equirectangular cameras, with simulations including motion blur, depth of field, film response, bloom, and glare.

* High dynamic range CIE XYZ frame buffer, which can be saved to disk to allow renders to be merged and resumed.

* Built-in job queue and cooperative network rendering.

* 100% free and open source, for both personal and commercial use, licensed under the GNU GPL version 3. 

# Physically Based, Spectral Rendering

LuxRender is built on physically based equations that model the transportation of light. This allows it to accurately capture a wide  range of phenomena which most other rendering programs are simply unable to reproduce. This also means that it fully supports high-dynamic range (HDR) rendering.

###### _Image by "kls"._

![Fp06_physbasren](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/ef442133-e805-43c8-8569-b444b1de1a56)

The core of Luxrender is fully spectral. Unlike other rendering software, which only operates on discrete colors (such as red, green and blue), Luxrender uses individual wavelengths. This allows LuxRender to correctly deal with wavelength dependent effects, such as  dispersion, or accurately capture the color of fluorescent lights. It also makes the rendered images look more natural.

# Optimized Rendering Methods 

LuxRender features various render algorithms. Depending on the kind  of scene and whether you're rendering a single image or an animation,  choosing the rights algorithm can speed up rendering significantly.

###### _Image by "kls"._

![Fp06_optimrenmeth](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/d534978f-05d3-4e2c-be7d-ef193f475153)

For simple scenes and exteriors path tracing is usually the most efficient method. Bidirectional path tracing combined with Metropolis  sampling gives excellent results for interiors and other scenes with complex lighting.

For animation rendering, there is an option for a low discrepancy (quasi-random) sampler that provides simpler noise control between frames. When speed is more desirable over perfect real-world accuracy, there is also an option for photon mapping.

# Materials & Textures

LuxRender features a variety of material types. Apart from generic materials such as matte and glossy, physically accurate representations  of metal, glass, and car paint are present. Complex properties such as absorption, dispersive refraction and thin film coating are available. 

###### _Image by "J. Peter Lloyd"._

![Fp06_materials2](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/d59ea119-0ea6-4169-90b7-0bbb45f9b63e)

All materials can be mixed and modified using textures, even recursively. LuxRender supports both procedural textures and image textures (in common file formats, but also HDR). Most material properties are texturable, and all materials support bump and normal mapping.

# Lighting

LuxRender supports emitters and environment light sources. All light sources can be either a constant color, a texture or a user defined spectrum – for example a blackbody color temperature. For optimal realism, it is recommended to use meshes emitting light instead of point or spot lights.

###### _Image by "Asbjørn Heid"._

![Spectrum](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/a0816929-6c01-4c1b-992c-997f77ad0bf8)

Photometric data in the form of IES diagrams can be used to accurately define the light distribution pattern of a light source.

As environment light, one can use a HDR image, a physical sun/sky system, or use distant and infinite lamps as a generic sun and sky. Using light groups, one can interactively adjust the color temperature of any light source during rendering. 

# Light Groups

By using light groups, one can output various light situations from a single rendering, or make adjustments to the balance between light  sources in real time. For each light source, intensity and color temperature can be adjusted on the fly.

###### _Image by "psychotron"._

![Fp06_lightgroups](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/20a50280-e6cb-4c45-b10d-68b5a3146a54)

It is also possible to export the light contributions of each light group as separate passes, as  either low or high dynamic range.

# Volumes

LuxRender includes a powerful volume system capable of physically accurate absorption and scattering. Absorption can be defined by  wavelengths or spectral tabulated data as well as RGB values, and scattering supports either single or multiple scattering with user-defined asymmetry.

###### _Image by "Eros"._

![Volumes_Features](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/7b555b6a-4f11-4c29-a067-59894011bf0b)

The volume system is object-based, using the mesh as the volume  bounds. This allows simple setup for internal volumetric effects, such  as subsurface scattering or volumetric color absorption.

The system also allows you to define the volume a ray exits into as it leaves an object. This allows for atmospheric scattering effects, and automatic calculation of relative index of refraction.

# Subdivision and Displacement 

Using displacement, detailed shapes and patterns can be rendered with relatively light models. LuxRender supports subdivision, so detailed displacement can be realised on simple meshes.

###### _Image by "Radiance"._

![Fp06_displacementmap](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/6960fe92-2689-4c54-a2dd-44c5415d77c5)

For fine details, LuxRender also supports micropolygon displacement. This allows displacement to be calculated on the fly as the ray strikes the mesh, rather than performing the calcuations in advance and storing the result in memory. This allows displacement without large memory use.

# Queuing and Network Rendering

LuxRender features support for cooperative cross-platform network rendering. Whether it is on a local network or over the internet, multiple computers can render together, both on animations and on single images. There is no limit on the number of computers that can work together. LuxRender includes a built in system to queue multiple scene files to render in sequence.

###### _Image by "Enrico Cerica"._

![Fp06_networkren](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/ad05c55b-a510-41f0-a919-f1b90011e99b)

Render servers can run a minimal version of LuxRender for maximum efficiency, while the whole render farm can be managed easily using LuxRender's graphical interface. 

# Instances

When working on huge projects with multiple copies of the same object, LuxRender's support for instances significantly lowers memory consumption.

###### _Image by "Phil Beauchamp"._

![Fp06_instances](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/e685b900-30d4-4bf4-9123-1b6a90db02ce)

# Cameras

Apart from the ubiquitous perspective camera, LuxRender supports orthographic and environment cameras. Using the orthographic camera, one can easily render a front or top view of a model, which can be very convenient for architects. The environment camera can be used to produce 360° panoramas or to produce HDR environment maps for image based lighting. 

###### _Image by "Radiance"._

![Fp06_cameras](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/abb1106d-a1df-4919-bc98-d1107e0b6068)

# Motion Blur, Depth Of Field and Lens Effects

LuxRender features true motion blur, both for the camera and individual objects. Just animate the camera or object, set the shutter time and you're done. Object movement is described in absolute time rather than simply over the exposure time, allowing real-world control of shutter time and resulting blur strength. Multiple-steps for curved-trail blur is also supported.

###### _Image by "J. Peter Lloyd"._

![Helicopter](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/71a613d1-2315-429e-94c5-876bf7308f7c)

By setting parameters such as focus distance, f-stop and number of aperture blades, depth of field can be controlled, including true bokeh.

While your rendering is running, you can add post process effects like bloom, glare, chromatic aberration and vignetting, giving the image a final touch of photo realism. 

# Tone Mapping

Internally, LuxRender stores the result of all light calculations as high dynamic range values. Using either linear or non linear (Reinhard)  tone mapping algorithms, these values can be converted to a ordinary low dynamic range image. This process can be influenced in real time, while a histogram aids in finding optimal settings.

###### _Image by "moure"._

![Tonemapping_Features](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/ce3808f1-f526-4de6-bce7-89b44027fa3e)

To minimize the amount of post processing after finishing the rendering, LuxRender can save the output image in various color spaces and any gamma.

# Image Denoising

Two noise reduction filters are included in LuxRender: GREYCStoration and Chiu. Using these filters can shorten the time needed to reach your desired render quality.

![Fp06_denoise](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/3996fa4c-5287-4e61-a2c6-f4bdc6427445)

# Fleximage (Virtual Film)

LuxRender's virtual film allows you to pause and continue a rendering at any time. The current state of the rendering can even be written to a file, so that the computer (or even another computer) can continue rendering at a later moment.

![Fp06_fleximage](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/f00c2d5f-f435-4dfe-a633-b97595e3b8d9)

# License

LuxRender is and will always be free software, both for private and commercial use. It is being developed by people with a passion for programming and for computer graphics who like sharing their work. We encourage you to download LuxRender and use it to express your artistic ideas.

###### _Image by "J. Peter Lloyd"._

![Fp06_license](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/c09e6237-cd9a-4458-bf98-5445dbb1a3a3)

LuxRender is an open source program. The source code of the program is freely available under the terms of the GNU General Public License version 3 as published by the Free Software Foundation.
