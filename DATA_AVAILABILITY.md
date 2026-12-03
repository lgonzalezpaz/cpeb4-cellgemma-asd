# Data Availability and Source Provenance

All primary datasets analyzed in this study are publicly accessible under open research terms:

1. **Parras et al. (2018) CPEB4-ASD Poly(A) & RIP-seq Supplementary Tables**
   - Source: *Nature* 560:441–446 (DOI: `10.1038/s41586-018-0423-5`)
   - Files: `41586_2018_423_MOESM3_ESM.xlsx` (ST1a/b), `41586_2018_423_MOESM4_ESM.xlsx` (ST2 SFARI), `41586_2018_423_MOESM5_ESM.xlsx` (ST3 human PFC poly(A)), `41586_2018_423_MOESM6_ESM.xlsx` (ST4 mouse TgCPEB4Δ4), `41586_2018_423_MOESM8_ESM.xlsx` (ST6 metadata).

2. **Velmeshev et al. (2019) Post-Mortem Human ASD snRNA-seq Atlas**
   - Source: *Science* 364:685–689 (DOI: `10.1126/science.aav8130`)
   - Endpoint: UCSC Cell Browser (`https://cells.ucsc.edu/autism/`, files `dataset.json`, `meta.tsv`, `exprMatrix.json`, `exprMatrix.bin`).
   - Script `02_velmeshev_acc_pfc_snrnaseq.py` downloads `meta.tsv`, `exprMatrix.json`, and fetches exact target/control/background Float32 vectors via byte-range HTTP requests into `data/velmeshev/gene_cache.npz`.

3. **Li et al. (2020) Thalamic Reticular Nucleus scRNA-seq**
   - Source: *Nature* 583:819–824 (DOI: `10.1038/s41586-020-2504-5`), NCBI GEO `GSE145273` (`GSE145273_TPM.TRN.tsv.gz`, `GSE145273_TPM.nonTRN.tsv.gz`).

4. **Lo Giudice et al. (2024) Developing Thalamus Lineage Markers**
   - Source: *Development* 151:dev202764 (DOI: `10.1242/dev.202764`), `develop-151-202764-TableS1.xlsx`.

5. **BrainSpan & Allen Human Brain Atlas (AHBA)**
   - BrainSpan (`https://www.brainspan.org/`): `CPEB4` developmental RNA-seq export (`BrainSpan atlas_CPEB4.csv`, 524 samples).
   - AHBA (`https://human.brain-map.org/`): `CPEB4` adult microarray export (`Allen Human Brain Atlas_CPEB4.csv`, 1,014 samples).

6. **MGI Mouse–Human One-to-One Orthology**
   - Source: Mouse Genome Informatics (`https://www.informatics.jax.org/downloads/reports/HOM_MouseHumanSequence.rpt`).

7. **LINCS L1000 & SciPlex Chemical Perturbation Libraries**
   - Retrieved via Enrichr (`https://maayanlab.cloud/Enrichr/geneSetLibrary?mode=text&libraryName=...`):
     - `LINCS_L1000_Chem_Pert_Consensus_Sigs` (5,425 paired compounds)
     - `LINCS_L1000_Chem_Pert_up` / `LINCS_L1000_Chem_Pert_down` (454 neural `NEU`/`NPC` pairs)
     - `Sciplex_Drug_Perturbation_Signatures_2025` (2,302 paired single-cell signatures)

8. **PubChem Physicochemical & BBB Descriptors**
   - Retrieved via PubChem PUG-REST API (`https://pubchem.ncbi.nlm.nih.gov/rest/pug/compound/name/<name>/property/...`).

9. **CellGemma (`google/cellgemma-e4b`) Model Assets**
   - Source: Hugging Face (`https://huggingface.co/google/cellgemma-e4b`, Apache 2.0 license).
   - Audited assets: `tokenizer.json`, `kg_sentences.json`, `controls_sample.json`, `decoders/{l1000,tahoe,sciplex}/mean_delta_global.json`.
