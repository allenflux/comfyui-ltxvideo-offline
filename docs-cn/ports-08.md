# ComfyUI-LTXVideo · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🅛🅣🅧 Get Tiling Sizes](#node-71) | `LTXVGetTilingSizes` | 6 / 1 | `INT` · `FLOAT` · `BOOLEAN` … |
| [🅛🅣🅧 Float To Int](#node-72) | `LTXFloatToInt` | 1 / 0 | `INT` |
| [🅛🅣🅧 LTXV Multi Prompt Provider](#node-73) | `LTXVMultiPromptProvider` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 Multi Prompt Provider](#node-74) | `MultiPromptProvider` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 LTXV Base Sampler](#node-75) | `LTXVBaseSampler` | 9 / 6 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV Extend Sampler](#node-76) | `LTXVExtendSampler` | 10 / 4 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV In Context Sampler](#node-77) | `LTXVInContextSampler` | 6 / 2 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV Looping Sampler](#node-78) | `LTXVLoopingSampler` | 15 / 9 | `LATENT` |
| [🅛🅣🅧 LTXV Tiled Sampler](#node-79) | `LTXVTiledSampler` | 13 / 3 | `LATENT` |
| [🅛🅣🅧 Tiled Fusion Sampler](#node-80) | `LTXVTiledFusionSampler` | 14 / 2 | `LATENT` |

<a name="node-71"></a>

### 🅛🅣🅧 Get Tiling Sizes

工作流标识 `LTXVGetTilingSizes`　·　菜单 `ltxvideo`

```mermaid
flowchart LR
    N["Get Tiling Sizes"]
    A["width · INT<br/>height · INT<br/>frame_count · INT<br/>tile_size · COMBO<br/>另有 2 项"] -->|必填| N
    B["image · IMAGE"] -->|可选| N
    N -->|输出| Z["initial_canvas_width · INT<br/>initial_canvas_height · INT<br/>tile_width · INT<br/>tile_height · INT<br/>另有 6 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `width` | `INT` | 1 ～ 16384 |
| 必填 | `height` | `INT` | 1 ～ 16384 |
| 必填 | `frame_count` | `INT` | 1 ～ 10000 |
| 必填 | `tile_size` | `COMBO` | 下拉选项 |
| 必填 | `initial_canvas_size` | `COMBO` | 下拉选项 |
| 必填 | `output_size` | `COMBO` | 下拉选项 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `initial_canvas_width` | `INT` | 整数 |
| 输出 2 | `initial_canvas_height` | `INT` | 整数 |
| 输出 3 | `tile_width` | `INT` | 整数 |
| 输出 4 | `tile_height` | `INT` | 整数 |
| 输出 5 | `output_width` | `INT` | 整数 |
| 输出 6 | `output_height` | `INT` | 整数 |
| 输出 7 | `overlap_frac` | `FLOAT` | 浮点数 |
| 输出 8 | `tile_frames` | `INT` | 整数 |
| 输出 9 | `is_8k` | `BOOLEAN` | 布尔值 |
| 输出 10 | `summary` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-72"></a>

### 🅛🅣🅧 Float To Int

工作流标识 `LTXFloatToInt`　·　菜单 `math/conversion`

```mermaid
flowchart LR
    N["Float To Int"]
    A["a · FLOAT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-73"></a>

### 🅛🅣🅧 LTXV Multi Prompt Provider

工作流标识 `LTXVMultiPromptProvider`　·　菜单 `prompt`

```mermaid
flowchart LR
    N["LTXV Multi Prompt Provider"]
    A["prompts · STRING<br/>clip · CLIP"] -->|必填| N
    N -->|输出| Z["conditionings · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompts` | `STRING` | 文本 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 输出 1 | `conditionings` | `CONDITIONING` | 条件数据 |

<a name="node-74"></a>

### 🅛🅣🅧 Multi Prompt Provider

工作流标识 `MultiPromptProvider`　·　菜单 `prompt`

```mermaid
flowchart LR
    N["Multi Prompt Provider"]
    A["prompts · STRING<br/>clip · CLIP"] -->|必填| N
    N -->|输出| Z["conditionings · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompts` | `STRING` | 文本 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 输出 1 | `conditionings` | `CONDITIONING` | 条件数据 |

<a name="node-75"></a>

### 🅛🅣🅧 LTXV Base Sampler

工作流标识 `LTXVBaseSampler`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["LTXV Base Sampler"]
    A["model · MODEL<br/>vae · VAE<br/>width · INT<br/>height · INT<br/>另有 5 项"] -->|必填| N
    B["optional_cond_images · IMAGE<br/>optional_cond_indices · STRING<br/>strength · FLOAT<br/>crop · COMBO<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["denoised · LATENT<br/>positive · CONDITIONING<br/>negative · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `width` | `INT` | 64 ～ 16384 |
| 必填 | `height` | `INT` | 64 ～ 16384 |
| 必填 | `num_frames` | `INT` | 1 ～ 16384 |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `noise` | `NOISE` | — |
| 可选 | `optional_cond_images` | `IMAGE` | 图像批次 |
| 可选 | `optional_cond_indices` | `STRING` | 文本 |
| 可选 | `strength` | `FLOAT` | 0 ～ 1 |
| 可选 | `crop` | `COMBO` | 下拉选项 |
| 可选 | `crf` | `INT` | 0 ～ 100 |
| 可选 | `blur` | `INT` | 0 ～ 10 |
| 输出 1 | `denoised` | `LATENT` | 潜空间样本 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 3 | `negative` | `CONDITIONING` | 条件数据 |

<a name="node-76"></a>

### 🅛🅣🅧 LTXV Extend Sampler

工作流标识 `LTXVExtendSampler`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["LTXV Extend Sampler"]
    A["model · MODEL<br/>vae · VAE<br/>latents · LATENT<br/>num_new_frames · INT<br/>另有 6 项"] -->|必填| N
    B["optional_guiding_latents · LATENT<br/>optional_cond_images · IMAGE<br/>optional_cond_indices · STRING<br/>cond_image_strength · FLOAT"] -->|可选| N
    N -->|输出| Z["denoised_video · LATENT<br/>positive · CONDITIONING<br/>negative · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `num_new_frames` | `INT` | -1 ～ 16384 |
| 必填 | `frame_overlap` | `INT` | 16 ～ 128 |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `noise` | `NOISE` | — |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `optional_guiding_latents` | `LATENT` | 潜空间样本 |
| 可选 | `optional_cond_images` | `IMAGE` | 图像批次 |
| 可选 | `optional_cond_indices` | `STRING` | 文本 |
| 可选 | `cond_image_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `denoised_video` | `LATENT` | 潜空间样本 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 3 | `negative` | `CONDITIONING` | 条件数据 |

<a name="node-77"></a>

### 🅛🅣🅧 LTXV In Context Sampler

工作流标识 `LTXVInContextSampler`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["LTXV In Context Sampler"]
    A["vae · VAE<br/>guider · GUIDER<br/>sampler · SAMPLER<br/>sigmas · SIGMAS<br/>另有 2 项"] -->|必填| N
    B["optional_cond_images · IMAGE<br/>num_frames · INT"] -->|可选| N
    N -->|输出| Z["denoised_video · LATENT<br/>positive · CONDITIONING<br/>negative · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `noise` | `NOISE` | — |
| 必填 | `guiding_latents` | `LATENT` | 潜空间样本 |
| 可选 | `optional_cond_images` | `IMAGE` | 图像批次 |
| 可选 | `num_frames` | `INT` | -1 ～ 1000 |
| 输出 1 | `denoised_video` | `LATENT` | 潜空间样本 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 3 | `negative` | `CONDITIONING` | 条件数据 |

<a name="node-78"></a>

### 🅛🅣🅧 LTXV Looping Sampler

工作流标识 `LTXVLoopingSampler`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["LTXV Looping Sampler"]
    A["model · MODEL<br/>vae · VAE<br/>noise · NOISE<br/>sampler · SAMPLER<br/>另有 11 项"] -->|必填| N
    B["optional_cond_images · IMAGE<br/>optional_guiding_latents · LATENT<br/>adain_factor · FLOAT<br/>optional_positive_conditionings · CONDITIONING<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["denoised_output · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `noise` | `NOISE` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `temporal_tile_size` | `INT` | 24 ～ 1000 |
| 必填 | `temporal_overlap` | `INT` | 16 ～ 80 |
| 必填 | `guiding_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `temporal_overlap_cond_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `cond_image_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `horizontal_tiles` | `INT` | 1 ～ 6 |
| 必填 | `vertical_tiles` | `INT` | 1 ～ 6 |
| 必填 | `spatial_overlap` | `INT` | 1 ～ 8 |
| 可选 | `optional_cond_images` | `IMAGE` | 图像批次 |
| 可选 | `optional_guiding_latents` | `LATENT` | 潜空间样本 |
| 可选 | `adain_factor` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `optional_positive_conditionings` | `CONDITIONING` | 条件数据 |
| 可选 | `optional_negative_index_latents` | `LATENT` | 潜空间样本 |
| 可选 | `guiding_start_step` | `INT` | 0 ～ 1000 |
| 可选 | `guiding_end_step` | `INT` | 0 ～ 1000 |
| 可选 | `optional_cond_image_indices` | `STRING` | 文本 |
| 可选 | `optional_normalizing_latents` | `LATENT` | 潜空间样本 |
| 输出 1 | `denoised_output` | `LATENT` | 潜空间样本 |

<a name="node-79"></a>

### 🅛🅣🅧 LTXV Tiled Sampler

工作流标识 `LTXVTiledSampler`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["LTXV Tiled Sampler"]
    A["model · MODEL<br/>vae · VAE<br/>noise · NOISE<br/>sampler · SAMPLER<br/>另有 9 项"] -->|必填| N
    B["optional_cond_images · IMAGE<br/>optional_cond_indices · STRING<br/>images_cond_strengths · STRING"] -->|可选| N
    N -->|输出| Z["output · LATENT<br/>denoised_output · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `noise` | `NOISE` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `horizontal_tiles` | `INT` | 1 ～ 6 |
| 必填 | `vertical_tiles` | `INT` | 1 ～ 6 |
| 必填 | `overlap` | `INT` | 1 ～ 8 |
| 必填 | `latents_cond_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `boost_latent_similarity` | `BOOLEAN` | 布尔值 |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 可选 | `optional_cond_images` | `IMAGE` | 图像批次 |
| 可选 | `optional_cond_indices` | `STRING` | 文本 |
| 可选 | `images_cond_strengths` | `STRING` | 文本 |
| 输出 1 | `output` | `LATENT` | 潜空间样本 |
| 输出 2 | `denoised_output` | `LATENT` | 潜空间样本 |

<a name="node-80"></a>

### 🅛🅣🅧 Tiled Fusion Sampler

工作流标识 `LTXVTiledFusionSampler`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["Tiled Fusion Sampler"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>latents · LATENT<br/>另有 10 项"] -->|必填| N
    B["vae · VAE<br/>canvas_device · COMBO"] -->|可选| N
    N -->|输出| Z["output · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `tile_width` | `INT` | 256 ～ 4096 |
| 必填 | `tile_height` | `INT` | 256 ～ 4096 |
| 必填 | `overlap_frac` | `FLOAT` | 0.25 ～ 0.75 |
| 必填 | `blend_var` | `FLOAT` | 0.01 ～ 0.2 |
| 必填 | `grid_cycle` | `INT` | 1 ～ 4 |
| 必填 | `tile_frames` | `INT` | 0 ～ 1000 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `canvas_device` | `COMBO` | 下拉选项 |
| 输出 1 | `output` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-07.md)　·　[下一页](ports-09.md)
