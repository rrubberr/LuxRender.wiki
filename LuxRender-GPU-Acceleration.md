# GPU Acceleration

LuxRender uses the open GPGPU computing standard OpenCL to allow a variety of "compute devices" (such as graphics cards) in your system to accelerate the render process. The purpose of this page is to help inform users of the features and status of GPU support in LuxRender.

# Introduction to OpenCL

OpenCL is an open specification for computing on "heterogeneous" devices. This means you can target various processing devices in the system simply as an "OpenCL device" and use them for your computation task, regardless as to what kind of device they actually are.

In most real-world situations, that device is a graphics card. However, you can also target the main CPU of a computer. This allows a fallback for OpenCL-enabled applications on systems that do not support OpenCL, as well as allowing a process to pull all resources of the system at once if need be. An OpenCL device can theoretically be any general-purpose computing device in the machine, not just the CPU or GPU. it could be another GPU not attached to any displays, or it could be a special acceleration card, such as a Cell Processor card. 

## Hybrid Rendering

LuxRender's GPU rendering optionally uses a CPU/GPU Hybrid Renderer, available by selecting "Hybrid Path" or "Hybrid Bidirectional."

The problem with using OpenCL is that some functions are difficult to implement within its code. LuxRender's Hybrid Renderer works uses a powerful OpenCL device (usually the machine's graphics card) to handle the brute-force work being fed to it by the regular CPU.

The CPU handles most of the tasks of the render, such as running the interface, sampling rays, and managing the image buffer and effects. The GPU handles the heavy lifting part of rendering: figuring out which pieces of geometry the ray hit. This allows for all the features of a CPU renderer, while running at 2-3 times the speed.

## Pure GPU Rendering

LuxRender includes the SLGRenderer, which packs SmallLuxGPU directly into LuxRender, complete with automatic material and light translation. This mode offers significantly improved performance compared to the Hybrid Renderer, but requires the entire scene to fit in GPU memory. Not all materials and textures are supported in this mode. 

# Getting Started with GPU in LuxRender

To set up GPU rendering, you will need to specify the Hybrid Renderer in the scene file. Most exporters have an option to set this up for you. When using the Hybrid Renderer, the Path and Bidirectional surface integrators are available. It is important to remember that the bidirectional integrator is currently still an experimental work in progress, so its results may not match the results from the normal Bidirectional integrator. It also does not support light strategies aside from one-uniform.

Generally, you should stick to the Path integrator when using Hybrid Rendering for production use.

# System Requirements

### NVIDIA

GPU rendering requires a GeForce 200-series or newer card, or equivalent Quadro card. Tesla support has not been tested, but is believed to work, at least with LuxRender 1.1+.

Note that older or lower-end cards may lack the ray tracing performance needed for the Hybrid Renderer to be faster than a pure CPU renderer. This is primarily a limitation of the technology, and is not likely to improve in the future.

Using the latest available drivers is strongly recommended for best performance and stability.

### AMD/ATI

You will need an HD 5000 series or newer card, or equivalent FirePro model. The HD 4000 series cards are not supported. This is due to a lack of proper driver support by AMD.

Using the latest available drivers is strongly recommended for best performance and stability!.

# Troubleshooting

### LuxRender seems to not render anything, I have blank (checker) or black screen in Blender

Images can be slow to update; you can configure the update speed options (it is same for GPU and regular render modes), or simply wait longer (10 sec - 2 minutes depending on mode), or switch to LuxRender GUI  and view the results in GUI window.

### LuxRender has started, but I get a black screen, and there are no log warnings

Several users have reported issues with setting the OpenCL work group size to 0, which is supposed to be the auto-detect mode. Setting it manually to 64 seems to work around the issue. Also, this can happen when using an ATI HD 4000 series card. While these cards technically support OpenCL, AMD has neglected to support several features on HD 4000 series cards in their recent drivers, and these features are required for running LuxRender.

### I have multiple graphics cards, but LuxRender will only use one

This was a known limitation in the old v0.8 release. This should not be an issue with v1.1+ unless you specifically tell LuxRender to use a single device.

### LuxRender's log does not show my GPU as being found, even though I have a supported card

By default, LuxRender will target OpenCL platform "0". While this is probably the platform that contains your graphics card, it may not be. You can try increasing the OpenCL Platform setting in the exporter/scene file by 1 until the graphics card is used.

### Hybrid is slower than the CPU renderer! Why!?

Being a hybrid CPU/GPU renderer, LuxRender has to deal with some overhead going back and forth between the CPU and GPU. On a simple scene, or with a slow GPU, this overhead may be larger than the speedup from the GPU, resulting in a slower overal render speed.

### The GPU efficiency stat in LuxRender does not match the load reported by my graphics driver

The load shown in the LuxRender GUI is not the computation load on the card as a whole. Rather, it shows the percentage of time that LuxRender is able to keep the GPU fed with rays to trace. In other words, it shows how LuxRender is balancing use between the CPU and the GPU. Since this is specific subset of the GPU's total load, and is only from one application, it will not match what your driver reports. 

Furthermore, remember that LuxRender is a hybrid CPU/GPU renderer. That means that there's a good chance your GPU is being limited by your CPU (or possibly vice versa). It is unlikely that both your normal CPU load and your actual GPU load will reach 100%.

### SLGRenderer says it is only using 1 thread? I have more cores than that!

The "threads" stat shows the number of OpenCL threads being used. You can think of these as individual OpenCL "jobs". These are generally 1 per OpenCL device.

If you have disabled CPU use or don't have an OpenCL CPU driver installed, you will just see 1 GPU thread. If you have several graphics cards, you will see more threads.

### I have strange black regions, or wrong shadows or glitches

There are many possible causes. Some are specific to GPU rendering, and some are not:

* bad model with invalid normals - flip/fix them
* overlapping models with faces in the same place (e.g. Z-fighting) - move them a bit
* bug in OpenCL driver - try another driver version
* bug in SLG Path OpenCL - try the most recent development version (e.g. build from source)
* not enough details in the object - see [New User Tips and Tricks](https://github.com/rrubberr/Flatpak-LuxRender/wiki/**-New-User-Tips-and-Tricks-**)
