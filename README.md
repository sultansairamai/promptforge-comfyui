# PromptForge-comfyui
PromptForge is an open and ready-to-use ComfyUI node-based workflow designed for generating high-quality images with a clean, structured setup.
Built for creators, beginners, and developers who want powerful results without building nodes from scratch.

🌍 Open for Everyone

This project is free and open to use, modify, and share.

Whether you're:

🎨 A beginner exploring AI art

⚙️ A developer building workflows

🚀 A creator scaling content

PromptForge is made to help you get started faster.

📸 Preview

📦 Included Files

workflow.json → Importable ComfyUI workflow

preview.png → Visual layout of node setup

ComfyUI_Setup.zip → Optional full installation package

🧠 Features

✅ Plug-and-play workflow

✅ Clean node structure (easy to understand)

✅ Beginner-friendly

✅ Expandable for advanced setups (ControlNet / AnimateDiff)

🛠️ Requirements

Make sure you have:

ComfyUI installed

A working GPU (recommended)

Required models:

Stable Diffusion checkpoint (.safetensors)

VAE (optional but recommended)

⚙️ Installation
1. Install ComfyUI
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
2. Run ComfyUI

Windows:

run_nvidia_gpu.bat

CPU:

run_cpu.bat
3. Open Interface

Go to:

http://127.0.0.1:8188
4. Load Workflow

Drag & drop workflow.json into ComfyUI
OR

Click Load → Select workflow.json

5. Set Model

Select your checkpoint in Load Checkpoint node

Adjust prompt as needed

📁 Folder Structure (Recommended)
ComfyUI/
│
├── models/
│   ├── checkpoints/
│   ├── vae/
│
├── input/
├── output/
├── custom_nodes/
│
├── workflow.json
├── preview.png
📤 Output

Generated images will be saved in:

ComfyUI/output/
⚠️ Troubleshooting

Red nodes
→ Missing models or custom nodes

Workflow not loading
→ Check JSON file integrity

Errors during generation
→ Ensure correct model paths

🎯 Tips

Start with 512x512 or 768x768 resolution

Use simple prompts first

Avoid changing node connections unless necessary

🔮 Future Expansion

PromptForge can be extended to:

ControlNet

Image-to-Image

AnimateDiff (motion workflows)

👤 Creator

Created by Sultan Sairam

📜 License

This project is open for public use.
You are free to use, modify, and share this workflow.

⭐ Support

If this helped you:

Star the repo ⭐

Share with others 🚀
