# Local LLM Setup Guide: Syncing LM Studio Models to Ollama

This document outlines the steps to download a new Large Language Model (LLM) using LM Studio and make it available in Ollama without duplicating massive model files. This setup is optimized for a Windows PC with an RTX 5060 Ti (16GB VRAM) and 16GB of System RAM.

## Step 1: Download the Model via LM Studio

1. Open LM Studio and search for the model you want to download (preferably in GGUF format).
2. Download the model. By default (or based on your custom setup), LM Studio stores downloaded models in your specified hub directory, such as `F:\LocalAI\lmstudio-community\`.

## Step 2: Locate the `.gguf` File

1. Navigate to the folder where LM Studio saved the model.
   - *Example Path:* `F:\LocalAI\lmstudio-community\lmstudio-community\Qwen3-Coder-30B-A3B-Instruct-GGUF`
2. Copy the **exact filename** of the `.gguf` file inside this folder.

## Step 3: Create the Modelfile (`.mf`)

To point Ollama to the LM Studio file, you need to create a custom Modelfile.

1. Create a new text file and name it something memorable, like `modelname.mf`.
2. Open it in a text editor (like Notepad).
3. Paste the following configuration, adjusting the `FROM` path to match your new model's exact location:

```dockerfile
# 1. Point directly to the LM Studio GGUF path to avoid file duplication
FROM "F:\LocalAI\lmstudio-community\lmstudio-community\YOUR_NEW_MODEL_FOLDER\YOUR_EXACT_FILENAME_HERE.gguf"

# 2. HARDWARE OPTIMIZATIONS (For 16GB VRAM + 16GB System RAM)
# Limit the context window to 4096. This ensures your 16GB System RAM isn't choked by context overflow from the GPU.
PARAMETER num_ctx 4096

# Instruct Ollama to offload as many layers as physically possible to your RTX 5060 Ti.
PARAMETER num_gpu 99

# 3. TEMPLATE & SYSTEM SETTINGS
# (Note: Specific models like Qwen-3 require their specific chat templates and stop tokens to prevent endless loops of text.)
TEMPLATE """{{ if .System }}<|im_start|>system
{{ .System }}<|im_end|>
{{ end }}{{ if .Prompt }}<|im_start|>user
{{ .Prompt }}<|im_end|>
{{ end }}<|im_start|>assistant
{{ .Response }}<|im_end|>
"""

# Set essential stop tokens
PARAMETER stop "<|im_start|>"
PARAMETER stop "<|im_end|>"
```

### Why these optimizations matter for this PC:
* **Memory Management:** A 30B parameter model at 4-bit quantization is roughly 17 to 19 GB, which exceeds the 16GB VRAM. Ollama will offload the maximum to the GPU and spill the rest to System RAM.
* **`num_ctx 4096`:** Context generation consumes massive amounts of RAM. Keeping it at 4096 prevents the 16GB System RAM (which runs Windows and background apps) from choking.
* **`num_gpu 99`:** Forces Ollama to prioritize the RTX 5060 Ti's VRAM over slower System RAM.
* **Templates:** Setting up the `TEMPLATE` block and `stop` tokens is mandatory for certain models (like Qwen-3) so the model knows when to stop generating text.

## Step 4: Register the Model into Ollama

1. Open your terminal (**Command Prompt** or **PowerShell**).
2. Navigate to the directory where you saved your new `.mf` file, or be prepared to use its absolute path.
3. Run the `ollama create` command to build the model entry:

```bash
ollama create my-new-model-name -f .\modelname.mf
```
*(If the `.mf` file is elsewhere, use the full path like `"C:\Users\YourName\Documents\modelname.mf"`)*.

Ollama will parse the GGUF metadata and track it instantly under your chosen name without moving the massive file from your `F:` drive.

## Step 5: Verify and Run

You can verify the model was added successfully by listing your Ollama models:

```bash
ollama list
```

To test the model via the command line interface, run:

```bash
ollama run my-new-model-name
```
