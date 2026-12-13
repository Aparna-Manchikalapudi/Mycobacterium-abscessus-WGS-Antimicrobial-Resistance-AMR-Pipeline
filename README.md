# Mycobacterium-abscessus-WGS-Antimicrobial-Resistance-AMR-Pipeline

A reproducible, clinical-grade whole-genome sequencing (WGS) bioinformatics workflow built on **UseGalaxy.org** to perform quality control, *de novo* assembly, multilocus sequence typing (MLST), and antimicrobial resistance characterization across the *Mycobacterium abscessus* complex.

## Clinical Motivation
*Mycobacterium abscessus* is a rapidly growing Nontuberculous Mycobacterium (NTM) comprising three subspecies—*subsp. abscessus*, *subsp. massiliense*, and *subsp. bolletii*—that NCBI Taxonomy groups under the single parent organism *Mycobacterium abscessus*. Differentiating subspecies and macrolide resistance mechanisms directly guides clinical therapy:
* **Inducible macrolide resistance (`erm(41)`):** Intact functional `erm(41)` (typically *subsp. abscessus* and *subsp. bolletii*) requires up to 14 days to detect by conventional broth microdilution.
* **Macrolide-susceptible subspecies (`subsp. massiliense`):** Carries a truncated/non-functional `erm(41)` locus, predicting true clarithromycin susceptibility and significantly higher clinical treatment response.
* **Constitutive macrolide resistance (`rrl`, 23S rRNA) & amikacin resistance (`rrs`, 16S rRNA):** Single-nucleotide point mutations (*E. coli* `rrl` A2058/A2059; `rrs` A1408G/C1409T) confer immediate high-level resistance regardless of `erm(41)` status.

> **Data Governance Note:** All sequencing datasets analyzed in this repository are publicly available de-identified microbial isolates retrieved from the NCBI Sequence Read Archive (SRA). No patient Protected Health Information (PHI) was used.

---

## Workflow Architecture (UseGalaxy.org)
1. **Data Retrieval:** `fasterq-dump` (paired-end Illumina FASTQ extraction from NCBI SRA).
2. **Read QC & Trimming:** `fastp` (`-q 15 -l50 --dont_eval_duplication`) aggregated via `MultiQC`.
3. **Per-Sample *De Novo* Assembly:** `Shovill` (paired-collection mode, preventing cross-sample co-assembly and automatically downsampling ultra-deep libraries to ~100x).
4. **Assembly QC & Typing:** `QUAST` (no reference) and `mlst` (PubMLST).
5. **AMR Gene & Point-Mutation Characterization:**
   * **Gene-level screening:** `NCBI AMRFinderPlus` (`--plus`) and `ABRicate` (CARD database, applying a ≥90% identity clinical reporting threshold).
   * **Chromosomal ribosomal variant calling:** `Snippy` v4.6.0 mapping trimmed reads against the complete annotated *M. abscessus* ATCC 19977 reference genome (`GCF_000069185.1` / `NC_010397.1`), followed by targeted filtering of 16S (`rrs`) and 23S (`rrl`) rRNA loci.

---

## Results

### 1. Read Quality, Assembly Continuity & MLST Summary

| SRA Accession | Read Length (bp) | Adapter (%) | Total Length (Mb) | N50 (kb) | Q30 (%) | GC (%) | MLST Scheme & ST | QC Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SRR768269** | 2×251 | 77.8% | 5.14 | 108.5 | 82.1% | 63.90% | `mycobacteria_2` (ST 5) | **PASS** (Control) |
| **SRR315382** | 2×100 | 0.8% | 5.13 | 173.9 | 83.1% | 64.06% | `mabscessus` (ST 5) | **PASS** (Control) |
| **SRR28113959** | 2×150 | 14.1% | 5.00 | 388.1 | 94.7% | 64.33% | `mycobacteria_2` (ST 63) | **PASS** |
| **SRR40576250** | 2×150 | 52.1% | 4.79 | 367.2 | 93.4% | 64.35% | `mabscessus` (Novel ST) | **PASS** |
| **SRR33530883** | 2×147 | 0.1% | 5.12 | 1,533.6 | 96.2% | 64.17% | `mycobacteria_2` (ST 3) | **PASS** |
| **SRR36562271** | 2×151 | 38.4% | 0.09 | 1.45 | 94.5% | 59.90% | Untyped (`-`) | **FAIL** (Excluded) |

### 2. Antimicrobial Resistance (AMR) & Clinical Interpretation

