# PointAlign — CPLC experimental analysis

**Curriculum-Guided Point-Language Contrastive Learning (CPLC)**

This repository presents tables and original figures from the extended PointAlign manuscript, organized for convenient inspection. The numerical values below are transcribed from the manuscript, not newly computed results. Original vector PDFs and PNG previews are supplied where available. Raw logs and training code are not included.

> **Protocol note:** The extended manuscript describes a staged, entity-wise candidate-selection curriculum (top half → all → bottom half, with default transitions at 0.4 and 0.8). The ICASSP 2027 submission describes a cosine schedule over semantic description pools after a 10-epoch warm-up. The extended-manuscript results below must not be interpreted as a verified matched comparison of the submitted cosine schedule without checking the experimental runs and their configurations. No equivalence between these schedules is asserted here.

## 1. Controlled alignment and curriculum analysis

ScanNet foreground mIoU (f-mIoU, %). The extended manuscript states that rows within each backbone group share training data and text encoder. Std. is the standard deviation over four random seeds. Time denotes early-stop training time, as reported in the manuscript; the stopping rule is not specified in the supplied source.

### (a) Single-positive baseline settings

| Setting | Pretrained | Early-stop time (h) | Point-level alignment | Multi-positive | Curriculum | f-mIoU (%) | Std (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Instance-level MPEC-style | No | 18.5 | No | No | No | 66.8 | 0.33 |
| Point-level MPEC-style | No | 20.0 | Yes | No | No | 67.0 | 0.38 |
| Instance-level Sonata-base | Yes | 9.0 | No | No | No | 62.6 | 0.31 |
| Point-level Sonata-base | Yes | 10.5 | Yes | No | No | 69.8 | 0.32 |

### (b) Frozen Sonata, multi-positive candidate settings

| Setting | Pretrained | Early-stop time (h) | Point-level alignment | Multi-positive | Curriculum | f-mIoU (%) | Std (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Instance-level, avg | Yes | 9.5 | No | Yes | No | 63.2 | 0.3 |
| Point-level, avg | Yes | 11.0 | Yes | Yes | No | 70.7 | 0.29 |
| Point-level, random | Yes | 12.0 | Yes | Yes | No | 72.6 | 0.4 |
| CPLC (ours) | Yes | 9.5 | Yes | Yes | Yes | 73.4 | 0.25 |

[CSV: controlled alignment](tables/controlled_alignment.csv)

The reported staged curriculum improves over random positive selection by 0.8 percentage points and reduces reported early-stop time from 12.0 to 9.5 h (20.8%). The reported seed standard deviation decreases from 0.40 to 0.25 percentage points. These comparisons refer to the extended-manuscript results, subject to the protocol note above.

## 2. Training dynamics

![Original training-dynamics figure](figures/training_dynamics.png)

The four panels report validation performance, alignment loss, gradient norm, and final performance with seed variance. The manuscript describes the curves as diagnostic runs continued to a 100-epoch budget for visualization. The figure's entity-level reference (66.8 ± 0.33, 18.5 h) is the single-positive MPEC-style setting, not the frozen-Sonata multi-positive averaging row (63.2). The original plot is provided as supplied; raw logs were not included in the manuscript archive.

[Original PDF](figures/training_dynamics.pdf)

## 3. Curriculum transition-point sensitivity (staged schedule)

ScanNet; mean and standard deviation over four seeds; all other settings fixed according to the extended manuscript.

| Transition points | f-mIoU (%) | Std (pp) | Early-stop time (h) |
| --- | --- | --- | --- |
| (0.2, 0.7) | 73.0 | 0.29 | 10.0 |
| (0.4, 0.8) | 73.4 | 0.25 | 9.5 |
| (0.6, 0.9) | 71.5 | 0.25 | 9.5 |

[CSV: sensitivity](tables/curriculum_sensitivity.csv)

## 4. Component ablation

| Sonata | CPLC | MFAD+ACM | f-mIoU (%) |
| --- | --- | --- | --- |
| No | No | No | 56.3 |
| Yes | No | No | 63.9 |
| No | Yes | No | 57.1 |
| Yes | Yes | No | 72.9 |
| No | No | Yes | 56.8 |
| Yes | No | Yes | 64.1 |
| No | Yes | Yes | 60.1 |
| Yes | Yes | Yes | 73.4 |

[CSV: component ablation](tables/component_ablation.csv)

The 56.3 baseline is described by the authors as an MPEC-style encoder trained from scratch, using only final SpConv32 decoder features projected through an MLP, with single-positive entity-level alignment. This component-ablation baseline is distinct from the 66.8 single-positive baseline in the controlled alignment table; the supplied manuscript does not establish all differences between those configurations.

## 5. Qualitative representation analysis

### Point-feature clustering

![Qualitative comparison of point-feature clustering](figures/alignment_clusters.png)

Comparison of frozen Sonata, PointAlign with point-level alignment, and EntityAlign with instance-level alignment, as described in the extended manuscript.

[Original PDF](figures/alignment_clusters.pdf)

### t-SNE feature visualization

![Original t-SNE visualization](figures/tsne.png)

The manuscript compares instance-level single-positive alignment (left) with point-level multi-positive curriculum alignment (right). The reported cluster purity for table increases from 51.9% to 57.1%, and chair from 58.3% to 77.8%. This comparison changes multiple factors and is not an isolated curriculum ablation.

### Qualitative category and compositional queries

![Point-text similarity maps](figures/open_vocabulary_queries.png)

Original query-conditioned point–text similarity visualization. Red denotes higher similarity. The leftmost panel shows the input scene; no separate ground-truth panel is identified here.

[Original PDF](figures/open_vocabulary_queries.pdf)

## 6. Supporting method-level efficiency results

These are overall PointAlign results from the extended manuscript, not isolated measurements of the curriculum contribution.

### Data efficiency (f-mIoU, %)

| Dataset | 1% | 5% | 10% | 20% | Full |
| --- | --- | --- | --- | --- | --- |
| ScanNet | 50.2 | 67.2 | 69.6 | 70.1 | 73.4 |
| ScanNet200 | 5.2 | 7.0 | 9.8 | 10.2 | 11.6 |

[CSV: data efficiency](tables/data_efficiency.csv)

### Efficiency and resource comparison on ScanNet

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

## Source mapping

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

