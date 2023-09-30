# Render Settings

This page contains an overview of the inner workings of the rendering engine and expands on the use of various variables. Although it may be interesting and useful for advanced users, the information presented here is not strictly necessary to generate nice looking renderings - usually using presets results in a sound selection of settings. 

## Introduction to LuxRender's Rendering Process

The goal of the rendering process is to create an image that is very close to how a scene would look in the real world. In order to achieve this, the way light behaves should be replicated. Luckily, light has been studied rather well and there is even a known formula that describes the behavior of light pretty accurately. Calculating the solution to this formula is what LuxRender does.

The way LuxRender approaches the process is by painstakingly calculating the illumination values at huge numbers of points on the camera surface - one by one. The principle of finding the illumination value for a certain point can be depicted like this:

![Scheme_rendering](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/2d090b48-4f27-4eba-b6e3-74a04de91df2)

Schematic view of the rendering process: 1 = camera surface, 2 = camera, 3 = scene geometry, 4 = light source, 5 = path.

The first step in the process is to define points on the camera surface for which the light intensity should be calculated.

Once a point is chosen, a surface integrator constructs a ray between a light source and the camera surface, taking the characteristics of the camera into account. The ray may be a direct straight line, but more typically a ray is reflected by multiple surfaces before hitting the camera plane.

The calculation of the reflection direction of a ray on the surface of an object is complicated somewhat by the fact that light is typically scattered in various directions when reflecting on a surface. Instead of splitting up the light beam into multiple directions, a single direction is chosen, based on the surface material's reflection properties and probability. Based on the light source brightness and material properties, the integrator calculates the resulting light intensity on the camera surface.

After the surface integrator has done its work, the volume integrator will calculate the effect of participating media (such as smoke) and adjust the calculated light intensity for this effect. This results in the final light intensity on the desired point of the camera surface, to which we will refer as sample.

After a number of samples has been calculated, an image needs to be generated. The filter decides to which pixels a calculated sample contributes. The tone mapping process converts calculated light intensities to color values of pixels.

# Renderer

The renderer is a "container" of sorts for the system outlined above. Each renderer contains a different set of surface integrators. The different renderers are to accommodate differences in how the surface integrators go about their work, as follows:

## Sampler

The sampler renderer is the "classic" LuxRender, it contains all the surface integrators present in versions prior to 0.8. It is a standard, CPU-based ray tracer. 

Available surface integrators:

* Direct
* Path
* Bidirectional
* ExPhotonMap
* Instant Global Illumnation
* Distributed Path 

## Hybrid Sampler

Hybrid sampler is a modified form of "sampler" that supports GPU-acceleration via OpenCL and the LuxRays Library. Hybrid sampler will use your computer's graphics card to handle calculating the ray's actual flight through the scene, freeing your CPU to handle things such as the filter and sampler. The available surface integrator, path, has the same settings as its counterpart in the regular "sampler" renderer, with the exception of light strategies. Path supports the "all", "auto", and "one" strategies.

Available surface integrators:

* Path 

## SPPM

SPPM is an experimental stochastic progressive photon mapping integrator. It perform a series of photon mapping passes, refining the image progressively. See the SPPM page for more info.

## SLG Renderer

The SLG renderer packs SmallLux GPU directly into LuxRender with automatic scene translation. This mode allows for pure GPU rendering with a limited subset of lights and materials. See the GPU page for more information.

# Sampler

A critical part of the above process is how to pick the location of a sample and which direction to select when reflecting a ray. These, and many other similar decisions, are based on "random" numbers. The sampler is responsible for generating all the numbers needed for a sample. A good sampler will distribute the numbers evenly (both within each sample and between samples), while avoid forming predictable patterns.

LuxRender's samplers can be divided into two categories: "dumb" and "intelligent". The "dumb" ones will generate samples, that is, pick locations and directions etc, without looking at the resulting sample values. That is, there's no feedback. The "intelligent" ones generate samples based on the results of the previous samples.

As "dumb" samplers don't analyze the values of calculated samples, they are a bit faster than the intelligent ones. However, except for very simple scenes this advantage gets lost as the rendering itself will be less efficient. This is especially noticeable with many light sources or specular materials and caustics. On the other hand, due to their non-adaptive nature, "dumb" samplers usually behave in a more predictive manner.

Therefore, for most regular scenes using an "intelligent" sampler is recommended. The "dumb" samplers are recommended for animations (where their predictive behavior is needed), really simple scenes or quick previews. 

## Metropolis

The metropolis sampler is an "intelligent" sampler that uses the Metropolis-Hastings algorithm and implements Metropolis Light Transport. The metropolis sampler tries to "seek the light". This makes it a good choice in almost all situations. It does this by making small random changes to an initial reference sample and looks to see if the new sample is more interesting, I.E. provides more light. If it is not, then the sample is discarded and a new sample is taken. If the new sample is a nice bright sample, metropolis will adopt the sample as the new reference sample. Then it explores the surrounding area using very small path mutations. This process of changing a sample is called a small mutation. This behavior can also lead to fireflies (overly bright spots in the image).

