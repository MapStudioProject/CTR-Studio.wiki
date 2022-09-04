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

### Wrap Modes (Mirror, Repeat)

### UV Config

### Transforming



### Filtering

![image](https://user-images.githubusercontent.com/13475262/188327597-58086b71-2f04-447e-a979-7df92d6f7134.png)

This mode is how the image should be displayed from a distance. 

- Linear : Blurry but looks more natural, less pixelated
- Nearest : Pixel perfect. Ideal for sprites.

**Make sure to use the mipmap option for min filter to use mipmaps.**

- Min LOD : The mip to display. This should be 0.
- LOD Bias : Adjusts the level of detail changing from a distance. Negative can be sharper, positive can be more blurry.

### Tips

To see the image better, you can resize the window from the bottom.

![image](https://user-images.githubusercontent.com/13475262/188328081-732e07dc-cdda-476e-b7cc-93c8a34b98ad.png)