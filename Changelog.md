# Changelog

See also the [releases](https://github.com/eduardoabreu81/flux3-image-forge-neo/releases).

## v0.3.4 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.3.3 - Edits With Any Seed

- **Edits with the seed that made the picture come out right** - editing a picture with the seed and size that made it gave a harsher picture with dull, dirty colors: a red car asked to be yellow came out ochre. Any seed works now, on Forge Neo and on reForge. Edits with the same seed and settings as before come out different; text-to-image pictures stay the same, pixel for pixel
- **The second reference is no longer ignored** - with the seed that had made the first picture, an edit with two references could leave the second one out: asked for both cars on the road, it drew only the first

## v0.3.2 - Fast Edits On 8 GB Cards

- **Edits with a large reference no longer crawl on 8 GB cards** - on an RTX 2070, an img2img edit (or a large ImageStitch reference) took about 5 minutes, against 25 seconds for a picture with no reference: Forge Neo planned the memory for the picture alone, kept the whole model on the card and ran out of room for the reference. The reference is now counted, and the same edit takes under a minute (46 s of sampling at 1024x1024, 16 steps)
- Nothing changes for pictures without a reference

## v0.3.1 - Quiet On reForge

- **No "not verified" notice on reForge** - reForge lists the extension among its verified third-party scripts, so the "is not verified with third-party scripts" notice it writes on every generation of other families no longer names it
- **Forge Neo unchanged** - the same pictures as v0.3.0, pixel for pixel

## v0.3.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6), which loads FLUX 3 on ComfyUI's code; the extension adds only what reForge lacks and changes no reForge file
- **Reference images on reForge** - reForge's own field (up to three), each brought down to about one megapixel on the 16-pixel grid before the autoencoder
- **Layout by Boxes on reForge** - the JSON that sd-dynamic-prompts breaks is put back together before the prompt is encoded
- **Forge Neo unchanged** - everything works as in v0.2.0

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
