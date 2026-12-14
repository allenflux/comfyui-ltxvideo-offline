<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="LTX-Video · 用参考视频引导新片段的生成"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/145-hdr-round-trip.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为 LTX-Video 组织视频引导、动态条件和采样流程。可以把参考片段作为 IC-LoRA 引导，也可以使用 FlowEdit 对现有内容做定向编辑。

## 使用示例

![准备参考视频 → 加载视频引导权重 → 为视频条件加入参考引导 → 采样生成新片段](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.5**　·　**83** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-ltxvideo-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Low VRAMLoad Latent Upscale Model**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Low VRAMLoad Latent Upscale Model](docs-cn/ports-01.md#node-1) | `LowVRAMLatentUpscaleModelLoader` | 1 / 1 | `LATENT_UPSCALE_MODEL` |
| [🅛🅣🅧 Low VRAM Audio VAE Loader](docs-cn/ports-01.md#node-2) | `LowVRAMAudioVAELoader` | 1 / 1 | `VAE` |
| [🅛🅣🅧 Low VRAM Checkpoint Loader](docs-cn/ports-01.md#node-3) | `LowVRAMCheckpointLoader` | 1 / 1 | `MODEL` · `CLIP` · `VAE` |
| [🅛🅣🅧 LTXV Load EXR Sequence](docs-cn/ports-01.md#node-4) | `LTXVLoadEXRSequence` | 3 / 3 | `IMAGE` · `FLOAT` · `INT` … |
| [🅛🅣🅧 LTXV Save HLG](docs-cn/ports-01.md#node-5) | `LTXVSaveHLG` | 3 / 2 | 执行终点 |
| [🅛🅣🅧 LTXVHDR Decode Postprocess](docs-cn/ports-01.md#node-6) | `LTXVHDRDecodePostprocess` | 1 / 7 | `IMAGE` |
| [🅛🅣🅧 LTXVSDR To HDR Working Space](docs-cn/ports-01.md#node-7) | `LTXVSDRToHDRWorkingSpace` | 2 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXVVAE Force Float32](docs-cn/ports-01.md#node-8) | `LTXVVAEForceFloat32` | 1 / 0 | `VAE` |
| [🅛🅣🅧 Add Video IC-LoRA Guide](docs-cn/ports-01.md#node-9) | `LTXAddVideoICLoRAGuide` | 12 / 2 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 Add Video IC-LoRA Guide Advanced](docs-cn/ports-01.md#node-10) | `LTXAddVideoICLoRAGuideAdvanced` | 13 / 3 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 IC-LoRA Loader Model Only](docs-cn/ports-02.md#node-11) | `LTXICLoRALoaderModelOnly` | 3 / 0 | `MODEL` · `FLOAT` |
| [🅛🅣🅧 Set Audio Ref Tokens](docs-cn/ports-02.md#node-12) | `LTXVSetAudioRefTokens` | 3 / 0 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Audio Only Empty Video Latent](docs-cn/ports-02.md#node-13) | `LTXVAudioOnlyEmptyVideoLatent` | 0 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Audio Only Model](docs-cn/ports-02.md#node-14) | `LTXVAudioOnlyModel` | 1 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Inpaint Preprocess](docs-cn/ports-02.md#node-15) | `LTXVInpaintPreprocess` | 2 / 0 | `IMAGE` |
| [🅛🅣🅧 Linear transition with overlap](docs-cn/ports-02.md#node-16) | `LinearOverlapLatentTransition` | 3 / 1 | `LATENT` |
| [🅛🅣🅧 LTXV Linear Overlap Latent Transition](docs-cn/ports-02.md#node-17) | `LTXVLinearOverlapLatentTransition` | 3 / 1 | `LATENT` |
| [🅛🅣🅧 LTXV Adain Latent](docs-cn/ports-02.md#node-18) | `LTXVAdainLatent` | 3 / 1 | `LATENT` |
| [🅛🅣🅧 LTXV Per Step Adain Patcher](docs-cn/ports-02.md#node-19) | `LTXVPerStepAdainPatcher` | 3 / 1 | `MODEL` |
| [🅛🅣🅧 LTXV Per Step Stat Norm Patcher](docs-cn/ports-02.md#node-20) | `LTXVPerStepStatNormPatcher` | 6 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Stat Norm Latent](docs-cn/ports-03.md#node-21) | `LTXVStatNormLatent` | 6 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Dilate Video Mask](docs-cn/ports-03.md#node-22) | `LTXVDilateVideoMask` | 2 / 2 | `MASK` |
| [🅛🅣🅧 LTXV Preprocess Masks](docs-cn/ports-03.md#node-23) | `LTXVPreprocessMasks` | 9 / 0 | `MASK` |
| [🅛🅣🅧 LTX Draw Sparse Tracks](docs-cn/ports-03.md#node-24) | `LTXVDrawTracks` | 3 / 0 | `IMAGE` |
| [🅛🅣🅧 LTX Sparse Track Editor](docs-cn/ports-03.md#node-25) | `LTXVSparseTrackEditor` | 4 / 0 | `STRING` |
| [🅛🅣🅧 LTX Laplacian Pyramid Blend](docs-cn/ports-03.md#node-26) | `LTXVLaplacianPyramidBlend` | 5 / 0 | `IMAGE` |
| [🅛🅣🅧 Gemma API Text Encode](docs-cn/ports-03.md#node-27) | `GemmaAPITextEncode` | 4 / 0 | `CONDITIONING` |
| [🅛🅣🅧 LTXV Add Guide Advanced](docs-cn/ports-03.md#node-28) | `LTXVAddGuideAdvanced` | 11 / 0 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Add Guide Advanced Attention](docs-cn/ports-03.md#node-29) | `LTXVAddGuideAdvancedAttention` | 12 / 1 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Img To Video Advanced](docs-cn/ports-03.md#node-30) | `LTXVImgToVideoAdvanced` | 13 / 0 | `CONDITIONING` · `LATENT` |
| [🅛🅣🅧 LTXV Img To Video Condition Only](docs-cn/ports-04.md#node-31) | `LTXVImgToVideoConditionOnly` | 4 / 1 | `LATENT` |
| [LTX Prepare Attn Injection](docs-cn/ports-04.md#node-32) | `LTXPrepareAttnInjections` | 6 / 1 | `LATENT` · `ATTN_INJ` |
| [🅛🅣🅧 LTXV Spatio Temporal Tiled VAE Decode](docs-cn/ports-04.md#node-33) | `LTXVSpatioTemporalTiledVAEDecode` | 9 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXV Tiled VAE Decode](docs-cn/ports-04.md#node-34) | `LTXVTiledVAEDecode` | 6 / 2 | `IMAGE` |
| [🅛🅣🅧 LTXV Add Latents](docs-cn/ports-04.md#node-35) | `LTXVAddLatents` | 2 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Dilate Latent](docs-cn/ports-04.md#node-36) | `LTXVDilateLatent` | 3 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Select Latents](docs-cn/ports-04.md#node-37) | `LTXVSelectLatents` | 3 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Set Video Latent Noise Masks](docs-cn/ports-04.md#node-38) | `LTXVSetVideoLatentNoiseMasks` | 2 / 0 | `LATENT` |
| [🅛🅣🅧 APG Guider](docs-cn/ports-04.md#node-39) | `APGGuider` | 7 / 0 | `GUIDER` |
| [🅛🅣🅧 Dynamic Conditioning](docs-cn/ports-04.md#node-40) | `DynamicConditioning` | 3 / 0 | `MODEL` |
| [🅛🅣🅧 Gemma 3 Model Loader](docs-cn/ports-05.md#node-41) | `LTXVGemmaCLIPModelLoader` | 3 / 0 | `CLIP` |
| [🅛🅣🅧 Gemma 3 Prompt Enhancer](docs-cn/ports-05.md#node-42) | `LTXVGemmaEnhancePrompt` | 5 / 2 | `STRING` |
| [🅛🅣🅧 Guider Parameters](docs-cn/ports-05.md#node-43) | `GuiderParameters` | 8 / 1 | `GUIDER_PARAMETERS` |
| [🅛🅣🅧 LTXQ8Patch](docs-cn/ports-05.md#node-44) | `LTXQ8Patch` | 6 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Apply STG](docs-cn/ports-05.md#node-45) | `LTXVApplySTG` | 2 / 0 | `MODEL` |
| [🅛🅣🅧 LTXV Load Conditioning](docs-cn/ports-05.md#node-46) | `LTXVLoadConditioning` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 LTXV Patcher VAE](docs-cn/ports-05.md#node-47) | `LTXVPatcherVAE` | 1 / 0 | `VAE` |
| [🅛🅣🅧 LTXV Prompt Enhancer](docs-cn/ports-05.md#node-48) | `LTXVPromptEnhancer` | 3 / 1 | `STRING` |
| [🅛🅣🅧 LTXV Prompt Enhancer Loader](docs-cn/ports-05.md#node-49) | `LTXVPromptEnhancerLoader` | 2 / 0 | `LTXV_PROMPT_ENHANCER` |
| [🅛🅣🅧 LTXV Save Conditioning](docs-cn/ports-05.md#node-50) | `LTXVSaveConditioning` | 3 / 0 | 执行终点 |
| [🅛🅣🅧 LTXVQ8Lora Model Loader](docs-cn/ports-06.md#node-51) | `LTXVQ8LoraModelLoader` | 3 / 0 | `MODEL` |
| [🅛🅣🅧 Multimodal Guider](docs-cn/ports-06.md#node-52) | `MultimodalGuider` | 5 / 0 | `GUIDER` |
| [🅛🅣🅧 Set VAE Decoder Noise](docs-cn/ports-06.md#node-53) | `Set VAE Decoder Noise` | 4 / 0 | `VAE` |
| [🅛🅣🅧 STG Advanced Presets](docs-cn/ports-06.md#node-54) | `STGAdvancedPresets` | 1 / 0 | `STG_ADVANCED_PRESET` |
| [🅛🅣🅧 STG Guider](docs-cn/ports-06.md#node-55) | `STGGuider` | 6 / 0 | `GUIDER` |
| [🅛🅣🅧 STG Guider Advanced](docs-cn/ports-06.md#node-56) | `STGGuiderAdvanced` | 10 / 5 | `GUIDER` |
| [🅛🅣🅧 STG Guider Node](docs-cn/ports-06.md#node-57) | `STGGuiderNode` | 6 / 0 | `GUIDER` |
| [Add LTX Latent Guide](docs-cn/ports-06.md#node-58) | `AddLatentGuide` | 5 / 0 | `MODEL` · `LATENT` |
| [LTX Attention Bank](docs-cn/ports-06.md#node-59) | `LTXAttentionBank` | 2 / 0 | `ATTN_BANK` |
| [LTX Attn Block Override](docs-cn/ports-06.md#node-60) | `LTXAttentioOverride` | 1 / 0 | `LTX_BLOCKS` |
| [LTX Feta Enhance](docs-cn/ports-07.md#node-61) | `LTXFetaEnhance` | 2 / 1 | `MODEL` |
| [LTX Flow Edit CFG Guider](docs-cn/ports-07.md#node-62) | `LTXFlowEditCFGGuider` | 7 / 0 | `GUIDER` |
| [LTX Flow Edit Sampler](docs-cn/ports-07.md#node-63) | `LTXFlowEditSampler` | 3 / 0 | `SAMPLER` |
| [LTX Forward Model Pred](docs-cn/ports-07.md#node-64) | `LTXForwardModelSamplingPred` | 1 / 0 | `MODEL` |
| [LTX Reverse Model Pred](docs-cn/ports-07.md#node-65) | `LTXReverseModelSamplingPred` | 1 / 0 | `MODEL` |
| [LTX Rf-Inv Forward Sampler](docs-cn/ports-07.md#node-66) | `LTXRFForwardODESampler` | 4 / 3 | `SAMPLER` |
| [LTX Rf-Inv Reverse Sampler](docs-cn/ports-07.md#node-67) | `LTXRFReverseODESampler` | 5 / 3 | `SAMPLER` |
| [Modify LTX Model](docs-cn/ports-07.md#node-68) | `ModifyLTXModel` | 1 / 0 | `MODEL` |
| [LTX Apply Perturbed Attention](docs-cn/ports-07.md#node-69) | `LTXPerturbedAttention` | 4 / 1 | `MODEL` |
| [LTX Attention Override](docs-cn/ports-07.md#node-70) | `LTXAttnOverride` | 1 / 0 | `ATTN_OVERRIDE` |
| [🅛🅣🅧 Get Tiling Sizes](docs-cn/ports-08.md#node-71) | `LTXVGetTilingSizes` | 6 / 1 | `INT` · `FLOAT` · `BOOLEAN` … |
| [🅛🅣🅧 Float To Int](docs-cn/ports-08.md#node-72) | `LTXFloatToInt` | 1 / 0 | `INT` |
| [🅛🅣🅧 LTXV Multi Prompt Provider](docs-cn/ports-08.md#node-73) | `LTXVMultiPromptProvider` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 Multi Prompt Provider](docs-cn/ports-08.md#node-74) | `MultiPromptProvider` | 2 / 0 | `CONDITIONING` |
| [🅛🅣🅧 LTXV Base Sampler](docs-cn/ports-08.md#node-75) | `LTXVBaseSampler` | 9 / 6 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV Extend Sampler](docs-cn/ports-08.md#node-76) | `LTXVExtendSampler` | 10 / 4 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV In Context Sampler](docs-cn/ports-08.md#node-77) | `LTXVInContextSampler` | 6 / 2 | `LATENT` · `CONDITIONING` |
| [🅛🅣🅧 LTXV Looping Sampler](docs-cn/ports-08.md#node-78) | `LTXVLoopingSampler` | 15 / 9 | `LATENT` |
| [🅛🅣🅧 LTXV Tiled Sampler](docs-cn/ports-08.md#node-79) | `LTXVTiledSampler` | 13 / 3 | `LATENT` |
| [🅛🅣🅧 Tiled Fusion Sampler](docs-cn/ports-08.md#node-80) | `LTXVTiledFusionSampler` | 14 / 2 | `LATENT` |
| [🅛🅣🅧 Image to CPU](docs-cn/ports-09.md#node-81) | `ImageToCPU` | 1 / 0 | `IMAGE` |
| [🅛🅣🅧 LTXV Normalizing Sampler](docs-cn/ports-09.md#node-82) | `LTXVNormalizingSampler` | 7 / 0 | `LATENT` |
| [🅛🅣🅧 LTXV Set Audio Video Mask By Time](docs-cn/ports-09.md#node-83) | `LTXVSetAudioVideoMaskByTime` | 14 / 1 | `CONDITIONING` · `LATENT` · `FLOAT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-ltxvideo-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`48` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `5` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
