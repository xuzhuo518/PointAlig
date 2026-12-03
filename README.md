# PointAlign | Supplementary Experiments

**Point-wise Alignment with Language Guidance for Open-Vocabulary 3D Understanding**

Additional experimental results from the extended manuscript, focusing on CPLC effectiveness, training stability and backbone-controlled comparisons.

## 1. CPLC effectiveness

| ScanNet f-mIoU ↑ | Early-stop time ↓ | Four-seed standard deviation ↓ |
| :---: | :---: | :---: |
| **73.4%** | **9.5 h** | **0.25 pp** |
| +0.8 pp vs. random | −20.8% vs. random | −37.5% vs. random |

**Frozen Sonata · ScanNet · four random seeds**

| Alignment | Description selection | f-mIoU (%) ↑ | Std. (pp) ↓ | Time (h) ↓ |
| :--- | :--- | ---: | ---: | ---: |
| Entity-level | Average | 63.2 | 0.30 | 9.5 |
| Point-level | Average | 70.7 | 0.29 | 11.0 |
| Point-level | Random | 72.6 | 0.40 | 12.0 |
| **Point-level (CPLC)** | **Curriculum** | **73.4** | **0.25** | **9.5** |

*Within each backbone group, training data and text encoder are shared. Time is reported at early stopping; the stopping rule is not specified in the extended manuscript.* [CSV](tables/controlled_alignment.csv)

> **Protocol note:** These results are from the extended manuscript's staged, entity-wise curriculum. Equivalence to the submitted 10-epoch warm-up and cosine description-pool schedule has not been verified.

## 2. Training dynamics and seed variability

![Validation f-mIoU, alignment loss, gradient norm and final four-seed performance](figures/training_dynamics.png)

*Original diagnostic figure (100 epochs). The entity-level reference is the MPEC-style single-positive baseline (66.8 ± 0.33), not the 63.2 row in Section 1. Raw logs are not included.* [PDF](figures/training_dynamics.pdf)

## 3. Backbone-controlled alignment

**Single-positive supervision · ScanNet f-mIoU (%)**

| Backbone | Entity-level | Point-level | Gain (pp) | Std. (entity / point) | Time (h, entity / point) |
| :--- | ---: | ---: | ---: | :---: | :---: |
| MPEC-style (from scratch) | 66.8 | 67.0 | +0.2 | 0.33 / 0.38 | 18.5 / 20.0 |
| Frozen Sonata | 62.6 | **69.8** | **+7.2** | 0.31 / 0.32 | 9.0 / 10.5 |

[Full controlled-alignment CSV](tables/controlled_alignment.csv)

## 4. Curriculum sensitivity

**Staged curriculum · ScanNet · four seeds**

| Transition points | f-mIoU (%) ↑ | Std. (pp) ↓ | Time (h) ↓ |
| :---: | ---: | ---: | ---: |
| (0.2, 0.7) | 73.0 | 0.29 | 10.0 |
| **(0.4, 0.8)** | **73.4** | **0.25** | **9.5** |
| (0.6, 0.9) | 71.5 | 0.25 | 9.5 |

[CSV](tables/curriculum_sensitivity.csv)

## 5. Representation analysis

### Point-feature clustering

![Frozen Sonata, PointAlign and EntityAlign feature clustering](figures/alignment_clusters.png)

[PDF](figures/alignment_clusters.pdf)

### t-SNE visualization

![Entity-level single-positive versus point-level multi-positive curriculum alignment](figures/tsne.png)

| Cluster purity (%) | Entity-level | Point-level + curriculum |
| :--- | ---: | ---: |
| Table | 51.9 | **57.1** |
| Chair | 58.3 | **77.8** |

*Multiple factors differ; this is not an isolated curriculum ablation.*

## 6. Additional results

<details>
<summary><b>Component ablation (submitted Table 4(a)) and baseline configuration</b></summary>

