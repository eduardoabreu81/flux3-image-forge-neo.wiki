# Reference Images

The distilled model with the **FLUX.3 Image** preset (**flux3** on an older Forge Neo; Euler, FLUX.3, 16 steps, CFG 1), `flux3_image_klein_sd_int8_convrot`.

### One reference: img2img

<table><tr><td align="center" valign="top"><a href="images/fox-distilled.jpg"><img src="images/fox-distilled.jpg" alt="The fox" width="420"></a><br><sub>input</sub></td><td align="center" valign="top"><a href="images/fox-scarf.jpg"><img src="images/fox-scarf.jpg" alt="The fox with a red scarf" width="420"></a><br><sub>result</sub></td></tr></table>

img2img with **Settings** → **[Klein] Enable Reference** on and **Denoising strength** 1: the input becomes the reference. The prompt describes the whole picture, with the change folded in:

```text
Full-color photograph, eye-level medium shot in late afternoon sunlight: the same red fox curled asleep in fresh snow at the edge of a pine forest, now wearing a chunky red knitted scarf wrapped around its neck, warm side light on its fur, soft blue shadows, shallow depth of field, the trees behind it blurred
```

1024×1024, seed 42 - about a minute.

### Two references: ImageStitch

<a href="images/fox-church-2-refs.jpg"><img src="images/fox-church-2-refs.jpg" alt="The fox asleep on the church pew" width="520"></a>

txt2img with the fox and the distilled church of [[Text to Image]] in **ImageStitch Integrated** (maximum side 1024). The prompt names them by their order:

```text
Full-color indoor large-format photograph in a vertical composition: the red fox from the first image lies curled asleep on the empty wooden pew inside the brutalist concrete church from the second image. A single slot of hard daylight falls diagonally from a narrow opening high in the raw concrete wall and lands on the sleeping fox, lighting its orange fur warmly, with dust particles suspended in the beam. The rest of the nave stays in dense grey-brown shadow, concrete walls with formwork seams rising around the pew.
```

832×1248, seed 42 - about 95 seconds.

### Three references

<a href="images/fox-church-poster-3-refs.jpg"><img src="images/fox-church-poster-3-refs.jpg" alt="The fox on the pew, under a poster of the running silhouette" width="520"></a>

The same two, plus the running silhouette of [[Layout and Box Edits]], with ImageStitch's maximum side at 768:

```text
Full-color indoor large-format photograph in a vertical composition: the red fox from the first image lies curled asleep on the empty wooden pew inside the brutalist concrete church from the second image. On the raw concrete wall behind the pew hangs a large framed poster of the third image, the black running silhouette on a vibrant chartreuse background. A single slot of hard daylight falls diagonally from a narrow opening high in the wall and lands on the sleeping fox, lighting its orange fur warmly, with dust particles suspended in the beam; the rest of the nave stays in dense grey-brown shadow.
```

832×1248, seed 42 - about 84 seconds. Each reference adds to the time; up to 10 are supported.
