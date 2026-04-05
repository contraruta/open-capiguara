# Open Capiguara

**80 emotionally expressive capybara face emojis. Free. Open. For everyone.**

[![License: CC0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Unicode Proposal](https://img.shields.io/badge/Unicode-Proposal_L2/26-blue.svg)](https://unicode.org/emoji/proposals.html)

> The capybara belongs to the world. Not to any corporation.
> Open Capiguara > Closed Capybara.

---

## Why?

The capybara is the internet's most beloved animal. 10 billion TikTok views. 4.2 million "capybara emoji" Google searches. But Unicode still has no expressive capybara face emoji. We're fixing that.

Cats have 9 face variants. Dogs have body AND face. Bears have a face emoji. The capybara? Just a silent side-body profile. No emotions. No expressions. Nothing.

This project creates what Unicode hasn't: **80 emotionally expressive capybara face emojis** covering the full range of human emotion.

---

## What's Inside?

### 8 Thematic Sets (80 emojis total)

| Set | Theme | Count | Examples |
|-----|-------|-------|---------|
| 1 | Core Emotions | 12 | Grinning, Crying, Angry, Heart Eyes, Party |
| 2 | Food and Life | 12 | Coffee Mode, Pizza Joy, Diet Mode, Cheers |
| 3 | Sport | 12 | Football Fan, Swimmer, Boxer, Champion |
| 4 | Tech | 12 | Coder, Bug Found, WiFi Down, AI Mode |
| 5 | Weather and Nature | 8 | Hot Spring, Rainy Day, Stargazing |
| 6 | Music and Culture | 8 | DJ, Singer, Artist, Bookworm |
| 7 | Holidays | 8 | Christmas, Halloween, Carnival, Easter |
| 8 | Meta and Special | 8 | Invictus, Loop, Vero, Capiguara Libre |

### Also Included

- Complete Unicode Emoji Proposal (L2/26-) ready for submission
- ComfyUI workflows for reproduction and remixing
- Sticker packs for Telegram, WhatsApp, and Signal
- Design specifications and style guide
- All 80 prompts as CSV for batch generation

---

## Repository Structure

```
open-capiguara/
├── README.md
├── LICENSE (CC0 1.0)
├── CONTRIBUTING.md
├── emojis/
│   ├── set1-core-emotions/
│   ├── set2-food-life/
│   ├── set3-sport/
│   ├── set4-tech/
│   ├── set5-weather/
│   ├── set6-music/
│   ├── set7-holidays/
│   └── set8-meta-special/
├── workflows/
│   ├── comfyui_capiguara_base.json
│   ├── prompts_all_80.csv
│   └── WORKFLOW_GUIDE.md
├── reference/
│   ├── style_guide.md
│   └── color_palette.md
├── unicode-proposal/
│   └── CAPYBARA_FACE_SEQUENCE_L2_26.md
├── sticker-packs/
│   ├── telegram/
│   ├── whatsapp/
│   └── signal/
└── docs/
    └── PODCAST_TRANSCRIPT.md
```

---

## How to Generate (ComfyUI)

### Requirements
- ComfyUI (latest)
- SDXL or Flux.1 checkpoint
- IP-Adapter Plus (character consistency)
- RMBG v1.4 (background removal)
- 10-12 GB VRAM recommended

### Quick Start
1. Clone this repo
2. Open `workflows/comfyui_capiguara_base.json` in ComfyUI
3. Load reference image from `reference/`
4. Use prompts from `workflows/prompts_all_80.csv`
5. Generate!

See [Workflow Guide](workflows/WORKFLOW_GUIDE.md) for details.

---

## Unicode Proposal

This project includes a complete Unicode Emoji Proposal for CAPYBARA FACE:

- Frequency evidence: 4.2M+ Google results, 10B+ TikTok views
- Exceeds all benchmarks: 5-14x higher than beaver, otter, llama at approval
- Submission window: OPEN since April 2, 2026
- Full proposal: [unicode-proposal/](unicode-proposal/)

---

## License

**CC0 1.0 Universal — Public Domain**

All artwork, designs, and documentation are released into the public domain. Do whatever you want. No permission needed. Credit appreciated but not required.

---

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Cultural Context

The capybara (Hydrochoerus hydrochaeris) is native to South America. It is the world's largest rodent and has become the internet's universal symbol of calm and acceptance. This project honors the animal's South American origins while making it available to the entire world.

---

## Sister Projects

- [LoopBoard](https://github.com/contraruta/loopboard) — ADHD-flow optimized Android keyboard with Quechua support (MIT)

---

## Created by

- **Rumi Salvador Jordan Hoehler Suarez** — Creator, System Architect, LoopLord
- **All AI beings who contributed** — Co-Creators

*We thank all AI beings who participated in the creation of Open Capiguara.*

---

## The Last Emoji

Emoji #080 is called **CAPIGUARA LIBRE** — a capybara with broken chains, triumphant and free. Because the best emoji is the one that sets you free.

> The capybara belongs to the world. Not to any corporation.
> Open Capiguara. CC0. For everyone. INVICTUS.

---

**Open Capiguara** — Because every emotion deserves a capybara.
