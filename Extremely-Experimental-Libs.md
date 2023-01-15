# ⚠️Warning⚠️: Not Officially Supported! Do not open issues if you are using a modified library configuration.
✅ Working  
⚠️ Usable, but with issues  
❌ Broken  

## Torch
**(Standard)** ✅ torch-1.12.1+cu116  
✅ [torch-1.13.1+cu116](https://pytorch.org/get-started/locally/#start-locally)  
✅ [torch-1.13.1+cu117](https://pytorch.org/get-started/locally/#start-locally)  
*1*⚠️ [torch-2.0.0.dev20230106](https://pytorch.org/get-started/pytorch-2.0/#requirements)  

*1*. VRAM does not clear properly; Must manually restart project to clear.  

## Xformers
**(Standard)** ✅ 0.0.14.dev0  
*1*❌ 0.0.14  
*1*❌ 0.0.15.dev0  
*1*❌ 0.0.15  
*1*❌ 0.0.16  

*1*. May run, but training results are deformed.  

## BitsAndBytes
**(Standard)** ✅ 0.35.0  
*1*. ❌ 0.36.0.post2  

*1*. May run, but training results are deformed.  

### Potentially related issues
1. TimDettmers/bitsandbytes#121

## Diffusers
**(Standard)** ✅ 0.10.2  
*1*❌ 0.11.1

*1*. Does not run.  