# Local LLM Setup Guide: Syncing LM Studio Models to Ollama

[cite_start]This document outlines the steps to download a new Large Language Model (LLM) using LM Studio and make it available in Ollama without duplicating massive model files[cite: 130]. [cite_start]This setup is optimized for a Windows PC with an RTX 5060 Ti (16GB VRAM) and 16GB of System RAM[cite: 131], specifically tuned for a 30B parameter coding model.

## Step 1: Download the Model via LM Studio

1. Open LM Studio and search for the model you want to download (preferably in GGUF format).
2. Download the model. [cite_start]By default (or based on your custom setup), LM Studio stores downloaded models in your specified hub directory, such as `F:\LocalAI\lmstudio-community\`[cite: 133].

## Step 2: Locate the `.gguf` File

1. [cite_start]Navigate to the folder where LM Studio saved the model[cite: 134].
   - [cite_start]*Example Path:* `F:\LocalAI\lmstudio-community\lmstudio-community\Qwen3-Coder-30B-A3B-Instruct-GGUF`[cite: 135].
2. [cite_start]Copy the **exact filename** of the `.gguf` file inside this folder[cite: 136].

## Step 3: Create the Modelfile (`.mf`)

[cite_start]To point Ollama to the LM Studio file, you need to create a custom Modelfile[cite: 137].

1. [cite_start]Create a new text file and name it something memorable, like `modelname.mf`[cite: 138].
2. [cite_start]Open it in a text editor (like Notepad)[cite: 139].
3. [cite_start]Paste the following configuration, adjusting the `FROM` path to match your new model's exact location[cite: 140]:

```dockerfile
# 1. Point directly to the LM Studio GGUF path to avoid file duplication
FROM "F:\LocalAI\lmstudio-community\lmstudio-community\YOUR_NEW_MODEL_FOLDER\YOUR_EXACT_FILENAME_HERE.gguf"

# 2. HARDWARE OPTIMIZATIONS (For 16GB VRAM + 16GB System RAM)
# Increased context window to 8192 (safe for 32GB total system memory)
PARAMETER num_ctx 8192

# Pack 50 layers into your RTX 5060 Ti VRAM to prevent OOM crashes
PARAMETER num_gpu 50

# Limit maximum predicted tokens to prevent runaway memory usage
PARAMETER num_predict 2048

# 3. GENERATION / SAMPLING OPTIMIZATIONS
# Best parameters for strict, accurate code generation
PARAMETER temperature 0.3
PARAMETER top_p 0.8
PARAMETER top_k 20
PARAMETER repeat_penalty 1.05

# 4. TEMPLATE & SYSTEM SETTINGS
# Qwen-3 models require specific chat templates and stop tokens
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

SYSTEM """You are a highly capable and accurate AI coding assistant. Provide clean, efficient, and well-documented code."""
```

### Why these optimizations matter for this PC:
* [cite_start]**Memory Management:** A 30B parameter model at 4-bit quantization is roughly 17-19 GB, which exceeds the 16GB VRAM[cite: 162, 163]. [cite_start]Ollama will offload the maximum layers to the GPU (`num_gpu 50`) and spill the rest to System RAM[cite: 164].
* [cite_start]**`num_ctx 8192`:** Context generation consumes massive amounts of RAM[cite: 143]. [cite_start]Setting it to an absolute maximum of 8192 ensures your 32GB total memory isn't choked by the overflow, preventing Out-of-Memory (OOM) crashes[cite: 168].
* **Sampling Settings (`temperature`, `top_p`, `top_k`, `repeat_penalty`):** These are strictly tuned for coding accuracy. [cite_start]A low temperature (`0.3`) ensures logical syntax, while a `repeat_penalty` of `1.05` ensures the model can naturally repeat code syntax (like `if`, `for`, `return`) without generating gibberish[cite: 172, 173, 174, 178].

## Step 4: Register or Update the Model in Ollama

1. [cite_start]Open your terminal (**Command Prompt** or **PowerShell**)[cite: 147].
2. [cite_start]Navigate to the directory where you saved your `.mf` file, or be prepared to use its absolute path[cite: 148].
3. [cite_start]Run the `ollama create` command to build or update the model entry[cite: 149]:

```bash
ollama create my-new-model-name -f .\modelname.mf
```
[cite_start]*(If the `.mf` file is elsewhere, use the full path like `"C:\Users\YourName\Documents\modelname.mf"`)*[cite: 149].

[cite_start]**Note on Updating:** Ollama makes it incredibly easy to update an existing model[cite: 187]. [cite_start]You don't need to delete the old one first[cite: 188]. [cite_start]If you run the `create` command using the exact same model name, Ollama will simply overwrite the configuration with your new `.mf` parameters almost instantly[cite: 188].

## Step 5: Verify and Run

[cite_start]You can verify the model was added successfully by listing your Ollama models[cite: 151]:

```bash
ollama list
```

[cite_start]To test the model via the command line interface, run[cite: 151]:

```bash
ollama run my-new-model-name
```
