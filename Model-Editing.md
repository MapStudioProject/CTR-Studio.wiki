## Model Importing

First open your .bcres/.bcmdl/.bch file. 

Then expand the **Models** folder. 

Right click the model you want to edit. You can **Export** the model to edit in blender, 3ds max, or another tool as **.dae**.

It is suggested you [convert this to **.fbx**](https://www.autodesk.com/developer-network/platform-technologies/fbx-converter-archives) if blender is used to keep shading.

You will want to do this to size your custom model to the one you are replacing.

![image](https://user-images.githubusercontent.com/13475262/188520719-aadf70c4-17b3-4b45-ac4a-63a52cf748b4.png)

When you are finished making edits, export your model as .dae. The program does support .fbx but support for it can vary.

Click **Replace** for replacing the model. 

![image](https://user-images.githubusercontent.com/13475262/188520981-a704c936-2c39-4b5f-a628-5c4d04e79158.png)

The default settings are fine to use. Make sure **Pokemon ORAS/XY** is used if the import is for those games else it will lack shading.

Now your model is imported, you can configure the [materials](https://github.com/MapStudioProject/CTR-Studio/wiki/Materials).

## Model UI

Models also have UI to configure visibilty, render layer, and mesh order.

![image](https://user-images.githubusercontent.com/13475262/188521117-c8f85ace-faac-4736-8545-a753b7eb174a.png)

### Model Transform

![image](https://user-images.githubusercontent.com/13475262/188521141-c4138dd4-caa2-494b-8341-9f20eb7c23d7.png)

Configures the model transform. Not all games may use this. **Do not use this to scale skinned models to fit the skeleton, it scales that aswell.**

### Mesh List

![image](https://user-images.githubusercontent.com/13475262/188521193-8a78a271-41f2-421e-b26a-5c8d3407b841.png)

Here you can drag the meshes in the list and reorder them. There is a toggle for visibility, the layer to determine what layer to draw in, and priorty for the render order.

![image](https://user-images.githubusercontent.com/13475262/188521292-cec12c73-e1d6-4c98-b59b-09b948e765d9.png)

Translucent objects should be in the translucent layer.
