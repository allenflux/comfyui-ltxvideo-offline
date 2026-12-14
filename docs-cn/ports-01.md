# LTX-Video · 接线图册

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

![Low VRAMLoad Latent Upscale Model · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 可选 | `dependencies` | `*` | 通配类型 |
| 输出 1 | `LATENT_UPSCALE_MODEL` | `LATENT_UPSCALE_MODEL` | — |

<a name="node-2"></a>

### 🅛🅣🅧 Low VRAM Audio VAE Loader

工作流标识 `LowVRAMAudioVAELoader`　·　菜单 `LTXV/loaders`

![🅛🅣🅧 Low VRAM Audio VAE Loader · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ckpt_name` | `COMBO` | 下拉选项 |
| 可选 | `dependencies` | `*` | 通配类型 |
| 输出 1 | `audio_vae` | `VAE` | 图像编解码器 |

<a name="node-3"></a>

### 🅛🅣🅧 Low VRAM Checkpoint Loader

工作流标识 `LowVRAMCheckpointLoader`　·　菜单 `LTXV/loaders`

![🅛🅣🅧 Low VRAM Checkpoint Loader · 接线图](art/node-003.svg)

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

![🅛🅣🅧 LTXV Load EXR Sequence · 接线图](art/node-004.svg)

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

![🅛🅣🅧 LTXV Save HLG · 接线图](art/node-005.svg)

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

![🅛🅣🅧 LTXVHDR Decode Postprocess · 接线图](art/node-006.svg)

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

![🅛🅣🅧 LTXVSDR To HDR Working Space · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `color_space` | `COMBO` | 下拉选项 |
| 输出 1 | `acescct` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### 🅛🅣🅧 LTXVVAE Force Float32

工作流标识 `LTXVVAEForceFloat32`　·　菜单 `Lightricks/HDR`

![🅛🅣🅧 LTXVVAE Force Float32 · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `VAE` | `VAE` | 图像编解码器 |

<a name="node-9"></a>

### 🅛🅣🅧 Add Video IC-LoRA Guide

工作流标识 `LTXAddVideoICLoRAGuide`　·　菜单 `Lightricks/IC-LoRA`

![🅛🅣🅧 Add Video IC-LoRA Guide · 接线图](art/node-009.svg)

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

![🅛🅣🅧 Add Video IC-LoRA Guide Advanced · 接线图](art/node-010.svg)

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