| SRA Accession | `blaMAB` (Beta-lactam) | `erm(41)` (Inducible Macrolide) | `rrl` 23S rRNA (Constitutive Macrolide) | `rrs` 16S rRNA (Amikacin) | Predicted Clinical Profile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SRR768269** | Present (100% cov, 99.9% ID) | **Intact** (417/417 bp, 99.0% ID) | Wild-type* | Wild-type | *subsp. abscessus* control; intact `erm(41)` locus |
| **SRR315382** | Present (100% cov, 99.9% ID) | **Intact** (417/417 bp, 99.0% ID) | Wild-type* | Wild-type | *subsp. abscessus* control; intact `erm(41)` locus |
| **SRR28113959** | Present (100% cov, 98.9% ID) | **Intact** (417/417 bp, 99.8% ID) | Wild-type (lineage SNP) | Wild-type | *subsp. abscessus* clinical isolate; intact `erm(41)` |
| **SRR40576250** | Present (100% cov, 96.1% ID) | **Intact** (417/417 bp, 98.3% ID) | Wild-type (4 lineage SNPs) | Wild-type | Divergent lineage (*subsp. bolletii*-like); intact `erm(41)` |
| **SRR33530883** | Present (100% cov, 96.8% ID) | **Absent / Truncated** | Wild-type (3 lineage SNPs) | Wild-type (lineage SNP) | *subsp. massiliense* profile; macrolide-susceptible |
| **SRR36562271** | *Excluded (QC Fail)* | *Excluded (QC Fail)* | *Excluded (QC Fail)* | *Excluded (QC Fail)* | Targeted capture panel (0.09 Mb), not WGS |

*\*`SRR768269` and `SRR315382` both exhibit a single-base insertion at `NC_010397:1466031` (`C→CA`), a known ATCC 19977 reference assembly artifact unrelated to clinical macrolide resistance.*

---

## Key Clinical & Bioinformatic Takeaways
* **Read Length, Adapter Read-Through & Contig Continuity:** Comparing the two *M. abscessus* ATCC 19977 reference controls demonstrates that nominal read length alone does not guarantee assembly continuity across repetitive mycobacterial regions. Although `SRR768269` used longer 2×251 bp reads than `SRR315382` (~2×100 bp), severe adapter read-through (77.8%, leaving 53.9% surviving bases after `fastp` trimming) reduced its effective read length and N50 (108.5 kb vs. 173.9 kb). In contrast, well-sized 2×150 bp libraries with low adapter content (`SRR33530883`, 0.1% adapter) achieved superior continuity (1.53 Mb N50).
* **Catching Non-WGS Data via Assembly QC (`SRR36562271`):** Although `SRR36562271` passed raw read quality (`Q30 = 94.5%`), `QUAST` flagged a 90.7 kb assembly (`59.9%` GC) and `Snippy` revealed 1,000x–8,300x read depth restricted to canonical mycobacterial drug-resistance loci (`gyrA`, `gyrB`, `rpoB`, `inhA`, `katG`, `16S/23S rRNA`). Excluding this targeted capture run prevented false-negative WGS AMR reporting.
* **Complementary AMR Tooling (`AMRFinderPlus` + `ABRicate` + `Snippy`):** Because `AMRFinderPlus` does not currently include a curated `--organism` point-mutation module for *M. abscessus*, pairing it with `ABRicate` (CARD) for `erm(41)` intactness and `Snippy` for single-copy rRNA operon variant calling provided complete coverage of both gene-level and chromosomal resistance mechanisms.
* **Filtering Cross-Species Homology False Positives:** `ABRicate` (CARD) flagged `rpoB2` (~80.8% identity to *Nocardia* `AP006618.1`) and `RbpA` (~80.3–82.1% identity) across all passing isolates. Applying a **≥90% nucleotide identity threshold** cleanly excluded off-target housekeeping homology hits while retaining true `blaMAB` and `erm(41)` calls.
* **Distinguishing Lineage Polymorphisms from Resistance Mutations:** All detected `rrl` and `rrs` variants in the passing cohort fell outside canonical resistance hotspots (`rrl` A2058/A2059 and `rrs` A1408/C1409), confirming wild-type ribosomal status across all five isolates.

---

## Repository Structure
```text
├── workflows/       # Exported Galaxy workflow (.ga)
├── results/
│   ├── multiqc/     # Combined fastp + QUAST QC summary tables
│   ├── mlst/        # PubMLST sequence typing output
│   ├── amr/         # AMRFinderPlus & ABRicate (CARD) reports
│   └── snippy/      # Filtered 16S/23S rRNA variant tables
└── README.md

```

```

### Quick Next Steps to Publish on GitHub
1. Create a new repository on GitHub (for example, `mabscessus-wgs-amr-pipeline`).
2. Paste the `README.md` above into the root of the repo.
3. Upload your `MultiQC` stats file, `mlst` table, `AMRFinderPlus` reports, `ABRicate` reports, the 6 small filtered `ribosomal RNA` `Snippy` tables (skip the huge 13 MB raw SNP files so GitHub stays lightweight), and your exported `.ga` Galaxy workflow file.

If you want to add a short bullet point for your resume describing this project, let me know and I'll draft it for you!

```
