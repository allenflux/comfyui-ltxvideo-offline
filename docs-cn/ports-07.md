# LTX-Video · 接线图册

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

![LTX Feta Enhance · 接线图](art/node-061.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `feta_weight` | `FLOAT` | -100.0 ～ 100.0 |
| 可选 | `attn_override` | `ATTN_OVERRIDE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-62"></a>

### LTX Flow Edit CFG Guider

工作流标识 `LTXFlowEditCFGGuider`　·　菜单 `ltxtricks`

![LTX Flow Edit CFG Guider · 接线图](art/node-062.svg)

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

![LTX Flow Edit Sampler · 接线图](art/node-063.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `skip_steps` | `INT` | 整数 |
| 必填 | `refine_steps` | `INT` | 整数 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `SAMPLER` | `SAMPLER` | 采样器 |

<a name="node-64"></a>

### LTX Forward Model Pred

工作流标识 `LTXForwardModelSamplingPred`　·　菜单 `ltxtricks`

![LTX Forward Model Pred · 接线图](art/node-064.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-65"></a>

### LTX Reverse Model Pred

工作流标识 `LTXReverseModelSamplingPred`　·　菜单 `ltxtricks`

![LTX Reverse Model Pred · 接线图](art/node-065.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-66"></a>

### LTX Rf-Inv Forward Sampler

工作流标识 `LTXRFForwardODESampler`　·　菜单 `ltxtricks`

![LTX Rf-Inv Forward Sampler · 接线图](art/node-066.svg)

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

![LTX Rf-Inv Reverse Sampler · 接线图](art/node-067.svg)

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

![Modify LTX Model · 接线图](art/node-068.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-69"></a>

### LTX Apply Perturbed Attention

工作流标识 `LTXPerturbedAttention`　·　菜单 `ltxtricks/attn`

![LTX Apply Perturbed Attention · 接线图](art/node-069.svg)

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

![LTX Attention Override · 接线图](art/node-070.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `layers` | `STRING` | 文本 |
| 输出 1 | `ATTN_OVERRIDE` | `ATTN_OVERRIDE` | — |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)　·　[下一页](ports-08.md)
