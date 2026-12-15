# LTX-Video · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `LTXVStatNormLatent` · Menu `Lightricks/latents`

![🅛🅣🅧 LTXV Stat Norm Latent · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latents` | `LATENT` | Latent samples |
| Required | `target_mean` | `FLOAT` | -10.0 to 10.0 |
| Required | `target_std` | `FLOAT` | 0.01 to 10.0 |
| Required | `percentile` | `FLOAT` | 50.0 to 100.0 |
| Required | `factor` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_outliers` | `BOOLEAN` | Boolean |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-22"></a>

### 🅛🅣🅧 LTXV Dilate Video Mask

Workflow ID `LTXVDilateVideoMask` · Menu `Lightricks/mask_operations`

![🅛🅣🅧 LTXV Dilate Video Mask · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `spatial_radius` | `INT` | 0 to 300 |
| Required | `temporal_radius` | `INT` | 0 to 10 |
| Optional | `mask` | `MASK` | Mask |
| Optional | `image_as_mask` | `IMAGE` | Image batch |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-23"></a>

### 🅛🅣🅧 LTXV Preprocess Masks

Workflow ID `LTXVPreprocessMasks` · Menu `Lightricks/mask_operations`

![🅛🅣🅧 LTXV Preprocess Masks · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `masks` | `MASK` | Mask |
| Required | `vae` | `VAE` | VAE |
| Required | `invert_input_masks` | `BOOLEAN` | Boolean |
| Required | `ignore_first_mask` | `BOOLEAN` | Boolean |
| Required | `pooling_method` | `COMBO` | Dropdown |
| Required | `grow_mask` | `INT` | -16384 to 16384 |
| Required | `tapered_corners` | `BOOLEAN` | Boolean |
| Required | `clamp_min` | `FLOAT` | 0.0 to 1.0 |
| Required | `clamp_max` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-24"></a>

### 🅛🅣🅧 LTX Draw Sparse Tracks

Workflow ID `LTXVDrawTracks` · Menu `Lightricks/motion_tracking`

![🅛🅣🅧 LTX Draw Sparse Tracks · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tracks` | `STRING` | Text |
| Required | `width` | `INT` | 8 to 8192 |
| Required | `height` | `INT` | 8 to 8192 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-25"></a>

### 🅛🅣🅧 LTX Sparse Track Editor

Workflow ID `LTXVSparseTrackEditor` · Menu `Lightricks/motion_tracking`

![🅛🅣🅧 LTX Sparse Track Editor · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `points_store` | `STRING` | Text |
| Required | `coordinates` | `STRING` | Text |
| Required | `points_to_sample` | `INT` | 2 to 10000 |
| Output 1 | `tracks` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-26"></a>

### 🅛🅣🅧 LTX Laplacian Pyramid Blend

Workflow ID `LTXVLaplacianPyramidBlend` · Menu `Lightricks/utility`

![🅛🅣🅧 LTX Laplacian Pyramid Blend · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_a` | `IMAGE` | Image batch |
| Required | `image_b` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `trim_to_shortest` | `BOOLEAN` | Boolean |
| Required | `mask_low_res_dilation` | `INT` | 0 to 15 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-27"></a>

### 🅛🅣🅧 Gemma API Text Encode

Workflow ID `GemmaAPITextEncode` · Menu `api node/text/Lightricks`

![🅛🅣🅧 Gemma API Text Encode · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `api_key` | `STRING` | Text |
| Required | `prompt` | `STRING` | Text |
| Required | `enhance_prompt` | `BOOLEAN` | Boolean |
| Required | `ckpt_name` | `COMBO` | Dropdown |
| Output 1 | `conditioning` | `CONDITIONING` | Conditioning |

<a name="node-28"></a>

### 🅛🅣🅧 LTXV Add Guide Advanced

Workflow ID `LTXVAddGuideAdvanced` · Menu `conditioning/video_models`

![🅛🅣🅧 LTXV Add Guide Advanced · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `image` | `IMAGE` | Image batch |
| Required | `frame_idx` | `INT` | -9999 to 9999 |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `crf` | `INT` | 0 to 51 |
| Required | `blur_radius` | `INT` | 0 to 7 |
| Required | `interpolation` | `COMBO` | `lanczos` / `bislerp` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `crop` | `COMBO` | Dropdown |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-29"></a>

### 🅛🅣🅧 LTXV Add Guide Advanced Attention

Workflow ID `LTXVAddGuideAdvancedAttention` · Menu `conditioning/video_models`

![🅛🅣🅧 LTXV Add Guide Advanced Attention · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `image` | `IMAGE` | Image batch |
| Required | `frame_idx` | `INT` | -9999 to 9999 |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `crf` | `INT` | 0 to 51 |
| Required | `blur_radius` | `INT` | 0 to 7 |
| Required | `interpolation` | `COMBO` | `lanczos` / `bislerp` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `crop` | `COMBO` | Dropdown |
| Required | `attention_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `attention_mask` | `MASK` | Mask |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

<a name="node-30"></a>

### 🅛🅣🅧 LTXV Img To Video Advanced

Workflow ID `LTXVImgToVideoAdvanced` · Menu `conditioning/video_models`

![🅛🅣🅧 LTXV Img To Video Advanced · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `vae` | `VAE` | VAE |
| Required | `image` | `IMAGE` | Image batch |
| Required | `width` | `INT` | 64 to 16384 |
| Required | `height` | `INT` | 64 to 16384 |
| Required | `length` | `INT` | 9 to 16384 |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `crf` | `INT` | 0 to 51 |
| Required | `blur_radius` | `INT` | 0 to 7 |
| Required | `interpolation` | `COMBO` | `lanczos` / `bislerp` / `nearest` / `bilinear` / `bicubic` / `area` / `nearest-exact` |
| Required | `crop` | `COMBO` | Dropdown |
| Required | `strength` | `FLOAT` | 0 to 1 |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `negative` | `CONDITIONING` | Conditioning |
| Output 3 | `latent` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
