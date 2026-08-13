# Analysis Pipeline

This workflow was used to re-analyse the genomic and transcriptomic data from Zhang et al. (2017).

The main analyses include genome assembly, assembly quality assessment, genome annotation, synteny comparison, RNA-seq quality control and preprocessing, RNA-seq mapping, read counting, differential expression analysis, and Tn-seq analysis.

Detailed scripts and commands are provided in the `code` directory of the GitHub repository.

---

# 1. Genome Assembly

## Methods

PacBio reads were assembled using Canu. The expected genome size was set to 3.0 Mb. The assembly was performed using four threads.

**Code:** `code/01_genome_assembly.sh`

## Results

The Canu assembly produced the following assembly statistics:

| Metric | Result |
|---|---:|
| Number of contigs | 9 |
| Total assembly length | 3.14 Mb |
| Longest contig | 2,763,566 bp |
| N50 | 2,763,566 bp |
| L50 | 1 |
| GC content | 37.79% |

The assembly consisted of nine contigs, with one major contig of approximately 2.76 Mb.

## Discussion

The Canu assembly produced a highly contiguous E745 genome. The N50 of 2.76 Mb and L50 of 1 indicate that most of the assembled genome is contained within one major contig.

---

# 2. Assembly Quality Evaluation

## Methods

Assembly quality was evaluated using QUAST. The assembled `E745.contigs.fasta` file was analysed to obtain basic assembly statistics, including total assembly length, number of contigs, N50 and L50.

**Code:** `code/02_assembly_evaluation.sh`

## Results

QUAST reported the following assembly statistics:

| Metric | Result |
|---|---:|
| Number of contigs | 9 |
| Total assembly length | 3.14 Mb |
| Largest contig | 2,763,566 bp |
| N50 | 2,763,566 bp |
| L50 | 1 |

The largest contig accounts for a substantial proportion of the total 3.14 Mb assembly.

## Discussion

The large N50 together with an L50 of 1 supports a highly contiguous assembly in which most of the genome is represented by one major contig.

---

# 3. Genome Annotation

## Methods

The assembled E745 genome was annotated using Prokka. The resulting annotation was used to identify protein-coding sequences and RNA features and to provide genomic coordinates for downstream RNA-seq analysis.

**Code:** `code/03_genome_annotation.sh`

## Results

The annotation identified:

| Feature | Number |
|---|---:|
| CDS | 3,118 |
| tRNA | 70 |
| tmRNA | 1 |

The main annotation file used for downstream analyses was `E745.gff`.

## Discussion

Prokka identified 3,118 protein-coding sequences and 70 tRNAs in the assembled E745 genome. The resulting annotation provided the gene coordinates and identifiers required for downstream read counting and differential expression analysis.

---

# 4. Synteny and Genome Comparison

## Methods

Genome structure was examined using MUMmer.

Two comparisons were performed:

1. Self-alignment of the assembled E745 genome.
2. Alignment of the E745 assembly against an *E. faecium* reference genome.

The resulting alignments were visualised using `mummerplot`.

**Code:** `code/04_synteny.sh`

## Results

### E745 self-alignment and reference comparison

<img width="400" height="400" alt="e745_self" src="https://github.com/user-attachments/assets/b603dc26-a097-425e-8cff-6b9529f2209c" />
<img width="400" height="400" alt="e745_vs_ef" src="https://github.com/user-attachments/assets/4f9ab563-c45e-4aa2-8510-4d864ddfd215" />

**Observation:** The self-alignment plot is dominated by a clear diagonal pattern, whereas the comparison with the reference genome contains additional alignment patterns indicating differences in genome organisation.

The left self-alignment plot’s clean purple diagonal confirms that the E745 genome assembly is structurally sound and highly contiguous.

The right synteny plot shows large inversions and rearrangements compared with the reference strain.

## Discussion

The self-alignment result is consistent with the high contiguity indicated by the assembly statistics.

The reference comparison suggests that the E745 genome contains structural differences relative to the comparison genome, including possible large-scale rearrangements.

---

# 5. RNA-seq Analysis

## 5.1 RNA-seq Quality Control and Trimming

### Methods

FastQC was used to evaluate the quality of the raw paired-end RNA-seq reads from the BHI and serum conditions.

The raw FastQC reports were inspected for per-base sequence quality, sequence length distribution, GC content and adapter contamination.

