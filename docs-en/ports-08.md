# LTX-Video · Node reference

[Node index](nodes.md) · [Previous](ports-07.md) · [Next](ports-09.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 Get Tiling Sizes](#node-71) | `LTXVGetTilingSizes` | 6 / 1 | `INT` · `FLOAT` · `BOOLEAN` … |
| [🅛🅣🅧 Float To Int](#node-72) | `LTXFloatToInt` | 1 / 0 | `INT` |
| [🅛🅣🅧 LTXV Multi Prompt Provider](#node-73) | `LTXVMultiPromptProvider` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 Multi Prompt Provider](#node-74) | `MultiPromptProvider` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 LTXV Base Sampler](#node-75) | `LTXVBaseSampler` | 9 / 6 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV Extend Sampler](#node-76) | `LTXVExtendSampler` | 10 / 4 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV In Context Sampler](#node-77) | `LTXVInContextSampler` | 6 / 2 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV Looping Sampler](#node-78) | `LTXVLoopingSampler` | 15 / 9 | `LATENT` |
| [🅛🅣🅧 LTXV Tiled Sampler](#node-79) | `LTXVTiledSampler` | 13 / 3 | `LATENT` |
| [🅛🅣🅧 Tiled Fusion Sampler](#node-80) | `LTXVTiledFusionSampler` | 14 / 2 | `LATENT` |

<a name="node-71"></a>

### 🅛🅣🅧 Get Tiling Sizes

Workflow ID `LTXVGetTilingSizes` · Menu `ltxvideo`

![🅛🅣🅧 Get Tiling Sizes · wiring diagram](../docs-cn/art/node-071.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `width` | `INT` | 1 to 16384 |
| Required | `height` | `INT` | 1 to 16384 |
| Required | `frame_count` | `INT` | 1 to 10000 |
| Required | `tile_size` | `COMBO` | Dropdown |
| Required | `initial_canvas_size` | `COMBO` | Dropdown |
| Required | `output_size` | `COMBO` | Dropdown |
| Optional | `image` | `IMAGE` | Image batch |
| Output 1 | `initial_canvas_width` | `INT` | Integer |
| Output 2 | `initial_canvas_height` | `INT` | Integer |
| Output 3 | `tile_width` | `INT` | Integer |
| Output 4 | `tile_height` | `INT` | Integer |
| Output 5 | `output_width` | `INT` | Integer |
| Output 6 | `output_height` | `INT` | Integer |
| Output 7 | `overlap_frac` | `FLOAT` | Float |
| Output 8 | `tile_frames` | `INT` | Integer |
| Output 9 | `is_8k` | `BOOLEAN` | Boolean |
| Output 10 | `summary` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-72"></a>

### 🅛🅣🅧 Float To Int

Workflow ID `LTXFloatToInt` · Menu `math/conversion`

![🅛🅣🅧 Float To Int · wiring diagram](../docs-cn/art/node-072.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-73"></a>

### 🅛🅣🅧 LTXV Multi Prompt Provider

Workflow ID `LTXVMultiPromptProvider` · Menu `prompt`

![🅛🅣🅧 LTXV Multi Prompt Provider · wiring diagram](../docs-cn/art/node-073.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompts` | `STRING` | Text |
| Required | `clip` | `CLIP` | Text encoder |
| Output 1 | `conditionings` | `CONDITIONING` | Conditioning |

<a name="node-74"></a>

### 🅛🅣🅧 Multi Prompt Provider

Workflow ID `MultiPromptProvider` · Menu `prompt`

![🅛🅣🅧 Multi Prompt Provider · wiring diagram](../docs-cn/art/node-074.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompts` | `STRING` | Text |
| Required | `clip` | `CLIP` | Text encoder |
| Output 1 | `conditionings` | `CONDITIONING` | Conditioning |

<a name="node-75"></a>

### 🅛🅣🅧 LTXV Base Sampler

Workflow ID `LTXVBaseSampler` · Menu `sampling`

![🅛🅣🅧 LTXV Base Sampler · wiring diagram](../docs-cn/art/node-075.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `vae` | `VAE` | VAE |
| Required | `width` | `INT` | 64 to 16384 |
| Required | `height` | `INT` | 64 to 16384 |
| Required | `num_frames` | `INT` | 1 to 16384 |
| Required | `guider` | `GUIDER` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `noise` | `NOISE` | — |
| Optional | `optional_cond_images` | `IMAGE` | Image batch |
| Optional | `optional_cond_indices` | `STRING` | Text |
| Optional | `strength` | `FLOAT` | 0 to 1 |
| Optional | `crop` | `COMBO` | Dropdown |
| Optional | `crf` | `INT` | 0 to 100 |
| Optional | `blur` | `INT` | 0 to 10 |
| Output 1 | `denoised` | `LATENT` | Latent samples |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |
| Output 3 | `negative` | `CONDITIONING` | Conditioning |

<a name="node-76"></a>

### 🅛🅣🅧 LTXV Extend Sampler

Workflow ID `LTXVExtendSampler` · Menu `sampling`

![🅛🅣🅧 LTXV Extend Sampler · wiring diagram](../docs-cn/art/node-076.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `vae` | `VAE` | VAE |
| Required | `latents` | `LATENT` | Latent samples |
| Required | `num_new_frames` | `INT` | -1 to 16384 |
| Required | `frame_overlap` | `INT` | 16 to 128 |
| Required | `guider` | `GUIDER` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `noise` | `NOISE` | — |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `optional_guiding_latents` | `LATENT` | Latent samples |
| Optional | `optional_cond_images` | `IMAGE` | Image batch |
| Optional | `optional_cond_indices` | `STRING` | Text |
| Optional | `cond_image_strength` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `denoised_video` | `LATENT` | Latent samples |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |
| Output 3 | `negative` | `CONDITIONING` | Conditioning |

<a name="node-77"></a>

### 🅛🅣🅧 LTXV In Context Sampler

Workflow ID `LTXVInContextSampler` · Menu `sampling`

![🅛🅣🅧 LTXV In Context Sampler · wiring diagram](../docs-cn/art/node-077.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Required | `guider` | `GUIDER` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `noise` | `NOISE` | — |
| Required | `guiding_latents` | `LATENT` | Latent samples |
| Optional | `optional_cond_images` | `IMAGE` | Image batch |
| Optional | `num_frames` | `INT` | -1 to 1000 |
| Output 1 | `denoised_video` | `LATENT` | Latent samples |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |
| Output 3 | `negative` | `CONDITIONING` | Conditioning |

<a name="node-78"></a>

### 🅛🅣🅧 LTXV Looping Sampler

Workflow ID `LTXVLoopingSampler` · Menu `sampling`

![🅛🅣🅧 LTXV Looping Sampler · wiring diagram](../docs-cn/art/node-078.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `vae` | `VAE` | VAE |
| Required | `noise` | `NOISE` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `guider` | `GUIDER` | — |
| Required | `latents` | `LATENT` | Latent samples |
| Required | `temporal_tile_size` | `INT` | 24 to 1000 |
| Required | `temporal_overlap` | `INT` | 16 to 80 |
| Required | `guiding_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `temporal_overlap_cond_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `cond_image_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `horizontal_tiles` | `INT` | 1 to 6 |
| Required | `vertical_tiles` | `INT` | 1 to 6 |
| Required | `spatial_overlap` | `INT` | 1 to 8 |
| Optional | `optional_cond_images` | `IMAGE` | Image batch |
| Optional | `optional_guiding_latents` | `LATENT` | Latent samples |
| Optional | `adain_factor` | `FLOAT` | 0.0 to 1.0 |
| Optional | `optional_positive_conditionings` | `CONDITIONING` | Conditioning |
| Optional | `optional_negative_index_latents` | `LATENT` | Latent samples |
| Optional | `guiding_start_step` | `INT` | 0 to 1000 |
| Optional | `guiding_end_step` | `INT` | 0 to 1000 |
| Optional | `optional_cond_image_indices` | `STRING` | Text |
| Optional | `optional_normalizing_latents` | `LATENT` | Latent samples |
| Output 1 | `denoised_output` | `LATENT` | Latent samples |

<a name="node-79"></a>

### 🅛🅣🅧 LTXV Tiled Sampler

Workflow ID `LTXVTiledSampler` · Menu `sampling`

![🅛🅣🅧 LTXV Tiled Sampler · wiring diagram](../docs-cn/art/node-079.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `vae` | `VAE` | VAE |
| Required | `noise` | `NOISE` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `guider` | `GUIDER` | — |
| Required | `latents` | `LATENT` | Latent samples |
| Required | `horizontal_tiles` | `INT` | 1 to 6 |
| Required | `vertical_tiles` | `INT` | 1 to 6 |
| Required | `overlap` | `INT` | 1 to 8 |
| Required | `latents_cond_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `boost_latent_similarity` | `BOOLEAN` | Boolean |
| Required | `crop` | `COMBO` | Dropdown |
| Optional | `optional_cond_images` | `IMAGE` | Image batch |
| Optional | `optional_cond_indices` | `STRING` | Text |
| Optional | `images_cond_strengths` | `STRING` | Text |
| Output 1 | `output` | `LATENT` | Latent samples |
| Output 2 | `denoised_output` | `LATENT` | Latent samples |

<a name="node-80"></a>

### 🅛🅣🅧 Tiled Fusion Sampler

Workflow ID `LTXVTiledFusionSampler` · Menu `sampling`

![🅛🅣🅧 Tiled Fusion Sampler · wiring diagram](../docs-cn/art/node-080.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `latents` | `LATENT` | Latent samples |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `seed` | `INT` | Integer |
| Required | `cfg` | `FLOAT` | 0.0 to 20.0 |
| Required | `tile_width` | `INT` | 256 to 4096 |
| Required | `tile_height` | `INT` | 256 to 4096 |
| Required | `overlap_frac` | `FLOAT` | 0.25 to 0.75 |
| Required | `blend_var` | `FLOAT` | 0.01 to 0.2 |
| Required | `grid_cycle` | `INT` | 1 to 4 |
| Required | `tile_frames` | `INT` | 0 to 1000 |
| Optional | `vae` | `VAE` | VAE |
| Optional | `canvas_device` | `COMBO` | Dropdown |
| Output 1 | `output` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-07.md) · [Next](ports-09.md)
