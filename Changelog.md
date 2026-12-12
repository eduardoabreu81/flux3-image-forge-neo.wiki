# Changelog

See also the [releases](https://github.com/eduardoabreu81/flux3-image-forge-neo/releases).

## v0.2.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **FLUX.3 Image** and shows in Forge's **Preset Editor**, where you can change it or save your own variants
- **Base suggestion for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, a **Base** profile is suggested for the base checkpoint: Euler, FLUX.3, 50 steps, CFG 4

## v0.1.2 - Black Forest Labs' New Defaults

- **New sampling defaults** - the FLUX.3 schedule and the base model's CFG now follow the values Black Forest Labs and ComfyUI use. The same seed gives a different picture than before.
- **New file names** - the installation table lists the names on Hugging Face today. Files you already have keep working.

## v0.1.1 - Works Alongside Other Extensions

- **Plays well with other extensions** - the Forge check no longer breaks when another extension loads first and hooks the loader.

## v0.1.0 - First Release

- **FLUX 3 Image Klein in Forge Neo** - the 16-step distilled model and the base model, in BF16, INT8 and NVFP4 files.
- **Reference images** - edit a picture, or combine up to 10 of them, with img2img and ImageStitch.
- **Layout by boxes** - place, add, move or remove things by giving their boxes in the prompt.
- **Draw the boxes with the mouse** - with the companion [Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) extension.
- **FLUX.3 Image UI preset** and **FLUX.3** schedule - ready to generate.
- **Older GPUs** - works on cards without bf16 (RTX 20xx), tested on an 8 GB RTX 2070.
