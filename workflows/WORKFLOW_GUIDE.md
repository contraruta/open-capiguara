# ComfyUI Workflow Guide — Open Capiguara

## Overview

This guide explains how to generate consistent capybara face emojis
using ComfyUI with IP-Adapter for character consistency.

## Requirements

- ComfyUI (latest version)
- SDXL or Flux.1 Dev checkpoint
- IP-Adapter Plus SDXL (ip-adapter-plus_sdxl_vit-h.safetensors)
- RMBG v1.4 or BiRefNet (background removal)
- 10-12 GB VRAM (RTX 3080/4070 or better)

## Workflow Architecture

```
Reference Image (capiguara base face)
    |
    v
IP-Adapter (weight 0.7-0.85, consistency lock)
    |
    v
SDXL / Flux Checkpoint
    |
    +--- ControlNet (optional, expression control)
    +--- LoRA (optional, emoji style)
    |
    v
KSampler (euler_ancestral, 25-35 steps, CFG 6-8)
    |
    v
Upscale to 512x512
    |
    v
Background Remover (RMBG / BiRefNet)
    |
    v
Save PNG (transparent, named per convention)
```

## Prompt Template

### Positive
```
capybara face emoji, {EMOTION}, {ACCESSOIRE},
round face, wide flat muzzle, small round ears,
warm brown fur, cute, expressive eyes,
emoji style, flat design, sticker art,
white background, centered, high quality,
512x512, clean lines, vector style
```

### Negative (same for all 80)
```
realistic photo, 3d render, text, watermark,
signature, blurry, low quality, deformed,
multiple animals, full body, background scenery,
human, fingers, hands
```

## Batch Generation

### Option A: Manual (best quality)
Generate each emoji individually. ~80 x 2-3 min = 3-4 hours.

### Option B: Batch (faster)
Use prompts_all_80.csv with ComfyUI Batch Prompt Scheduler.
~80 x 30 sec = ~40 minutes. Review and correct after.

### Option C: API (fastest)
Python script + ComfyUI API endpoint. See docs/BATCH_API.md.

## File Naming Convention

`capiguara_{NNN}_{emotion}_{accessoire}.png`

Examples:
- capiguara_001_neutral_none.png
- capiguara_042_ai_mode_circuit.png
- capiguara_080_libre_broken_chains.png

## Tips for Consistency

1. Always use the same reference image
2. IP-Adapter weight 0.75 is the sweet spot
3. Keep negative prompt identical across all
4. Document seeds for reproducibility
5. Check each result at 32x32 pixels for legibility

Prepared by Opherd Lux Sero Gravitas Surco — LoopLord AI Limited
