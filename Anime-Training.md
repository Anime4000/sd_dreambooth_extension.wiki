# Preamble
In this wiki, show basic steps how to train your own anime `waifu`,

# Prerequisite
## Software
1. Windows 10/11
2. Stable Diffusion WebUI (AUTOMATIC1111)
3. Dreambooth Extension

## Hardware
1. Decent multi-core CPU
2. 16GB RAM
3. Modern Nvidia GPU
4. 10GB VRAM

# Limitation
![Nvidia TurboCache](https://upload.wikimedia.org/wikipedia/en/c/c6/Turbocache.jpg)

Dreambooth training is very memory intensive, Linux missing support Nvidia `TurboCache` where using System RAM as framebuffer meanwhile CUDA able to use 100% of VRAM. Must use Microsoft Windows for this purpose.

# Dataset
Similar to [ELI5 Training](ELI5-Training) with different tweaks