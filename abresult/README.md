# Image A/B for 1.11.1

The comparisons behind [Measured on images (1.11.1)](../README.md#measured-on-images-1111).

Every variant ran with the same prompt, seed and resolution; RMSE (shown under each tile) is the pixel distance to a reference of the same seed, lower is closer. References: Flow Matching - HC2 at 4x the steps; EDM - RK4 at the same steps (4x the calls). Seeds 5050 and 505050, as in `docs/ab-1.9.0`. RTX 2070 8 GB.

| Sheet | What it shows |
|:--|:--|
| `01_anima_integrators_s*.jpg` | Anima, CFG 4, 25 calls: Euler, DPM++ 2M (ComfyUI), HC2, HC3 - a draw between the last three |
| `02_anima_beta_schedule_s*.jpg` | Anima, CFG 4: the model's schedule vs `ddrk_model_beta` - beta closer on both seeds |
| `03_anima_sigma_adapt_s*.jpg` | Anima, CFG 4: `sigma_adapt` 0 vs 0.10 - 0.10 furthest from the reference on both seeds |
| `04_illustrious_equal_calls_s*.jpg` | Illustrious (EDM), CFG 5, 20 calls: Euler, Heun 10, DPM++ 2M Karras, HC3 |
| `05_krea_cfg1_s*.jpg` | RedCraft Krea 2, CFG 1, 12 steps: Euler, HC2, HC3, HC3 + beta - a tie |
| `06_anima_sharpness_s5050.jpg` | Anima: character `neutral` vs `sharp` (sharpness 0.12), crop of the hands |

`results.csv` - every generation of the run: `model`, `seed`, `variant`, `rmse_to_reference`, `sharpness_vs_reference` (variance of the Laplacian of luminance, 1.0 = as the reference), `detail_vs_reference` (mean luminance gradient, same scale), `luma_range` (0.5-99.5 percentile spread), `seconds` (with model loading). Qwen Image ran one seed without a reference, so it has no RMSE. The "stock ComfyUI sampler (registry settings)" rows are the harness's own ComfyUI path with each checkpoint's CivitAI settings; on Krea 2 and Qwen Image it produced noise, which says more about those settings than about any sampler.
