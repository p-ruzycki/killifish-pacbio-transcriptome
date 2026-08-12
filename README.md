# Killifish PacBio Retinal Transcriptome

PacBio Kinnex long-read retinal transcriptome reconstruction and annotation for the African turquoise killifish (*Nothobranchius furzeri*).

## Overview

This repository contains the processing pipeline and reference files used to generate an improved retinal transcriptome for the African turquoise killifish (*Nothobranchius furzeri*) using PacBio Kinnex long-read RNA sequencing.

PacBio long reads were processed using the Iso-Seq workflow, aligned to the NCBI 2024 *Nothobranchius furzeri* reference genome, and collapsed into nonredundant transcript models. Transcript models were evaluated and filtered using SQANTI3 with additional short-read RNA-seq support. Open reading frames were predicted using TransDecoder, followed by functional annotation using eggNOG-mapper.

The resulting transcriptome provides an expanded retinal transcript reference for downstream analyses.

---
<p align="center">
  <img src="figures/pacbio_pipeline.png"
       alt="PacBio Iso-Seq transcriptome reconstruction pipeline"
       width="100%">
</p>

### Sample barcodes

PacBio Kinnex libraries were demultiplexed using the following sample-specific barcodes:

| Sample | Barcode | Primer pair | Barcode sequence |
|---|---|---|---|
| KF_8wk | bc11 | IsoSeqX_bc11_5p--IsoSeqX_3p | GTAGATAG / CTATCTAC |
| KF_22wk | bc12 | IsoSeqX_bc12_5p--IsoSeqX_3p | GTATGACG / CGTCATAC |
# Transcriptome Generation Pipeline

## 1. Primer Removal and Demultiplexing — Lima


```bash
lima segmented.bam \
    primers.fasta \
    trimmed.bam \
    --isoseq \
    --peek-guess
```



---

## 2. Full-Length Read Refinement — Iso-Seq Refine

Full-length non-concatemer (FLNC) reads were generated using `isoseq refine`. 

```bash
isoseq refine \
    trimmed.IsoSeqX_bc12_5p--IsoSeqX_3p.bam \
    primers.fasta \
    flnc.polya.bam \
    --require-polya
```



---

## 3. Transcript Clustering — Iso-Seq Cluster2

FLNC reads were clustered to generate consensus transcript sequences using `isoseq cluster2`.

```bash
isoseq cluster2 \
    flnc.polya.bam \
    clustered.bam 
```


---

## 4. Alignment to the NCBI 2024 Reference Genome — pbmm2

Clustered transcripts were aligned to the NCBI 2024 *Nothobranchius furzeri* reference genome.


```bash
pbmm2 index \
    genome.fna \
    genome_2024.mmi
```


```bash
pbmm2 align \
    genome_2024.mmi \
    clustered.bam \
    clustered.pbmm2.2024.bam \
    --preset ISOSEQ 
```


---

## 5. Transcript Collapsing — Iso-Seq Collapse

Genome-aligned transcripts were collapsed into nonredundant transcript models using `isoseq collapse`.

```bash
isoseq collapse \
    --min-aln-coverage 0.99 \
    --min-aln-identity 0.95 \
    --max-fuzzy-junction 5 \
    --max-5p-diff 50 \
    --max-3p-diff 100 \
    --log-level INFO \
    clustered.pbmm2.2024.bam \
    flnc.polya.bam \
    collapsed.pbmm2.2024.gff
```


---

## 6. SQANTI3 Transcript Classification and Quality Control

Collapsed transcript models were evaluated using **SQANTI3** relative to the NCBI 2024 *Nothobranchius furzeri* genome and annotation.

Short-read RNA-seq data were also provided to SQANTI3 as independent transcript and splice-junction support.

```bash
python sqanti3_qc.py \
    --isoforms collapsed.pbmm2.2024.gff \
    --refGTF genomic.gtf \
    --refFasta genome.fa \
    --short_reads short_reads.fofn \
    --force_id_ignore \
    -t 16 \
    --report both \
    -o SR009745 \
    -d sqanti3
```



---

## 7. SQANTI3 Rules-Based Transcript Filtering

SQANTI3 transcript classifications were filtered using a custom rules-based filtering configuration.

```bash
python sqanti3_filter.py rules \
    SR009745_classification.txt \
    -j filter.json \
    --gtf SR009745_corrected.gtf \
    --isoforms SR009745_corrected.fasta \
    -o SR009745 \
    -d sqanti3_filter_rules_out
```

### Filtering criteria

Transcript quality filtering evaluated:

- **Internal priming:** `perc_A_downstream_TTS` restricted to 0–59
- **Reverse-transcriptase switching:** `RTS_stage = FALSE`
- **Transcript structure:** multi-exonic transcripts (`exons >= 2`)
- **Splice-junction quality:** canonical splice junctions
- **Short-read support:** minimum coverage of 3 (`min_cov >= 3`)


The filtered transcript models were carried forward for subsequent annotation and construction of the final retinal transcriptome.

---




## 9. Open Reading Frame Prediction — TransDecoder

Open reading frames were predicted from the filtered transcript sequences using TransDecoder.

Long candidate ORFs were first identified:

```bash
TransDecoder.LongOrfs \
    -t rescued_transcripts_ncbi.fa
```

Protein-coding regions were then predicted:

```bash
TransDecoder.Predict \
    -t rescued_transcripts_ncbi.fa
```


---

## 10. Functional Annotation — eggNOG-mapper

Predicted protein sequences were functionally annotated using eggNOG-mapper with DIAMOND sequence search.

```bash
emapper.py \
    -i rescued_transcripts_ncbi.fa.transdecoder.pep \
    --itype proteins \
    --cpu 8 \
    --data_dir eggnog_data \
    -m diamond \
    -o SR009745 \
    --output_dir EggNog_rescued
```


The resulting orthology-based annotations were used for downstream functional annotation of the PacBio transcriptome.

---

## Software versions

- Lima v2.13.0
- Iso-Seq v4.3.0
- pbmm2 v1.13.0
- SQANTI3 v5.3.0
- TransDecoder v5.5.0
- eggNOG-mapper version: v2.1.13
# Raw Sequencing Data

PacBio Kinnex long-read RNA sequencing data generated in this study have been deposited in the NCBI Sequence Read Archive (SRA).

- **NCBI BioProject:** PRJNA1511413
- **SRA Run:** SRR40124706


---

##  Contact

For questions, feel free to contact [naga@wustl.edu].

