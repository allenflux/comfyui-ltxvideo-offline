# ComfyUI-LTXVideo · 接线图册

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

```mermaid
flowchart LR
    N["Gemma 3 Model Loader"]
    A["gemma_path · COMBO<br/>ltxv_path · COMBO<br/>max_length · INT"] -->|必填| N
    N -->|输出| Z["clip · CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `gemma_path` | `COMBO` | 下拉选项 |
| 必填 | `ltxv_path` | `COMBO` | 下拉选项 |
| 必填 | `max_length` | `INT` | 16 ～ 131072 |
| 输出 1 | `clip` | `CLIP` | 文本编码器 |

<a name="node-42"></a>

### 🅛🅣🅧 Gemma 3 Prompt Enhancer

工作流标识 `LTXVGemmaEnhancePrompt`　·　菜单 `lightricks/LTXV`

```mermaid
flowchart LR
    N["Gemma 3 Prompt Enhancer"]
    A["clip · CLIP<br/>prompt · STRING<br/>system_prompt · STRING<br/>max_tokens · INT<br/>另有 1 项"] -->|必填| N
    B["image · IMAGE<br/>seed · INT"] -->|可选| N
    N -->|输出| Z["enhanced_prompt · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Guider Parameters"]
    A["modality · COMBO<br/>cfg · FLOAT<br/>stg · FLOAT<br/>perturb_attn · BOOLEAN<br/>另有 4 项"] -->|必填| N
    B["parameters · GUIDER_PARAMETERS"] -->|可选| N
    N -->|输出| Z["GUIDER_PARAMETERS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LTXQ8Patch"]
    A["model · MODEL<br/>use_fp8_attention · BOOLEAN<br/>quantization_preset · COMBO<br/>quantize_self_attn · BOOLEAN<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LTXV Apply STG"]
    A["model · MODEL<br/>block_indices · STRING"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `block_indices` | `STRING` | 文本 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

<a name="node-46"></a>

### 🅛🅣🅧 LTXV Load Conditioning

工作流标识 `LTXVLoadConditioning`　·　菜单 `lightricks/LTXV`

```mermaid
flowchart LR
    N["LTXV Load Conditioning"]
    A["file_name · COMBO<br/>device · COMBO"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `file_name` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-47"></a>

### 🅛🅣🅧 LTXV Patcher VAE

工作流标识 `LTXVPatcherVAE`　·　菜单 `lightricks/LTXV`

```mermaid
flowchart LR
    N["LTXV Patcher VAE"]
    A["vae · VAE"] -->|必填| N
    N -->|输出| Z["VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `VAE` | `VAE` | 图像编解码器 |

<a name="node-48"></a>

### 🅛🅣🅧 LTXV Prompt Enhancer

工作流标识 `LTXVPromptEnhancer`　·　菜单 `lightricks/LTXV`

```mermaid
flowchart LR
    N["LTXV Prompt Enhancer"]
    A["prompt · STRING<br/>prompt_enhancer · LTXV_PROMPT_ENHANCER<br/>max_resulting_tokens · INT"] -->|必填| N
    B["image_prompt · IMAGE"] -->|可选| N
    N -->|输出| Z["str · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LTXV Prompt Enhancer Loader"]
    A["llm_name · STRING<br/>image_captioner_name · STRING"] -->|必填| N
    N -->|输出| Z["prompt_enhancer · LTXV_PROMPT_ENHANCER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `llm_name` | `STRING` | 文本 |
| 必填 | `image_captioner_name` | `STRING` | 文本 |
| 输出 1 | `prompt_enhancer` | `LTXV_PROMPT_ENHANCER` | — |

<a name="node-50"></a>

### 🅛🅣🅧 LTXV Save Conditioning

工作流标识 `LTXVSaveConditioning`　·　菜单 `lightricks/LTXV`

```mermaid
flowchart LR
    N["LTXV Save Conditioning"]
    A["conditioning · CONDITIONING<br/>filename · STRING<br/>dtype · COMBO"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `filename` | `STRING` | 文本 |
| 必填 | `dtype` | `COMBO` | 下拉选项 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
