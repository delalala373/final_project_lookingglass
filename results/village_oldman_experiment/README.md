# Snowy mountain village and an old man

This run tests whether a single painting can show a snowy village when viewed directly and an old man's face in a cylindrical mirror. The village is recognizable, but the simulated reflection shows only part of the face.

![Left: village canvas with a curved band. Center: generated portrait. Right: simulated mirror showing the lower face.](comparison.jpg)

| Image (left to right) | What to look for |
| --- | --- |
| [Canvas](canvas.png) | Snow-covered roofs and mountains are visible. A curved band crosses the landscape on the right. |
| [Second view](view2.png) | The model generated a recognizable portrait. This is the second view's prediction, not a reflection rendered from the canvas. |
| [Mirror preview](preview_cylindrical_mirror.png) | The cylindrical surface reflects the beard and lower face. The eyes and forehead are missing from the reflection. The black ellipse is the cylinder's top cap. |

The **mirror preview** is the relevant test of the optical effect. The portrait in the middle alone does not demonstrate that the canvas reproduces the full face. This is one seed and one camera configuration, not an ablation study.

## Run settings

| Parameter | Value |
| --- | --- |
| Model | `stabilityai/stable-diffusion-3.5-medium` (local cache) |
| Hardware | NVIDIA GeForce RTX 5060 Laptop GPU, 8 GB VRAM |
| Precision and memory | BF16, CPU offload |
| Resolution | 1024 × 1024 per view |
| Sampling | 28 steps, guidance 4.5, seed 0, no time travel |
| Blending | 5 pyramid levels, alpha 0.5, LOD-aware warping and VAE correction enabled |
| Mirror | Default radius 0.18, height 0.22, camera distance 1.0 (fractions of image size), elevation 40°, field of view 35° |
| Generation time | 442.8 s (15.81 s/step on average), excluding model loading |

See [meta.json](meta.json) for the recorded arguments and [run.log](run.log) for the sampling milestones. The log excerpt omits local paths, warnings and loading progress bars.

## Reproduce

Follow the [project setup instructions](../../README.md#3-install). This run used the inference code from `9f5a33d` with a local CUDA compatibility fix in [`CylindricalMirrorView.render_scene`](../../lookingglass/mirror.py): pass `mirror_px.to(img.device)` and `cap_px.to(img.device)` as the respective `torch.where` conditions. On that revision, the masks otherwise remain on the CPU and preview rendering fails before the images are saved. The fix affects preview rendering only and is not included in this results folder.

From the repository root, run the following command. It writes to a separate folder to preserve the original outputs.

```bash
python scripts/generate.py \
  --prompt1 "an oil painting of a snowy mountain village" \
  --prompt2 "an oil painting of an old man" \
  --view mirror --size 1024 --steps 28 --guidance 4.5 --seed 0 \
  --levels 5 --alpha 0.5 --dtype bf16 --cpu-offload \
  --out results/village_oldman_rerun
```

The script writes the three PNGs and `meta.json`. The comparison above places 512 × 512 copies of the PNGs side by side.
