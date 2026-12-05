# Example Workflows

Tested and tuned for Return Current. Drop these `.json` files into the app via **Import workflow (PNG / JSON)** — they also open cleanly in ComfyUI itself.

The image workflows share the same surrealist botanical default prompt (each rendering its own model name as a glass emblem), and the Wan 2.2 video workflow's default prompt is built to animate their outputs — an end-to-end demo chain out of the box.

---

### Ideogram 4 — Text-to-Image

The most feature-rich workflow in the set. Leverages the IdeogramStudio node for structured prompt control.

- JSON-formatted prompt with style, composition, and scene description fields
- Aspect ratio grid (8 presets) with resolution override
- Quality presets: 🐇 Turbo (12 steps) · 🦅 Default (20) · 🐢 Quality (28)
- Color palette picker — define up to 12 hex colors that influence the output
- Width/height fine-tuning below aspect ratio
- Power Lora Loader with trigger keyword tracking
- Text → JSON and Image → JSON prompt generation via Tools pane (requires LM Studio nodes)

### Krea 2 Turbo — Text-to-Image

Fast, clean T2I workflow built around the new Krea 2 model.

- UNET model dropdown (subfolder organized)
- DPRandomGenerator prompt input with `{ x | y | z }` random substitution syntax
- ResolutionSelector with aspect ratio + megapixel control
- KSampler with full parameter access (seed, steps, cfg, sampler, scheduler, denoise)
- Power Lora Loader with trigger keyword tracking

### Qwen Image 2.1 Omni — Image Edit

Edit or re-pose from reference photos with Qwen Image 2.1. `QwenImage21_Omni_Edit_Example.json`

- All core ComfyUI nodes (Qwen Image 2.1 support needs a recent ComfyUI), plus rgthree for the LoRA stack and the NVIDIA RTX nodes for DLSS and upscaling
- Model: `qwen-image-2.1-step90000-INT8-ConvRot-comfy.safetensors` in `models/diffusion_models/Qwen2.1/`
- Text encoder: `qwen3vl_8b_int8_convrot.safetensors` in `models/text_encoders/Qwen2.1/`, loaded with type **qwen_image**
- VAE: `qwen_image_2.1_vae_bf16.safetensors` in `models/vae/Qwen2.1/`
- **Omni Turbo LoRA at 1.0 is required** with this model: `chatrlabs-omni-turbo-8step-fp32.safetensors` in `models/loras/qwen/2.1/`. Euler, simple, 8 steps, CFG 1
- Reference 1 is wired and sets the output's shape. Fill it and a Reference 2 tile appears, then 3, and so on; clearing the last one removes the spare. The encoder accepts up to 16, though two to four is the practical range for edits
- **Megapixels** (default 1.0) sets the output size at the first reference's aspect ratio, on a 32-pixel grid
- **DLSS Ray Reconstruction** and **Upscale** switches. The upscaler is set to scale by 2× rather than fixed dimensions, so it suits any reference shape
- The example prompt is a template worth keeping: name what to keep from the reference ("the same adult woman… retaining her age, face, hair and natural build"), then describe pose, wardrobe, light and mood in plain sentences

### MOSS Image — Text-to-Image

OpenMOSS's 5B DiT, known for clean text rendering. Two versions:

**`MOSS_Image_Example.json`, native (recommended).** Uses ComfyUI's own loaders, so it needs **ComfyUI v0.42.0 or newer** (MOSS support landed October 18) and nothing else. Native loading reads every MOSS checkpoint layout, base or SFT, fused or separate attention weights.
- `models/diffusion_models/moss_image_sft_int8_convrot.safetensors` (or the base model)
- `models/text_encoders/qwen3.5_9b_int8_convrot.safetensors`, loaded with Load CLIP set to type **moss_image**
- `models/vae/flux2-vae.safetensors`
- All three are in the `Comfy-Org/MOSS-Image` repo on Hugging Face
- The plugin's own DiT and VAE files load fine natively, but **its text encoder does not**: it stores its weights under different names, so Load CLIP can't recognise it as Qwen3.5, falls back to an old CLIP model, and fails with `Cannot copy out of meta tensor; no data!`. Use the Comfy-Org text encoder

**`MOSS_Image_Plugin_Example.json`, plugin.** Uses the MOSS-Image custom nodes (`OpenMOSS/MOSS-Image`, `comfyui` folder) and their own model files. Only checkpoints exported for that plugin load here: its attention layer expects separate q, k and v weights, and a checkpoint that stores them fused (the Comfy-Org repacks, several community quants) crashes in the sampler with `'NoneType' object has no attribute 'dtype'`. If you see that error, use the native workflow instead.

Both share:
- Turbo LoRA in the Power Lora Loader at **0.7**, 8 steps, CFG 1, euler / sgm_uniform
- Skip Layer Guidance and the official flow sigma shift (5) pre-set; both sit under Advanced in the app
- ResolutionSelector with aspect ratio + megapixel control
- **DLSS Ray Reconstruction** and **Upscale** (RTX Video Super Resolution) as switches. The upscaler is set to fixed target dimensions for 9:16; pick a different aspect and either change those to match or set Resize Type to "scale by multiplier", both right in the app
- rgthree Image Comparer shows before and after in ComfyUI

### Anima — Text-to-Image

SDXL-architecture workflow using UNETLoader.

- UNET model dropdown
- Prompt and negative prompt
- KSampler parameters
- Power Lora Loader with trigger keyword tracking

### SDXL — Text-to-Image

Standard SDXL checkpoint workflow. The baseline.

- Checkpoint model dropdown (subfolder organized)
- Prompt and negative prompt
- KSampler parameters (seed, steps, cfg, sampler, scheduler, denoise)
- Width/height controls
- Power Lora Loader with trigger keyword tracking

---

### Wan 2.2 — Image-to-Video

Two-stage HIGH/LOW I2V pipeline tuned for speed via Lightning LoRAs. The default prompt is designed to animate outputs from the other example workflows — generate a botanical, feed it straight in.

- Dual Insight Q8 GGUF models (HIGH + LOW stages) with split sampling (steps 0–3 HIGH, 3–end LOW)
- Lightning 4-step LoRAs pre-loaded and enabled on both stages (strength 1.0)
- 720×1280 @ 121 frames, h264 output
- RIFE interpolation with in-app on/off toggle
- Upscale pass via 4x-ClearRealityV1
- Load image input with camera/library picker in the app
- Power Lora Loader on both stages with trigger keyword tracking

**Required downloads:**

| File | Goes in |
|------|---------|
| `Wan2_2-I2V-A14B-HIGH_Insight-Q8_0.gguf` | `models/unet/` |
| `Wan2_2-I2V-A14B-LOW_Insight-Q8_0.gguf` | `models/unet/` |
| `Wan2.2-Lightning_I2V-A14B-4steps-lora_HIGH_fp16.safetensors` | `models/loras/` |
| `Wan2.2-Lightning_I2V-A14B-4steps-lora_LOW_fp16.safetensors` | `models/loras/` |
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | `models/clip/` |
| `wan_2.1_vae.safetensors` | `models/vae/` |
| `4x-ClearRealityV1.pth` | `models/upscale_models/` |
| `rife47.pth` | auto-downloaded by RIFE VFI node |

Custom nodes required: [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF), [VHS](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite), [Frame Interpolation (RIFE)](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation), [rgthree-comfy](https://github.com/rgthree/rgthree-comfy)

---

All workflows automatically get a virtual Power Lora Loader if one isn't already present — you can add LoRAs to any workflow regardless. Unrecognized custom nodes fall into the collapsible **Advanced** section with full parameter access.
