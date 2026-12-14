# ComfyUI-LTXVideo · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [LTX Feta Enhance](#node-61) | `LTXFetaEnhance` | 2 / 1 | `MODEL` |
| [LTX Flow Edit CFG Guider](#node-62) | `LTXFlowEditCFGGuider` | 7 / 0 | `GUIDER` |
| [LTX Flow Edit Sampler](#node-63) | `LTXFlowEditSampler` | 3 / 0 | `SAMPLER` |
| [LTX Forward Model Pred](#node-64) | `LTXForwardModelSamplingPred` | 1 / 0 | `MODEL` |
| [LTX Reverse Model Pred](#node-65) | `LTXReverseModelSamplingPred` | 1 / 0 | `MODEL` |
| [LTX Rf-Inv Forward Sampler](#node-66) | `LTXRFForwardODESampler` | 4 / 3 | `SAMPLER` |
| [LTX Rf-Inv Reverse Sampler](#node-67) | `LTXRFReverseODESampler` | 5 / 3 | `SAMPLER` |
| [Modify LTX Model](#node-68) | `ModifyLTXModel` | 1 / 0 | `MODEL` |
| [LTX Apply Perturbed Attention](#node-69) | `LTXPerturbedAttention` | 4 / 1 | `MODEL` |
| [LTX Attention Override](#node-70) | `LTXAttnOverride` | 1 / 0 | `ATTN_OVERRIDE` |

<a name="node-61"></a>

### LTX Feta Enhance

工作流标识 `LTXFetaEnhance`　·　菜单 `ltxtricks`

```mermaid
flowchart LR
    N["LTX Feta Enhance"]
    A["model · MODEL<br/>feta_weight · FLOAT"] -->|必填| N
    B["attn_override · ATTN_OVERRIDE"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `feta_weight` | `FLOAT` | -100.0 ～ 100.0 |
| 可选 | `attn_override` | `ATTN_OVERRIDE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-62"></a>

### LTX Flow Edit CFG Guider

工作流标识 `LTXFlowEditCFGGuider`　·　菜单 `ltxtricks`

```mermaid
flowchart LR
    N["LTX Flow Edit CFG Guider"]
    A["model · MODEL<br/>source_pos · CONDITIONING<br/>source_neg · CONDITIONING<br/>target_pos · CONDITIONING<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["GUIDER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `source_pos` | `CONDITIONING` | 条件数据 |
| 必填 | `source_neg` | `CONDITIONING` | 条件数据 |
| 必填 | `target_pos` | `CONDITIONING` | 条件数据 |
| 必填 | `target_neg` | `CONDITIONING` | 条件数据 |
| 必填 | `source_cfg` | `FLOAT` | 浮点数 |
| 必填 | `target_cfg` | `FLOAT` | 浮点数 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

<a name="node-63"></a>

### LTX Flow Edit Sampler

工作流标识 `LTXFlowEditSampler`　·　菜单 `ltxtricks`

```mermaid
flowchart LR
    N["LTX Flow Edit Sampler"]
    A["skip_steps · INT<br/>refine_steps · INT<br/>seed · INT"] -->|必填| N
    N -->|输出| Z["SAMPLER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `skip_steps` | `INT` | 整数 |
| 必填 | `refine_steps` | `INT` | 整数 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `SAMPLER` | `SAMPLER` | 采样器 |

<a name="node-64"></a>

### LTX Forward Model Pred

工作流标识 `LTXForwardModelSamplingPred`　·　菜单 `ltxtricks`

```mermaid
flowchart LR
    N["LTX Forward Model Pred"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-65"></a>

### LTX Reverse Model Pred

工作流标识 `LTXReverseModelSamplingPred`　·　菜单 `ltxtricks`

```mermaid
flowchart LR
    N["LTX Reverse Model Pred"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-66"></a>

### LTX Rf-Inv Forward Sampler

工作流标识 `LTXRFForwardODESampler`　·　菜单 `ltxtricks`

```mermaid
flowchart LR
    N["LTX Rf-Inv Forward Sampler"]
    A["gamma · FLOAT<br/>start_step · INT<br/>end_step · INT<br/>gamma_trend · COMBO"] -->|必填| N
    B["seed · INT<br/>attn_bank · ATTN_BANK<br/>order · COMBO"] -->|可选| N
    N -->|输出| Z["SAMPLER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `gamma` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `start_step` | `INT` | 0 ～ 1000 |
| 必填 | `end_step` | `INT` | 0 ～ 1000 |
| 必填 | `gamma_trend` | `COMBO` | 下拉选项 |
| 可选 | `seed` | `INT` | 整数 |
| 可选 | `attn_bank` | `ATTN_BANK` | — |
| 可选 | `order` | `COMBO` | 下拉选项 |
| 输出 1 | `SAMPLER` | `SAMPLER` | 采样器 |

<a name="node-67"></a>

### LTX Rf-Inv Reverse Sampler

工作流标识 `LTXRFReverseODESampler`　·　菜单 `ltxtricks`

```mermaid
flowchart LR
    N["LTX Rf-Inv Reverse Sampler"]
    A["model · MODEL<br/>latent_image · LATENT<br/>eta · FLOAT<br/>start_step · INT<br/>另有 1 项"] -->|必填| N
    B["eta_trend · COMBO<br/>attn_inj · ATTN_INJ<br/>order · COMBO"] -->|可选| N
    N -->|输出| Z["SAMPLER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `eta` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `start_step` | `INT` | 0 ～ 1000 |
| 必填 | `end_step` | `INT` | 0 ～ 1000 |
| 可选 | `eta_trend` | `COMBO` | 下拉选项 |
| 可选 | `attn_inj` | `ATTN_INJ` | — |
| 可选 | `order` | `COMBO` | 下拉选项 |
| 输出 1 | `SAMPLER` | `SAMPLER` | 采样器 |

<a name="node-68"></a>

### Modify LTX Model

工作流标识 `ModifyLTXModel`　·　菜单 `ltxtricks`

```mermaid
flowchart LR
    N["Modify LTX Model"]
    A["model · MODEL"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-69"></a>

### LTX Apply Perturbed Attention

工作流标识 `LTXPerturbedAttention`　·　菜单 `ltxtricks/attn`

```mermaid
flowchart LR
    N["LTX Apply Perturbed Attention"]
    A["model · MODEL<br/>scale · FLOAT<br/>rescale · FLOAT<br/>cfg · FLOAT"] -->|必填| N
    B["attn_override · ATTN_OVERRIDE"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `rescale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 可选 | `attn_override` | `ATTN_OVERRIDE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-70"></a>

### LTX Attention Override

工作流标识 `LTXAttnOverride`　·　菜单 `ltxtricks/attn`

```mermaid
flowchart LR
    N["LTX Attention Override"]
    A["layers · STRING"] -->|必填| N
    N -->|输出| Z["ATTN_OVERRIDE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `layers` | `STRING` | 文本 |
| 输出 1 | `ATTN_OVERRIDE` | `ATTN_OVERRIDE` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)
