# Preamble
In this wiki, show basic steps how to train your own anime `waifu`,

# Prerequisite
## Software
1. Windows 10/11
2. Stable Diffusion WebUI (AUTOMATIC1111)
3. Dreambooth Extension
4. [Dataset Tag Editor](https://github.com/toshiaki1729/stable-diffusion-webui-dataset-tag-editor)

## Hardware
1. Decent multi-core CPU (High GHz 4-core minimum)
2. 16GB RAM
3. Modern Nvidia GPU
4. 10GB VRAM

# Limitation
![Nvidia TurboCache](https://upload.wikimedia.org/wikipedia/en/c/c6/Turbocache.jpg)

Dreambooth training requires a lot of memory. Linux does not support using a technology called [Nvidia TurboCache](https://en.wikipedia.org/wiki/TurboCache), which allows using system RAM as a memory buffer for graphics. However, CUDA (a technology for programming graphics processing units) is able to use 100% of the VRAM (video memory).

# Dataset
Similar to [ELI5 Training](ELI5-Training#1-create-a-dataset) with different tweaks

## Source Image
### Good Source
* **Sharp and High Resolution** - *Picture will be down-scaled to 512x512 pixel*
* **Clear and Clean** - *Waifu must be alone without other character in the frame*
* **Diversity** - *All waifu activity, location, different background, face expression, `from` `above`, `below`, `side`, `behind` `...`*
* **Uncomplicated** - *Avoid rare expression, wearing a mask, glitched, blurry, ...*
* **Too Close** - *Too many close-up will make txt2img more close-up, losing it's diversity*

### Bad Source
* **Wrong Aspect Ratio** - *Your waifu getting squeezed*
* **Low Light/Too Bright** - *It's advisable to avoid low light (dungeon, underworld) or bright (lens flare, god rays over character face)*
* **Indistinguishable** - *Repeated frame, same background, same angle*
* **Multiple Character** - *Other dude getting close to your waifu that can't be crop away*
* **Background Waifu** - *Your waifu is not main focus and blurred, behind another*
* **Text** - *Having text inside, subtitle, dialog. Try minimise/less of this*

Think of Dreambooth as an employee that is learning from your dataset. Don't give it too complex of tasks or it can result in incomplete training (under-trained), errors and glitches in the training (over-trained), or the model becoming too specific to your dataset and not generalizing well to new data (over-fitting).

# Preprocess
Check every picture manually make sure picture fall into **Good Source** category.

## Upscale
If your source from a screenshot, or low resolution JPEG, you need upscale it first to reduce compression artifacts, using build-in upscaler at **Extra** tab inside Stable Diffusion WebUI, and choose **R-ESRGAN 4x+ Anime6B** at `2.5`
![SDWebUI_ExtraTab.PNG](https://github.com/Anime4000/anime4000.github.io/raw/master/images/SDWebUI_ExtraTab.PNG)

## Downscale
Upscaled picture must be download scale!
1. Hide bad upscale
2. Reduce art line thickness
3. Eliminate compression artifact
4. Making it look sharp

Use [XnConvert](https://www.xnview.com/en/xnconvert/#downloads) to properly downscale at highest quality. Do not mix Wide and Portrait in the input files, process Wide or Portrait first...
1. Add action > Image > Resize
2. Enlarge/Reduce: `Always`
3. Resample: `Lanczos2` (high

### Wide Screen
1. Mode: `Height`
![Wide](https://github.com/Anime4000/anime4000.github.io/raw/master/images/XnConvert%20CropH.png)

### Portrait
1. Mode: `Width`
![Height](https://github.com/Anime4000/anime4000.github.io/raw/master/images/XnConvert%20CropW.png)

## Crop
After down scale to 512 pixel width or height. Upload to [BIRME](https://www.birme.net/?target_width=512&target_height=512) and crop to your subject, if unrelated character in crop area, remove it!

### NOTE
BIRME downscale using **Nearest Neighbor Algorithm** will cause your picture no longer anti-aliased, always downscale with XnConvert!: 
![XnConvert vs BRIME](https://github.com/Anime4000/anime4000.github.io/raw/master/images/XnConvertVsBRIME.png)

### Good Cropping
Waifu is focused and blur background<br>
![other char background blured](https://github.com/Anime4000/anime4000.github.io/raw/master/images/BIRME_OK1.png)

### Acceptable
![OK MAYBE](https://github.com/Anime4000/anime4000.github.io/blob/master/images/BIRME_OK2.png) ![50-50](https://github.com/Anime4000/anime4000.github.io/raw/master/images/BIRME_OK3.png)

### NO!
![visible eye](https://github.com/Anime4000/anime4000.github.io/raw/master/images/BIRME_NO1.png) ![another char in frame](https://github.com/Anime4000/anime4000.github.io/raw/master/images/BIRME_NO2.png)