# AI Image Generator

A high-quality AI image generation tool powered by Stable Diffusion, optimized for NVIDIA RTX 3090 GPUs. This project leverages advanced VRAM optimizations and efficient schedulers to deliver fast, realistic image synthesis from text prompts.

## Features

- **Stable Diffusion v1-4**: State-of-the-art text-to-image generation.
- **RTX 3090 Optimizations**: FP16 precision, attention/vae slicing, and xFormers support.
- **Custom Scheduler**: Uses DPMSolverMultistep for improved quality and speed.
- **Flexible Prompting**: Generate images from any text prompt.
- **Performance Tweaks**: Disables safety checker for maximum throughput (optional).

## Installation

1. **Clone the repository**
   ```sh
   git clone https://github.com/yourusername/ai-image-generator.git
   cd ai-image-generator
   ```

2. **Create and activate a virtual environment (optional but recommended)**
   ```sh
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**
   ```sh
   pip install -r requirements.txt
   ```

   *Example `requirements.txt`:*
   ```
   torch>=2.0
   diffusers>=0.18.0
   xformers  # Optional, for memory-efficient attention
   ```

4. **(Optional) Install xFormers for better performance**
   ```sh
   pip install xformers
   ```

## Usage

Generate an image from a text prompt:

```python
from ai_image_generator.generator.utils import generate_image

prompt = "A futuristic cityscape at sunset, ultra-realistic"
output_path = "output.png"
generate_image(prompt, output_path)
print(f"Image saved to {output_path}")
```

Or run from the command line (if you add a CLI script):

```sh
python generate.py --prompt "A futuristic cityscape at sunset, ultra-realistic" --output output.png
```

## Requirements

- Python 3.8+
- NVIDIA RTX 3090 (or similar CUDA-enabled GPU)
- CUDA drivers installed

## Notes

- For best results, use with an RTX 3090 or higher.
- Disabling the safety checker may generate NSFW content.
- xFormers is optional but recommended for large batch sizes or high resolutions.

## License

This project is licensed under the MIT License.

---

*Powered by [Stable Diffusion](https://github.com/CompVis/stable-diffusion) and [Hugging Face Diffusers](https://github.com/huggingface/diffusers).*