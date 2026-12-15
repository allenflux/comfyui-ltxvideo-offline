# LTX-Video · Node reference

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXVQ8Lora Model Loader](#node-51) | `LTXVQ8LoraModelLoader` | 3 / 0 | `MODEL` |
| [🅛🅣🅧 Multimodal Guider](#node-52) | `MultimodalGuider` | 5 / 0 | `GUIDER` |
| [🅛🅣🅧 Set VAE Decoder Noise](#node-53) | `Set VAE Decoder Noise` | 4 / 0 | `VAE` |
| [🅛🅣🅧 STG Advanced Presets](#node-54) | `STGAdvancedPresets` | 1 / 0 | `STG_ADVANCED_PRESET` |
| [🅛🅣🅧 STG Guider](#node-55) | `STGGuider` | 6 / 0 | `GUIDER` |
| [🅛🅣🅧 STG Guider Advanced](#node-56) | `STGGuiderAdvanced` | 10 / 5 | `GUIDER` |
| [🅛🅣🅧 STG Guider Node](#node-57) | `STGGuiderNode` | 6 / 0 | `GUIDER` |
| [Add LTX Latent Guide](#node-58) | `AddLatentGuide` | 5 / 0 | `MODEL` · `LATENT` |
| [LTX Attention Bank](#node-59) | `LTXAttentionBank` | 2 / 0 | `ATTN_BANK` |
| [LTX Attn Block Override](#node-60) | `LTXAttentioOverride` | 1 / 0 | `LTX_BLOCKS` |

<a name="node-51"></a>

### 🅛🅣🅧 LTXVQ8Lora Model Loader

Workflow ID `LTXVQ8LoraModelLoader` · Menu `lightricks/LTXV`

![🅛🅣🅧 LTXVQ8Lora Model Loader · wiring diagram](../docs-cn/art/node-051.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -100.0 to 100.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-52"></a>

### 🅛🅣🅧 Multimodal Guider

Workflow ID `MultimodalGuider` · Menu `lightricks/LTXV`

![🅛🅣🅧 Multimodal Guider · wiring diagram](../docs-cn/art/node-052.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `parameters` | `GUIDER_PARAMETERS` | — |
| Required | `skip_blocks` | `STRING` | Text |
| Output 1 | `GUIDER` | `GUIDER` | — |

<a name="node-53"></a>

### 🅛🅣🅧 Set VAE Decoder Noise

Workflow ID `Set VAE Decoder Noise` · Menu `lightricks/LTXV`

![🅛🅣🅧 Set VAE Decoder Noise · wiring diagram](../docs-cn/art/node-053.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Required | `timestep` | `FLOAT` | 0.0 to 1.0 |
| Required | `scale` | `FLOAT` | 0.0 to 1.0 |
| Required | `seed` | `INT` | Integer |
| Output 1 | `VAE` | `VAE` | VAE |

<a name="node-54"></a>

### 🅛🅣🅧 STG Advanced Presets

Workflow ID `STGAdvancedPresets` · Menu `lightricks/LTXV`

![🅛🅣🅧 STG Advanced Presets · wiring diagram](../docs-cn/art/node-054.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `preset` | `COMBO` | Dropdown |
| Output 1 | `STG_ADVANCED_PRESET` | `STG_ADVANCED_PRESET` | — |

<a name="node-55"></a>

### 🅛🅣🅧 STG Guider

Workflow ID `STGGuider` · Menu `lightricks/LTXV`

![🅛🅣🅧 STG Guider · wiring diagram](../docs-cn/art/node-055.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `stg` | `FLOAT` | 0.0 to 100.0 |
| Required | `rescale` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `GUIDER` | `GUIDER` | — |

<a name="node-56"></a>

### 🅛🅣🅧 STG Guider Advanced

Workflow ID `STGGuiderAdvanced` · Menu `lightricks/LTXV`

![🅛🅣🅧 STG Guider Advanced · wiring diagram](../docs-cn/art/node-056.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `skip_steps_sigma_threshold` | `FLOAT` | 0.0 to 100.0 |
| Required | `cfg_star_rescale` | `BOOLEAN` | Boolean |
| Required | `sigmas` | `STRING` | Text |
| Required | `cfg_values` | `STRING` | Text |
| Required | `stg_scale_values` | `STRING` | Text |
| Required | `stg_rescale_values` | `STRING` | Text |
| Required | `stg_layers_indices` | `STRING` | Text |
| Optional | `preset` | `STG_ADVANCED_PRESET` | — |
| Optional | `apply_apg` | `BOOLEAN` | Boolean |
| Optional | `apg_cfg_scale` | `FLOAT` | 0.0 to 100.0 |
| Optional | `eta` | `FLOAT` | 0.0 to 100.0 |
| Optional | `norm_threshold` | `FLOAT` | 0.0 to 100.0 |
| Output 1 | `GUIDER` | `GUIDER` | — |

<a name="node-57"></a>

### 🅛🅣🅧 STG Guider Node

Workflow ID `STGGuiderNode` · Menu `lightricks/LTXV`

![🅛🅣🅧 STG Guider Node · wiring diagram](../docs-cn/art/node-057.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `stg` | `FLOAT` | 0.0 to 100.0 |
| Required | `rescale` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `GUIDER` | `GUIDER` | — |

<a name="node-58"></a>

### Add LTX Latent Guide

Workflow ID `AddLatentGuide` · Menu `ltxtricks`

![Add LTX Latent Guide · wiring diagram](../docs-cn/art/node-058.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `image_latent` | `LATENT` | Latent samples |
| Required | `index` | `INT` | -1 to 9999 |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `latent` | `LATENT` | Latent samples |

<a name="node-59"></a>

### LTX Attention Bank

Workflow ID `LTXAttentionBank` · Menu `ltxtricks`

![LTX Attention Bank · wiring diagram](../docs-cn/art/node-059.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `save_steps` | `INT` | 0 to 1000 |
| Required | `blocks` | `STRING` | Text |
| Output 1 | `ATTN_BANK` | `ATTN_BANK` | — |

<a name="node-60"></a>

### LTX Attn Block Override

Workflow ID `LTXAttentioOverride` · Menu `ltxtricks`

![LTX Attn Block Override · wiring diagram](../docs-cn/art/node-060.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `blocks` | `STRING` | Text |
| Output 1 | `LTX_BLOCKS` | `LTX_BLOCKS` | — |

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)