| Sonata | CPLC | MFAD+ACM | f-mIoU (%) ↑ |
| :---: | :---: | :---: | ---: |
| — | — | — | 56.3 |
| ✓ | — | — | 63.9 |
| — | ✓ | — | 57.1 |
| ✓ | ✓ | — | 72.9 |
| — | — | ✓ | 56.8 |
| ✓ | — | ✓ | 64.1 |
| — | ✓ | ✓ | 60.1 |
| ✓ | ✓ | ✓ | **73.4** |

**56.3 baseline:** MPEC-style encoder trained from scratch; final SpConv32 decoder features → MLP → text embedding space; single-positive entity-level alignment without multi-scale fusion. Distinct from the 66.8 controlled-alignment baseline; full configuration differences are not established in the supplied manuscript.

[CSV](tables/component_ablation.csv)

</details>

<details>
<summary><b>Data efficiency and computational resources</b></summary>

Overall PointAlign results, not isolated CPLC effects.

| Dataset (f-mIoU, %) | 1% | 5% | 10% | 20% | Full |
| :--- | ---: | ---: | ---: | ---: | ---: |
| ScanNet | 50.2 | 67.2 | 69.6 | 70.1 | 73.4 |
| ScanNet200 | 5.2 | 7.0 | 9.8 | 10.2 | 11.6 |

[CSV](tables/data_efficiency.csv)

| Method | f-mIoU (%) | f-mAcc (%) | Multi-view inference | Early-stop time (h) | Extra storage (GB) | Latency (s/scene) |
| --- | --- | --- | --- | --- | --- | --- |
| MaskCLIP | 23.1 | 40.9 | Yes | -- | -- | 1.7 |
| OpenScene-2D | 58.0 | 68.5 | Yes | -- | -- | 106.1 |
| OpenScene-3D (SPUNet16) | 57.2 | 69.9 | No | 24.7 | 117.3 | 0.08 |
| OpenScene-3D (SPUNet32) | 57.8 | 70.3 | No | 25.3 | 117.3 | 0.1 |
| PLA (SPUNet16) | 17.7 | 33.5 | No | 11.5 | 1.1 | 0.08 |
| PLA (SPUNet32) | 19.1 | 41.5 | No | 12.0 | 1.1 | 0.1 |
| RegionPLC (SPUNet16) | 56.9 | 75.6 | No | 12.5 | 5.5 | 0.08 |
| RegionPLC (SPUNet32) | 59.6 | 77.5 | No | 13.0 | 5.5 | 0.1 |
| RegionPLC + OpenScene-3D (SPUNet16) | 60.1 | 74.4 | No | 25.9 | 122.8 | 0.08 |
| RegionPLC + OpenScene-3D (SPUNet32) | 63.6 | 80.3 | No | 26.4 | 122.8 | 0.1 |
| PointAlign (SpConv32-Decoder) | 73.4 | 87.2 | No | 9.5 | 1.8 | 0.1 |

[CSV: resource comparison](tables/resource_comparison.csv)

</details>

<details>
<summary><b>Qualitative category and compositional queries</b></summary>

![Point-text similarity maps](figures/open_vocabulary_queries.png)

Red denotes higher similarity. Left: input scene. [PDF](figures/open_vocabulary_queries.pdf)

</details>

<details>
<summary><b>Source mapping and reproducibility notes</b></summary>

All numerical results and figures are from the extended manuscript, except the submitted component-ablation table and the author's baseline clarification. No new experimental runs are claimed. Training code and raw logs are not included.

| Repository item | Extended manuscript label |
|---|---|
| Controlled alignment | `tab:controlled_curriculum` |
| Curriculum sensitivity | `tab:cplc_sensitivity` |
| Component ablation | `tab:Component analysis on ScanNet.` |
| Training dynamics | `fig:curriculum` |
| Point-feature clustering | `fig:alignment_clusters` |
| t-SNE | `fig:tsne` |
| Compositional queries | `fig:open_vocabulary_qa` |
| Data efficiency | `tab:Data Efficiency.` |
| Resource comparison | `tab:method_comparison` |

</details>
