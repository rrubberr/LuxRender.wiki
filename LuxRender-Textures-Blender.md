# Blender Procedurals

LuxRender includes an implementation of the procedural textures from Blender. This not only simplifies using LuxRender with Blender, but also allows LuxRender to use a powerful set of a textures to complement its own. Note that these textures are supported within LuxRender directly (thanks to GPL, that is possible). Blender itself does not generate these for Lux in any way, and you need not be using Blender to call them.

## Blender Blend

![Procedural_blender_blend](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/71466836-9d66-4a06-9a60-92726d84b13d)

This is one of the most important procedural textures. You can use blend textures to blend other textures together (with Stencil) or to create special effects (especially with the Map Input: Nor trick). If you use a colour band to create a custom blending, you may have to use No RGB, if the Map To value needs an intensity input.

### Parameters

* lin: a linear progression.
* quad: a quadratic progression.
* ease: a flowing, non-linear progression.
* diag: a diagonal progression.
* sphere: a progression with the shape of a three-dimensional ball.
* halo: a quadratic progression with the shape of a three-dimensional ball.
* flip XY: the direction of the progression is flipped a quarter turn.