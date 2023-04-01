## Adding Images

Right click the **Textures **folder then click **Import**.

![image](https://user-images.githubusercontent.com/13475262/187785721-31ceef04-8288-42a8-a64c-66ffc48b0813.png)

## Replacing Images

Right click the texture you want to replace then click **Replace**.

![image](https://user-images.githubusercontent.com/13475262/187786155-6a8443f8-638d-429f-8354-3b74b6364f22.png)

## Configuring Image

![image](https://user-images.githubusercontent.com/13475262/187786769-0c59d235-c75f-4907-b2af-95654949cc93.png)

The tool will default to what might be best for the image. ETC1 is the smallest and most optimal for file sizes. ETC1_A1 will be selected if the image requires transparency.

ETC1 may have issues with gradients and can cause some artifacts. 

![image](https://user-images.githubusercontent.com/13475262/187787440-113c3861-d836-481f-9f15-42e8e7d20dfb.png)

To fix this you will want to use one of the rgba formats.

![image](https://user-images.githubusercontent.com/13475262/187787519-a8a37ad0-9029-489b-899d-5bf15fe4a049.png)

Each type will have varying results. **Rgba8** will give out uncompressed results but will make the **file size bigger** (much more prone to crashes)

### Compressed Types:

| Format| Info | Supports Alpha |
| ------------- | ------------- | ------------- |
| ETC1 | Compressed. Best file size. | :x:   |
| ETC1_A1 | Compressed. Great file size. | :white_check_mark: |

### Uncompressed Types:

| Format| Info | Supports Alpha |
| ------------- | ------------- | ------------- |
| RGBA8 | No loss in quality. Very big file size. | :white_check_mark:  |
| RGB8 | No loss in quality.  Very big file size. | :x:|
| RGB565 | Better results than rgb555.   | :x: |
| RGB555_1 | Better results than rgba4.  | :white_check_mark:  (1 bit alpha) |
| RGBA_4 | Half the size of rgba8. May give varying results.  | :white_check_mark:  |
| HiLO8| Red Green channel format. | :x: |

### Grayscale Types:

| Format| Info | Supports Alpha |
| ------------- | ------------- | ------------- |
| LA8 |  | :white_check_mark: |
| L8 |   | :x: |
| LA4 |  | :white_check_mark:  |
| L4 |   | :x: |
| A4 |   | :white_check_mark: |
| A8 |   | :white_check_mark:  |

