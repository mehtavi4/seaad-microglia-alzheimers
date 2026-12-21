# Microglial states along Alzheimer's disease progression

An analysis of public single-nucleus RNA-seq data from the **Seattle Alzheimer's Disease Brain Cell Atlas (SEA-AD)**, asking how the mix of microglial states changes as Alzheimer's pathology increases across nine brain regions.

**Author:** Vira Mehta · **Tools:** Python, scanpy, Google Colab · **Notebook:** [`SEA-AD_microglia_analysis.ipynb`](SEA-AD_microglia_analysis.ipynb)

## Question

Microglia are the brain's resident immune cells. In the middle temporal gyrus (MTG), which microglial states become more or less common as local Alzheimer's pathology increases, what changes inside those cells, and does the same pattern hold in other brain regions?

## Data

- SEA-AD 2026 multiregion release, immune-cell object (~240,000 nuclei from 10 regions), Allen Institute Open Data on AWS
- Local continuous pseudo-progression scores (CPS): a per-donor, per-region measure of Alzheimer's pathology from quantitative neuropathology
- 84 aged donors in MTG; 38–84 donors per region

## Approach

1. Loaded only MTG nuclei labelled as microglia supertypes (SEA-AD reference taxonomy), reading rows directly from disk to stay within Colab's memory
2. Normalized counts, embedded with UMAP for display
3. **Composition:** for each donor, each supertype's share of that donor's microglia, correlated with local CPS (Spearman, Benjamini–Hochberg FDR). Donors, not nuclei, are the unit of analysis
4. **Gene programs:** homeostatic, disease-associated (DAM) and inflammatory gene sets scored per nucleus and averaged per donor, across all microglia and within the expanding supertype
5. **Timing:** LOWESS trends and separate correlations in the lower and upper halves of the pathology range
6. **Replication across regions:** the composition test repeated in all nine regions

## Findings

**1. One supertype expands with pathology.** The share of microglia in the Micro-PVM_3-SEAAD supertype rose from roughly 5% at low pathology to roughly 20% at high pathology in MTG (ρ = 0.48, q < 0.001). No other supertype changed significantly after correction.

![Composition vs CPS](figures/03_composition_vs_cps.png)

**2. The pattern holds across the brain.** The same positive correlation appeared in all nine regions (ρ = 0.37–0.51) and was significant in six. The three that did not reach significance had about half as many donors, with similar effect sizes.

![Region heatmap](figures/06_region_heatmap.png)

**3. The expanding cells also become more lipid-associated.** Within Micro-PVM_3-SEAAD, GPNMB rose with pathology (ρ = 0.32, q = 0.04) and APOE showed a similar trend (ρ = 0.28, q = 0.056). Averages across all microglia barely changed, because the shift is concentrated in this one population.

![Within-supertype genes](figures/07_within_micro3_vs_cps.png)

**4. APOE rises late.** Within the expanding supertype, APOE stayed flat until roughly CPS 0.6 and then increased, consistent with SEA-AD's report of late APOE increases in microglia. With ~42 donors per half, this timing comparison is suggestive rather than significant.

![Early vs late](figures/08_early_vs_late.png)

**Agreement with the original study.** Gabitto et al. (2024) identified Micro-PVM_3 as a disease-associated microglial supertype that increases with Alzheimer's disease across datasets. This analysis reproduces that result in MTG and extends it to all nine regions of the 2026 release.

## Limitations

- Cross-sectional data: each donor is one point in time, so "progression" is inferred, not observed
- Proportions are compositional; a dedicated method such as scCODA would be the rigorous next step
- No adjustment for age, sex, APOE genotype or post-mortem interval
- Short-lived cytokine transcripts (IL1B, TNF, CCL3/4) are rarely detected in single-nucleus data, limiting the inflammatory score
- Supertype labels are taken from SEA-AD, not re-derived

## How to run

Open the notebook in [Google Colab](https://colab.research.google.com) (File › Upload notebook, or open it from this repository), then Runtime › Run all. It downloads about 3 GB of public data; no account or credentials needed. Runs on the free tier.

## How this was built

I designed the question and ran and interpreted the analysis; Claude (Anthropic) wrote most of the code with me. Getting it to run on real data meant catching and fixing four problems: a package-version conflict with Colab, a file search that picked the wrong pathology table, a memory crash from loading more data than needed, and a scanpy/SciPy incompatibility that only appeared above ~4,000 cells. I checked the results against the original SEA-AD paper before writing them up.

## Data and citation

Data from the Seattle Alzheimer's Disease Brain Cell Atlas (SEA-AD), Allen Institute for Brain Science, supported by NIA grant U19AG060909. Available at [brain-map.org/consortia/sea-ad](https://brain-map.org/consortia/sea-ad/our-data).

Gabitto MI, Travaglini KJ, et al. Integrated multimodal cell atlas of Alzheimer's disease. *Nature Neuroscience* 27, 2366–2383 (2024). [doi:10.1038/s41593-024-01774-5](https://doi.org/10.1038/s41593-024-01774-5)
