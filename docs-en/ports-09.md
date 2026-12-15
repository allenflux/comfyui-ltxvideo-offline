# LTX-Video · Node reference

[Node index](nodes.md) · [Previous](ports-08.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 Image to CPU](#node-81) | `ImageToCPU` | 1 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXV Normalizing Sampler](#node-82) | `LTXVNormalizingSampler` | 7 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Set Audio Video Mask By Time](#node-83) | `LTXVSetAudioVideoMaskByTime` | 14 / 1 | `CONDITIONING` · `LATENT` · `FLOAT` |

<a name="node-81"></a>

### 🅛🅣🅧 Image to CPU

Workflow ID `ImageToCPU` · Menu `utility`

![🅛🅣🅧 Image to CPU · wiring diagram](../docs-cn/art/node-081.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-82"></a>

### 🅛🅣🅧 LTXV Normalizing Sampler

Workflow ID `LTXVNormalizingSampler` · Menu `utility`

![🅛🅣🅧 LTXV Normalizing Sampler · wiring diagram](../docs-cn/art/node-082.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `noise` | `NOISE` | — |
| Required | `guider` | `GUIDER` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `video_normalization_factors` | `STRING` | Text |
| Required | `audio_normalization_factors` | `STRING` | Text |
| Output 1 | `denoised_output` | `LATENT` | Latent samples |

<a name="node-83"></a>

### 🅛🅣🅧 LTXV Set Audio Video Mask By Time

Workflow ID `LTXVSetAudioVideoMaskByTime` · Menu `utility`

![🅛🅣🅧 LTXV Set Audio Video Mask By Time · wiring diagram](../docs-cn/art/node-083.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `av_latent` | `LATENT` | Latent samples |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `start_time` | `FLOAT` | 0.0 to 2000.0 |
| Required | `end_time` | `FLOAT` | 0.0 to 2000.0 |
| Required | `video_fps` | `FLOAT` | 0.0 to 500.0 |
| Required | `mask_video` | `BOOLEAN` | Boolean |
| Required | `mask_audio` | `BOOLEAN` | Boolean |
| Required | `mask_init_value_video` | `FLOAT` | 0.0 to 1.0 |
| Required | `mask_init_value_audio` | `FLOAT` | 0.0 to 1.0 |
| Required | `slope_len` | `INT` | 1 to 100 |
| Optional | `spatial_mask` | `MASK` | Mask |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `av_latent` | `LATENT` | Latent samples |
| Output 4 | `video_latent_blend_coefficients` | `FLOAT` | Float |
| Output 5 | `video_pixel_blend_coefficients` | `FLOAT` | Float |

[Node index](nodes.md) · [Previous](ports-08.md)
