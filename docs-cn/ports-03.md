# ComfyUI-LTXVideo · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Stat Norm Latent](#node-21) | `LTXVStatNormLatent` | 6 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Dilate Video Mask](#node-22) | `LTXVDilateVideoMask` | 2 / 2 | `MASK` |
| [🅛🅣🅧 LTXV Preprocess Masks](#node-23) | `LTXVPreprocessMasks` | 9 / 0 | `MASK` |
| [🅛🅣🅧 LTX Draw Sparse Tracks](#node-24) | `LTXVDrawTracks` | 3 / 0 | `IMAGE` |
| [🅛🅣🅧 LTX Sparse Track Editor](#node-25) | `LTXVSparseTrackEditor` | 4 / 0 | `STRING` |
| [🅛🅣🅧 LTX Laplacian Pyramid Blend](#node-26) | `LTXVLaplacianPyramidBlend` | 5 / 0 | `IMAGE` |
| [🅛🅣🅧 Gemma API Text Encode](#node-27) | `GemmaAPITextEncode` | 4 / 0 | `CONDITIONING` |
| [🅛🅣🅧 LTXV Add Guide Advanced](#node-28) | `LTXVAddGuideAdvanced` | 11 / 0 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Add Guide Advanced Attention](#node-29) | `LTXVAddGuideAdvancedAttention` | 12 / 1 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Img To Video Advanced](#node-30) | `LTXVImgToVideoAdvanced` | 13 / 0 | `CONDITIONING` · `LATENT` |

<a name="node-21"></a>

### 🅛🅣🅧 LTXV Stat Norm Latent

工作流标识 `LTXVStatNormLatent`　·　菜单 `Lightricks/latents`

```mermaid
flowchart LR
    N["LTXV Stat Norm Latent"]
    A["latents · LATENT<br/>target_mean · FLOAT<br/>target_std · FLOAT<br/>percentile · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `target_mean` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `target_std` | `FLOAT` | 0.01 ～ 10.0 |
| 必填 | `percentile` | `FLOAT` | 50.0 ～ 100.0 |
| 必填 | `factor` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_outliers` | `BOOLEAN` | 布尔值 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-22"></a>

### 🅛🅣🅧 LTXV Dilate Video Mask

工作流标识 `LTXVDilateVideoMask`　·　菜单 `Lightricks/mask_operations`

```mermaid
flowchart LR
    N["LTXV Dilate Video Mask"]
    A["spatial_radius · INT<br/>temporal_radius · INT"] -->|必填| N
    B["mask · MASK<br/>image_as_mask · IMAGE"] -->|可选| N
    N -->|输出| Z["mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `spatial_radius` | `INT` | 0 ～ 300 |
| 必填 | `temporal_radius` | `INT` | 0 ～ 10 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `image_as_mask` | `IMAGE` | 图像批次 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-23"></a>

### 🅛🅣🅧 LTXV Preprocess Masks

工作流标识 `LTXVPreprocessMasks`　·　菜单 `Lightricks/mask_operations`

```mermaid
flowchart LR
    N["LTXV Preprocess Masks"]
    A["masks · MASK<br/>vae · VAE<br/>invert_input_masks · BOOLEAN<br/>ignore_first_mask · BOOLEAN<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `invert_input_masks` | `BOOLEAN` | 布尔值 |
| 必填 | `ignore_first_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `pooling_method` | `COMBO` | 下拉选项 |
| 必填 | `grow_mask` | `INT` | -16384 ～ 16384 |
| 必填 | `tapered_corners` | `BOOLEAN` | 布尔值 |
| 必填 | `clamp_min` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `clamp_max` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-24"></a>

### 🅛🅣🅧 LTX Draw Sparse Tracks

工作流标识 `LTXVDrawTracks`　·　菜单 `Lightricks/motion_tracking`

```mermaid
flowchart LR
    N["LTX Draw Sparse Tracks"]
    A["tracks · STRING<br/>width · INT<br/>height · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tracks` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 8 ～ 8192 |
| 必填 | `height` | `INT` | 8 ～ 8192 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-25"></a>

### 🅛🅣🅧 LTX Sparse Track Editor

工作流标识 `LTXVSparseTrackEditor`　·　菜单 `Lightricks/motion_tracking`

```mermaid
flowchart LR
    N["LTX Sparse Track Editor"]
    A["image · IMAGE<br/>points_store · STRING<br/>coordinates · STRING<br/>points_to_sample · INT"] -->|必填| N
    N -->|输出| Z["tracks · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `points_store` | `STRING` | 文本 |
| 必填 | `coordinates` | `STRING` | 文本 |
| 必填 | `points_to_sample` | `INT` | 2 ～ 10000 |
| 输出 1 | `tracks` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-26"></a>

### 🅛🅣🅧 LTX Laplacian Pyramid Blend

工作流标识 `LTXVLaplacianPyramidBlend`　·　菜单 `Lightricks/utility`

```mermaid
flowchart LR
    N["LTX Laplacian Pyramid Blend"]
    A["image_a · IMAGE<br/>image_b · IMAGE<br/>mask · MASK<br/>trim_to_shortest · BOOLEAN<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_a` | `IMAGE` | 图像批次 |
| 必填 | `image_b` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `trim_to_shortest` | `BOOLEAN` | 布尔值 |
| 必填 | `mask_low_res_dilation` | `INT` | 0 ～ 15 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-27"></a>

### 🅛🅣🅧 Gemma API Text Encode

工作流标识 `GemmaAPITextEncode`　·　菜单 `api node/text/Lightricks`

```mermaid
flowchart LR
    N["Gemma API Text Encode"]
    A["api_key · STRING<br/>prompt · STRING<br/>enhance_prompt · BOOLEAN<br/>ckpt_name · COMBO"] -->|必填| N
    N -->|输出| Z["conditioning · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `api_key` | `STRING` | 文本 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `enhance_prompt` | `BOOLEAN` | 布尔值 |
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 输出 1 | `conditioning` | `CONDITIONING` | 条件数据 |

<a name="node-28"></a>

### 🅛🅣🅧 LTXV Add Guide Advanced

工作流标识 `LTXVAddGuideAdvanced`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["LTXV Add Guide Advanced"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>latent · LATENT<br/>另有 7 项"] -->|必填| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `frame_idx` | `INT` | -9999 ～ 9999 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `crf` | `INT` | 0 ～ 51 |
| 必填 | `blur_radius` | `INT` | 0 ～ 7 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `bislerp` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-29"></a>

### 🅛🅣🅧 LTXV Add Guide Advanced Attention

工作流标识 `LTXVAddGuideAdvancedAttention`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["LTXV Add Guide Advanced Attention"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>latent · LATENT<br/>另有 8 项"] -->|必填| N
    B["attention_mask · MASK"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `frame_idx` | `INT` | -9999 ～ 9999 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `crf` | `INT` | 0 ～ 51 |
| 必填 | `blur_radius` | `INT` | 0 ～ 7 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `bislerp` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 必填 | `attention_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `attention_mask` | `MASK` | 遮罩 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-30"></a>

### 🅛🅣🅧 LTXV Img To Video Advanced

工作流标识 `LTXVImgToVideoAdvanced`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["LTXV Img To Video Advanced"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>image · IMAGE<br/>另有 9 项"] -->|必填| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 64 ～ 16384 |
| 必填 | `height` | `INT` | 64 ～ 16384 |
| 必填 | `length` | `INT` | 9 ～ 16384 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `crf` | `INT` | 0 ～ 51 |
| 必填 | `blur_radius` | `INT` | 0 ～ 7 |
| 必填 | `interpolation` | `COMBO` | `lanczos` / `bislerp` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
