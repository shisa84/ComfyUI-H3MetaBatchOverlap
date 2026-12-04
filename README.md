# H3 Meta Batch Overlap

Loop a long source video through MiniMax H3 (e.g. the Character Swap LoRA) with a VHS **Meta Batch Manager**, chaining the clips with [H3 Motion Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) for seamless joins.

Motion Context pins the previous clip's last `context_length` frames at the head of each new clip, so every generated clip is `context_length` frames longer than the batch, and those frames are trimmed off afterward. For the reference video to stay frame-aligned with the generated clip, it has to start with those same frames. **H3 Meta Batch Overlap** does that: it prepends the previous batch's last `overlap` frames to each batch, and gives the batch index used to load and save the Motion Context latents.

**Live demo:** https://youtu.be/Rt_X0STyIZc

## Installation

```
cd ComfyUI/custom_nodes
git clone https://github.com/shisa84/ComfyUI-H3MetaBatchOverlap
git clone https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context
git clone https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite
```

Restart ComfyUI. No extra Python dependencies.

The example workflows also use:

- [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes): Set/Get nodes, sampling preview, VRAM Debug (2-pass workflows).
- [ComfyUI_essentials](https://github.com/cubiq/ComfyUI_essentials): Display Any (optional).
- [H3-Optimizations](https://github.com/Zironic/H3-Optimizations): sparse attention + memory optimization (all example workflows).
- [ComfyUI-H3MotionContextResize](https://github.com/shisa84/ComfyUI-H3MotionContextResize): `2pass_x2` only.
- ComfyUI-Viggle-Remake (Viggle Remake workflow): the [`comfyui/ComfyUI-Viggle-Remake`](https://huggingface.co/Viggle/Viggle-Remake/tree/main/comfyui/ComfyUI-Viggle-Remake) folder of [Viggle/Viggle-Remake](https://huggingface.co/Viggle/Viggle-Remake), copied into `ComfyUI/custom_nodes/`.

## Example workflows

All in `example_workflows/`. Each one is the Character Swap LoRA in a Meta Batch loop with Motion Context, `overlap` 22, Meta Batch 119, except the Viggle Remake one (last row).

| Workflow | Model | Sampling |
|---|---|---|
| `H3_Character_Swap_Pro_1pass_turbo_switch.json` | MiniMax H3 ref2va + Character Swap v1 | 1 pass at 0.8 MP, optional turbo LoRA, sparse + memopt |
| `H3_Character_Swap_Pro_2pass_x2.json` | MiniMax H3 ref2va + Character Swap v1 | Pass 1 draft at 0.2 MP, latent x2 upscale, pass 2 = 3 turbo steps with sparse + memopt |
| `H3_Character_Swap_Pro_2pass_x2_Singularity.json` | Singularity v1.3 + Character Swap v1 | Pass 1 = Pika flex LoRA, lcm 6 steps at 0.4 MP; latent x2 upscale; pass 2 = 1 DMD step with sparse + memopt |
| `H3_Character_Swap_Pro_2pass_x2_Singularity_silver_8steps.json` | same | same, with pass 1 = silver dareties ref2v turbo LoRA at 0.75, er_sde, beta, 8 steps |
| `H3_Character_Swap_Pro_v1.5_1pass_turbo_switch.json` | MiniMax H3 ref2va + Character Swap v1.5 | same as `Pro_1pass_turbo_switch` |
| `H3_Character_Swap_Pro_v1.5_2pass_x2.json` | MiniMax H3 ref2va + Character Swap v1.5 | same as `Pro_2pass_x2` |
| `H3_Character_Swap_Pro_v1.5_2pass_x2_Singularity.json` | Singularity v1.3 + Character Swap v1.5 | same as `Pro_2pass_x2_Singularity` |
| `H3_Character_Swap_Pro_v1.5_2pass_x2_Singularity_silver_8steps.json` | same | same as `Pro_2pass_x2_Singularity_silver_8steps` |
| `H3_BFS_Character_Swap_v1.1_1pass_turbo_switch.json` | MiniMax H3 ref2va + Character Swap v1.1 | 1 pass at 0.8 MP, 4-step turbo LoRA, sparse + memopt; the source batch goes into Add Guide instead of `<Video 1>` |
| `H3_BFS_Character_Swap_v1.1_DMD_1pass_turbo_switch.json` | same | same, with the DMD 8-step turbo LoRA instead |
| `H3_BFS_Character_Swap_v1.1_2pass_LMS.json` | MiniMax H3 ref2va + Character Swap v1.1 | Pass 1 draft at 0.2 MP with the 4-step turbo LoRA; LMS latent x2 upscale; pass 2 = 2 steps from sigma 0.63, same model, reference and prompt as pass 1, sparse + memopt |
| `H3_BFS_Character_Swap_v1.1_DMD_2pass_LMS.json` | same | same, with the DMD 8-step turbo LoRA instead |
| `H3_Viggle_Remake_Character_Swap_Meta_Batch_Overlap.json` | Viggle Remake swap | 1 pass at 480p (832 x 480), 6 steps. No Motion Context: each render starts with the previous render's last 17 frames (Remake Prefix), `overlap` 17, Meta Batch 124 |

### Choosing a workflow

Tested on 6 videos (dance and close-ups, 9:16 and 16:9) with the same character reference sheet and seed.

![Which workflow for which shot](images/which_workflow_for_which_shot.webp)

| Source video | Shot | Workflow |
|---|---|---|
| Portrait (9:16) | Wide shot | BFS v1.1: the one that seems to work best. |
| Portrait (9:16) | Medium shot | BFS v1.1 or Viggle Remake: both seem to work well. |
| Portrait padded to landscape (16:9) | Medium shot | Swap Pro or Viggle Remake: Swap Pro works most often. |
| Landscape (16:9) | Wide shot | BFS v1.1: clearly the best here. |
| Landscape (16:9) | Medium shot | Almost any workflow: nearly all of them work. |
| Landscape (16:9) | Close-up, source very different from the target | BFS v1.1 or Swap Pro v1.5: about 50/50 between the two. |

**Avoid** 2 passes on the base model: it always changes the face.

Times are for one batch of 119 frames (124 for Viggle) on an RTX 5060 Ti 8 GB, final size 1216 x 672.

| | 1 pass turbo | 1 pass no turbo | 2 passes | Singularity | Singularity silver |
|---|---|---|---|---|---|
| Pro v1 / v1.5 | ~4min7s | ~14min31s | ~4min55s | ~3min36s | ~4min14s |
| BFS v1.1 | ~5min52s | ~21min58s | ~4min54s (LMS) | | |
| BFS v1.1 DMD | ~9min51s | ~21min35s | ~5min36s (LMS) | | |
| Viggle Remake (832 x 480) | ~6min14s | | | | |

- **Character Swap Pro (v1 and v1.5)** needs a 16:9 video. On a 9:16 video the face and hair mostly stay the source's and only the clothes change; v1.5 `1pass_turbo` is the only one that half works. Even in 16:9, the 2-pass and Singularity workflows sometimes keep the source face on close-ups. Padding a 9:16 video to 16:9 with bands of its background colour makes the 1-pass workflows work: the bands come out as a continuous background. On a plain, empty background, the 1-pass workflows also replace the background (`turbo` copies the reference sheet into it). v1.5 keeps the reference's glasses better when the head turns; otherwise v1 and v1.5 give the same results.
- **BFS Character Swap v1.1 and DMD** swap the character on 9:16 and 16:9 videos in one pass, but fail on a 9:16 video padded to 16:9, and are hit and miss on close-ups (only `DMD_1pass_turbo` passed there). They follow the source as a guide, so padding bands stay visible and a coloured background can turn grey. `2pass_LMS` is as fast as the 1-pass turbo or faster, and sharper, but it changes the face: see "Avoid" above.
- **Viggle Remake** swaps the character on the medium shots (9:16, padded 16:9 and 16:9) and keeps the background (an empty one too), but only at 480p. It did not pass on the two wide shots or on the close-up. Padding bands stay visible.

**v1.1: 4-step turbo vs DMD 8-step.** With the same seed (0.2 MP, 2 meta batches), `DMD` gives more detail: hair strands, face and glasses are sharper. It takes about 1.5x longer (8 steps instead of 4). Colours, motion and the joins between batches are the same. Use the 4-step version for quick tests.

**Singularity: Pika vs silver.** With the same seed (0.2 MP, 2 meta batches), the silver version takes about 15% longer and loses the reference's glasses; the Pika version keeps them. Motion and joins are the same.

Motion Context in the 2-pass workflows: `2pass_x2_Singularity` and the `2pass_LMS` workflows keep one chain per pass (`h3_swap_context_p1/` and `h3_swap_context_x2/`); `2pass_x2` saves only the x2 latent and shrinks it with H3 Motion Context Resize for pass 1.

**8 GB VRAM**: all example workflows run on 8 GB cards (RTX 5060 Ti 8 GB and RTX 5050) with their default settings. Only `2pass_x2_Singularity` has been pushed to its maximum so far: Load Video `custom_height` 480 with Resolution Selector 0.4 MP (draft 864 x 480, final 1728 x 960) at Meta Batch 119.

### Models

- MiniMax H3 models (ref2va diffusion model, video/audio VAEs, text encoder, turbo and Pika LoRAs): [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3). Each workflow's "Model Links" note lists the files and their folders. The workflows load the LoRAs from `ComfyUI/models/loras/mmh3/` (Pika flex from `loras/pika/`): put them there, or pick them again in the LoRA loaders.
- Character Swap LoRA v1: [akatz-ai/MiniMax-H3-Character-Swap-LoRA](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA) · [download `h3_character_swap_pro4500_1000.safetensors`](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA/resolve/main/h3_character_swap_pro4500_1000.safetensors), into `ComfyUI/models/loras/mmh3/`, strength 1.0.
- Character Swap LoRA v1.5 (`Pro_v1.5` workflows): [download `h3_character_swap_v1.5.safetensors`](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA/resolve/main/h3_character_swap_v1.5.safetensors), into `ComfyUI/models/loras/mmh3/`, strength 1.0.
- Character Swap LoRA v1.1 (v1.1 workflows): [download `minimax_h3_character_swap_v1.1_ref2va_fro.safetensors`](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/loras/minimax_h3_character_swap_v1.1_ref2va_fro.safetensors) from [Alissonerdx/Minimax-H3-ComfyUI](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI), into `ComfyUI/models/loras/mmh3/`, strength 1.0.
- Singularity v1.3: [WarmBloodAban/Minimax-h3_Singularity](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity), `Minimax-h3_Singularity_ref2va_Pruned_v1.3_int8.safetensors` into `ComfyUI/models/diffusion_models/`.
- Silver dareties ref2v turbo LoRA (`Singularity_silver_8steps`): [download `minimax_h3_ref2v_turbo_silver_dareties_comfy_pruned_v2.safetensors`](https://huggingface.co/silveroxides/MiniMax-H3_tests/resolve/main/silver_official_releases/minimax_h3_ref2v_turbo_silver_dareties_comfy_pruned_v2.safetensors) from [silveroxides/MiniMax-H3_tests](https://huggingface.co/silveroxides/MiniMax-H3_tests/tree/main/silver_official_releases), into `ComfyUI/models/loras/mmh3/`.
- DMD turbo LoRA: [RunningHubAI/rh-minimax-h3-dmd-ref2va-8step-turbo-pruned.safetensors-lora](https://huggingface.co/RunningHubAI/rh-minimax-h3-dmd-ref2va-8step-turbo-pruned.safetensors-lora), `minimax_h3_dmd_ref2va_8step_turbo_pruned.safetensors` into `ComfyUI/models/loras/mmh3/`.
- Latent x2 upscaler (`2pass_x2` workflows): [download `minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors`](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/resolve/main/minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors) from [LBH-123-AI/Minimax_h3_latent_Upscaler](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler), saved as `minimax_h3_latent_upscaler_3d_fp16.safetensors` in `ComfyUI/models/latent_upscale_models/`.
- Viggle Remake swap model (Viggle Remake workflow): [download `viggle_remake_swap_pruned_int8_convrot.safetensors`](https://huggingface.co/Viggle/Viggle-Remake/resolve/main/int8/viggle_remake_swap_pruned_int8_convrot.safetensors) from [Viggle/Viggle-Remake](https://huggingface.co/Viggle/Viggle-Remake), into `ComfyUI/models/diffusion_models/`. The swap LoRA is already merged in. It uses the MiniMax H3 text encoder and VAEs.
- LMS latent x2 upscaler (`2pass_LMS` workflows): [download `h3_upscaler_lms_v0.1.safetensors`](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/resolve/main/latent_upscaler/h3_upscaler_lms_v0.1.safetensors) ([doc](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/docs/lms.md)) into `ComfyUI/models/latent_upscale_models/`.
- Live preview (all workflows): [download `taeh3.safetensors`](https://huggingface.co/Kijai/MiniMax-H3-TAE/resolve/main/vae_approx/taeh3.safetensors) from [Kijai/MiniMax-H3-TAE](https://huggingface.co/Kijai/MiniMax-H3-TAE), into `ComfyUI/models/vae_approx/`.

## Node

**H3 Meta Batch Overlap** (category `video/minimax`)

| Input | |
|---|---|
| meta_batch | The same Meta Batch Manager as the Load Video. |
| images | This batch's frames, from the meta-batched Load Video. |
| overlap | Frames carried over from the previous batch. Same value as Motion Context's `context_length`. |

| Output | |
|---|---|
| images | The previous batch's last `overlap` frames followed by this batch. On the first batch, its first frame is repeated instead. |
| batch_index | 0 for the first batch, then 1, 2, ... |

## Wiring

See `example_workflows/H3_Character_Swap_Pro_1pass_turbo_switch.json`.

- **Meta Batch Manager** → Load Video `meta_batch` and Overlap `meta_batch` (and Video Combine `meta_batch`).
- **Load Video** `IMAGE` → Overlap `images`. Set `force_rate` to 24 and `format` to `None` (the Wan preset rejects batch sizes that aren't 4k+1). Use VHS **Load Video (FFmpeg)**, as the example workflows do: the plain Load Video can drop the last batch when it resizes the video.
- **Overlap** `images` → MiniMaxH3ReferenceToVideo `ref_video`, and → Get Image Size, whose `batch_size` goes into the H3 `length`.
- **Motion Context** between MiniMaxH3ReferenceToVideo and the guider, `context_length` = `overlap`.
- **Motion Context Load Latent** `clip_index` = `batch_index` (0 loads nothing, so the first clip runs without context).
- **Motion Context Save Latent** after the sampler, `clip_index` = `batch_index + 1` (e.g. a Math Expression `a + 1`). Use the same folder on both: Load `latent_path` `h3_swap_context`, Save `filename_prefix` `h3_swap_context/clip`.
- **Motion Context Trim** after the decode, `trim_frames` typed in as `overlap`. Don't wire it from Motion Context's `trim_frames`: that one is 0 on the first batch, which would leave the first clip `overlap` frames too long.

## Settings

H3 only generates 17k+5 frames and `overlap` is one of 5, 22, 39, 56, so the batch must be a multiple of 17.

| overlap | Meta Batch | H3 length (= batch + overlap) | frame_load_cap (= batch × n) |
|---|---|---|---|
| 5 | 119 | 124 | 119 × n (4.96 s × n) |
| 5 | 136 | 141 | 136 × n (5.67 s × n) |
| 5 | 170 | 175 | 170 × n (7.08 s × n) |
| 5 | 238 | 243 | 238 × n (9.92 s × n) |
| 22 | 85 | 107 | 85 × n (3.54 s × n) |
| 22 | 102 | 124 | 102 × n (4.25 s × n) |
| 22 | 119 | 141 | 119 × n (4.96 s × n) |
| 22 | 136 | 158 | 136 × n (5.67 s × n) |
| 22 | 153 | 175 | 153 × n (6.38 s × n) |
| 22 | 170 | 192 | 170 × n (7.08 s × n) |
| 22 | 187 | 209 | 187 × n (7.79 s × n) |
| 22 | 204 | 226 | 204 × n (8.50 s × n) |
| 22 | 221 | 243 | 221 × n (9.21 s × n) |
| 22 | 238 | 260 | 238 × n (9.92 s × n) |
| 22 | 289 | 311 | 289 × n (12.04 s × n) |
| 22 | 340 | 362 | 340 × n (14.17 s × n) |
| 39 | 119 | 158 | 119 × n (4.96 s × n) |
| 39 | 170 | 209 | 170 × n (7.08 s × n) |
| 39 | 238 | 277 | 238 × n (9.92 s × n) |
| 56 | 119 | 175 | 119 × n (4.96 s × n) |
| 56 | 170 | 226 | 170 × n (7.08 s × n) |
| 56 | 238 | 294 | 238 × n (9.92 s × n) |

- overlap = context_length = trim_frames.
- n = number of loops: the largest whole number with batch × n ≤ (video seconds × 24 − skip_first_frames). `skip_first_frames` and `frame_load_cap` both count frames after `force_rate` 24.
- With `frame_load_cap` = 0 the last batch only gets the leftover frames: H3 rounds its length up to the next 17k+5, so the output ends up to 16 frames longer than the source, and that last clip has a very short reference video.
- H3's trained range is about 124-362 frames.

## Notes

- Always run the meta batch from the start. The previous batch's frames are kept in memory only, so after a ComfyUI restart mid-run the next batch stops with an error.
- The previous batch's tail is kept at the Load Video's resolution. With a 4K source, set Load Video `custom_width` or `custom_height` to save RAM.
- H3 does not resize the reference video to the generation size: it keeps the Load Video size, capped at a 768 short edge. The reference video runs through every sampling step at that size, so Load Video's size weighs on VRAM as much as the generation size. Lower it first if a batch runs out of memory.
