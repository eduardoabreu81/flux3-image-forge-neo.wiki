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

### Any seed works

<a href="images/edit-any-seed.jpg"><img src="images/edit-any-seed.jpg" alt="A red convertible, the edit to yellow before version 0.3.3, ochre and dull, and the edit now, bright yellow" width="900"></a>

Before version 0.3.3, an edit with the seed and size that had made its picture came out harsher, with dull and dirty colors: it started from the very noise the picture had grown from. The extension now shuffles the noise of every edit, so any seed works, also that one. The same seed and pictures still give the same edit.

img2img, 1024×1024, seed 42 for the picture and for both edits, the whole picture described again with the new color:

```text
Full-color photograph, wide shot from the side of the road in bright late-morning sun: four friends in their twenties ride in a vintage yellow convertible with the top down, driving along a coastal highway. The driver, a young man with a short beard and sunglasses, holds the wheel; next to him a young woman with long braids raises both arms in the wind; in the back seat a red-haired man laughs and a woman in a straw hat holds it down with one hand. The car's yellow paint and chrome bumper shine, its wheels are blurred by the speed. Behind them, a low stone wall, dark cliffs and a turquoise sea with white waves under a blue sky with a few small clouds. Natural skin texture, crisp detail
```

With two references the same seed could leave the second one out. The two cars in **ImageStitch Integrated**, txt2img, seed 42, which had made the first picture:

<a href="images/edit-any-seed-2-refs.jpg"><img src="images/edit-any-seed-2-refs.jpg" alt="Two pictures of red convertibles; before, only the first car, painted yellow; now, the yellow car in front and the red one behind" width="900"></a>

```text
Full-color photograph, wide shot from the side of the road in bright late-morning sun: on a coastal highway, the red convertible of the first image with its four friends drives in front, now painted yellow, and the red convertible of the second image with its four friends follows close behind it, still red. Behind them, a low stone wall, dark cliffs and a turquoise sea with white waves under a blue sky with a few small clouds. Natural skin texture, crisp detail
```

On an A40 with `flux3-image-klein-int8-convrot`: about 20 seconds with one reference, 30 with two.
