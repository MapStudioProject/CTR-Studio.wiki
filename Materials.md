3DS materials are handled by a fixed pipeline (similar to Wii/Gamecube) instead of using fragment shaders. 

The materials are built using combiners and stages which determine how to display the material.

![image](https://user-images.githubusercontent.com/13475262/188322581-8cb22022-750d-45e2-9306-6ff988c96f23.png)

This is the example of a very simple material. PixelL is shading/lighting. It multiplies by the texture to get a shaded output with texture.

This guide will be split into 5 parts.

- Texture Maps (configures what textures to use)
- Colors (configures emission, ambient and specular colors)
- Render State (transparency toggling)
- LUT editing (Lighting gradients that configure specular/fresnel lighting)
- Combiner UI (combines everything together)

## Info

![image](https://user-images.githubusercontent.com/13475262/188328483-79c51589-53f5-42af-8d4b-6324598be9cf.png)

Face Culling - Controls what face to hide. Hides the back face by default. Set to *Never* to show both faces.

Enable Fog - Uses fog if the game supports loading them for the model.
Light Set - Determines what light ID to use. The lights are handled game specific. MK7 for example has a seperate light file for tracks.

## Texture Maps

![image](https://user-images.githubusercontent.com/13475262/188327351-01be2e9c-4a30-477b-a7dc-67ecea8f2375.png)

Texture maps configure what texture to display on the material (when used in the combiner section).

### Changing

To select or change the texture, you can click this button. It will give you a list of all current textures loaded.

![image](https://user-images.githubusercontent.com/13475262/188327442-8b56a6b5-134e-4aa5-a54f-085d1d4f25c2.png)

Or you can type in the name manually.

![image](https://user-images.githubusercontent.com/13475262/188328413-bc511319-61ef-4aab-9323-32c116848314.png)

### Wrap Modes (Mirror, Repeat)

### UV Config

![image](https://user-images.githubusercontent.com/13475262/188328196-062ffedb-89b9-42a2-9e0b-604a6d45b252.png)

Mapping Type - Controls how to display the texture onto the model. UV Coordinates is default. Projection map and other types can do more fancy effects but may not display in the 3D view currently.

UV Layer - Determines what UV layer to use. Some games use the second one for shadow maps so you can have one UV for base texture, second for shadows.

### Transforming

![image](https://user-images.githubusercontent.com/13475262/188328157-44bb0d11-fe56-4fa9-a0d7-f0b5fa814f8d.png)

Simply controls the scale, rotation and translation of the UVs. The transform method is based on different 3D programs.

### Filtering

![image](https://user-images.githubusercontent.com/13475262/188327597-58086b71-2f04-447e-a979-7df92d6f7134.png)

This mode is how the image should be displayed from a distance. 

- Linear : Blurry but looks more natural, less pixelated
- Nearest : Pixel perfect. Ideal for sprites.

**Make sure to use the mipmap option for min filter to use mipmaps.**

- Min LOD : The mip to display. This should be 0.
- LOD Bias : Adjusts the level of detail changing from a distance. Negative can be sharper, positive can be more blurry.

### Tex Coord IDs

![image](https://user-images.githubusercontent.com/13475262/188328288-03a02bbd-1bf8-4a03-8e3a-82b5e3134b2d.png)

Simply configures what set of texture coordinates to use. 0 1 2 0 uses the first 3 texture coordinates. Other types will share the second and third coordinate set to help save on performance. This shouldn't be requried to edit unless a texture doesn't use the normal 0 1 2 0 type and you need a unique third UV. 

### Tips

To see the image better, you can resize the window from the bottom.

![image](https://user-images.githubusercontent.com/13475262/188328081-732e07dc-cdda-476e-b7cc-93c8a34b98ad.png)

## Colors

![image](https://user-images.githubusercontent.com/13475262/188328566-b7a39fcc-6107-4cd2-8a67-538d82f7b421.png)

Diffuse Color - The color of diffuse lighting *Pixel Lighting in combiner must be used*
Emission Color - The color of emissive lighting *Pixel Lighting in combiner must be used*
Ambient Color - The color of ambient lighting *Pixel Lighting in combiner must be used*

Specular Color 0 - The color of specular 0 lighting *Specular Lighting in combiner must be used*
Specular Color 1 - The color of specular 1 lighting *Specular Lighting in combiner must be used*

Constant Colors - Colors configured with the combiner. These can be adjusted inside the combiner UI.

Blend Color - Color optionally used based on render state blend settings.

## Render State

![image](https://user-images.githubusercontent.com/13475262/188328670-5764686e-8c7e-445a-9f03-c8295025662a.png)

Configures how to render effects like blending and depth.

You shouldn't need to edit most of this data as you can use the presets.

![image](https://user-images.githubusercontent.com/13475262/188328703-f7af1d29-0d44-48a8-b47a-e59196749976.png)

Opaque - Non transparent.
Transparent - Supports transparency but not see through.
Translucent - Can be seen through.

## LUTs

These are look up tables used for configuring lighting.

![image](https://user-images.githubusercontent.com/13475262/188328771-edb0e616-3b8b-4b6d-9ec8-6d4af422ece7.png)

These can be somewhat difficult to explain so you may want to play around with it. Many games will load the LUTs outside the file. You can load external LUTs from other bcres/bch by putting them in the LUTs folder of the program.

![image](https://user-images.githubusercontent.com/13475262/188328805-2d08734b-a949-479a-ac88-dd4e9b6a85c7.png)

To get a good view of how these look, you can switch to *specular* debug shading mode to view the specular directly.

![image](https://user-images.githubusercontent.com/13475262/188328860-08cfece7-b941-4f7d-9cbd-822cc341a0ab.png)

Here we can see the lighting being used all around this model aside from that darkened spot. The light is represented up to 180 degrees.
