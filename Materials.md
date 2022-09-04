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