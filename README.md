# LTX-Video

简体中文 · [English](README.en.md)

## 简介

为 LTX-Video 组织视频引导、动态条件和采样流程。

**主要功能**

- 可指定引导片段的起始帧和参考强度
- 分块编码支持调整块尺寸与重叠范围
- 支持按帧分段的流式编码

<a name="catalog"></a>

[查看全部 83 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>用参考视频引导新镜头</summary>

把参考片段编码为视频引导条件，接入采样流程生成新镜头。需要修改已有片段时，也可以使用定向编辑节点调整画面内容。

相关节点　[🅛🅣🅧 IC-LoRA Loader Model Only](docs-cn/ports-02.md#node-11) · [🅛🅣🅧 Add Video IC-LoRA Guide](docs-cn/ports-01.md#node-9)

![用参考视频引导新镜头](docs-cn/art/workflow.svg)

![🅛🅣🅧 IC-LoRA Loader Model Only 接线图](docs-cn/art/node-011.svg)

</details>

<details>
<summary>往返转换 HDR 色彩空间</summary>

将 `srgb_gamma` 图像转入 HDR 工作空间，再用 `acescct` 解码，曝光补偿为 `0`。

示例节点　[🅛🅣🅧 LTXVHDR Decode Postprocess](docs-cn/ports-01.md#node-6)

![往返转换 HDR 色彩空间](docs-cn/art/node-006.svg)

</details>

## ComfyUI 工作流

[往返转换 HDR 色彩空间 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/145-hdr-round-trip.json)

预览图尺寸应为 `96 × 64` 像素。

[用猫头鹰插图生成对话视频 · JSON](example_workflows/2.0/LTX-2_I2V_Distilled_wLora.json) · [用蒸馏版 LTX-2 从文本生成视频 · JSON](example_workflows/2.0/LTX-2_T2V_Distilled_wLora.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-ltxvideo-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `🅛🅣🅧 Add Video IC-LoRA Guide`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
