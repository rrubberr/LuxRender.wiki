# Motion Blur

The motion blur effect in LuxRender is achieved by using a special, animated transform that describes an object's movement over the course of the frame.

## How to do it

Simply animate your object normally, and enable motion blur in your exporter. if you just want motion blur in a still, some people find it easier to simply make a two-frame animation: Start on frame one and insert a key frame for all of your objects that will be moving. Move to frame 2. Now move/rotate your objects and insert another key frame. At this point you may want to switch back and forth between frames 1 and 2 to make sure everything is moving the way it should. Go back to frame one. Set Luxrender to use motion blur, select objects/camera, select your shutter speed, select your blur type, then render like a normal still image.

Other people find it's easier to get the movement right if you animate the object over a number of frames so it moves at real-world speeds. No matter the method, motion blur will always use the motion over a single frame.

## Limitations

At this time, motion blur doesn't support mesh deformations (modifications to the mesh shape), but only object transformations (moving, scaling, and rotating).

However, there is a workaround for these limitations which is described in "Alternate method" section down below.

## Settings

* Shutteropen. This is a float telling luxrender when to open the camera shutter.

* Shutterclose. This is a float telling luxrender when to close the camera shutter. Longer duration between shutter open and close means more blur.

* Shutterdistribution. This is a string telling LuxRender what kind of blur to apply. Valid values are "gaussian" and "uniform".

* Subdivisions. Most exporters will also configure a number of steps to use. Internally, motion blur is set via special animated transform, listing the objects transformation at several points in time. This setting will configure the number of points in time set for each object. At least 2 subdivisions (three steps in total when adding the initial step) are required for curved trails.

## Example

![Motion_blur](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/56e5e789-effe-4fd2-aad3-1bf1bc5ead09)

Motion blur of an object.

![Motion_blur_camera](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/75a38ae4-269d-474d-9965-b06b4ee08ec7)

Motion blur of the camera.

## Alternate Method: Subframes

The only way to overcome current limitations of LuxRender motion blur (short of postprocessing in graphics editor) is using subframes -- most like some other renderers implement motion blur, e.g. Blender Internal Renderer. Subframes are additional keyframe positions for the moving/deforming object between the starting and final position. More the subframes, more fluent (less discreet) will be the motion in the resulting image.

### How to do it

Lets say you're going to use 10 subframes. Then between the first and the final position of object movement add 10 intermediate frame positions. For each subframe you can freely transform an object or deform its shape, but do this subtly to not have discreteness.

In the exporter of your choice set Halt SPP to 0.1 or 0.15 of the desired SPP for the final image (thus if you want to reach 5000 SPP for the final, set Halt SPP for each subframe to 500-750; if you're going to use not 10, but 25 subframes, correct the values accordingly to 0.04 - 0.06 of the final SPP) and activate FLM file saving. Now render the scene as an animation. You may also want to enable motion blur to make it smoother, but keep in mind the limitations of the normal motion blur listed above. When all frames are finished use the command line luxmerger tool (which is shipped with LuxRender) to merge all of the flm files together into the final film file. This can be done with a single command from the command line. You can now load the completed flm in LuxRender and export to an LDR or HDR image. 

![Subframe_moblur](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/58970613-5dd5-41bd-b4db-dbd6079f0a2e)

Or alternately perform an export only of each subframe after the first, then change the name to match that of the original frame and then render, this will negate the need to merge flm files, but will prevent you from further rendering of the subframes if you find it is not enough. 

### Limitations

With this approach you can workaround all current LuxRender limitations like no motion blur for emitters. However fast moving objects may require quite a lot of subframes and even then some discreteness (individual frames) will be visible. 

