# LTX-Video

[简体中文](README.md) · English

## About

Use a reference clip to guide LTX-Video with IC-LoRA, vary conditioning over time, or edit an existing sequence with FlowEdit.

**Features**

- Set the guide's starting frame and strength
- Tune tile size and overlap for tiled encoding
- Stream encoding in configurable groups of frames

<a name="catalog"></a>

[Browse all 83 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Guide a new shot with a reference clip</summary>

1. Prepare a reference clip.
2. Load the video guidance weights.
3. Add the reference to video conditioning.
4. Sample a new clip.

Nodes · [🅛🅣🅧 IC-LoRA Loader Model Only](docs-en/ports-02.md#node-11) · [🅛🅣🅧 Add Video IC-LoRA Guide](docs-en/ports-01.md#node-9)

![Guide a new shot with a reference clip (Chinese diagram)](docs-cn/art/workflow.svg)

![🅛🅣🅧 IC-LoRA Loader Model Only wiring diagram](docs-cn/art/node-011.svg)

</details>

<details>
<summary>Round-trip HDR color</summary>

A `srgb_gamma` image enters the HDR working space and returns through `acescct` decoding with exposure set to `0`.

Example node · [🅛🅣🅧 LTXVHDR Decode Postprocess](docs-en/ports-01.md#node-6)

![Round-trip HDR color](docs-cn/art/node-006.svg)

</details>

## ComfyUI workflow

[Round-trip HDR color · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/145-hdr-round-trip.json)

The preview should measure `96 × 64` pixels.

[Animate a conversation from an owl illustration · JSON](example_workflows/2.0/LTX-2_I2V_Distilled_wLora.json) · [Generate video from text with distilled LTX-2 · JSON](example_workflows/2.0/LTX-2_T2V_Distilled_wLora.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-ltxvideo-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `🅛🅣🅧 Add Video IC-LoRA Guide`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
