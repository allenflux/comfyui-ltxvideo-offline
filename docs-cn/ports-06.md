# LTX-Video · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `LTXVQ8LoraModelLoader`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 LTXVQ8Lora Model Loader · 接线图](art/node-051.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -100.0 ～ 100.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-52"></a>

### 🅛🅣🅧 Multimodal Guider

工作流标识 `MultimodalGuider`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 Multimodal Guider · 接线图](art/node-052.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `parameters` | `GUIDER_PARAMETERS` | — |
| 必填 | `skip_blocks` | `STRING` | 文本 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

<a name="node-53"></a>

### 🅛🅣🅧 Set VAE Decoder Noise

工作流标识 `Set VAE Decoder Noise`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 Set VAE Decoder Noise · 接线图](art/node-053.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `timestep` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `scale` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `VAE` | `VAE` | 图像编解码器 |

<a name="node-54"></a>

### 🅛🅣🅧 STG Advanced Presets

工作流标识 `STGAdvancedPresets`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 STG Advanced Presets · 接线图](art/node-054.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 输出 1 | `STG_ADVANCED_PRESET` | `STG_ADVANCED_PRESET` | — |

<a name="node-55"></a>

### 🅛🅣🅧 STG Guider

工作流标识 `STGGuider`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 STG Guider · 接线图](art/node-055.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `stg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `rescale` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

<a name="node-56"></a>

### 🅛🅣🅧 STG Guider Advanced

工作流标识 `STGGuiderAdvanced`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 STG Guider Advanced · 接线图](art/node-056.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `skip_steps_sigma_threshold` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `cfg_star_rescale` | `BOOLEAN` | 布尔值 |
| 必填 | `sigmas` | `STRING` | 文本 |
| 必填 | `cfg_values` | `STRING` | 文本 |
| 必填 | `stg_scale_values` | `STRING` | 文本 |
| 必填 | `stg_rescale_values` | `STRING` | 文本 |
| 必填 | `stg_layers_indices` | `STRING` | 文本 |
| 可选 | `preset` | `STG_ADVANCED_PRESET` | — |
| 可选 | `apply_apg` | `BOOLEAN` | 布尔值 |
| 可选 | `apg_cfg_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 可选 | `eta` | `FLOAT` | 0.0 ～ 100.0 |
| 可选 | `norm_threshold` | `FLOAT` | 0.0 ～ 100.0 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

<a name="node-57"></a>

### 🅛🅣🅧 STG Guider Node

工作流标识 `STGGuiderNode`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 STG Guider Node · 接线图](art/node-057.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `stg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `rescale` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

<a name="node-58"></a>

### Add LTX Latent Guide

工作流标识 `AddLatentGuide`　·　菜单 `ltxtricks`

![Add LTX Latent Guide · 接线图](art/node-058.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `image_latent` | `LATENT` | 潜空间样本 |
| 必填 | `index` | `INT` | -1 ～ 9999 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-59"></a>

### LTX Attention Bank

工作流标识 `LTXAttentionBank`　·　菜单 `ltxtricks`

![LTX Attention Bank · 接线图](art/node-059.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `save_steps` | `INT` | 0 ～ 1000 |
| 必填 | `blocks` | `STRING` | 文本 |
| 输出 1 | `ATTN_BANK` | `ATTN_BANK` | — |

<a name="node-60"></a>

### LTX Attn Block Override

工作流标识 `LTXAttentioOverride`　·　菜单 `ltxtricks`

![LTX Attn Block Override · 接线图](art/node-060.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `blocks` | `STRING` | 文本 |
| 输出 1 | `LTX_BLOCKS` | `LTX_BLOCKS` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)
