Image Tagger is a cross-platform Python app and library that captions and tags photos. It can run a local BLIP captioning model or connect to an Ollama server so you can choose the workflow that best fits your computer and bandwidth.

## What you can do
- Drag-and-drop photos or whole folders and process them in batches with live progress
- Create clean, alt-text-friendly captions plus keyword tags
- Write results straight into the image metadata or into YAML sidecar files
- Switch between local BLIP models and remote Ollama vision models without touching the code
- Suggest file names based on content, and automatically rename if wanted.

## How tagging works

### Local BLIP captioners (default)
- Runs directly on your CPU or GPU using PyTorch and Hugging Face Transformers.
- First launch downloads ~1 GB of weights and caches them in your Hugging Face cache directory (usually `~/.cache/huggingface`).
- Works fully offline once the weights are cached.

### Ollama vision models (optional)
- Requires the free [Ollama](https://ollama.com/download) desktop/server app.
- You download the multimodal model you want (`ollama run llava`, `qwen2.5-vl`, `minicpm-v`, etc.).
- Image Tagger talks to the local Ollama HTTP endpoint and streams the captions/tags back into the app.

Here is a screen shot running in Windows:

<img width="1080" height="720" alt="python_vKSZezXsjk" src="https://github.com/user-attachments/assets/8d490f6a-e231-4802-b071-1f5147c5a84b" />

<img width="562" height="908" alt="python_b99UGN75VK" src="https://github.com/user-attachments/assets/cf9b7e2c-8fea-437d-9fd1-e14d5b99f273" />

Simple select images, or drag/drop those images into the application. IF properly configured it will call the specified AI model and get it to generate tags and descriptions.  It can output the details into a YAML or JSON sidecar file. It is also able to embed those details into the image file itself IF the image type supports it. 

## Sample output: 

### Sample Image

![00c9ddcb-a4a5-4857-a78e-8fac4d1bddc7](https://github.com/user-attachments/assets/15fc19f6-e000-4e1c-b7b2-f99d5b54daa7)

### Sample YAML output

```yaml
image: C:\images\00c9ddcb-a4a5-4857-a78e-8fac4d1bddc7.png
model: remote.ollama
caption: A bonsai tree in a dark, neon-lit environment with blurred figures in the
  background.
tags:
- value: bonsai
- value: tree
- value: neon
- value: lighting
- value: dark
- value: background
- value: figures
- value: blurry
- value: artificial
- value: illuminated
- value: plant
- value: silhouette
- value: design
- value: contrast
- value: art
- value: sculpture
- value: modern
- value: urban
- value: style
suggested_filename: bonsai-neon-dark
extras:
  backend: ollama
  remote_model: qwen2.5vl:7b
  temperature: 0.2
  prompt_version: vision_remote/v1
```
