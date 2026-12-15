# LTX-Video · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [LTXV/loaders](#group-1) (3)
- [Lightricks/HDR](#group-2) (5)
- [Lightricks/IC-LoRA](#group-3) (4)
- [Lightricks/audio](#group-4) (2)
- [Lightricks/image_processing](#group-5) (1)
- [Lightricks/latent](#group-6) (2)
- [Lightricks/latents](#group-7) (4)
- [Lightricks/mask_operations](#group-8) (2)
- [Lightricks/motion_tracking](#group-9) (2)
- [Lightricks/utility](#group-10) (1)
- [api node/text/Lightricks](#group-11) (1)
- [conditioning/video_models](#group-12) (4)
- [fluxtapoz](#group-13) (1)
- [latent](#group-14) (2)
- [latent/video](#group-15) (4)
- [lightricks/LTXV](#group-16) (19)
- [ltxtricks](#group-17) (11)
- [ltxtricks/attn](#group-18) (2)
- [ltxvideo](#group-19) (1)
- [math/conversion](#group-20) (1)
- [prompt](#group-21) (2)
- [sampling](#group-22) (6)
- [utility](#group-23) (3)

</details>

<a name="group-1"></a>

### LTXV/loaders

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Low VRAMLoad Latent Upscale Model](ports-01.md#node-1) | `LowVRAMLatentUpscaleModelLoader` | 1 / 1 | `LATENT_UPSCALE_MODEL` |
| [🅛🅣🅧 Low VRAM Audio VAE Loader](ports-01.md#node-2) | `LowVRAMAudioVAELoader` | 1 / 1 | `VAE` |
| [🅛🅣🅧 Low VRAM Checkpoint Loader](ports-01.md#node-3) | `LowVRAMCheckpointLoader` | 1 / 1 | `MODEL` · `CLIP` · `VAE` |

<a name="group-2"></a>

### Lightricks/HDR

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Load EXR Sequence](ports-01.md#node-4) | `LTXVLoadEXRSequence` | 3 / 3 | `IMAGE` · `FLOAT` · `INT` … |
| [🅛🅣🅧 LTXV Save HLG](ports-01.md#node-5) | `LTXVSaveHLG` | 3 / 2 | Output node |
| [🅛🅣🅧 LTXVHDR Decode Postprocess](ports-01.md#node-6) | `LTXVHDRDecodePostprocess` | 1 / 7 | `IMAGE` |
| [🅛🅣🅧 LTXVSDR To HDR Working Space](ports-01.md#node-7) | `LTXVSDRToHDRWorkingSpace` | 2 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXVVAE Force Float32](ports-01.md#node-8) | `LTXVVAEForceFloat32` | 1 / 0 | `VAE` |

<a name="group-3"></a>

### Lightricks/IC-LoRA

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 Add Video IC-LoRA Guide](ports-01.md#node-9) | `LTXAddVideoICLoRAGuide` | 12 / 2 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 Add Video IC-LoRA Guide Advanced](ports-01.md#node-10) | `LTXAddVideoICLoRAGuideAdvanced` | 13 / 3 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 IC-LoRA Loader Model Only](ports-02.md#node-11) | `LTXICLoRALoaderModelOnly` | 3 / 0 | `MODEL` · `FLOAT` |
| [🅛🅣🅧 Set Audio Ref Tokens](ports-02.md#node-12) | `LTXVSetAudioRefTokens` | 3 / 0 | `CONDITIONING` · `LATENT` |

<a name="group-4"></a>

### Lightricks/audio

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Audio Only Empty Video Latent](ports-02.md#node-13) | `LTXVAudioOnlyEmptyVideoLatent` | 0 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Audio Only Model](ports-02.md#node-14) | `LTXVAudioOnlyModel` | 1 / 0 | `MODEL` |

<a name="group-5"></a>

### Lightricks/image_processing

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Inpaint Preprocess](ports-02.md#node-15) | `LTXVInpaintPreprocess` | 2 / 0 | `IMAGE` |

<a name="group-6"></a>

### Lightricks/latent

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 Linear transition with overlap](ports-02.md#node-16) | `LinearOverlapLatentTransition` | 3 / 1 | `LATENT` |
| [🅛🅣🅧 LTXV Linear Overlap Latent Transition](ports-02.md#node-17) | `LTXVLinearOverlapLatentTransition` | 3 / 1 | `LATENT` |

<a name="group-7"></a>

### Lightricks/latents

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Adain Latent](ports-02.md#node-18) | `LTXVAdainLatent` | 3 / 1 | `LATENT` |
| [🅛🅣🅧 LTXV Per Step Adain Patcher](ports-02.md#node-19) | `LTXVPerStepAdainPatcher` | 3 / 1 | `MODEL` |
| [🅛🅣🅧 LTXV Per Step Stat Norm Patcher](ports-02.md#node-20) | `LTXVPerStepStatNormPatcher` | 6 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Stat Norm Latent](ports-03.md#node-21) | `LTXVStatNormLatent` | 6 / 0 | `LATENT` |

<a name="group-8"></a>

### Lightricks/mask_operations

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Dilate Video Mask](ports-03.md#node-22) | `LTXVDilateVideoMask` | 2 / 2 | `MASK` |
| [🅛🅣🅧 LTXV Preprocess Masks](ports-03.md#node-23) | `LTXVPreprocessMasks` | 9 / 0 | `MASK` |

<a name="group-9"></a>

### Lightricks/motion_tracking

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTX Draw Sparse Tracks](ports-03.md#node-24) | `LTXVDrawTracks` | 3 / 0 | `IMAGE` |
| [🅛🅣🅧 LTX Sparse Track Editor](ports-03.md#node-25) | `LTXVSparseTrackEditor` | 4 / 0 | `STRING` |

<a name="group-10"></a>

### Lightricks/utility

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTX Laplacian Pyramid Blend](ports-03.md#node-26) | `LTXVLaplacianPyramidBlend` | 5 / 0 | `IMAGE` |

<a name="group-11"></a>

### api node/text/Lightricks

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 Gemma API Text Encode](ports-03.md#node-27) | `GemmaAPITextEncode` | 4 / 0 | `CONDITIONING` |

<a name="group-12"></a>

### conditioning/video_models

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Add Guide Advanced](ports-03.md#node-28) | `LTXVAddGuideAdvanced` | 11 / 0 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Add Guide Advanced Attention](ports-03.md#node-29) | `LTXVAddGuideAdvancedAttention` | 12 / 1 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Img To Video Advanced](ports-03.md#node-30) | `LTXVImgToVideoAdvanced` | 13 / 0 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Img To Video Condition Only](ports-04.md#node-31) | `LTXVImgToVideoConditionOnly` | 4 / 1 | `LATENT` |

<a name="group-13"></a>

### fluxtapoz

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [LTX Prepare Attn Injection](ports-04.md#node-32) | `LTXPrepareAttnInjections` | 6 / 1 | `LATENT` · `ATTN_INJ` |

<a name="group-14"></a>

### latent

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Spatio Temporal Tiled VAE Decode](ports-04.md#node-33) | `LTXVSpatioTemporalTiledVAEDecode` | 9 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXV Tiled VAE Decode](ports-04.md#node-34) | `LTXVTiledVAEDecode` | 6 / 2 | `IMAGE` |

<a name="group-15"></a>

### latent/video

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Add Latents](ports-04.md#node-35) | `LTXVAddLatents` | 2 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Dilate Latent](ports-04.md#node-36) | `LTXVDilateLatent` | 3 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Select Latents](ports-04.md#node-37) | `LTXVSelectLatents` | 3 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Set Video Latent Noise Masks](ports-04.md#node-38) | `LTXVSetVideoLatentNoiseMasks` | 2 / 0 | `LATENT` |

<a name="group-16"></a>

### lightricks/LTXV

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 APG Guider](ports-04.md#node-39) | `APGGuider` | 7 / 0 | `GUIDER` |
| [🅛🅣🅧 Dynamic Conditioning](ports-04.md#node-40) | `DynamicConditioning` | 3 / 0 | `MODEL` |
| [🅛🅣🅧 Gemma 3 Model Loader](ports-05.md#node-41) | `LTXVGemmaCLIPModelLoader` | 3 / 0 | `CLIP` |
| [🅛🅣🅧 Gemma 3 Prompt Enhancer](ports-05.md#node-42) | `LTXVGemmaEnhancePrompt` | 5 / 2 | `STRING` |
| [🅛🅣🅧 Guider Parameters](ports-05.md#node-43) | `GuiderParameters` | 8 / 1 | `GUIDER_PARAMETERS` |
| [🅛🅣🅧 LTXQ8Patch](ports-05.md#node-44) | `LTXQ8Patch` | 6 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Apply STG](ports-05.md#node-45) | `LTXVApplySTG` | 2 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Load Conditioning](ports-05.md#node-46) | `LTXVLoadConditioning` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 LTXV Patcher VAE](ports-05.md#node-47) | `LTXVPatcherVAE` | 1 / 0 | `VAE` |
| [🅛🅣🅧 LTXV Prompt Enhancer](ports-05.md#node-48) | `LTXVPromptEnhancer` | 3 / 1 | `STRING` |
| [🅛🅣🅧 LTXV Prompt Enhancer Loader](ports-05.md#node-49) | `LTXVPromptEnhancerLoader` | 2 / 0 | `LTXV_PROMPT_ENHANCER` |
| [🅛🅣🅧 LTXV Save Conditioning](ports-05.md#node-50) | `LTXVSaveConditioning` | 3 / 0 | Output node |
| [🅛🅣🅧 LTXVQ8Lora Model Loader](ports-06.md#node-51) | `LTXVQ8LoraModelLoader` | 3 / 0 | `MODEL` |
| [🅛🅣🅧 Multimodal Guider](ports-06.md#node-52) | `MultimodalGuider` | 5 / 0 | `GUIDER` |
| [🅛🅣🅧 Set VAE Decoder Noise](ports-06.md#node-53) | `Set VAE Decoder Noise` | 4 / 0 | `VAE` |
| [🅛🅣🅧 STG Advanced Presets](ports-06.md#node-54) | `STGAdvancedPresets` | 1 / 0 | `STG_ADVANCED_PRESET` |
| [🅛🅣🅧 STG Guider](ports-06.md#node-55) | `STGGuider` | 6 / 0 | `GUIDER` |
| [🅛🅣🅧 STG Guider Advanced](ports-06.md#node-56) | `STGGuiderAdvanced` | 10 / 5 | `GUIDER` |
| [🅛🅣🅧 STG Guider Node](ports-06.md#node-57) | `STGGuiderNode` | 6 / 0 | `GUIDER` |

<a name="group-17"></a>

### ltxtricks

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Add LTX Latent Guide](ports-06.md#node-58) | `AddLatentGuide` | 5 / 0 | `MODEL` · `LATENT` |
| [LTX Attention Bank](ports-06.md#node-59) | `LTXAttentionBank` | 2 / 0 | `ATTN_BANK` |
| [LTX Attn Block Override](ports-06.md#node-60) | `LTXAttentioOverride` | 1 / 0 | `LTX_BLOCKS` |
| [LTX Feta Enhance](ports-07.md#node-61) | `LTXFetaEnhance` | 2 / 1 | `MODEL` |
| [LTX Flow Edit CFG Guider](ports-07.md#node-62) | `LTXFlowEditCFGGuider` | 7 / 0 | `GUIDER` |
| [LTX Flow Edit Sampler](ports-07.md#node-63) | `LTXFlowEditSampler` | 3 / 0 | `SAMPLER` |
| [LTX Forward Model Pred](ports-07.md#node-64) | `LTXForwardModelSamplingPred` | 1 / 0 | `MODEL` |
| [LTX Reverse Model Pred](ports-07.md#node-65) | `LTXReverseModelSamplingPred` | 1 / 0 | `MODEL` |
| [LTX Rf-Inv Forward Sampler](ports-07.md#node-66) | `LTXRFForwardODESampler` | 4 / 3 | `SAMPLER` |
| [LTX Rf-Inv Reverse Sampler](ports-07.md#node-67) | `LTXRFReverseODESampler` | 5 / 3 | `SAMPLER` |
| [Modify LTX Model](ports-07.md#node-68) | `ModifyLTXModel` | 1 / 0 | `MODEL` |

<a name="group-18"></a>

### ltxtricks/attn

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [LTX Apply Perturbed Attention](ports-07.md#node-69) | `LTXPerturbedAttention` | 4 / 1 | `MODEL` |
| [LTX Attention Override](ports-07.md#node-70) | `LTXAttnOverride` | 1 / 0 | `ATTN_OVERRIDE` |

<a name="group-19"></a>

### ltxvideo

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 Get Tiling Sizes](ports-08.md#node-71) | `LTXVGetTilingSizes` | 6 / 1 | `INT` · `FLOAT` · `BOOLEAN` … |

<a name="group-20"></a>

### math/conversion

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 Float To Int](ports-08.md#node-72) | `LTXFloatToInt` | 1 / 0 | `INT` |

<a name="group-21"></a>

### prompt

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Multi Prompt Provider](ports-08.md#node-73) | `LTXVMultiPromptProvider` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 Multi Prompt Provider](ports-08.md#node-74) | `MultiPromptProvider` | 2 / 0 | `CONDITIONING` |

<a name="group-22"></a>

### sampling

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 LTXV Base Sampler](ports-08.md#node-75) | `LTXVBaseSampler` | 9 / 6 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV Extend Sampler](ports-08.md#node-76) | `LTXVExtendSampler` | 10 / 4 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV In Context Sampler](ports-08.md#node-77) | `LTXVInContextSampler` | 6 / 2 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV Looping Sampler](ports-08.md#node-78) | `LTXVLoopingSampler` | 15 / 9 | `LATENT` |
| [🅛🅣🅧 LTXV Tiled Sampler](ports-08.md#node-79) | `LTXVTiledSampler` | 13 / 3 | `LATENT` |
| [🅛🅣🅧 Tiled Fusion Sampler](ports-08.md#node-80) | `LTXVTiledFusionSampler` | 14 / 2 | `LATENT` |

<a name="group-23"></a>

### utility

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🅛🅣🅧 Image to CPU](ports-09.md#node-81) | `ImageToCPU` | 1 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXV Normalizing Sampler](ports-09.md#node-82) | `LTXVNormalizingSampler` | 7 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Set Audio Video Mask By Time](ports-09.md#node-83) | `LTXVSetAudioVideoMaskByTime` | 14 / 1 | `CONDITIONING` · `LATENT` · `FLOAT` |
