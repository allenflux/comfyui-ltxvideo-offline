# LTX-Video · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Low VRAMLoad Latent Upscale Model](#node-1) | `LowVRAMLatentUpscaleModelLoader` | 1 / 1 | `LATENT_UPSCALE_MODEL` |
| [🅛🅣🅧 Low VRAM Audio VAE Loader](#node-2) | `LowVRAMAudioVAELoader` | 1 / 1 | `VAE` |
| [🅛🅣🅧 Low VRAM Checkpoint Loader](#node-3) | `LowVRAMCheckpointLoader` | 1 / 1 | `MODEL` · `CLIP` · `VAE` |
| [🅛🅣🅧 LTXV Load EXR Sequence](#node-4) | `LTXVLoadEXRSequence` | 3 / 3 | `IMAGE` · `FLOAT` · `INT` … |
| [🅛🅣🅧 LTXV Save HLG](#node-5) | `LTXVSaveHLG` | 3 / 2 | Output node |
| [🅛🅣🅧 LTXVHDR Decode Postprocess](#node-6) | `LTXVHDRDecodePostprocess` | 1 / 7 | `IMAGE` |
| [🅛🅣🅧 LTXVSDR To HDR Working Space](#node-7) | `LTXVSDRToHDRWorkingSpace` | 2 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXVVAE Force Float32](#node-8) | `LTXVVAEForceFloat32` | 1 / 0 | `VAE` |
| [🅛🅣🅧 Add Video IC-LoRA Guide](#node-9) | `LTXAddVideoICLoRAGuide` | 12 / 2 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 Add Video IC-LoRA Guide Advanced](#node-10) | `LTXAddVideoICLoRAGuideAdvanced` | 13 / 3 | `CONDITIONING` · `LATENT` |

<a name="node-1"></a>

### Low VRAMLoad Latent Upscale Model

Workflow ID `LowVRAMLatentUpscaleModelLoader` · Menu `LTXV/loaders`

![Low VRAMLoad Latent Upscale Model · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Optional | `dependencies` | `*` | Wildcard |
| Output 1 | `LATENT_UPSCALE_MODEL` | `LATENT_UPSCALE_MODEL` | — |

<a name="node-2"></a>

### 🅛🅣🅧 Low VRAM Audio VAE Loader

Workflow ID `LowVRAMAudioVAELoader` · Menu `LTXV/loaders`

![🅛🅣🅧 Low VRAM Audio VAE Loader · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Optional | `dependencies` | `*` | Wildcard |
| Output 1 | `audio_vae` | `VAE` | VAE |

<a name="node-3"></a>

### 🅛🅣🅧 Low VRAM Checkpoint Loader

Workflow ID `LowVRAMCheckpointLoader` · Menu `LTXV/loaders`

![🅛🅣🅧 Low VRAM Checkpoint Loader · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Optional | `dependencies` | `*` | Wildcard |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `VAE` | `VAE` | VAE |

<a name="node-4"></a>

### 🅛🅣🅧 LTXV Load EXR Sequence

Workflow ID `LTXVLoadEXRSequence` · Menu `Lightricks/HDR`

![🅛🅣🅧 LTXV Load EXR Sequence · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `path` | `STRING` | Text |
| Required | `color_space` | `COMBO` | Dropdown |
| Required | `frame_rate` | `FLOAT` | 1.0 to 120.0 |
| Optional | `frame_start` | `INT` | 0 to 100000 |
| Optional | `frame_cap` | `INT` | 0 to 100000 |
| Optional | `trim_to_8k1` | `BOOLEAN` | Boolean |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `frame_rate` | `FLOAT` | Float |
| Output 3 | `width` | `INT` | Integer |
| Output 4 | `height` | `INT` | Integer |
| Output 5 | `frame_count` | `INT` | Integer |
| Output 6 | `audio` | `AUDIO` | Audio |

<a name="node-5"></a>

### 🅛🅣🅧 LTXV Save HLG

Workflow ID `LTXVSaveHLG` · Menu `Lightricks/HDR`

![🅛🅣🅧 LTXV Save HLG · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `hdr_linear` | `IMAGE` | Image batch |
| Required | `frame_rate` | `FLOAT` | 1.0 to 120.0 |
| Required | `filename_prefix` | `STRING` | Text |
| Optional | `linear_primaries` | `COMBO` | Dropdown |
| Optional | `audio` | `AUDIO` | Audio |

This node can serve as a workflow output.

<a name="node-6"></a>

### 🅛🅣🅧 LTXVHDR Decode Postprocess

Workflow ID `LTXVHDRDecodePostprocess` · Menu `Lightricks/HDR`

![🅛🅣🅧 LTXVHDR Decode Postprocess · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Optional | `transfer` | `COMBO` | Dropdown |
| Optional | `exposure` | `FLOAT` | -10.0 to 10.0 |
| Optional | `save_exr` | `BOOLEAN` | Boolean |
| Optional | `exr_color_space` | `COMBO` | Dropdown |
| Optional | `output_dir` | `STRING` | Text |
| Optional | `filename_prefix` | `STRING` | Text |
| Optional | `half_precision` | `BOOLEAN` | Boolean |
| Output 1 | `tonemapped` | `IMAGE` | Image batch |
| Output 2 | `hdr_linear` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-7"></a>

### 🅛🅣🅧 LTXVSDR To HDR Working Space

Workflow ID `LTXVSDRToHDRWorkingSpace` · Menu `Lightricks/HDR`

![🅛🅣🅧 LTXVSDR To HDR Working Space · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `color_space` | `COMBO` | Dropdown |
| Output 1 | `acescct` | `IMAGE` | Image batch |

<a name="node-8"></a>

### 🅛🅣🅧 LTXVVAE Force Float32

Workflow ID `LTXVVAEForceFloat32` · Menu `Lightricks/HDR`

![🅛🅣🅧 LTXVVAE Force Float32 · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Output 1 | `VAE` | `VAE` | VAE |

<a name="node-9"></a>

### 🅛🅣🅧 Add Video IC-LoRA Guide

Workflow ID `LTXAddVideoICLoRAGuide` · Menu `Lightricks/IC-LoRA`

![🅛🅣🅧 Add Video IC-LoRA Guide · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `image` | `IMAGE` | Image batch |
| Required | `frame_idx` | `INT` | -9999 to 9999 |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `latent_downscale_factor` | `FLOAT` | 1.0 to 10.0 |
| Required | `crop` | `COMBO` | Dropdown |
| Required | `use_tiled_encode` | `BOOLEAN` | Boolean |
| Required | `tile_size` | `INT` | 64 to 512 |
| Required | `tile_overlap` | `INT` | 16 to 256 |
| Optional | `use_streaming` | `BOOLEAN` | Boolean |
| Optional | `tile_frames` | `INT` | 0 to 1000 |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-10"></a>

### 🅛🅣🅧 Add Video IC-LoRA Guide Advanced

Workflow ID `LTXAddVideoICLoRAGuideAdvanced` · Menu `Lightricks/IC-LoRA`

![🅛🅣🅧 Add Video IC-LoRA Guide Advanced · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `image` | `IMAGE` | Image batch |
| Required | `frame_idx` | `INT` | -9999 to 9999 |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `latent_downscale_factor` | `FLOAT` | 1.0 to 10.0 |
| Required | `crop` | `COMBO` | Dropdown |
| Required | `use_tiled_encode` | `BOOLEAN` | Boolean |
| Required | `tile_size` | `INT` | 64 to 512 |
| Required | `tile_overlap` | `INT` | 16 to 256 |
| Required | `attention_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `attention_mask` | `MASK` | Mask |
| Optional | `use_streaming` | `BOOLEAN` | Boolean |
| Optional | `tile_frames` | `INT` | 0 to 1000 |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Next](ports-02.md)
