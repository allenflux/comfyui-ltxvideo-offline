# ComfyUI-LTXVideo · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Low VRAMLoad Latent Upscale Model](#node-1) | `LowVRAMLatentUpscaleModelLoader` | 1 / 1 | `LATENT_UPSCALE_MODEL` |
| [🅛🅣🅧 Low VRAM Audio VAE Loader](#node-2) | `LowVRAMAudioVAELoader` | 1 / 1 | `VAE` |
| [🅛🅣🅧 Low VRAM Checkpoint Loader](#node-3) | `LowVRAMCheckpointLoader` | 1 / 1 | `MODEL` · `CLIP` · `VAE` |
| [🅛🅣🅧 LTXV Load EXR Sequence](#node-4) | `LTXVLoadEXRSequence` | 3 / 3 | `IMAGE` · `FLOAT` · `INT` … |
| [🅛🅣🅧 LTXV Save HLG](#node-5) | `LTXVSaveHLG` | 3 / 2 | 执行终点 |
| [🅛🅣🅧 LTXVHDR Decode Postprocess](#node-6) | `LTXVHDRDecodePostprocess` | 1 / 7 | `IMAGE` |
| [🅛🅣🅧 LTXVSDR To HDR Working Space](#node-7) | `LTXVSDRToHDRWorkingSpace` | 2 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXVVAE Force Float32](#node-8) | `LTXVVAEForceFloat32` | 1 / 0 | `VAE` |
| [🅛🅣🅧 Add Video IC-LoRA Guide](#node-9) | `LTXAddVideoICLoRAGuide` | 12 / 2 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 Add Video IC-LoRA Guide Advanced](#node-10) | `LTXAddVideoICLoRAGuideAdvanced` | 13 / 3 | `CONDITIONING` · `LATENT` |

<a name="node-1"></a>

### Low VRAMLoad Latent Upscale Model

工作流标识 `LowVRAMLatentUpscaleModelLoader`　·　菜单 `LTXV/loaders`

```mermaid
flowchart LR
    N["Low VRAMLoad Latent Upscale Model"]
    A["model_name · COMBO"] -->|必填| N
    B["dependencies · *"] -->|可选| N
    N -->|输出| Z["LATENT_UPSCALE_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 可选 | `dependencies` | `*` | 通配类型 |
| 输出 1 | `LATENT_UPSCALE_MODEL` | `LATENT_UPSCALE_MODEL` | — |

<a name="node-2"></a>

### 🅛🅣🅧 Low VRAM Audio VAE Loader

工作流标识 `LowVRAMAudioVAELoader`　·　菜单 `LTXV/loaders`

```mermaid
flowchart LR
    N["Low VRAM Audio VAE Loader"]
    A["ckpt_name · COMBO"] -->|必填| N
    B["dependencies · *"] -->|可选| N
    N -->|输出| Z["audio_vae · VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 可选 | `dependencies` | `*` | 通配类型 |
| 输出 1 | `audio_vae` | `VAE` | 图像编解码器 |

<a name="node-3"></a>

### 🅛🅣🅧 Low VRAM Checkpoint Loader

工作流标识 `LowVRAMCheckpointLoader`　·　菜单 `LTXV/loaders`

```mermaid
flowchart LR
    N["Low VRAM Checkpoint Loader"]
    A["ckpt_name · COMBO"] -->|必填| N
    B["dependencies · *"] -->|可选| N
    N -->|输出| Z["MODEL<br/>CLIP<br/>VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 可选 | `dependencies` | `*` | 通配类型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `VAE` | `VAE` | 图像编解码器 |

<a name="node-4"></a>

### 🅛🅣🅧 LTXV Load EXR Sequence

工作流标识 `LTXVLoadEXRSequence`　·　菜单 `Lightricks/HDR`

```mermaid
flowchart LR
    N["LTXV Load EXR Sequence"]
    A["path · STRING<br/>color_space · COMBO<br/>frame_rate · FLOAT"] -->|必填| N
    B["frame_start · INT<br/>frame_cap · INT<br/>trim_to_8k1 · BOOLEAN"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>frame_rate · FLOAT<br/>width · INT<br/>height · INT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 必填 | `color_space` | `COMBO` | 下拉选项 |
| 必填 | `frame_rate` | `FLOAT` | 1.0 ～ 120.0 |
| 可选 | `frame_start` | `INT` | 0 ～ 100000 |
| 可选 | `frame_cap` | `INT` | 0 ～ 100000 |
| 可选 | `trim_to_8k1` | `BOOLEAN` | 布尔值 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `frame_rate` | `FLOAT` | 浮点数 |
| 输出 3 | `width` | `INT` | 整数 |
| 输出 4 | `height` | `INT` | 整数 |
| 输出 5 | `frame_count` | `INT` | 整数 |
| 输出 6 | `audio` | `AUDIO` | 音频 |

<a name="node-5"></a>

### 🅛🅣🅧 LTXV Save HLG

工作流标识 `LTXVSaveHLG`　·　菜单 `Lightricks/HDR`

```mermaid
flowchart LR
    N["LTXV Save HLG"]
    A["hdr_linear · IMAGE<br/>frame_rate · FLOAT<br/>filename_prefix · STRING"] -->|必填| N
    B["linear_primaries · COMBO<br/>audio · AUDIO"] -->|可选| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `hdr_linear` | `IMAGE` | 图像批次 |
| 必填 | `frame_rate` | `FLOAT` | 1.0 ～ 120.0 |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 可选 | `linear_primaries` | `COMBO` | 下拉选项 |
| 可选 | `audio` | `AUDIO` | 音频 |

可作为工作流执行终点。

<a name="node-6"></a>

### 🅛🅣🅧 LTXVHDR Decode Postprocess

工作流标识 `LTXVHDRDecodePostprocess`　·　菜单 `Lightricks/HDR`

```mermaid
flowchart LR
    N["LTXVHDR Decode Postprocess"]
    A["image · IMAGE"] -->|必填| N
    B["transfer · COMBO<br/>exposure · FLOAT<br/>save_exr · BOOLEAN<br/>exr_color_space · COMBO<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["tonemapped · IMAGE<br/>hdr_linear · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `transfer` | `COMBO` | 下拉选项 |
| 可选 | `exposure` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `save_exr` | `BOOLEAN` | 布尔值 |
| 可选 | `exr_color_space` | `COMBO` | 下拉选项 |
| 可选 | `output_dir` | `STRING` | 文本 |
| 可选 | `filename_prefix` | `STRING` | 文本 |
| 可选 | `half_precision` | `BOOLEAN` | 布尔值 |
| 输出 1 | `tonemapped` | `IMAGE` | 图像批次 |
| 输出 2 | `hdr_linear` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-7"></a>

### 🅛🅣🅧 LTXVSDR To HDR Working Space

工作流标识 `LTXVSDRToHDRWorkingSpace`　·　菜单 `Lightricks/HDR`

```mermaid
flowchart LR
    N["LTXVSDR To HDR Working Space"]
    A["image · IMAGE<br/>color_space · COMBO"] -->|必填| N
    N -->|输出| Z["acescct · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `color_space` | `COMBO` | 下拉选项 |
| 输出 1 | `acescct` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### 🅛🅣🅧 LTXVVAE Force Float32

工作流标识 `LTXVVAEForceFloat32`　·　菜单 `Lightricks/HDR`

```mermaid
flowchart LR
    N["LTXVVAE Force Float32"]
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

<a name="node-9"></a>

### 🅛🅣🅧 Add Video IC-LoRA Guide

工作流标识 `LTXAddVideoICLoRAGuide`　·　菜单 `Lightricks/IC-LoRA`

```mermaid
flowchart LR
    N["Add Video IC-LoRA Guide"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>latent · LATENT<br/>另有 8 项"] -->|必填| N
    B["use_streaming · BOOLEAN<br/>tile_frames · INT"] -->|可选| N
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
| 必填 | `latent_downscale_factor` | `FLOAT` | 1.0 ～ 10.0 |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 必填 | `use_tiled_encode` | `BOOLEAN` | 布尔值 |
| 必填 | `tile_size` | `INT` | 64 ～ 512 |
| 必填 | `tile_overlap` | `INT` | 16 ～ 256 |
| 可选 | `use_streaming` | `BOOLEAN` | 布尔值 |
| 可选 | `tile_frames` | `INT` | 0 ～ 1000 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-10"></a>

### 🅛🅣🅧 Add Video IC-LoRA Guide Advanced

工作流标识 `LTXAddVideoICLoRAGuideAdvanced`　·　菜单 `Lightricks/IC-LoRA`

```mermaid
flowchart LR
    N["Add Video IC-LoRA Guide Advanced"]
    A["positive · CONDITIONING<br/>negative · CONDITIONING<br/>vae · VAE<br/>latent · LATENT<br/>另有 9 项"] -->|必填| N
    B["attention_mask · MASK<br/>use_streaming · BOOLEAN<br/>tile_frames · INT"] -->|可选| N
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
| 必填 | `latent_downscale_factor` | `FLOAT` | 1.0 ～ 10.0 |
| 必填 | `crop` | `COMBO` | 下拉选项 |
| 必填 | `use_tiled_encode` | `BOOLEAN` | 布尔值 |
| 必填 | `tile_size` | `INT` | 64 ～ 512 |
| 必填 | `tile_overlap` | `INT` | 16 ～ 256 |
| 必填 | `attention_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `attention_mask` | `MASK` | 遮罩 |
| 可选 | `use_streaming` | `BOOLEAN` | 布尔值 |
| 可选 | `tile_frames` | `INT` | 0 ～ 1000 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 3 | `latent` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
