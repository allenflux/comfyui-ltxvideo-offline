# LTX-Video · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Img To Video Condition Only](#node-31) | `LTXVImgToVideoConditionOnly` | 4 / 1 | `LATENT` |
| [LTX Prepare Attn Injection](#node-32) | `LTXPrepareAttnInjections` | 6 / 1 | `LATENT` · `ATTN_INJ` |
| [🅛🅣🅧 LTXV Spatio Temporal Tiled VAE Decode](#node-33) | `LTXVSpatioTemporalTiledVAEDecode` | 9 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXV Tiled VAE Decode](#node-34) | `LTXVTiledVAEDecode` | 6 / 2 | `IMAGE` |
| [🅛🅣🅧 LTXV Add Latents](#node-35) | `LTXVAddLatents` | 2 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Dilate Latent](#node-36) | `LTXVDilateLatent` | 3 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Select Latents](#node-37) | `LTXVSelectLatents` | 3 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Set Video Latent Noise Masks](#node-38) | `LTXVSetVideoLatentNoiseMasks` | 2 / 0 | `LATENT` |
| [🅛🅣🅧 APG Guider](#node-39) | `APGGuider` | 7 / 0 | `GUIDER` |
| [🅛🅣🅧 Dynamic Conditioning](#node-40) | `DynamicConditioning` | 3 / 0 | `MODEL` |

<a name="node-31"></a>

### 🅛🅣🅧 LTXV Img To Video Condition Only

Workflow ID `LTXVImgToVideoConditionOnly` · Menu `conditioning/video_models`

![🅛🅣🅧 LTXV Img To Video Condition Only · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Required | `image` | `IMAGE` | Image batch |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `bypass` | `BOOLEAN` | Boolean |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-32"></a>

### LTX Prepare Attn Injection

Workflow ID `LTXPrepareAttnInjections` · Menu `fluxtapoz`

![LTX Prepare Attn Injection · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `attn_bank` | `ATTN_BANK` | — |
| Required | `query` | `BOOLEAN` | Boolean |
| Required | `key` | `BOOLEAN` | Boolean |
| Required | `value` | `BOOLEAN` | Boolean |
| Required | `inject_steps` | `INT` | 0 to 1000 |
| Optional | `blocks` | `LTX_BLOCKS` | — |
| Output 1 | `LATENT` | `LATENT` | Latent samples |
| Output 2 | `ATTN_INJ` | `ATTN_INJ` | — |

<a name="node-33"></a>

### 🅛🅣🅧 LTXV Spatio Temporal Tiled VAE Decode

Workflow ID `LTXVSpatioTemporalTiledVAEDecode` · Menu `latent`

![🅛🅣🅧 LTXV Spatio Temporal Tiled VAE Decode · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Required | `latents` | `LATENT` | Latent samples |
| Required | `spatial_tiles` | `INT` | 1 to 8 |
| Required | `spatial_overlap` | `INT` | 0 to 8 |
| Required | `temporal_tile_length` | `INT` | 2 to 1000 |
| Required | `temporal_overlap` | `INT` | 0 to 8 |
| Required | `last_frame_fix` | `BOOLEAN` | Boolean |
| Required | `working_device` | `COMBO` | Dropdown |
| Required | `working_dtype` | `COMBO` | Dropdown |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-34"></a>

### 🅛🅣🅧 LTXV Tiled VAE Decode

Workflow ID `LTXVTiledVAEDecode` · Menu `latent`

![🅛🅣🅧 LTXV Tiled VAE Decode · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Required | `latents` | `LATENT` | Latent samples |
| Required | `horizontal_tiles` | `INT` | 1 to 6 |
| Required | `vertical_tiles` | `INT` | 1 to 6 |
| Required | `overlap` | `INT` | 1 to 8 |
| Required | `last_frame_fix` | `BOOLEAN` | Boolean |
| Optional | `working_device` | `COMBO` | Dropdown |
| Optional | `working_dtype` | `COMBO` | Dropdown |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-35"></a>

### 🅛🅣🅧 LTXV Add Latents

Workflow ID `LTXVAddLatents` · Menu `latent/video`

![🅛🅣🅧 LTXV Add Latents · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents1` | `LATENT` | Latent samples |
| Required | `latents2` | `LATENT` | Latent samples |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-36"></a>

### 🅛🅣🅧 LTXV Dilate Latent

Workflow ID `LTXVDilateLatent` · Menu `latent/video`

![🅛🅣🅧 LTXV Dilate Latent · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Required | `horizontal_scale` | `INT` | 1 to 100 |
| Required | `vertical_scale` | `INT` | 1 to 100 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-37"></a>

### 🅛🅣🅧 LTXV Select Latents

Workflow ID `LTXVSelectLatents` · Menu `latent/video`

![🅛🅣🅧 LTXV Select Latents · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Required | `start_index` | `INT` | -9999 to 9999 |
| Required | `end_index` | `INT` | -9999 to 9999 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-38"></a>

### 🅛🅣🅧 LTXV Set Video Latent Noise Masks

Workflow ID `LTXVSetVideoLatentNoiseMasks` · Menu `latent/video`

![🅛🅣🅧 LTXV Set Video Latent Noise Masks · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Required | `masks` | `MASK` | Mask |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-39"></a>

### 🅛🅣🅧 APG Guider

Workflow ID `APGGuider` · Menu `lightricks/LTXV`

![🅛🅣🅧 APG Guider · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `cfg_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `eta` | `FLOAT` | 0.0 to 100.0 |
| Required | `norm_threshold` | `FLOAT` | 0.0 to 100.0 |
| Required | `momentum_coefficient` | `FLOAT` | -3.0 to 3.0 |
| Output 1 | `GUIDER` | `GUIDER` | — |

<a name="node-40"></a>

### 🅛🅣🅧 Dynamic Conditioning

Workflow ID `DynamicConditioning` · Menu `lightricks/LTXV`

![🅛🅣🅧 Dynamic Conditioning · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `power` | `FLOAT` | 1 to 2 |
| Required | `only_first_frame` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
