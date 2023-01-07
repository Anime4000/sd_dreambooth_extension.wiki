**Here is a list of all the setting that one can edit in the extension**<BR>
<BR>
# Create model tab
**Name** <BR>
The name of the model to create.<BR>
<BR>
Import Model from Huggingface Hub<BR>
Import a model from Huggingface.co instead of using a local checkpoint. Hub model MUST contain diffusion weights.
<BR>
**Source Checkpoint**<BR>
The source checkpoint to extract for training.<BR>
<BR>
**Extract EMA Weights**<BR>
If EMA weights are saved in a mode. these will be extracted instead of the full Unet. Probably not necessary for training or fine-tuning.<BR>
<BR>
**Scheduler**<BR>
Model scheduler to use. Only applies to models before 2.0.<BR>
<BR>
# Settings model tab
WIP












# Concepts
WIP










# Saving

**Custom Model Name**<BR>
A custom name to use when saving .ckpt and .pt files. Subdirectories will also be named this.<BR>
<BR>
**Half Model**<BR>
Enable this to generate model with fp16 precision. Results in a smaller checkpoint with minimal loss in quality.<BR>
<BR>
**Save Checkpoint to Subdirectory**<BR>
When enable. checkpoints will be saved to a subdirectory in the selected checkpoints folder.<BR>
<BR>
<BR>
**Generate A .ckpt file when saving during training.**<BR>
When enable. a checkpoint will be generated at the specified epoch intervals while training is active. This also controls manual generation using the 'save weights' button while training is active.<BR>
<BR>
**Generate A .ckpt file when training completes.**<BR>
When enable. a checkpoint will be generated when training completes successfully.<BR>
<BR>
**Generate A .ckpt file when training is cancelled.**<BR>
When enable. a checkpoint will be generated when training is cancelled by the user.<BR>
<BR>
**Save separate diffusers snapshots when saving during training.**<BR>
When enable. a unique snapshot of the diffusion weights will be saved at each specified epoch interval. This uses more HDD space (A LOT. but allows resuming from trainin. including the optimizer state. <BR>
<BR>
**Save separate diffusers snapshots when training completes.**<BR>
When enable. a unique snapshot of the diffusion weights will be saved when training completes. This uses more HDD spac. but allows resuming from training including the optimizer state.<BR>
<BR>
**Save separate diffusers snapshots when training is cancelled.**<BR>
When enable. a unique snapshot of the diffusion weights will be saved when training is canceled. This uses more HDD spac. but allows resuming from training including the optimizer state. <BR>
<BR>
# Generate

**Generate Class Images**<BR>
Create classification images using training settings without training.<BR>
<BR>
**Preview Prompts**<BR>
Generate a JSON representation of prompt data used for training.<BR>
<BR>
**Generate Graph**<BR>
Generate graphs from training logs showing learning rate and loss averages over the course of training.<BR>
<BR>
**Graph Smoothing Steps**<BR>
How many timesteps to smooth graph data over. A lower value means a more jagged graph with more informatio. higher value will make things prettier but slightly less accurate.<BR>
<BR>
**Generate Sample Images**<BR>
Generate sample images using the currently saved diffusers model.<BR>
<BR>
**Sample Prompt**<BR>
The prompt to use to generate a sample imag.<BR>
<BR>
**Sample Negative Prompt**<BR>
A negative prompt to use when generating preview images.<BR>
<BR>
**Sample Seed**<BR>
The seed to use when generating samples. Set to -1 to use a random seed every time.<BR>
<BR>
**Number of Samples to Generate**<BR>
How many samples to generate. 
**Sample Steps**<BR>
The number of steps to use when generating the sample image<BR>
<BR>
**Sample CFG Scale**<BR>
The Classifier-Free Guidance Scale to use for preview images.<BR>
<BR>