# ComfyUI-LTXVideo · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🅛🅣🅧 Image to CPU](#node-81) | `ImageToCPU` | 1 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXV Normalizing Sampler](#node-82) | `LTXVNormalizingSampler` | 7 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Set Audio Video Mask By Time](#node-83) | `LTXVSetAudioVideoMaskByTime` | 14 / 1 | `CONDITIONING` · `LATENT` · `FLOAT` |

<a name="node-81"></a>

### 🅛🅣🅧 Image to CPU

工作流标识 `ImageToCPU`　·　菜单 `utility`

```mermaid
flowchart LR
    N["Image to CPU"]
    A["image · IMAGE"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-82"></a>

### 🅛🅣🅧 LTXV Normalizing Sampler

工作流标识 `LTXVNormalizingSampler`　·　菜单 `utility`

```mermaid
flowchart LR
    N["LTXV Normalizing Sampler"]
    A["noise · NOISE<br/>guider · GUIDER<br/>sampler · SAMPLER<br/>sigmas · SIGMAS<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["denoised_output · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `noise` | `NOISE` | — |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `video_normalization_factors` | `STRING` | 文本 |
| 必填 | `audio_normalization_factors` | `STRING` | 文本 |
| 输出 1 | `denoised_output` | `LATENT` | 潜空间样本 |

<a name="node-83"></a>

### 🅛🅣🅧 LTXV Set Audio Video Mask By Time

工作流标识 `LTXVSetAudioVideoMaskByTime`　·　菜单 `utility`

```mermaid
flowchart LR
    N["LTXV Set Audio Video Mask By Time"]
    A["av_latent · LATENT<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>model · MODEL<br/>另有 10 项"] -->|必填| N
    B["spatial_mask · MASK"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>negative · CONDITIONING<br/>av_latent · LATENT<br/>video_latent_blend_coefficients · FLOAT<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `av_latent` | `LATENT` | 潜空间样本 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `start_time` | `FLOAT` | 0.0 ～ 2000.0 |
| 必填 | `end_time` | `FLOAT` | 0.0 ～ 2000.0 |
| 必填 | `video_fps` | `FLOAT` | 0.0 ～ 500.0 |
| 必填 | `mask_video` | `BOOLEAN` | 布尔值 |
| 必填 | `mask_audio` | `BOOLEAN` | 布尔值 |
| 必填 | `mask_init_value_video` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `mask_init_value_audio` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `slope_len` | `INT` | 1 ～ 100 |
| 可选 | `spatial_mask` | `MASK` | 遮罩 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `av_latent` | `LATENT` | 潜空间样本 |
| 输出 4 | `video_latent_blend_coefficients` | `FLOAT` | 浮点数 |
| 输出 5 | `video_pixel_blend_coefficients` | `FLOAT` | 浮点数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-08.md)
