# LTX-Video · Node reference

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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
| [🅛🅣🅧 LTXV Save Conditioning](#node-50) | `LTXVSaveConditioning` | 3 / 0 | Output node |

<a name="node-41"></a>

### 🅛🅣🅧 Gemma 3 Model Loader

Workflow ID `LTXVGemmaCLIPModelLoader` · Menu `lightricks/LTXV`

![🅛🅣🅧 Gemma 3 Model Loader · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `gemma_path` | `COMBO` | Dropdown |
| Required | `ltxv_path` | `COMBO` | Dropdown |
| Required | `max_length` | `INT` | 16 to 131072 |
| Output 1 | `clip` | `CLIP` | Text encoder |

<a name="node-42"></a>

### 🅛🅣🅧 Gemma 3 Prompt Enhancer

Workflow ID `LTXVGemmaEnhancePrompt` · Menu `lightricks/LTXV`

![🅛🅣🅧 Gemma 3 Prompt Enhancer · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `prompt` | `STRING` | Text |
| Required | `system_prompt` | `STRING` | Text |
| Required | `max_tokens` | `INT` | 32 to 1024 |
| Required | `bypass_i2v` | `BOOLEAN` | Boolean |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `seed` | `INT` | Integer |
| Output 1 | `enhanced_prompt` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-43"></a>

### 🅛🅣🅧 Guider Parameters

Workflow ID `GuiderParameters` · Menu `lightricks/LTXV`

![🅛🅣🅧 Guider Parameters · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `modality` | `COMBO` | Dropdown |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `stg` | `FLOAT` | 0.0 to 100.0 |
| Required | `perturb_attn` | `BOOLEAN` | Boolean |
| Required | `rescale` | `FLOAT` | 0.0 to 100.0 |
| Required | `modality_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `skip_step` | `INT` | 0 to 100 |
| Required | `cross_attn` | `BOOLEAN` | Boolean |
| Optional | `parameters` | `GUIDER_PARAMETERS` | — |
| Output 1 | `GUIDER_PARAMETERS` | `GUIDER_PARAMETERS` | — |

<a name="node-44"></a>

### 🅛🅣🅧 LTXQ8Patch

Workflow ID `LTXQ8Patch` · Menu `lightricks/LTXV`

![🅛🅣🅧 LTXQ8Patch · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `use_fp8_attention` | `BOOLEAN` | Boolean |
| Required | `quantization_preset` | `COMBO` | Dropdown |
| Required | `quantize_self_attn` | `BOOLEAN` | Boolean |
| Required | `quantize_cross_attn` | `BOOLEAN` | Boolean |
| Required | `quantize_ffn` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-45"></a>

### 🅛🅣🅧 LTXV Apply STG

Workflow ID `LTXVApplySTG` · Menu `lightricks/LTXV`

![🅛🅣🅧 LTXV Apply STG · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `block_indices` | `STRING` | Text |
| Output 1 | `model` | `MODEL` | Diffusion model |

<a name="node-46"></a>

### 🅛🅣🅧 LTXV Load Conditioning

Workflow ID `LTXVLoadConditioning` · Menu `lightricks/LTXV`

![🅛🅣🅧 LTXV Load Conditioning · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `file_name` | `COMBO` | Dropdown |
| Required | `device` | `COMBO` | Dropdown |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-47"></a>

### 🅛🅣🅧 LTXV Patcher VAE

Workflow ID `LTXVPatcherVAE` · Menu `lightricks/LTXV`

![🅛🅣🅧 LTXV Patcher VAE · wiring diagram](../docs-cn/art/node-047.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Output 1 | `VAE` | `VAE` | VAE |

<a name="node-48"></a>

### 🅛🅣🅧 LTXV Prompt Enhancer

Workflow ID `LTXVPromptEnhancer` · Menu `lightricks/LTXV`

![🅛🅣🅧 LTXV Prompt Enhancer · wiring diagram](../docs-cn/art/node-048.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt` | `STRING` | Text |
| Required | `prompt_enhancer` | `LTXV_PROMPT_ENHANCER` | — |
| Required | `max_resulting_tokens` | `INT` | 32 to 512 |
| Optional | `image_prompt` | `IMAGE` | Image batch |
| Output 1 | `str` | `STRING` | Text |

<a name="node-49"></a>

### 🅛🅣🅧 LTXV Prompt Enhancer Loader

Workflow ID `LTXVPromptEnhancerLoader` · Menu `lightricks/LTXV`

![🅛🅣🅧 LTXV Prompt Enhancer Loader · wiring diagram](../docs-cn/art/node-049.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `llm_name` | `STRING` | Text |
| Required | `image_captioner_name` | `STRING` | Text |
| Output 1 | `prompt_enhancer` | `LTXV_PROMPT_ENHANCER` | — |

<a name="node-50"></a>

### 🅛🅣🅧 LTXV Save Conditioning

Workflow ID `LTXVSaveConditioning` · Menu `lightricks/LTXV`

![🅛🅣🅧 LTXV Save Conditioning · wiring diagram](../docs-cn/art/node-050.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `filename` | `STRING` | Text |
| Required | `dtype` | `COMBO` | Dropdown |

This node can serve as a workflow output.

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)
