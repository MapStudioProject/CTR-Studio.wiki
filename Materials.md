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