Reads were subsequently processed using fastp. A minimum Phred quality threshold of Q20 and a minimum retained read length of 50 bp were applied.

FastQC was then repeated after trimming to evaluate the effect of preprocessing.

**Code:** `code/05_rnaseq_preprocessing.sh`

### Results

#### Overall quality before and after trimming

| Quality metric | Before trimming | After trimming |
|---|---:|---:|
| Total reads | 46,480,354 | 41,080,716 |
| Q20 rate | 97.03% | 98.62% |
| Q30 rate | 92.80% | 95.29% |

The number of reads decreased from 46,480,354 to 41,080,716 after filtering, while both Q20 and Q30 rates increased.

For the representative sample ERR1797972, post-trimming FastQC reported:

| Metric | Result |
|---|---:|
| Total sequences | 23,711,726 |
| Total bases | 2 Gbp |
| Poor quality sequences | 0 |
| Sequence length | 50–100 bp |
| GC content | 41% |

#### Per-base sequence quality

**Before → After**

<img width="425" height="300" alt="ERR1797972_before_per_base_quality" src="https://github.com/user-attachments/assets/7ffb5a6f-b8f0-459c-b832-572d99980a99" />

<img width="425" height="300" alt="ERR1797972_after_per_base_quality" src="https://github.com/user-attachments/assets/15679fc5-8dcb-4990-abda-3f01ea122fe2" />

**Observation:** Per-base sequence quality was generally high before trimming, although quality gradually decreased towards the 3' end. The retained reads remained predominantly within the high-quality range after trimming.

The overall per-base sequence quality remained high after trimming, while lower-quality bases towards the 3' end were reduced.

#### Adapter content

**Before → After**

<img width="425" height="300" alt="ERR1797972_before_adapter_content" src="https://github.com/user-attachments/assets/67620295-4018-48b7-827b-5715da74ab2e" />

<img width="425" height="300" alt="ERR1797972_after_adapter_content" src="https://github.com/user-attachments/assets/2478fcfe-8763-49dd-a574-d833621e1c2f" />

**Observation:** Illumina Universal Adapter content increased strongly towards the 3' end of the raw reads and reached approximately 44%. After preprocessing, the corresponding signal was reduced to only a few percent.

Adapter contamination was strongly reduced after trimming. Illumina Universal Adapter content reached approximately 44% towards the 3' end before trimming, but only a small residual signal remained after trimming.

### Discussion

The comparison between raw and trimmed reads demonstrates that preprocessing improved the RNA-seq dataset.

Filtering removed reads that did not meet the quality and length thresholds while retaining the majority of the sequencing data. The Q20 rate increased from 97.03% to 98.62%, while the Q30 rate increased from 92.80% to 95.29%.

The FastQC adapter-content plots provide particularly clear evidence of the effect of preprocessing, with a substantial reduction in adapter-associated sequence after trimming.

---

## 5.2 RNA-seq Mapping

### Methods

The assembled E745 genome was indexed using HISAT2. Trimmed paired-end RNA-seq reads from three BHI replicates and three serum replicates were aligned against the assembled genome.

The resulting alignments were sorted and indexed using SAMtools.

**Code:** `code/06_rnaseq_mapping.sh`

### Results

The following alignment rates were obtained:

| Condition | Replicate | Alignment rate |
|---|---|---:|
| BHI | Replicate 1 | 94.82% |
| BHI | Replicate 2 | 95.96% |
| BHI | Replicate 3 | 95.58% |
| Serum | Replicate 1 | 95.96% |
| Serum | Replicate 2 | 95.58% |
| Serum | Replicate 3 | 93.92% |

All six RNA-seq samples achieved alignment rates above 93%.

### Discussion

The consistently high alignment rates indicate that the RNA-seq reads mapped well against the assembled E745 genome.

The similar mapping performance across BHI and serum replicates also indicates that there was no major condition-specific difference in overall mapping success.

---

# 6. Read Counting

## Methods

Gene-level read counts were generated using HTSeq-count. Reads were assigned to CDS features in the Prokka-generated `E745.gff` annotation.

Counts from the three BHI and three serum samples were subsequently combined into a single count matrix for differential expression analysis.

**Code:** `code/07_read_counting.sh`

## Output

The resulting matrix contained the following columns:

- Gene ID
- BHI replicate 1
- BHI replicate 2
- BHI replicate 3
- Serum replicate 1
- Serum replicate 2
- Serum replicate 3

