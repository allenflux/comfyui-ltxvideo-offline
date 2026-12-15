# LTX-Video · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 IC-LoRA Loader Model Only](#node-11) | `LTXICLoRALoaderModelOnly` | 3 / 0 | `MODEL` · `FLOAT` |
| [🅛🅣🅧 Set Audio Ref Tokens](#node-12) | `LTXVSetAudioRefTokens` | 3 / 0 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Audio Only Empty Video Latent](#node-13) | `LTXVAudioOnlyEmptyVideoLatent` | 0 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Audio Only Model](#node-14) | `LTXVAudioOnlyModel` | 1 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Inpaint Preprocess](#node-15) | `LTXVInpaintPreprocess` | 2 / 0 | `IMAGE` |
| [🅛🅣🅧 Linear transition with overlap](#node-16) | `LinearOverlapLatentTransition` | 3 / 1 | `LATENT` |
| [🅛🅣🅧 LTXV Linear Overlap Latent Transition](#node-17) | `LTXVLinearOverlapLatentTransition` | 3 / 1 | `LATENT` |
| [🅛🅣🅧 LTXV Adain Latent](#node-18) | `LTXVAdainLatent` | 3 / 1 | `LATENT` |
| [🅛🅣🅧 LTXV Per Step Adain Patcher](#node-19) | `LTXVPerStepAdainPatcher` | 3 / 1 | `MODEL` |
| [🅛🅣🅧 LTXV Per Step Stat Norm Patcher](#node-20) | `LTXVPerStepStatNormPatcher` | 6 / 0 | `MODEL` |

<a name="node-11"></a>

### 🅛🅣🅧 IC-LoRA Loader Model Only

Workflow ID `LTXICLoRALoaderModelOnly` · Menu `Lightricks/IC-LoRA`

![🅛🅣🅧 IC-LoRA Loader Model Only · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -100.0 to 100.0 |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `latent_downscale_factor` | `FLOAT` | Float |

<a name="node-12"></a>

### 🅛🅣🅧 Set Audio Ref Tokens

Workflow ID `LTXVSetAudioRefTokens` · Menu `Lightricks/IC-LoRA`

![🅛🅣🅧 Set Audio Ref Tokens · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `audio_latent` | `LATENT` | Latent samples |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `frozen_audio` | `LATENT` | Latent samples |

<a name="node-13"></a>

### 🅛🅣🅧 LTXV Audio Only Empty Video Latent

Workflow ID `LTXVAudioOnlyEmptyVideoLatent` · Menu `Lightricks/audio`

![🅛🅣🅧 LTXV Audio Only Empty Video Latent · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-14"></a>

### 🅛🅣🅧 LTXV Audio Only Model

Workflow ID `LTXVAudioOnlyModel` · Menu `Lightricks/audio`

![🅛🅣🅧 LTXV Audio Only Model · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-15"></a>

### 🅛🅣🅧 LTXV Inpaint Preprocess

Workflow ID `LTXVInpaintPreprocess` · Menu `Lightricks/image_processing`

![🅛🅣🅧 LTXV Inpaint Preprocess · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-16"></a>

### 🅛🅣🅧 Linear transition with overlap

Workflow ID `LinearOverlapLatentTransition` · Menu `Lightricks/latent`

![🅛🅣🅧 Linear transition with overlap · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples1` | `LATENT` | Latent samples |
| Required | `samples2` | `LATENT` | Latent samples |
| Required | `overlap` | `INT` | 1 to 256 |
| Optional | `axis` | `INT` | Integer |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-17"></a>

### 🅛🅣🅧 LTXV Linear Overlap Latent Transition

Workflow ID `LTXVLinearOverlapLatentTransition` · Menu `Lightricks/latent`

![🅛🅣🅧 LTXV Linear Overlap Latent Transition · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples1` | `LATENT` | Latent samples |
| Required | `samples2` | `LATENT` | Latent samples |
| Required | `overlap` | `INT` | 1 to 256 |
| Optional | `axis` | `INT` | Integer |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-18"></a>

### 🅛🅣🅧 LTXV Adain Latent

Workflow ID `LTXVAdainLatent` · Menu `Lightricks/latents`

![🅛🅣🅧 LTXV Adain Latent · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `reference` | `LATENT` | Latent samples |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Optional | `per_frame` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-19"></a>

### 🅛🅣🅧 LTXV Per Step Adain Patcher

Workflow ID `LTXVPerStepAdainPatcher` · Menu `Lightricks/latents`

![🅛🅣🅧 LTXV Per Step Adain Patcher · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `factors` | `STRING` | Text |
| Required | `reference` | `LATENT` | Latent samples |
| Optional | `per_frame` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-20"></a>

### 🅛🅣🅧 LTXV Per Step Stat Norm Patcher

Workflow ID `LTXVPerStepStatNormPatcher` · Menu `Lightricks/latents`

![🅛🅣🅧 LTXV Per Step Stat Norm Patcher · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `factors` | `STRING` | Text |
| Required | `target_mean` | `FLOAT` | -10.0 to 10.0 |
| Required | `target_std` | `FLOAT` | 0.01 to 10.0 |
| Required | `percentile` | `FLOAT` | 50.0 to 100.0 |
| Required | `clip_outliers` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
