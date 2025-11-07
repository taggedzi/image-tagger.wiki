# Welcome!

Image Tagger is a cross-platform Python app and library that captions and tags photos. It can run a local BLIP captioning model or connect to an Ollama server so you can choose the workflow that best fits your computer and bandwidth.

## What you can do
- Drag-and-drop photos or whole folders and process them in batches with live progress
- Create clean, alt-text-friendly captions plus keyword tags
- Write results straight into the image metadata or into YAML sidecar files
- Switch between local BLIP models and remote Ollama vision models without touching the code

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

<img width="1080" height="720" alt="python_TtlKqFjn4B" src="https://github.com/user-attachments/assets/7d86ce42-8d62-4233-94d9-1d0c7d9c4063" />

<img width="560" height="816" alt="python_gBk3gY3sBb" src="https://github.com/user-attachments/assets/a1e99918-20d3-4552-8777-6d3a3e4a09ba" />

Simple select images, or drag/drop those images into the application. IF properly configured it will call the specified AI model and get it to generate tags and descriptions.  It can output the details into a YAML or JSON sidecar file. It is also able to embed those details into the image file itself IF the image type supports it. 

## Sample output: 

### Sample Image

![00c9ddcb-a4a5-4857-a78e-8fac4d1bddc7](https://github.com/user-attachments/assets/15fc19f6-e000-4e1c-b7b2-f99d5b54daa7)

### Sample YAML output

```yaml
image: E:\InvokeAI\outputs\images\00c9ddcb-a4a5-4857-a78e-8fac4d1bddc7.png
model: remote.ollama
caption: A bonsai tree in a modern, dimly lit setting with vibrant neon lights and
  silhouetted figures in the background.
tags:
- value: bonsai
- value: tree
- value: neon
- value: lights
- value: silhouette
- value: figures
- value: modern
- value: interior
- value: dark
- value: vibrant
- value: contrast
- value: artistic
- value: design
- value: contemporary
- value: illuminated
- value: urban
- value: style
- value: minimalist
- value: sculptural
extras:
  backend: ollama
  remote_model: qwen2.5vl:7b
  temperature: 0.2
  prompt_version: vision_remote/v1
```

Here