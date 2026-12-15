# LTX-Video · Node reference

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `LTXFetaEnhance` · Menu `ltxtricks`

![LTX Feta Enhance · wiring diagram](../docs-cn/art/node-061.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `feta_weight` | `FLOAT` | -100.0 to 100.0 |
| Optional | `attn_override` | `ATTN_OVERRIDE` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-62"></a>

### LTX Flow Edit CFG Guider

Workflow ID `LTXFlowEditCFGGuider` · Menu `ltxtricks`

![LTX Flow Edit CFG Guider · wiring diagram](../docs-cn/art/node-062.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `source_pos` | `CONDITIONING` | Conditioning |
| Required | `source_neg` | `CONDITIONING` | Conditioning |
| Required | `target_pos` | `CONDITIONING` | Conditioning |
| Required | `target_neg` | `CONDITIONING` | Conditioning |
| Required | `source_cfg` | `FLOAT` | Float |
| Required | `target_cfg` | `FLOAT` | Float |
| Output 1 | `GUIDER` | `GUIDER` | — |

<a name="node-63"></a>

### LTX Flow Edit Sampler

Workflow ID `LTXFlowEditSampler` · Menu `ltxtricks`

![LTX Flow Edit Sampler · wiring diagram](../docs-cn/art/node-063.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `skip_steps` | `INT` | Integer |
| Required | `refine_steps` | `INT` | Integer |
| Required | `seed` | `INT` | Integer |
| Output 1 | `SAMPLER` | `SAMPLER` | Sampler |

<a name="node-64"></a>

### LTX Forward Model Pred

Workflow ID `LTXForwardModelSamplingPred` · Menu `ltxtricks`

![LTX Forward Model Pred · wiring diagram](../docs-cn/art/node-064.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-65"></a>

### LTX Reverse Model Pred

Workflow ID `LTXReverseModelSamplingPred` · Menu `ltxtricks`

![LTX Reverse Model Pred · wiring diagram](../docs-cn/art/node-065.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-66"></a>

### LTX Rf-Inv Forward Sampler

Workflow ID `LTXRFForwardODESampler` · Menu `ltxtricks`

![LTX Rf-Inv Forward Sampler · wiring diagram](../docs-cn/art/node-066.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `gamma` | `FLOAT` | 0.0 to 100.0 |
| Required | `start_step` | `INT` | 0 to 1000 |
| Required | `end_step` | `INT` | 0 to 1000 |
| Required | `gamma_trend` | `COMBO` | Dropdown |
| Optional | `seed` | `INT` | Integer |
| Optional | `attn_bank` | `ATTN_BANK` | — |
| Optional | `order` | `COMBO` | Dropdown |
| Output 1 | `SAMPLER` | `SAMPLER` | Sampler |

<a name="node-67"></a>

### LTX Rf-Inv Reverse Sampler

Workflow ID `LTXRFReverseODESampler` · Menu `ltxtricks`

![LTX Rf-Inv Reverse Sampler · wiring diagram](../docs-cn/art/node-067.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `eta` | `FLOAT` | 0.0 to 100.0 |
| Required | `start_step` | `INT` | 0 to 1000 |
| Required | `end_step` | `INT` | 0 to 1000 |
| Optional | `eta_trend` | `COMBO` | Dropdown |
| Optional | `attn_inj` | `ATTN_INJ` | — |
| Optional | `order` | `COMBO` | Dropdown |
| Output 1 | `SAMPLER` | `SAMPLER` | Sampler |

<a name="node-68"></a>

### Modify LTX Model

Workflow ID `ModifyLTXModel` · Menu `ltxtricks`

![Modify LTX Model · wiring diagram](../docs-cn/art/node-068.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-69"></a>

### LTX Apply Perturbed Attention

Workflow ID `LTXPerturbedAttention` · Menu `ltxtricks/attn`

![LTX Apply Perturbed Attention · wiring diagram](../docs-cn/art/node-069.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `rescale` | `FLOAT` | 0.0 to 100.0 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Optional | `attn_override` | `ATTN_OVERRIDE` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-70"></a>

### LTX Attention Override

Workflow ID `LTXAttnOverride` · Menu `ltxtricks/attn`

![LTX Attention Override · wiring diagram](../docs-cn/art/node-070.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `layers` | `STRING` | Text |
| Output 1 | `ATTN_OVERRIDE` | `ATTN_OVERRIDE` | — |

[Node index](nodes.md) · [Previous](ports-06.md) · [Next](ports-08.md)
