3DS materials are handled by a fixed pipeline (similar to Wii/Gamecube) instead of using fragment shaders. 

The materials are built using combiners and stages which determine how to display the material.

![image](https://user-images.githubusercontent.com/13475262/188322581-8cb22022-750d-45e2-9306-6ff988c96f23.png)

This is the example of a very simple material. PixelL is shading/lighting. It multiplies by the texture to get a shaded output with texture.

## General 

You can save the material as a preset (gets saved to tool directory) for easy reuse.

![image](https://user-images.githubusercontent.com/13475262/188334466-a47087b2-c0e5-45c2-91f4-eef7ef5311b0.png)

The top of the material editor includes material name and option to use fragment lighting.

![image](https://user-images.githubusercontent.com/13475262/188334485-e0163867-f8c5-48ad-aca9-4a3b9d7d881b.png)

Fragment lighting must be enabled for combiners that use pixel/specular lighting!

### Copy Paste

You can copy/paste individual materials to clipboard from the right click menu.

![image](https://user-images.githubusercontent.com/13475262/188337198-5d273bf1-59d2-464d-81ff-01fb2f8411ab.png)

![image](https://user-images.githubusercontent.com/13475262/188337214-1b8f66b3-c893-4bc9-a7d8-bf367020895e.png)

### Export/Replace

Materials can be exported/replaced as .json from the right click menu.

![image](https://user-images.githubusercontent.com/13475262/188337263-a931e39a-38cf-4a46-8fe1-b16e1d27de72.png)

These can be edited in a text editor.

## Info

![image](https://user-images.githubusercontent.com/13475262/188328483-79c51589-53f5-42af-8d4b-6324598be9cf.png)

Face Culling - Controls what face to hide. Hides the back face by default. Set to **Never** to show both faces.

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

![image](https://user-images.githubusercontent.com/13475262/188522730-a80afac3-ba81-43c7-bf8d-e20e9cce87e8.png)

Configures how the texture will wrap in the border of the UV box. Mirror will mirror the texture, clamp will clamp the last pixels used.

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

* Linear : Blurry but looks more natural, less pixelated
* Nearest : Pixel perfect. Ideal for sprites.

**Make sure to use the mipmap option for min filter to use mipmaps.**

* Min LOD : The mip to display. This should be 0.
* LOD Bias : Adjusts the level of detail changing from a distance. Negative can be sharper, positive can be more blurry.

### Tex Coord IDs

![image](https://user-images.githubusercontent.com/13475262/188328288-03a02bbd-1bf8-4a03-8e3a-82b5e3134b2d.png)

Simply configures what set of texture coordinates to use. 0 1 2 0 uses the first 3 texture coordinates. Other types will share the second and third coordinate set to help save on performance. This shouldn't be requried to edit unless a texture doesn't use the normal 0 1 2 0 type and you need a unique third UV. 

### Tips

To see the image better, you can resize the window from the bottom.

![image](https://user-images.githubusercontent.com/13475262/188328081-732e07dc-cdda-476e-b7cc-93c8a34b98ad.png)

## Colors

![image](https://user-images.githubusercontent.com/13475262/188328566-b7a39fcc-6107-4cd2-8a67-538d82f7b421.png)

* Diffuse Color - The color of diffuse lighting **Pixel Lighting in combiner must be used**
* Emission Color - The color of emissive lighting **Pixel Lighting in combiner must be used**
* Ambient Color - The color of ambient lighting **Pixel Lighting in combiner must be used**

* Specular Color 0 - The color of specular 0 lighting *Specular Lighting in combiner must be used*
* Specular Color 1 - The color of specular 1 lighting *Specular Lighting in combiner must be used*

* Constant Colors - Colors configured with the combiner. These can be adjusted inside the combiner UI.

* Blend Color - Color optionally used based on render state blend settings.

## Render State

![image](https://user-images.githubusercontent.com/13475262/188328670-5764686e-8c7e-445a-9f03-c8295025662a.png)

Configures how to render effects like blending and depth.

You shouldn't need to edit most of this data as you can use the presets.

![image](https://user-images.githubusercontent.com/13475262/188328703-f7af1d29-0d44-48a8-b47a-e59196749976.png)

* Opaque - Non transparent.
* Transparent - Supports transparency but not see through.
* Translucent - Can be seen through.

## LUTs

These are look up tables used for configuring lighting.

![image](https://user-images.githubusercontent.com/13475262/188328771-edb0e616-3b8b-4b6d-9ec8-6d4af422ece7.png)

### Previewing

Many games will load the LUTs outside the file so if you are trying to preview them in MK7 or SM3DL, those are in seperate files. You can load external LUTs from other bcres/bch by putting them in the LUTs folder of the program.

* MK7 LUTs - **RaceCommon.szs\DFD3F577.bcres** in STB or **RaceCommon.szs\LUT\common_lut.bclts** in EFE.
* SM3DL LUTs - **ObjectData\Shader.szs\Shader.bcsdr**

![image](https://user-images.githubusercontent.com/13475262/188329721-16c79c75-1ddf-453f-ae26-d2ad04dc0502.png)

To get a good view of how these look, you can switch to **Specular** debug shading mode to view the specular directly. 

![image](https://user-images.githubusercontent.com/13475262/188328860-08cfece7-b941-4f7d-9cbd-822cc341a0ab.png)

Here we can see the lighting being used all around this model aside from that darkened spot. The light is represented up to 180 degrees.

![image](https://user-images.githubusercontent.com/13475262/188329014-a0446ad8-c929-426b-9289-eda6677fc9b3.png)

### Types

#### Distribution Specular 0/1

This is the primary way specular effects are handled. Specular 1 being like an optional layer of specular to add on.

#### Reflect RGB

Extra layer of specular with 3 optional channels.

#### Fresnel

Gives fresnel lighting.

### Using LUTs

You need to checkmark the LUT you want to use.

![image](https://user-images.githubusercontent.com/13475262/188329429-28a64c79-dd13-4f63-86d6-8947c35e7fa4.png)

If the option is grayed out, configure the layer config.

![image](https://user-images.githubusercontent.com/13475262/188329365-b296b912-3028-41b0-89f7-3f8368f504e6.png)

Switch to different presets until the options enabled are what you want. **Keep in mind the bottom most are performance intensive**

Next select the LUT you want to use. If you want to add them, refer to [this guide.](https://github.com/MapStudioProject/CTR-Studio/wiki/LUT-Creation)

![image](https://user-images.githubusercontent.com/13475262/188329452-5db314e6-6601-49e6-b0d1-0eab39b59c95.png)

Next select your LUT. Configure the other options if wanted.

### Input

![image](https://user-images.githubusercontent.com/13475262/188329272-397281e9-e99b-4277-81bd-c4f1e6d18a3c.png)

Determines the lighting model to use on the LUT. Phong or blinn phong is best used. Use fixed lighting for certain effects like cell shading or fresnel if desired. 

### Scale

![image](https://user-images.githubusercontent.com/13475262/188329319-6eb77ede-5379-4afb-b212-33a351601fac.png)

The LUT intensity.

### Geometric Factor

This setting determines to use the normals from the model to affect the specular 0/1 light.

![image](https://user-images.githubusercontent.com/13475262/188329098-2c0b7931-1b45-43c3-bee6-7cefcb27811a.png)

## Combiners

These combine everything together, similar to shader nodes or tev stages used on Wii/Gamecube. 
There is up to 6 stages. Each stage has a function to multiply/add/subtract/mix different inputs.
Inputs include lighting, shading, textures, and previous stages. 

### Stages

![image](https://user-images.githubusercontent.com/13475262/188334011-8b35cf6c-25f8-4c47-a8f4-7c6d47e7cf7a.png)

A stage stores a set of inputs **A**, **B** and **C** which get used in a function. These inputs range from textures, shading, lighting and colors.
This example I multiply texture times the model shading. 

A stage combines multiple functions together.

![image](https://user-images.githubusercontent.com/13475262/188334161-29415f70-c08b-46be-8c3f-f565bff7f69d.png)

Here I added a stage. Put the last stage (one above it) as an input, then multipled by constant color 5.

You can add stages with **Add Stage** at the bottom.

![image](https://user-images.githubusercontent.com/13475262/188334194-b533dd42-4770-4ec5-be19-f46272582d92.png)

### Inputs

| Icon | Type | Info | Preview |
| ------------- | ------------- | ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/13475262/188329890-fb4657d8-8df7-4795-995b-6ac2314efd82.png) | SpecL | Controls specular lighting configured by LUTs and specular colors.  | ![image](https://user-images.githubusercontent.com/13475262/188330117-aa5ade38-b8b0-4383-8a95-c6f22b26c168.png) |
| ![FragmentPrimaryCombinerSource](https://user-images.githubusercontent.com/13475262/188329983-2e2adb96-58b1-4cb2-8c38-b9a9d8533ec7.png) | PixelL | Controls shading along with using diffuse, ambient and emissive colors.  | ![image](https://user-images.githubusercontent.com/13475262/188330128-1f8917f3-3999-4195-8c82-e93d8dfc2969.png) |
| ![VertexCombinerSource](https://user-images.githubusercontent.com/13475262/188331429-df448f51-64e7-4021-9fbe-872fb3d8a26f.png) | VertexL | Controls vertex color/alpha. Games with custom vertex shaders may use this for custom effects.  | ![image](https://user-images.githubusercontent.com/13475262/188331477-97a022b9-acfc-4a06-bee3-57a01a84449a.png) |
| ![image](https://user-images.githubusercontent.com/13475262/188330196-975b2d08-d9c6-4bc9-8e7a-3695c7c04478.png) | PrevStage | Uses the last stage on top of the current one.| |
| ![image](https://user-images.githubusercontent.com/13475262/188330237-5f569e73-11f1-4d36-bafb-b34da6dba48f.png) | PrevBuffer| Uses the previous stage of the stage with **Update Buffer** checked. Else it uses a fixed color. | |
| ![image](https://user-images.githubusercontent.com/13475262/188331261-96b90e9b-5b4e-44df-a96c-450c6315e1b5.png) | Tex0 - Tex2 | Select the first, second or third texture maps. | |
| ![image](https://user-images.githubusercontent.com/13475262/188331338-ef341bab-6d33-496b-8954-0e0498c1c1cd.png) | Constant | Selects a specified color. | |

### Functions

![image](https://user-images.githubusercontent.com/13475262/188334231-e6241bed-e758-4dcc-ad51-10c7815422a6.png)

Here you can use various functions to compute your material. A/B/C being the input values you can configure.

### Update Buffer

This is a feature that allows you to save the previous stage to use later.

![image](https://user-images.githubusercontent.com/13475262/188334358-c989dafe-63d2-4c68-ab4a-a80b376b03de.png)

### Channel Component

![image](https://user-images.githubusercontent.com/13475262/188332119-ec7b55ce-e5c3-42d4-bde5-c652ff0b0e62.png)

Color is made up of red, green and alpha channels. You can switch between red, green, blue and alpha (transparent) channels.

## Fresnel Guide

![image](https://github.com/MapStudioProject/CTR-Studio/assets/13475262/ad8dd0ad-43be-4de8-b974-d8400c3cf31d)

If you want glow around your model like this, first go to the LUT tab.

![image](https://github.com/MapStudioProject/CTR-Studio/assets/13475262/ac5d49d1-4261-41aa-bf2e-89f1362e0953)

Make sure the layer config includes fresnel. If it does not, keep changing until one does with desired effects.

Then select the LUT to use. Also make sure **fresnel primary** is selected. **Fresnel secondary** can be toggled for specular if needed.

Lastly use the PixelL alpha channel in the stage tab which will display fresnel

![image](https://github.com/MapStudioProject/CTR-Studio/assets/13475262/ba086984-9075-4639-b782-1f0e283b6f1d)

You want it to add to the previous stage to show the glow above.

![image](https://github.com/MapStudioProject/CTR-Studio/assets/13475262/b41cff06-d255-4175-9fd9-3aeabec4b03c)

If desired, you can multiply a color to PixelL alpha to control the fresnel color.

![image](https://github.com/MapStudioProject/CTR-Studio/assets/13475262/73c70143-e7fa-45fd-b2ec-796da479dce1)
