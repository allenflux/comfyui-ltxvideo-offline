# LTX-Video · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🅛🅣🅧 Gemma 3 Model Loader](#node-41) | `LTXVGemmaCLIPModelLoader` | 3 / 0 | `CLIP` |
| [🅛🅣🅧 Gemma 3 Prompt Enhancer](#node-42) | `LTXVGemmaEnhancePrompt` | 5 / 2 | `STRING` |
| [🅛🅣🅧 Guider Parameters](#node-43) | `GuiderParameters` | 8 / 1 | `GUIDER_PARAMETERS` |
| [🅛🅣🅧 LTXQ8Patch](#node-44) | `LTXQ8Patch` | 6 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Apply STG](#node-45) | `LTXVApplySTG` | 2 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Load Conditioning](#node-46) | `LTXVLoadConditioning` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 LTXV Patcher VAE](#node-47) | `LTXVPatcherVAE` | 1 / 0 | `VAE` |
| [🅛🅣🅧 LTXV Prompt Enhancer](#node-48) | `LTXVPromptEnhancer` | 3 / 1 | `STRING` |
| [🅛🅣🅧 LTXV Prompt Enhancer Loader](#node-49) | `LTXVPromptEnhancerLoader` | 2 / 0 | `LTXV_PROMPT_ENHANCER` |
| [🅛🅣🅧 LTXV Save Conditioning](#node-50) | `LTXVSaveConditioning` | 3 / 0 | 执行终点 |

<a name="node-41"></a>

### 🅛🅣🅧 Gemma 3 Model Loader

工作流标识 `LTXVGemmaCLIPModelLoader`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 Gemma 3 Model Loader · 接线图](art/node-041.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `gemma_path` | `COMBO` | 下拉选项 |
| 必填 | `ltxv_path` | `COMBO` | 下拉选项 |
| 必填 | `max_length` | `INT` | 16 ～ 131072 |
| 输出 1 | `clip` | `CLIP` | 文本编码器 |

<a name="node-42"></a>

### 🅛🅣🅧 Gemma 3 Prompt Enhancer

工作流标识 `LTXVGemmaEnhancePrompt`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 Gemma 3 Prompt Enhancer · 接线图](art/node-042.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `system_prompt` | `STRING` | 文本 |
| 必填 | `max_tokens` | `INT` | 32 ～ 1024 |
| 必填 | `bypass_i2v` | `BOOLEAN` | 布尔值 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `seed` | `INT` | 整数 |
| 输出 1 | `enhanced_prompt` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-43"></a>

### 🅛🅣🅧 Guider Parameters

工作流标识 `GuiderParameters`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 Guider Parameters · 接线图](art/node-043.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `modality` | `COMBO` | 下拉选项 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `stg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `perturb_attn` | `BOOLEAN` | 布尔值 |
| 必填 | `rescale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `modality_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `skip_step` | `INT` | 0 ～ 100 |
| 必填 | `cross_attn` | `BOOLEAN` | 布尔值 |
| 可选 | `parameters` | `GUIDER_PARAMETERS` | — |
| 输出 1 | `GUIDER_PARAMETERS` | `GUIDER_PARAMETERS` | — |

<a name="node-44"></a>

### 🅛🅣🅧 LTXQ8Patch

工作流标识 `LTXQ8Patch`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 LTXQ8Patch · 接线图](art/node-044.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `use_fp8_attention` | `BOOLEAN` | 布尔值 |
| 必填 | `quantization_preset` | `COMBO` | 下拉选项 |
| 必填 | `quantize_self_attn` | `BOOLEAN` | 布尔值 |
| 必填 | `quantize_cross_attn` | `BOOLEAN` | 布尔值 |
| 必填 | `quantize_ffn` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-45"></a>

### 🅛🅣🅧 LTXV Apply STG

工作流标识 `LTXVApplySTG`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 LTXV Apply STG · 接线图](art/node-045.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `block_indices` | `STRING` | 文本 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-46"></a>

### 🅛🅣🅧 LTXV Load Conditioning

工作流标识 `LTXVLoadConditioning`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 LTXV Load Conditioning · 接线图](art/node-046.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file_name` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-47"></a>

### 🅛🅣🅧 LTXV Patcher VAE

工作流标识 `LTXVPatcherVAE`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 LTXV Patcher VAE · 接线图](art/node-047.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `VAE` | `VAE` | 图像编解码器 |

<a name="node-48"></a>

### 🅛🅣🅧 LTXV Prompt Enhancer

工作流标识 `LTXVPromptEnhancer`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 LTXV Prompt Enhancer · 接线图](art/node-048.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `prompt_enhancer` | `LTXV_PROMPT_ENHANCER` | — |
| 必填 | `max_resulting_tokens` | `INT` | 32 ～ 512 |
| 可选 | `image_prompt` | `IMAGE` | 图像批次 |
| 输出 1 | `str` | `STRING` | 文本 |

<a name="node-49"></a>

### 🅛🅣🅧 LTXV Prompt Enhancer Loader

工作流标识 `LTXVPromptEnhancerLoader`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 LTXV Prompt Enhancer Loader · 接线图](art/node-049.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `llm_name` | `STRING` | 文本 |
| 必填 | `image_captioner_name` | `STRING` | 文本 |
| 输出 1 | `prompt_enhancer` | `LTXV_PROMPT_ENHANCER` | — |

<a name="node-50"></a>

### 🅛🅣🅧 LTXV Save Conditioning

工作流标识 `LTXVSaveConditioning`　·　菜单 `lightricks/LTXV`

![🅛🅣🅧 LTXV Save Conditioning · 接线图](art/node-050.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `filename` | `STRING` | 文本 |
| 必填 | `dtype` | `COMBO` | 下拉选项 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