This process of mutation allows the metropolis to efficiently locate and explore paths which are important. However in order to avoid the sampler getting stuck on some small but very bright area it will once in a while generate a completely random sample and force this to become the new reference sample. This is called a "large mutation".

The "maxconsecrejects" (Maximum Consecutive Rejects) parameter controls when to generate a path mutation. The default value is 512, so if 512 samples are discarded it generates a new path mutation (time to look somewhere else). Then the "lmprob" (Large Mutation Probability) parameter is used to determine the chances of generating a large path mutation (new completely random sample from somewhere else in the image) or a small path mutation (something nearby). Before a sample is added to the film, the metropolis sampler decides if the sample should be accepted as the new base for mutations or rejected (the previous sample is then used instead). Lowering the maxconsecrejects parameter introduces bias and mutes light sources and caustics. For caustics higher values are better. Raising the lmprob value also introduces bias, setting it to 1 turns metropolis into a dumb random sampler. Lower values are less biased and will produce a more realistic result. Be careful not to bring this too low or it may introduce undesirable effects.

LuxRender's metropolis sampler is based on Kelemen's paper "A Simple and Robust Mutation Strategy for the Metropolis Light Transport".


## Sobol

A progressive quasi-random "dumb" sampler. It distributes samples in an even but random fashion, using a sobol sequence. Sobol is the best choice when you want a "dumb" sampler, such as simple scenes. It also offers excellent performance with GPU rendering, where metropolis can be slow. Unlike the lowdiscrepancy sampler, sobol offers a continuous even distribution of pixels, regardless of how many samples per pixel are used, and can be stopped at any time. It is based on Blender Cycles' sobol sampler.

The sobol sampler does not have any parameters besides the noise-aware options. 

## Low Discrepancy

The lowdiscrepancy sampler is a quasi-random "dumb" sampler It uses [0,2] quasi random sequences for all parts of the engine. That means it works in power of 2 sequences of samples. This can make it awkward to control, and can reduce quality when multiple sequences are used. The sobol sampler does not have these limitations and generally should be used instead.

Within the lowdiscreapancy sampler there are various pixel samplers, which controls the order in which the pixels are sampled. The default is "Vegas" but "hilbert" is very popular and the default for animation settings in luxblend. Valid values for pixelsampler are hilbert, linear, vegas, lowdiscrepancy, tile, and random. Vegas, lowdiscrepancy, and random all take samples from random points around the image then select new random points to sample. Hilbert, linear, and tile all take the complete number of samples before moving on to the next section, in other words your image will not be fully filled covered right away. The 'lowdiscrepancy' pixel sampler is recommended for progressive rendering, 'hilbert', 'linerar', and 'tile' is recommended for tiled rendering. 

### Parameters

Pixelsampler

* The linear pixelsampler completes one row of pixels each one with [pixelsamples] number of samples taken before moving on. Then the next row is sampled and so on.

* The tile pixelsampler renders a 32x32 pixel square using linear before moving on to the next square to the right, when the end of the row is reached it moves down to the next row of 32x32 pixel squares. Should perform slightly better than "linear" due to cache coherency.

* The hilbert pixel sampler renders smaller squares of pixels and crawls around the image. It starts in the upper left, moves right, then down, once it is near the bottom it swings right again, then back up, once at the top it moves to the right again then down to the bottom and finishes the very bottom when it gets there. It's kind of a zigzag pattern that resembles the flight path of a drunken butterfly. Should perform slightly better than "tile" due to cache coherency. 

Pixelsamples

* The "pixelsamples" parameter controls how many samples the sampler will compute at once for a given pixel. Number of samples per pixel, per pass. The default value is 4. It must be a power of 2 (i.e. 2, 4, 8, 16...) otherwise it is rounded up to the nearest power of 2. So a pixelsamples setting of 42 will be automatically shifted internally to 64. The higher the value, the better the stratification and the quality, however it will increase the time per pass correspondingly.

## Random

The random sampler is the simplest sampler. It generates completely (pseudo-)random sample positions, resulting in low convergence speed. This sampler is only intended for testing and analysis purposes by developers.
Parameters

Pixelsampler

* Which pixel sampler to use. Default is "vegas". 

Pixelsamples

* Number of samples per pixel, per pass. Default is 4. Higher values will improve quality, however it will increase the time per pass correspondingly. 

## ERPT

The Energy Redistribution Path Tracing sampler is similar to the Metropolis sampler and is based on an Energy Redistribution scheme. It mutates samples which show good contribution, but instead of randomly walking over samples returned, it keeps a pool of image space samples. These image space samples, called chains, are mutated a number of times before the pool is updated.

## Noise-Aware Sampling and User-Driven Sampling

LuxRender's samplers (except for erpt) have an additional feature to help them "focus fire" in order to refine a render. This function works by applying adding an additional channel to the framebuffer that acts as a "heat map" of where the sampler should add rays. There are two ways this map can be defined, noise-aware sampling and a user-defined map (either a pre-loaded one, or with the refine area tool). 