The final count matrix used for downstream analysis was:

`final_count_matrix_for_R.txt`

This file is available in the GitHub repository.

---

# 7. Differential Expression Analysis

## Methods

Differential gene expression between BHI and serum conditions was analysed using DESeq2 in R.

The analysis used three biological replicates for each condition. The count matrix generated from HTSeq-count was used as input, and the experimental design was based on growth condition.

The DESeq2 analysis produced normalised expression comparisons and statistical estimates for serum relative to BHI.

Genes were classified as significantly differentially expressed when:

- adjusted p-value < 0.05
- |log2 fold change| > 1

A PCA plot was generated to examine the overall relationship between samples, and a volcano plot was used to visualise the magnitude and statistical significance of differential expression.

Gene annotations from the E745 GFF file were used to label selected strongly differentially expressed genes.

**Complete R code:** `code/08_differential_expression.R`

## Results

### PCA

<img width="800" height="220" alt="pca" src="https://github.com/user-attachments/assets/54cc7e55-a023-4586-8135-926f5cdcb6e4" />

**Observation:** The BHI and serum samples occupy clearly separated positions in the PCA, showing that the overall expression profiles differ between the two growth conditions.

There is a large difference in gene expression between the BHI and serum groups, with a clear separation of samples.

### Volcano plot

<img width="800" height="515" alt="VO" src="https://github.com/user-attachments/assets/b3d3a1ad-ace2-424a-a7ea-f35f16e57ce0" />

**Observation:** The volcano plot contains significant genes on both sides of zero, indicating both increased and decreased expression in serum relative to BHI. Several of the strongly upregulated genes belong to nucleotide biosynthesis and carbohydrate transport pathways.

Red points are genes significantly upregulated in serum, including the pur operon (`purD`, `purH`, `purL`, `purC`, `purQ`, `purM`), pyrimidine synthesis genes (`pyrK_2`, `pyrF`, `pyrD`), and PTS sugar transporters (`manY_2`, `manZ_3`, `ptsL`).

### Output files

The main outputs from the analysis were:

- `PCA_plot.pdf`
- `Volcano_plot_publication.pdf`
- `DESeq2_all_genes.txt`
- `Extreme_volcano_genes.txt`

## Discussion

The PCA shows a clear difference between the overall transcriptional profiles of bacteria grown in BHI and serum.

The differential expression results indicate that growth in serum is associated with changes in genes involved in nucleotide biosynthesis and carbohydrate transport.

In particular, several genes involved in purine and pyrimidine biosynthesis and the PTS system showed increased expression in serum.

These results provide evidence that *E. faecium* E745 changes its transcriptional programme in response to the serum environment.

A detailed comparison of these results with Zhang et al. (2017) is presented separately in the discussion of the biological findings.

---

# 8. Tn-seq Analysis

## Methods

Tn-seq reads from BHI, serum and human serum conditions were aligned against the assembled E745 genome using Bowtie2.

SAMtools was used to sort and index the resulting alignments.

Potential TA insertion sites were identified in the assembled genome, and read coverage at these positions was extracted to generate a Tn-seq count matrix.

**Code:** `code/09_tnseq_analysis.sh`

## Results

### Alignment rates

| Condition | Alignment rate |
|---|---:|
| BHI | 1.01% |
| Serum | 1.07% |
| Human serum | 1.28% |

A final matrix containing insertion-site counts across the three conditions was generated:

`TN_SEQ_FINAL_MATRIX.txt`

The matrix is available in the GitHub repository.

### Note

The Tn-seq analysis was treated as an additional analysis and was not used as the primary basis for the RNA-seq differential expression results.

---

# Summary

The analysis workflow successfully reconstructed and characterised the *Enterococcus faecium* E745 genome and examined its transcriptional response to growth in serum.

The PacBio assembly produced a 3.14 Mb genome with an N50 of 2.76 Mb and L50 of 1. Genome annotation identified 3,118 CDS features.

RNA-seq quality control demonstrated improved read quality and strongly reduced adapter contamination after preprocessing. More than 93% of RNA-seq reads aligned to the assembled genome across all six samples.

Differential expression analysis showed a clear separation between BHI and serum samples and identified changes in genes associated with nucleotide biosynthesis and carbohydrate transport.

The biological interpretation of these findings and their relationship to the results reported by Zhang et al. (2017) are discussed separately.