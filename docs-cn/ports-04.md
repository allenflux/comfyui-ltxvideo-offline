# ComfyUI-LTXVideo · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Img To Video Condition Only](#node-31) | `LTXVImgToVideoConditionOnly` | 4 / 1 | `LATENT` |
| [LTX Prepare Attn Injection](#node-32) | `LTXPrepareAttnInjections` | 6 / 1 | `LATENT` · `ATTN_INJ` |
| [🅛🅣🅧 LTXV Spatio Temporal Tiled VAE Decode](#node-33) | `LTXVSpatioTemporalTiledVAEDecode` | 9 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXV Tiled VAE Decode](#node-34) | `LTXVTiledVAEDecode` | 6 / 2 | `IMAGE` |
| [🅛🅣🅧 LTXV Add Latents](#node-35) | `LTXVAddLatents` | 2 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Dilate Latent](#node-36) | `LTXVDilateLatent` | 3 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Select Latents](#node-37) | `LTXVSelectLatents` | 3 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Set Video Latent Noise Masks](#node-38) | `LTXVSetVideoLatentNoiseMasks` | 2 / 0 | `LATENT` |
| [🅛🅣🅧 APG Guider](#node-39) | `APGGuider` | 7 / 0 | `GUIDER` |
| [🅛🅣🅧 Dynamic Conditioning](#node-40) | `DynamicConditioning` | 3 / 0 | `MODEL` |

<a name="node-31"></a>

### 🅛🅣🅧 LTXV Img To Video Condition Only

工作流标识 `LTXVImgToVideoConditionOnly`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["LTXV Img To Video Condition Only"]
    A["vae · VAE<br/>image · IMAGE<br/>latent · LATENT<br/>strength · FLOAT"] -->|必填| N
    B["bypass · BOOLEAN"] -->|可选| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `bypass` | `BOOLEAN` | 布尔值 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-32"></a>

### LTX Prepare Attn Injection

工作流标识 `LTXPrepareAttnInjections`　·　菜单 `fluxtapoz`

```mermaid
flowchart LR
    N["LTX Prepare Attn Injection"]
    A["latent · LATENT<br/>attn_bank · ATTN_BANK<br/>query · BOOLEAN<br/>key · BOOLEAN<br/>另有 2 项"] -->|必填| N
    B["blocks · LTX_BLOCKS"] -->|可选| N
    N -->|输出| Z["LATENT<br/>ATTN_INJ"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `attn_bank` | `ATTN_BANK` | — |
| 必填 | `query` | `BOOLEAN` | 布尔值 |
| 必填 | `key` | `BOOLEAN` | 布尔值 |
| 必填 | `value` | `BOOLEAN` | 布尔值 |
| 必填 | `inject_steps` | `INT` | 0 ～ 1000 |
| 可选 | `blocks` | `LTX_BLOCKS` | — |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `ATTN_INJ` | `ATTN_INJ` | — |

<a name="node-33"></a>

### 🅛🅣🅧 LTXV Spatio Temporal Tiled VAE Decode

工作流标识 `LTXVSpatioTemporalTiledVAEDecode`　·　菜单 `latent`

```mermaid
flowchart LR
    N["LTXV Spatio Temporal Tiled VAE Decode"]
    A["vae · VAE<br/>latents · LATENT<br/>spatial_tiles · INT<br/>spatial_overlap · INT<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `spatial_tiles` | `INT` | 1 ～ 8 |
| 必填 | `spatial_overlap` | `INT` | 0 ～ 8 |
| 必填 | `temporal_tile_length` | `INT` | 2 ～ 1000 |
| 必填 | `temporal_overlap` | `INT` | 0 ～ 8 |
| 必填 | `last_frame_fix` | `BOOLEAN` | 布尔值 |
| 必填 | `working_device` | `COMBO` | 下拉选项 |
| 必填 | `working_dtype` | `COMBO` | 下拉选项 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-34"></a>

### 🅛🅣🅧 LTXV Tiled VAE Decode

工作流标识 `LTXVTiledVAEDecode`　·　菜单 `latent`

```mermaid
flowchart LR
    N["LTXV Tiled VAE Decode"]
    A["vae · VAE<br/>latents · LATENT<br/>horizontal_tiles · INT<br/>vertical_tiles · INT<br/>另有 2 项"] -->|必填| N
    B["working_device · COMBO<br/>working_dtype · COMBO"] -->|可选| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latents` | `LATENT` | 潜空间样本 |
| 必填 | `horizontal_tiles` | `INT` | 1 ～ 6 |
| 必填 | `vertical_tiles` | `INT` | 1 ～ 6 |
| 必填 | `overlap` | `INT` | 1 ～ 8 |
| 必填 | `last_frame_fix` | `BOOLEAN` | 布尔值 |
| 可选 | `working_device` | `COMBO` | 下拉选项 |
| 可选 | `working_dtype` | `COMBO` | 下拉选项 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-35"></a>

### 🅛🅣🅧 LTXV Add Latents

工作流标识 `LTXVAddLatents`　·　菜单 `latent/video`

```mermaid
flowchart LR
    N["LTXV Add Latents"]
    A["latents1 · LATENT<br/>latents2 · LATENT"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latents1` | `LATENT` | 潜空间样本 |
| 必填 | `latents2` | `LATENT` | 潜空间样本 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-36"></a>

### 🅛🅣🅧 LTXV Dilate Latent

工作流标识 `LTXVDilateLatent`　·　菜单 `latent/video`

```mermaid
flowchart LR
    N["LTXV Dilate Latent"]
    A["latent · LATENT<br/>horizontal_scale · INT<br/>vertical_scale · INT"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `horizontal_scale` | `INT` | 1 ～ 100 |
| 必填 | `vertical_scale` | `INT` | 1 ～ 100 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-37"></a>

### 🅛🅣🅧 LTXV Select Latents

工作流标识 `LTXVSelectLatents`　·　菜单 `latent/video`

```mermaid
flowchart LR
    N["LTXV Select Latents"]
    A["samples · LATENT<br/>start_index · INT<br/>end_index · INT"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `start_index` | `INT` | -9999 ～ 9999 |
| 必填 | `end_index` | `INT` | -9999 ～ 9999 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-38"></a>

### 🅛🅣🅧 LTXV Set Video Latent Noise Masks

工作流标识 `LTXVSetVideoLatentNoiseMasks`　·　菜单 `latent/video`

```mermaid
flowchart LR
    N["LTXV Set Video Latent Noise Masks"]
    A["samples · LATENT<br/>masks · MASK"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `masks` | `MASK` | 遮罩 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-39"></a>

### 🅛🅣🅧 APG Guider

工作流标识 `APGGuider`　·　菜单 `lightricks/LTXV`

```mermaid
flowchart LR
    N["APG Guider"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>cfg_scale · FLOAT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["GUIDER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `cfg_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `eta` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `norm_threshold` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `momentum_coefficient` | `FLOAT` | -3.0 ～ 3.0 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

<a name="node-40"></a>

### 🅛🅣🅧 Dynamic Conditioning

工作流标识 `DynamicConditioning`　·　菜单 `lightricks/LTXV`

```mermaid
flowchart LR
    N["Dynamic Conditioning"]
    A["model · MODEL<br/>power · FLOAT<br/>only_first_frame · BOOLEAN"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `power` | `FLOAT` | 1 ～ 2 |
| 必填 | `only_first_frame` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
