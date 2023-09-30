LuxRender supports a variety of light types: point lights, spot lights, area lights (also known as emitters) and environment lights. A scene needs to contain at least one light source. Multiple light types can be combined in a scene.

# Area Lights and Mesh lights

Area lights are objects that emit light. They can be used to create all kinds of lights and other glowing objects of various colors. For example, modelling a light bulb and assigning an emissive material to the tungsten wire will result in a realistic light bulb.

Objects only emit light in the direction that the normals of the object's faces are pointing. For rendering speed it is best to use as few faces as possible on emissive objects.

Many 3D packages feature an "area lamp" object. This is generally exported as a mesh light of the area lamp's dimensions.

In most cases, it is recommended to use only mesh lights/area lights and environmental lighting for your scene, rather than point or spot lights. This is because the point and spot lights are not physical and have no real world equivalent. As a result, they tend to produce unnaturally hard lighting and sharp shadows. Avoiding the point and spot lights will help improve the realism of your scene. 