The first method for generating the sampling map is to let LuxRender attempt to generate one itself based on the noisy regions of the image. This can be enabled with the "noise aware" option on the sampler. At a predetermined interval, LuxRender will evaluate the perceptual noise level in the rendered image. The map that is generated here will cause LuxRender to focus its samples on the areas it sees as being more noisy.

Note that noise-aware sampling may not always be effective with the bidirectional integrator, as it has no control over bidir's "light tracing" side. Noise that comes from variance in the light path (such as caustics or areas that are only lit indirectly) may not clear even if focused on.

LuxRender also allows the user to define a sampling map themselves. You can pre-load one by supplying an OpenEXR file (of the same dimensions as the render) for the "user sampling map" parameter. Additionally, the LuxRender GUI has a tool for painting a map over your render as it runs, found in the "refine area" tab. User-driven sampling does not require the "use noise aware" option to be enabled, but if both are enabled, a combination of the noise-aware map and the user-set map are used. See Refine Brush for more info on the refine-area brush.

Note that neither map replaces the normal behavior of the sampler entirely. For example, the metropolis sampler with noise-aware enabled will "steer" using a combination of a pixel's brightness and noise level.

# Surface Integrator

Surface integrators are central to the rendering process; they construct paths between light sources and the camera surface and calculate the incoming light intensity. The choice of the best integrator depends on the type of scene that needs to be rendered - for example, interiors usually benefit from a different integrator than exteriors.

## Bidirectional

The bidirectional integrator works by tracing rays both from the light towards the camera ("light path") and from the camera towards the light ("eye path"), hence the name. After it has generated a path in each direction, it will form new paths by trying all possible connections between the two original paths. In other words, it looks for a place where an eye path hit something within a line of sight of a light path hit point. This means that it is able to overcome the major problem with regular path tracing: finding the light sources.

The bidirectional integrator is unbiased, and considers all types of light interactions. It is suitable for interior renderings and other scenes with "difficult" lighting.

![Scheme_rendering](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/2aab43d1-1d9b-455c-8a16-7b25a6a0d4db)

### Parameters

Eye Depth

* Maximum number of bounces of the eye path. The higher the value, the more complicated indirect lighting will be considered, however at a cost in speed (how much depends on the sampler used). If this value is set very low, the result may be biased. 

Light Depth

* Maximum number of bounces of the light path. As with the eye depth, the higher the value, the more complicated indirect lighting will be considered, however at a cost in speed (how much depends on the sampler used). If this value is set very low, the result may be biased. If your scene contains mostly direct lighting, you may be able get a small speed boost without any detrimental effects by setting this lower than the eye depth. In most other cases, eye depth and light depth should be equal 

Light Ray Count

* Number of light rays traced per sampled lamp. This control acts a multiplier on the effect of light path strategy (see below). Once a lamp gets ready to fire, it will launch a number of light rays equal to the value set here. For example, if you set it to 3, and are using the "all" light path strategy, each lamp will start 3 light paths. Higher numbers of light rays shift the contribution away from the eye paths, which can signifcantly speed up situations that light tracing is more effective for, such as caustics and indirect light. The light rays cannot solve reflections or refractions, however. These require eye rays, so setting this value too high can cause excessive noise in surfaces requiring many eye rays, such as rough metals. Also, all things being equal, eye paths are more useful since they allow adaptive sampling and are always cast in a useful direction. As a result, raising light ray count above 1 can do more harm than good in some cases. You should experiment with several small values (such as 1, 3, and 5) while rendering for a fixed amount of time to determine the best value for your scene. 

Russian Roulette

* Determines the Russian Roulette strategy. The Russian Roulette technique is used to avoid spending time considering "unimportant" paths. This is done by terminating a path at an earlier stage. The default is efficiency, which tries to optimize the overall efficiency by considering past sample values. The alternative strategy is probability which will determine at each bounce if the path should be continued based on a fixed probability. This will significantly speed up rendering but may introduce more noise in the result. If set to none paths will be terminated based only on the bounces parameter. This is very slow and not recommended (most paths are terminated quickly, only a few need to run all the way). 

### Light path strategy

This option determines the strategy that will be used to decide which lamps start a light path. It is similar to the normal light strategy option used for shadow rays. (The bidirectional integrator uses this option as well to configure the eye path. Most of the time, you will want to use the same strategy for both)

Auto

* Uses the "all" strategy if there are fewer than 5 lights in the scene, otherwise it will use the "one" strategy 

One

* Chooses a single light at random to start the light path. 

All

* All lights will start a light path. 

Importance

* Chooses a single lamp, based on the "importance" value set by the user. By giving a light an importance value of 0, you can prevent it from starting light paths. For dim lights that have little effect on scene illumination - such as indicator LEDs on a device in a well-lit room - this can improve performance significantly. 

Power

* This strategy functions similarly to Importance, but it also takes into account the power of the light. The final probability of a light being chosen is its power multiplied by its importance 

All Power

* Starts a number of light paths equal to the number of lamps, and distributes them according to power and importance 

Auto Power

* Uses the "all power" strategy if there are fewer than 5 lights in the scene, otherwise it will use the "power" strategy. A power/importance version of the basic "auto" strategy 

Log Power

* Modified version of Power that uses the logarithm of a lamp's power. 



