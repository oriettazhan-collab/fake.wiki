Welcome to my Genome analysis program wiki!

# Project Plan: Paper 1 - Enterococcus faecium E745 Genome Analysis

## 1. Project Aim
This project aims to reproduce the analysis of Zhang et al. (2017), focusing on the multi-drug resistant *Enterococcus faecium* E745 strain.
The core goals are:
- Assemble the complete genome of E. faecium E745 using PacBio long-read and Illumina short-read data
- Perform RNA-seq analysis to identify differentially expressed genes between growth in BHI medium and human serum
- Conduct Tn-seq analysis to discover essential genes for survival in human serum
- Link these findings to the pathogenicity and antibiotic resistance of E. faecium

## 2. Data & Samples
- **Strain**: *Enterococcus faecium* E745 (clinical vancomycin-resistant isolate)
- **Sequencing data**:
  - PacBio long reads (for de novo genome assembly)
  - Illumina short reads (for error correction and RNA-seq)
  - RNA-seq: BHI culture vs human serum (2 conditions)
  - Tn-seq: transposon mutant library sequencing
- **Data source**: Provided via UPPMAX / NCBI SRA

## 3. Analysis Pipeline
1.  **Quality control**: FastQC + Trimmomatic for raw read trimming
2.  **Genome assembly**: Canu/Flye for PacBio reads, SPAdes for Illumina reads
3.  **Assembly evaluation**: QUAST + BUSCO
4.  **Genome annotation**: Prokka + eggNOG-mapper
5.  **RNA-seq analysis**: BWA alignment → read counting → DESeq2 differential expression
6.  **Tn-seq analysis**: Transposon insertion site mapping → essential gene screening

## 4. Tools & Software
FastQC, Trimmomatic, Canu, SPAdes, QUAST, BUSCO, Prokka, BWA, SAMtools, HTSeq, DESeq2, MUMmerplot

## 5. Timeline
- Week 1 (Apr 7-13): Finalize project plan, set up GitHub Wiki, download raw data
- Week 2 (Apr 14-20): Genome assembly and quality control
- Week 3 (Apr 21-27): Genome annotation and comparative analysis
- Week 4 (Apr 28-May 4): RNA-seq alignment and read counting
- Week 5 (May 5-11): Differential expression analysis
- Week 6 (May 12-18): Tn-seq analysis and result visualization
- Week 7 (May 19-25): Finalize Wiki, prepare presentation

## 6. Data Management
- Use soft links for large raw data on UPPMAX to avoid duplication
- Repository structure: `raw_data/ → trimmed_data/ → code/ → analyses/ → results/`
- All analysis scripts and small results are committed to GitHub


The link to turn:
https://github.com/oriettazhan-collab/fake/wiki/Full-Analysis-Workflow