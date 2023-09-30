# Interface

LuxRender uses a tabbed interface. By default, the Render tab is shown, but there is also a Log tab and a Network tab available. The menu and status bar are always shown, regardless of which tab has been selected.

![tabbed-interface](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/0bf42ad8-1bbc-4fb1-8ed6-9212591e2d1c)

## Menu Bar

The menu bar items are 'file', 'render', 'view' and 'help'.


### File

The file menu contains the following items:

* Open - this lets you open a file with the .lxs extension.

* Open Recent - opens a scene that's been used recently.

* Resume FLM - this lets you open a .lxs file and it's corresponding .flm file in order to resume rendering of a scene.

* Load FLM - this lets you open a .flm file in order to perform post-processing. It will not perform any rendering.

* Save FLM - this lets you save the current render to a .flm file which you can use to resume a render or to perform tonem apping later.

* Save Panel Settings - this lets you save the settings you modified in the LuxRender window (such as lens flare and noise reduction parameters) to be used later for another scene.

* Load Panel Settings - this allows you to load a panel settings file and apply its parameters to the current scene.

* Export to Image - this sub-menu will let you save the current render to a standard image file in several different ways (more details on each option below).

* Exit - this exits the program

Currently LuxRender saves the output at regular intervals into the directory of the .lxs file. This is controlled with settings inside the .lxs file itself and cannot be accessed or controlled within LuxRender. You can change the intervals, which image types are written and settings for each image type in LuxBlend.


### Export to Image

This is a sub-menu under the file menu with the following items:

* Tone mapped Image... - saves the exact image shown in the GUI (with all tone mapping & other filters applied) to a standard image file. You will be prompted for a file name and format. You can choose from PNG, BMP, JPEG and TIFF image types (note: some additional formats supported by Qt can be specified if you use the proper extension, file type is derived from the extension).

* High Dynamic Range Image... - saves the photometric responses at each pixel to a floating point OpenEXR file. This preserves more detail in the image (particularly in the shadows and highlights) and is more accurate but the file will be larger and may require special software to view. Tone mapping and other filters are NOT applied when using this option. At present, only OpenEXR format is supported.

* Light Groups to Tone mapped Images... - If you have multiple light groups defined then this option will save a separate image for each one. Each group is saved by itself with the specified filename and type. The filenames are appended with the name of the specific light group from which it was generated. As before, all tone mapping and other filters are applied for each light group prior to saving.

* Light Groups to High Dynamic Range Images... - Similar to the previous option only high dynamic range, OpenEXR files are created without tone mapping and other filters applied.

* Batch Process... - Use this option to convert a directory of .flm files to images. You are prompted to indicate the input directory containing the .flm files and an output directory to store the generated images. You can select either tone mapped or HDR output and can specify if you want to save individual light groups for each file.

Note: for all of these menu entries (except the 'Batch Process') you must first have a rendering in process or have loaded an existing FLM. When executing a Batch process any rendering in process must first be completely stopped and you will be prompted to save the results before continuing. After a batch process the last FLM processed is loaded into the GUI so any unsaved changes will be lost. 


### Render

* Resume - this will resume the rendering process after it has been paused.

* Pause - this pauses the rendering process.

* Stop - this stops the rendering process. If you resume after stopping, the render will restart (instead of continuing).\

The functionality of this menu can also be accessed by using the buttons at the top left of the render tab. 


### View