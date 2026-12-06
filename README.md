<div align="center">

# FENIX-AD
### Explainable MRI–FDG-PET Fusion for Alzheimer's Disease Spectrum Classification

**Structural anatomy × cerebral metabolism × interpretable deep learning**

![Research status](https://img.shields.io/badge/Status-Research%20manuscript-176d86)
![Task](https://img.shields.io/badge/Task-CN%20%7C%20MCI%20%7C%20AD-546b91)
![Code](https://img.shields.io/badge/Implementation-Available%20on%20request-e29343)

Muhammad Zubair · Muzammil Hussain · Saeed Iqbal · Tahir Mahmood · Malika Bendechache

[Architecture](#architecture) · [Study design](#study-design) · [Findings](#key-findings) · [Explainability](#anatomical-explainability) · [Code access](#code-availability)

</div>

| **962 participants** | **2 independent cohorts** | **3 diagnostic classes** | **5 training seeds** |
|:---:|:---:|:---:|:---:|
| 656 ADNI + 306 J-ADNI | Development + external evaluation | CN / MCI / AD | Controlled experiments |

## Why FENIX-AD?

Structural MRI characterizes anatomical changes, while FDG-PET captures cerebral glucose metabolism. Combining them is not simply a matter of stacking images: the model must learn how the modalities complement each other, how their contributions vary across participants, and whether the resulting predictions remain interpretable and generalizable.

FENIX-AD investigates these questions within a single computational neuroimaging framework. Its contribution lies in the integration and controlled assessment of adaptive fusion, complementary prediction mechanisms, anatomical attribution and independent external evaluation—not in claiming to be the first MRI–PET attention model.

## Architecture

<p align="center"><img src="figures/architecture.png" alt="Original FENIX-AD architecture, manuscript Figure 2" width="100%"></p>

*Figure 2 from the manuscript: separate 3D encoders, adaptive weighting, bidirectional attention, fused representation, complementary ConvNeXt and ViT prediction heads, optimized ensemble and anatomical interpretation.*

| Component | Function |
|---|---|
| Paired MRI and FDG-PET | Spatially aligned 128 × 128 × 128 volumes at 1.5 mm isotropic resolution |
| Independent 3D encoders | Learn modality-specific representations; 32 → 64 → 128 → 256 channels |
| Subject-adaptive weighting | Learn participant-specific relative modality weights |
| Bidirectional cross-attention | Exchange structural and metabolic information over 512 spatial tokens per modality |
| Hybrid mid-level fusion | Combine weighted and cross-attended representations |
| ConvNeXt + Vision Transformer | Complementary local and global prediction mechanisms |
| Validation-optimized ensemble | Aggregate logits using a coefficient chosen only on ADNI validation data |
| AAL3-guided grouped Shapley attribution | Examine region- and modality-specific contributions to the final ensemble |

The ensemble logits are computed as **z = π z(ViT) + (1 − π) z(ConvNeXt)**, followed by softmax. The reported mean validation-selected Transformer coefficient is 0.40.

[Detailed methodology](docs/methodology.md)

## Study design

<p align="center"><img src="figures/study_design.png" alt="Original study design and cohort selection" width="82%"></p>

| Partition | N | CN | MCI | AD |
|---|---:|---:|---:|---:|
| ADNI training | 459 | 138 | 186 | 135 |
| ADNI validation | 99 | 30 | 40 | 29 |
| ADNI held-out test | 98 | 29 | 40 | 29 |
| J-ADNI independent external test | 306 | 104 | 124 | 78 |

J-ADNI was reserved for independent evaluation of the locked model, with no retraining, tuning or recalibration. CN = cognitively normal; MCI = mild cognitive impairment; AD = Alzheimer's disease. The task is cross-sectional classification, not longitudinal conversion prediction.

## Key findings

![Internal and external performance](figures/performance.png)

| Metric | ADNI held-out | J-ADNI external | Change |
|---|---:|---:|---:|
| Accuracy | **0.796** | **0.719** | −0.077 |
| Balanced accuracy | 0.805 | 0.718 | −0.087 |
| Macro-F1 | 0.802 | 0.722 | −0.080 |
| Macro-AUROC | **0.891** | **0.838** | −0.053 |

**Independent validation matters.** The model retains discrimination on J-ADNI, but the lower scores indicate partial transportability rather than equivalence across cohorts. The reported confidence intervals for the cross-cohort differences include zero; these numerical reductions should not be interpreted as statistically established declines.

### Where does the gain come from?

![Ablation summary](figures/ablation_summary.png)

| Comparison (FENIX-AD minus baseline) | Macro-F1 gain | 95% CI | Holm-adjusted p |
|---|---:|---|---:|
| MRI only | +0.104 | [0.038, 0.171] | 0.012 |
| FDG-PET only | +0.075 | [0.018, 0.132] | 0.042 |
| Simple feature fusion | +0.054 | [−0.011, 0.118] | 0.158 |
| Uniform ensemble | +0.012 | [−0.023, 0.047] | 0.440 |

The gains over unimodal baselines reach the reported adjusted significance threshold of 0.05; gains over simple fusion and uniform aggregation are numerical, not statistically significant.

### The intermediate diagnostic category remains challenging

| Actual \ Predicted | CN | MCI | AD |
|---|---:|---:|---:|
| CN | **24** | 5 | 0 |
| MCI | 5 | **29** | 6 |
| AD | 0 | 4 | **25** |

The manuscript's consensus confusion matrix shows the greatest overlap around MCI. CN versus AD is the most separable secondary pairwise task (AUROC 0.969). See [reported results and interpretation](docs/results.md).

## Anatomical explainability

FENIX-AD uses AAL3 anatomical groups as attribution units, separately for MRI and FDG-PET, and explains target-class ensemble logits. Signed attributions, regional rankings, perturbation analysis and across-seed/cross-cohort consistency are part of the proposed evaluation strategy.

![Illustrative regional importance profiles](figures/regional_profiles.png)

*Manuscript Figure 4. The manuscript explicitly describes the displayed regional numerical patterns as illustrations of the planned reporting format, not observed disease-related effects. They are presented here as methodological illustrations, not validated biomarkers.*

[Explainability approach and interpretation caveats](docs/explainability.md)

## Significance and research positioning

| Research challenge | FENIX-AD design response |
|---|---|
| Predefined regional representations | Learned volumetric structural and metabolic features |
| Heterogeneous modality contributions | Subject-adaptive weighting |
| Modeling inter-modality relationships | Bidirectional cross-attention alongside adaptive fusion |
| Attribution of performance gains | Unimodal, fusion, attention, backbone and ensemble ablations |
| Anatomical interpretation | Grouped attribution of the final ensemble rather than a single head |
| Generalization beyond development data | Independent J-ADNI evaluation |

The manuscript contextualizes its contribution against recent radiomics, cross-modal gating and quantitative explainability research. These are differences in methodological scope, not head-to-head superiority claims. [Research gap summary](docs/research_gap.md).

## Code availability

**The source code and implementation details supporting this study may be obtained from the corresponding author, Dr. Muhammad Zubair, upon reasonable request, subject to appropriate academic and research use.**

Contact: [muhammad.zubair@universityofgalway.ie](mailto:muhammad.zubair@universityofgalway.ie?subject=FENIX-AD%20code%20request) — School of Computer Science, University of Galway, Ireland.

Please describe your affiliation, research purpose and requested implementation components. This repository is a research documentation companion, not a public release of training scripts, model weights or patient-level data. [Request guidance](docs/code_access.md).

## Data availability and responsible use

ADNI and J-ADNI data are governed by their respective data-use agreements and must be obtained through authorized access channels. No participant-level data are redistributed here. The study is retrospective and research-oriented; it requires paired images and further external and prospective validation before clinical deployment. Attributions do not establish causal mechanisms or validated biomarkers.

## Repository contents

- [Methodology](docs/methodology.md) — preprocessing, architecture and training design
- [Results](docs/results.md) — reported aggregate findings and statistical interpretation
- [Research gap](docs/research_gap.md) — methodological positioning
- [Explainability](docs/explainability.md) — regional attribution and limitations
- [Aggregate results files](results/) — CSV summaries transcribed from the manuscript
- [Figures](figures/) — manuscript diagrams and derived performance charts
- [Citation information](CITATION.cff) — manuscript citation (publication details pending)

## Authors and acknowledgements

Muhammad Zubair (corresponding author), Muzammil Hussain, Saeed Iqbal, Tahir Mahmood, and Malika Bendechache. Affiliations: University of Galway and ADAPT Research Centre (Ireland), University of Tabuk (Saudi Arabia), Shenzhen University (China), and Dongguk University (South Korea).

The manuscript acknowledges Taighde Éireann – Research Ireland under GOIPD/2025/1159, 13/RC/2106/P 2 (ADAPT Centre), and 13/RC/2094/P 2 (Lero Centre), and the ADNI/J-ADNI research communities.

## Citation

Zubair, M., Hussain, M., Iqbal, S., Mahmood, T., & Bendechache, M. (2026). *FENIX-AD: Explainable Mid-Level MRI–FDG-PET Fusion with CNN-Transformer Ensemble Learning for Alzheimer’s Disease Spectrum Classification*. Research manuscript. Publication details pending.

All numerical results are reported manuscript values, not independently reproduced by this repository. No open-source license is implied by the availability of these documentation files.
