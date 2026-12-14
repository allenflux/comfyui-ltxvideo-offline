# LTX-Video · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `LTXICLoRALoaderModelOnly`　·　菜单 `Lightricks/IC-LoRA`

![🅛🅣🅧 IC-LoRA Loader Model Only · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -100.0 ～ 100.0 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `latent_downscale_factor` | `FLOAT` | 浮点数 |

<a name="node-12"></a>

### 🅛🅣🅧 Set Audio Ref Tokens

工作流标识 `LTXVSetAudioRefTokens`　·　菜单 `Lightricks/IC-LoRA`

![🅛🅣🅧 Set Audio Ref Tokens · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `audio_latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `frozen_audio` | `LATENT` | 潜空间样本 |

<a name="node-13"></a>

### 🅛🅣🅧 LTXV Audio Only Empty Video Latent

工作流标识 `LTXVAudioOnlyEmptyVideoLatent`　·　菜单 `Lightricks/audio`

![🅛🅣🅧 LTXV Audio Only Empty Video Latent · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-14"></a>

### 🅛🅣🅧 LTXV Audio Only Model

工作流标识 `LTXVAudioOnlyModel`　·　菜单 `Lightricks/audio`

![🅛🅣🅧 LTXV Audio Only Model · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-15"></a>

### 🅛🅣🅧 LTXV Inpaint Preprocess

工作流标识 `LTXVInpaintPreprocess`　·　菜单 `Lightricks/image_processing`

![🅛🅣🅧 LTXV Inpaint Preprocess · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-16"></a>

### 🅛🅣🅧 Linear transition with overlap

工作流标识 `LinearOverlapLatentTransition`　·　菜单 `Lightricks/latent`

![🅛🅣🅧 Linear transition with overlap · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples1` | `LATENT` | 潜空间样本 |
| 必填 | `samples2` | `LATENT` | 潜空间样本 |
| 必填 | `overlap` | `INT` | 1 ～ 256 |
| 可选 | `axis` | `INT` | 整数 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-17"></a>

### 🅛🅣🅧 LTXV Linear Overlap Latent Transition

工作流标识 `LTXVLinearOverlapLatentTransition`　·　菜单 `Lightricks/latent`

![🅛🅣🅧 LTXV Linear Overlap Latent Transition · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples1` | `LATENT` | 潜空间样本 |
| 必填 | `samples2` | `LATENT` | 潜空间样本 |
| 必填 | `overlap` | `INT` | 1 ～ 256 |
| 可选 | `axis` | `INT` | 整数 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-18"></a>

### 🅛🅣🅧 LTXV Adain Latent

工作流标识 `LTXVAdainLatent`　·　菜单 `Lightricks/latents`

![🅛🅣🅧 LTXV Adain Latent · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `reference` | `LATENT` | 潜空间样本 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `per_frame` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-19"></a>

### 🅛🅣🅧 LTXV Per Step Adain Patcher

工作流标识 `LTXVPerStepAdainPatcher`　·　菜单 `Lightricks/latents`

![🅛🅣🅧 LTXV Per Step Adain Patcher · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `factors` | `STRING` | 文本 |
| 必填 | `reference` | `LATENT` | 潜空间样本 |
| 可选 | `per_frame` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-20"></a>

### 🅛🅣🅧 LTXV Per Step Stat Norm Patcher

工作流标识 `LTXVPerStepStatNormPatcher`　·　菜单 `Lightricks/latents`

![🅛🅣🅧 LTXV Per Step Stat Norm Patcher · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `factors` | `STRING` | 文本 |
| 必填 | `target_mean` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `target_std` | `FLOAT` | 0.01 ～ 10.0 |
| 必填 | `percentile` | `FLOAT` | 50.0 ～ 100.0 |
| 必填 | `clip_outliers` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
