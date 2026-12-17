# Cell-Type-Specific Vulnerability Mapping and Small-Molecule Rescue Prioritization in CPEB4-Mediated Idiopathic Autism

[![Open T4 Pilot in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1bK-wlp70xm5q6IGocnsITxiGaGZUGDUQ)
[![CellGemma on Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Model-google%2Fcellgemma--e4b-blue)](https://huggingface.co/google/cellgemma-e4b)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Citation: CFF](https://img.shields.io/badge/Citation-CITATION.cff-orange.svg)](CITATION.cff)

Reproducible bioinformatics pipeline, empirical perturbation screen, publication figures, and turnkey free-GPU validation notebooks accompanying the study by **Ysaías J. Alvarado¹, Arlene Cardozo-Urdaneta¹, Carla Lossada¹, Ariana Delgado¹, Máximo Quintero²,³, and Lenin González-Paz¹\*** (*IVIC / SAHUM / Universidad del Zulia, Maracaibo, Venezuela*; correspondence: `lgonzalezpaz@gmail.com`).

---

## Launch CellGemma Validation for Free (No Paid GPU Required)

Referees and readers can launch and reproduce the `google/cellgemma-e4b` counterfactual perturbation inferences directly in **Google Colab Free Tier (Tesla T4, 15 GB VRAM, 4-bit NF4)** with one click:

| Workflow | Scope & Runtime | Free GPU Launch |
| :--- | :--- | :--- |
| **T4 GPU Pilot (Self-Contained, Verified)** | 16 embedded prompts: Top 6 BBB+ drugs × `ACC::L2/3` & `L4` + 2 `Microglia` controls + 2 *CPEB4* knockdowns (executed cleanly in 1,240.9 s on free Colab Tesla T4; outputs archived in [`results/cellgemma_t4_pilot_results.csv` (in `results.zip`)](results.zip)) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1bK-wlp70xm5q6IGocnsITxiGaGZUGDUQ) |
| **Full Validation Suite** | Full 187-prompt matrix (`results/cellgemma_prompts_top20.jsonl`; upload alongside notebook; recommended `L4`/`A100` `bfloat16` or batched `T4`) | [`notebooks/cellgemma_cpeb4_gpu_validation.ipynb` (in `notebooks.zip`)](notebooks.zip) |
| **Official Model Weights** | Open-weights Gemma 4 E4B (`google/cellgemma-e4b`, Apache 2.0) & Stage-2 `ExpressionDecoder`s | [Hugging Face Hub](https://huggingface.co/google/cellgemma-e4b) |

> **Repository maintainers (GitHub → Colab & Zenodo setup):**
> 1. After pushing this repository to GitHub (`<USER>/<REPO>`), you may also replace or add the GitHub-linked Colab URL:
>    `https://colab.research.google.com/github/<USER>/<REPO>/blob/main/notebooks/cellgemma_cpeb4_t4_pilot.ipynb`
> 2. To mint a permanent DOI via **Zenodo**: enable this repository under *Zenodo → GitHub* and create GitHub release `v1.0.0`. Zenodo automatically parses [`.zenodo.json`](.zenodo.json) and [`CITATION.cff`](CITATION.cff) with full author, affiliation, keyword, and MIT license metadata, after which you can insert your Zenodo DOI badge (`[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)`) above.

---

## Repository Layout

The `code/`, `results/`, `figures/`, and `notebooks/` directories are packaged on GitHub as [`code.zip`](code.zip), [`results.zip`](results.zip), [`figures.zip`](figures.zip), and [`notebooks.zip`](notebooks.zip), respectively (uncompressed layout shown below):

```text
cpeb4-cellgemma-asd/
├── code/
│   ├── 01_curate_cpeb4_network.py             # Curates Parras 2018 CPEB4-ASD network & audits google/cellgemma-e4b
│   ├── 02_velmeshev_acc_pfc_snrnaseq.py       # ACC vs PFC vulnerability mapping (104,559 nuclei, Woodbury Ledoit-Wolf)
│   ├── 03_thalamus_trn_vulnerability.py       # Li 2020 TRN scRNA-seq, Lo Giudice 2024 dev. thalamus, BrainSpan & AHBA
│   ├── 04_lincs_l1000_virtual_screen.py       # 5,425-compound LINCS L1000 screen, NEU/NPC/SciPlex & PubChem BBB+ filter
│   ├── 05_cellgemma_integration_and_colab.py  # Generates 187 spec-compliant CellGemma prompts & GPU validation notebook
│   ├── 06_generate_figures.py                 # Generates Figures 1-5 (600 dpi PNG & vector PDF, colour-blind-safe)
│   ├── 07_verify_references.py                # Verifies all 22 bibliographic references via Crossref & Hugging Face
│   ├── 08_build_manuscript_and_supp.py        # Reconstructs DOCX/MD manuscript & Supplementary Tables S1-S8
│   ├── 09_check_document.py                   # Automated editorial, OMML, citation-order & word-count QA audit
│   ├── 10_multiseed_sensitivity.py            # 10-seed stochastic invariance audit -> results/multiseed_sensitivity.csv
│   └── docx_tools.py, omml.py, fig_style.py   # Word XML, native OMML math, and plotting helpers
├── results/                                   # Deterministic CSV/JSON/JSONL outputs used for all tables & figures
├── figures/                                   # Publication-ready Figure1-5 (.png at 600 dpi and .pdf)
├── notebooks/
│   ├── cellgemma_cpeb4_t4_pilot.ipynb         # Self-contained 16-prompt Colab Free Tier (T4 4-bit) notebook
│   └── cellgemma_cpeb4_gpu_validation.ipynb   # Full 187-prompt GPU inference notebook
├── .zenodo.json                               # Automated Zenodo archive metadata
├── CITATION.cff                               # Standard GitHub/Zenodo citation file
├── DATA_AVAILABILITY.md                       # Primary public dataset accessions & provenance
├── requirements.txt                           # Python dependencies (>= 3.12)
├── environment.yml                            # Conda environment specification
└── LICENSE                                    # MIT License
```

---

## Quick Start for Referees (Local CPU Pipeline)

Every statistical table, permutation test ($B = 2{,}000$ donor permutations; $B = 10{,}000$ LINCS permutations), sensitivity analysis, and publication figure runs deterministically on a standard laptop CPU (`--seed 42` by default):

```bash
# First unzip code.zip (and results.zip / notebooks.zip if needed)
pip install -r requirements.txt
cd code
python 01_curate_cpeb4_network.py
python 02_velmeshev_acc_pfc_snrnaseq.py
python 03_thalamus_trn_vulnerability.py
python 04_lincs_l1000_virtual_screen.py
python 05_cellgemma_integration_and_colab.py
python 06_generate_figures.py
python 07_verify_references.py
python 10_multiseed_sensitivity.py
```

### Seed Invariance and Reproducibility

- **Default seed preservation (`--seed 42`):** When invoked without arguments, `02_velmeshev_acc_pfc_snrnaseq.py`, `03_thalamus_trn_vulnerability.py`, and `04_lincs_l1000_virtual_screen.py` default to `42` solely to guarantee bit-for-bit reproduction of all published manuscript tables in `results/`.
- **Running with arbitrary seeds:** Pass `--seed <N>` on the CLI (e.g., `python 04_lincs_l1000_virtual_screen.py --seed 101`) or set the environment variable `CPEB4_SEED=<N>` prior to execution. In the GPU inference notebooks (`notebooks/cellgemma_cpeb4_t4_pilot.ipynb` and `notebooks/cellgemma_cpeb4_gpu_validation.ipynb`), PyTorch RNG state is seeded at the top of the inference cell via `CELLGEMMA_SEED` (default `42`).
- **Multi-seed invariance check (`code/10_multiseed_sensitivity.py`):** Evaluates stochastic background-gene sampling, donor permutations/bootstraps, and LINCS permutations across 10 independent non-42 seeds (`101, 202, 303, 404, 505, 606, 707, 808, 909, 1010`), writing a compact summary to [`results/multiseed_sensitivity.csv` (in `results.zip`)](results.zip). Across all 10 seeds: Velmeshev donor-permutation $p$-value rankings retain Spearman $\rho = 0.9960 \pm 0.0016$ vs baseline (`ACC::L2/3` and `ACC::IN-SST` remain $p < 0.05$ in 10/10 seeds); Li et al. (2020) full-universe 250-gene background controls retain TRN separation in 10/10 seeds ($\text{Cliff's }\delta = -0.2244 \pm 0.0346$); LINCS consensus selectivity ranking (`I_sel`) is strictly deterministic ($\rho = 1.0000$) with permutation `z_perm` rank correlation $\rho = 0.99990 \pm 0.000003$; `Robustic-Acid` stays significant at $q_z < 0.01$ in 10/10 seeds ($q_z = 0.0057 \pm 0.0007$); and all six BBB+ pilot candidates stay $p_{\text{perm}} < 0.05$ in 10/10 seeds.

See [`DATA_AVAILABILITY.md`](DATA_AVAILABILITY.md) for all public source accessions (Parras et al. 2018, Velmeshev et al. 2019 via UCSC Cell Browser, Li et al. 2020 `GSE145273`, Lo Giudice et al. 2024, BrainSpan, Allen Human Brain Atlas, MGI, Enrichr LINCS L1000 / SciPlex, PubChem PUG-REST, and `google/cellgemma-e4b`). Note that the manuscript files under editorial review are distributed separately from this public code/data archive.

## License

Released under the **MIT License** ([`LICENSE`](LICENSE)). Third-party primary datasets remain governed by their respective public licenses.
