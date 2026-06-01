# NPM1 Sequence Analysis — Genomic Biomarker in Acute Myeloid Leukemia

A computational biology project analyzing the **NPM1 gene** (Nucleophosmin 1) from sequence to evolutionary interpretation, using Python and Biopython.

NPM1 is mutated in ~30% of Acute Myeloid Leukemia (AML) cases, making it one of the most clinically significant genomic biomarkers in hematological cancers. This notebook walks through the full sequence analysis pipeline: loading the reference mRNA, translating it to protein, scanning reading frames, and profiling cross-species conservation via BLAST and pairwise alignment.

---

## What This Project Does

| Step | What it produces |
|---|---|
| Load FASTA (NM_002520.7) | Verified 1320 bp mRNA sequence |
| CDS extraction + translation | 294 aa NPM1 protein, verified against NCBI reference |
| ORF analysis (6 reading frames) | Confirms single dominant coding frame |
| BLAST vs nr database (100 hits) | 96–100% identity across all mammals |
| Cross-species pairwise alignment | Conservation traced back 450 million years to zebrafish |

---

## Key Findings

- NPM1 is **96–100% identical** across all mammals in the top 100 BLAST hits — extreme purifying selection
- Conservation extends to non-mammalian vertebrates: **~95% in mouse**, **~77% in chicken**, **~73% in frog**, **~61% in zebrafish**
- This 450-million-year conservation is the molecular basis for why NPM1 mutations are pathogenic rather than neutral polymorphisms
- All BLAST E-values = 0.0, confirming every hit is statistically unambiguous

---

## Repository Structure

```
npm1_leukemia_biomarker.ipynb   # Main analysis notebook
npm1.fasta                      # NPM1 mRNA reference sequence (NM_002520.7)
npm1_blast.xml                  # Cached BLAST results (100 hits, blastp nr)
requirements.txt                # Python dependencies
README.md                       # This file
```

---

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/npm1-leukemia-biomarker
cd npm1-leukemia-biomarker
```

**2. Create and activate a conda environment**
```bash
conda create -n bioinfo python=3.11
conda activate bioinfo
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Open the notebook**
```bash
jupyter notebook npm1_leukemia_biomarker.ipynb
```

**5. Set your email**
In the setup cell, replace `your@email.com` with your real email (required by NCBI Entrez API).

**6. Run all cells**
BLAST results are cached in `npm1_blast.xml` — no re-querying needed. Full execution takes under 2 minutes.


