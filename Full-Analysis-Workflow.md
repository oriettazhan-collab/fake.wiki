# Analysis Pipeline


## 0. Reads Quality Control & Trimming

### 0.1 FastQC before trimming
```bash
module load FastQC/0.12.1-Java-17
module load fastp
fastqc ../raw_data/RNA-Seq_BH/*.fastq.gz -o qc_raw/
fastqc ../raw_data/RNA-Seq_Serum/*.fastq.gz -o qc_raw/
```

### 0.2 Directory Setup
```bash
# Navigate to project directory
cd /home/zhanji/genome_analyses

# Create output directories
mkdir -p qc_raw
mkdir -p trimmed_reads
mkdir -p qc_trimmed
```

### 0.3 Quality Control Before Trimming
```bash
fastqc raw_data/RNA-Seq_BH/raw/*.fastq.gz -o qc_raw/
```
Output directory: qc_raw/

### 0.4 Read Trimming with fastp
```bash
for f1 in raw_data/RNA-Seq_BH/raw/*_1.fastq.gz; do
    f2=${f1/_1.fastq.gz/_2.fastq.gz}
    base=$(basename $f1 _1.fastq.gz)
    fastp -i $f1 -I $f2 \
    -o trimmed_reads/${base}_1_trim.fastq.gz \
    -O trimmed_reads/${base}_2_trim.fastq.gz \
    --qualified_quality_phred 20 \
    --length_required 50
done
```

### 0.5 Quality Control After Trimming
```bash
fastqc trimmed_reads/*.fastq.gz -o qc_trimmed/
```
### 0.6 Results (Representative Sample: ERR1797972)
Post-trimming Basic Statistics
*  Filename: ERR1797972_1_trim.fastq.gz
*  Total Sequences: 23,711,726
*  Total Bases: 2 Gbp
*  Poor quality sequences: 0
*  Sequence length: 50–100 bp
*  GC content: 41%
Quality Summary
All bases show Phred scores ≥ Q36, consistently in the green quality range.
No adapter contamination or low-quality tails detected after trimming.
Other samples (ERR1797973, ERR1797974) showed similar results.



The full reads preprocessing pipeline was successfully completed:
FastQC before trimming
Trimming with fastp (quality ≥ Q20, length ≥ 50 bp)
FastQC after trimming
All low-quality regions and adapters were removed. Clean reads passed quality control and are ready for alignment and downstream analysis.

## 1. Genome Assembly (Canu + PacBio)

### Load module

```bash
module load canu
```

### Run assembly

```bash
canu \
-p E745 \
-d assembly_output \
genomeSize=3.0m \
-pacbio ../raw_data/PacBio/*.fastq.gz \
useGrid=false maxThreads=4 \
bamOutput=false
```

### Assembly statistics

- Contigs: 9
- Total length: 3.14 Mb
- Longest contig: 2,763,566 bp
- N50: 2,763,566 bp
- L50: 1
- GC content: 37.79%

The Canu assembly produced a highly contiguous E745 genome, with a total length of 3.14 Mb and an N50 of 2.76 Mb, indicating the main contig nearly covers the entire genome.

---

## 2. Assembly Quality Control (QUAST)

```bash
module load QUAST/5.3.0-gfbf-2024a
quast -o quast_result E745.contigs.fasta
```

### Output

- `quast_result/report.txt`

### Result

- Excellent completeness, continuity, and quality.

---

## 3. Genome Annotation (Prokka)

```bash
module load prokka
prokka --outdir prokka_annotation --prefix E745 --force E745.contigs.fasta
```

### Annotation summary

- CDS: 3118
- tRNA: 70
- tmRNA: 1



### Key output

- `E745.gff`

Prokka successfully annotated the E745 genome, identifying 3118 protein-coding genes and 70 tRNAs, providing a reliable reference for subsequent RNA-seq and Tn-seq analyses.

---

## 4. Synteny & Comparison (MUMmerplot)

### Self-alignment

```bash
module load MUMmer/4.0.1-GCCcore-13.3.0

nucmer --prefix=e745_self E745.contigs.fasta E745.contigs.fasta

mummerplot --png --prefix=e745_self --layout e745_self.delta
```

### Compare with *E. faecium* reference

```bash
wget -O e_faecium.fna "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=CP003351.1&rettype=fasta&retmode=text"

nucmer --prefix=e745_vs_ef e_faecium.fna E745.contigs.fasta

mummerplot --png --prefix=e745_vs_ef --layout e745_vs_ef.delta
```
---
<img width="400" height="400" alt="e745_self" src="https://github.com/user-attachments/assets/b603dc26-a097-425e-8cff-6b9529f2209c" />
<img width="400" height="400" alt="e745_vs_ef" src="https://github.com/user-attachments/assets/4f9ab563-c45e-4aa2-8510-4d864ddfd215" />

The left self-alignment plot’s clean purple diagonal confirms the E745 genome assembly is structurally sound and highly contiguous.

The right synteny plot shows large inversions and rearrangements compared to the reference strain.


---
## 5.0 RNA‑seq Quality Control & Trimming
```bash
module load FastQC/0.12.1-Java-17
module load fastp
```

# FastQC before trimming on raw RNA‑seq reads
fastqc raw_data/RNA-Seq_BH/*.fastq.gz -o qc_raw/
fastqc raw_data/RNA-Seq_Serum/*.fastq.gz -o qc_raw/

# Directory Setup
```bash
cd /home/zhanji/genome_analyses
mkdir -p qc_raw
mkdir -p trimmed_reads
mkdir -p qc_trimmed
```

# fastp trimming Q≥20, minimal read length 50 bp
```bash
for f1 in raw_data/RNA-Seq_BH/*_1.fastq.gz; do
    f2=${f1/_1.fastq.gz/_2.fastq.gz}
    base=$(basename $f1 _1.fastq.gz)
    fastp -i $f1 -I $f2 \
    -o trimmed_reads/${base}_1_trim.fastq.gz \
    -O trimmed_reads/${base}_2_trim.fastq.gz \
    --qualified_quality_phred 20 \
    --length_required 50
done
```
# FastQC after trimming on cleaned RNA‑seq reads
fastqc trimmed_reads/*.fastq.gz -o qc_trimmed/

Output directories
qc_raw/: FastQC reports for raw untrimmed RNA‑seq reads
trimmed_reads/: fastp filtered clean RNA‑seq paired‑end reads
qc_trimmed/: FastQC reports for trimmed RNA‑seq reads

Results (Representative Sample: ERR1797972)
Observation before trimming:
Raw RNA‑seq reads showed gradual per‑base quality drop towards the 3' end, with residual adapter sequences detected.

Observation after trimming:
Total Sequences: 23,711,726
Total Bases: 2 Gbp
Poor quality sequences: 0
Sequence length: 50–100 bp
GC content: 41%
Quality Summary: All bases show Phred scores ≥ Q36, consistently within high‑quality green range. No adapter contamination or low‑quality tails remain after trimming.
Other RNA‑seq samples ERR1797969, ERR1797970, ERR1797971, ERR1797973, ERR1797974 return comparable QC profiles.

Figure caption: Basic statistics and per‑base quality plot for ERR1797972 after trimming, illustrating uniform high Phred scores across read length.

Discussion
Expected outcome:
Trimming aims to remove sequencing adapters and low‑quality terminal bases, retaining high‑quality RNA‑seq reads ready for genome mapping.

What I found:
Side‑by‑side FastQC comparison shows clear quality improvement after filtering. Low‑quality 3' tails and adapter artefacts present in raw RNA‑seq reads are eliminated. GC‑content of 41% matches the *E. faecium* genome.

Reason for observations:
Illumina RNA‑seq data commonly exhibits 3'‑end quality decay and leftover adapters from library preparation. Q20 filtering and 50 bp length threshold successfully remove these sequencing artefacts.

Following Zhang et al. (2017), high‑quality trimmed RNA‑seq reads are produced for downstream HISAT2 mapping and gene‑expression quantification.

## 5. RNA-seq Mapping (HISAT2)

### Build index

```bash
hisat2-build E745.contigs.fasta E745_index
```

### Map BHI samples

```bash
# BHI rep1
hisat2 -p 4 -x E745_index \
-1 ../raw_data/RNA-Seq_BH/trimmed/trim_paired_ERR1797972_pass_1.fastq.gz \
-2 ../raw_data/RNA-Seq_BH/trimmed/trim_paired_ERR1797972_pass_2.fastq.gz | \
samtools sort -@4 -o BHI_rep1.bam

# BHI rep2
hisat2 -p 4 -x E745_index \
-1 ../raw_data/RNA-Seq_BH/trimmed/trim_paired_ERR1797973_pass_1.fastq.gz \
-2 ../raw_data/RNA-Seq_BH/trimmed/trim_paired_ERR1797973_pass_2.fastq.gz | \
samtools sort -@4 -o BHI_rep2.bam

# BHI rep3
hisat2 -p 4 -x E745_index \
-1 ../raw_data/RNA-Seq_BH/trimmed/trim_paired_ERR1797974_pass_1.fastq.gz \
-2 ../raw_data/RNA-Seq_BH/trimmed/trim_paired_ERR1797974_pass_2.fastq.gz | \
samtools sort -@4 -o BHI_rep3.bam
```

### Map Serum samples

```bash
# Serum rep1
hisat2 -p 4 -x E745_index \
-1 ../raw_data/RNA-Seq_Serum/trimmed/trim_paired_ERR1797969_pass_1.fastq.gz \
-2 ../raw_data/RNA-Seq_Serum/trimmed/trim_paired_ERR1797969_pass_2.fastq.gz | \
samtools sort -@4 -o Serum_rep1.bam

# Serum rep2
hisat2 -p 4 -x E745_index \
-1 ../raw_data/RNA-Seq_Serum/trimmed/trim_paired_ERR1797970_pass_1.fastq.gz \
-2 ../raw_data/RNA-Seq_Serum/trimmed/trim_paired_ERR1797970_pass_2.fastq.gz | \
samtools sort -@4 -o Serum_rep2.bam

# Serum rep3
hisat2 -p 4 -x E745_index \
-1 ../raw_data/RNA-Seq_Serum/trimmed/trim_paired_ERR1797971_pass_1.fastq.gz \
-2 ../raw_data/RNA-Seq_Serum/trimmed/trim_paired_ERR1797971_pass_2.fastq.gz | \
samtools sort -@4 -o Serum_rep3.bam
```

### Index BAM files

```bash
samtools index BHI_rep1.bam
samtools index BHI_rep2.bam
samtools index BHI_rep3.bam

samtools index Serum_rep1.bam
samtools index Serum_rep2.bam
samtools index Serum_rep3.bam
```

### Alignment rates

- BHI: 94.82%, 95.96%, 95.58%
- Serum: 95.96%, 95.58%, 93.92%

### Result

- All alignment rates >93%, indicating excellent mapping quality.

---

## 6. Read Counting (htseq-count)

```bash
htseq-count -f bam -r pos -t CDS -i ID BHI_rep1.bam prokka_annotation/E745.gff > count_BHI_rep1.txt

htseq-count -f bam -r pos -t CDS -i ID BHI_rep2.bam prokka_annotation/E745.gff > count_BHI_rep2.txt

htseq-count -f bam -r pos -t CDS -i ID BHI_rep3.bam prokka_annotation/E745.gff > count_BHI_rep3.txt

htseq-count -f bam -r pos -t CDS -i ID Serum_rep1.bam prokka_annotation/E745.gff > count_Serum_rep1.txt

htseq-count -f bam -r pos -t CDS -i ID Serum_rep2.bam prokka_annotation/E745.gff > count_Serum_rep2.txt

htseq-count -f bam -r pos -t CDS -i ID Serum_rep3.bam prokka_annotation/E745.gff > count_Serum_rep3.txt
```

### Build count matrix

```bash
paste count_BHI_rep1.txt count_BHI_rep2.txt count_BHI_rep3.txt \
count_Serum_rep1.txt count_Serum_rep2.txt count_Serum_rep3.txt | \
awk 'BEGIN{OFS="\t"; print "Gene_ID","BHI1","BHI2","BHI3","Serum1","Serum2","Serum3"} \
{print $1,$2,$4,$6,$8,$10,$12}' > final_count_matrix_for_R.txt
```

---

## 7. Differential Expression (DESeq2)

### Run in RStudio

```r
##############################
# 第1步：安装必须的包（仅第一次需要）
##############################

if (!require("BiocManager")) install.packages("BiocManager")

BiocManager::install("DESeq2", update = FALSE)

install.packages("ggplot2")
install.packages("ggrepel")
install.packages("dplyr")
install.packages("stringr")

##############################

library(DESeq2)
library(ggplot2)
library(ggrepel)
library(dplyr)
library(stringr)

setwd("C:/Users/orietta.zhan/Desktop/G A")


count_data <- read.table(
  "final_count_matrix_for_R.txt",
  header = TRUE,
  row.names = 1,
  sep = "\t"
)

############################## SAMPLE INFO


sample_info <- data.frame(
  condition = factor(c(
    "BHI",
    "BHI",
    "BHI",
    "Serum",
    "Serum",
    "Serum"
  ))
)

rownames(sample_info) <- colnames(count_data)

##############################DESeq2 分析

dds <- DESeqDataSetFromMatrix(
  countData = round(count_data),
  colData = sample_info,
  design = ~ condition
)

dds <- DESeq(dds)

res <- results(
  dds,
  contrast = c("condition", "Serum", "BHI")
)

##############################RESULT

write.table(
  res,
  "DESeq2_all_genes.txt",
  sep = "\t",
  quote = FALSE,
  row.names = TRUE
)

##############################PCA PLOT


pca_data <- rlog(dds)

pdf(
  "PCA_plot.pdf",
  width = 7,
  height = 5
)

plotPCA(
  pca_data,
  intgroup = "condition"
) +
  theme_bw() +
  ggtitle("PCA: BHI vs Serum")

dev.off()

##############################READ GFF 注释


gff <- readLines("E745_clean.gff")


gff <- gff[!grepl("^#", gff)]

#  CDS ONLY
gff_cds <- gff[grepl("\tCDS\t", gff)]
# WITHDRAW gene ID
extract_id <- function(x) {
  
  id <- str_match(
    x,
    "ID=([^;]+)"
  )[,2]
  
  return(id)
}

# gene symbol

extract_gene <- function(x) {
  
  gene <- str_match(
    x,
    "gene=([^;]+)"
  )[,2]
  
  return(gene)
}

extract_product <- function(x) {
  
  product <- str_match(
    x,
    "product=([^;]+)"
  )[,2]
  
  return(product)
}

# BUILD annotation 

annotation_df <- data.frame(
  gene_id = sapply(gff_cds, extract_id),
  gene_name = sapply(gff_cds, extract_gene),
  product = sapply(gff_cds, extract_product),
  stringsAsFactors = FALSE
)

annotation_df <- annotation_df %>%
  distinct(gene_id, .keep_all = TRUE)


res_df <- as.data.frame(res)

res_df$gene_id <- rownames(res_df)

# CONBINE annotation
res_df <- merge(
  res_df,
  annotation_df,
  by = "gene_id",
  all.x = TRUE
)

#  locus tag

res_df$label <- ifelse(
  is.na(res_df$gene_name) |
    res_df$gene_name == "",
  res_df$gene_id,
  res_df$gene_name
)

# REMOVE NA


res_df <- na.omit(res_df)
res_df$status <- "Not significant"

res_df$status[
  res_df$log2FoldChange > 1 &
    res_df$padj < 0.05
] <- "Upregulated"

res_df$status[
  res_df$log2FoldChange < -1 &
    res_df$padj < 0.05
] <- "Downregulated"



# TWO SIDE
left_genes <- res_df %>%
  filter(
    log2FoldChange <= -3,
    padj < 0.05
  ) %>%
  arrange(log2FoldChange) %>%
  head(20)

right_genes <- res_df %>%
  filter(
    log2FoldChange >= 5,
    padj < 0.05
  ) %>%
  arrange(desc(log2FoldChange)) %>%
  head(20)

label_genes <- rbind(
  left_genes,
  right_genes
)

write.table(
  label_genes,
  "Extreme_volcano_genes.txt",
  sep = "\t",
  quote = FALSE,
  row.names = FALSE
)

# VOLCANO
pdf(
  "Volcano_plot_publication.pdf",
  width = 10,
  height = 8
)

ggplot(
  res_df,
  aes(
    x = log2FoldChange,
    y = -log10(padj),
    color = status
  )
) +

geom_point(
  size = 2,
  alpha = 0.7
) +

scale_color_manual(
  values = c(
    "Upregulated" = "red",
    "Downregulated" = "blue",
    "Not significant" = "gray70"
  )
) +
  

geom_vline(
  xintercept = c(-1, 1),
  linetype = "dashed",
  color = "black"
) +
  
  geom_hline(
    yintercept = -log10(0.05),
    linetype = "dashed",
    color = "black"
  ) +
  

geom_text_repel(
  data = label_genes,
  aes(label = label),
  
  size = 4,
  
  box.padding = 0.5,
  point.padding = 0.4,
  
  segment.color = "black",
  
  max.overlaps = 100
) +

ggtitle(
  "Volcano Plot: Serum vs BHI"
) +
  

xlab("log2(Fold Change)") +
  
  ylab("-log10(Adjusted p-value)") +

theme_bw(base_size = 15) +
  
  theme(
    plot.title = element_text(
      hjust = 0.5,
      face = "bold"
    ),
    
    legend.title = element_blank(),
    
    panel.grid.minor = element_blank()
  )

dev.off()

cat("====================================\n")
cat("✅ FINISH\n")
cat("====================================\n")
cat("OUTPUT：\n")
cat("1. PCA_plot.pdf\n")
cat("2. Volcano_plot_publication.pdf\n")
cat("3. DESeq2_all_genes.txt\n")
cat("4. Extreme_volcano_genes.txt\n")
cat("====================================\n")
```

### Output

- `PCA_plot.pdf`
- `Volcano_plot.pdf`
- `DESeq2_all_genes.txt`
---
<img width="800" height="220" alt="pca" src="https://github.com/user-attachments/assets/54cc7e55-a023-4586-8135-926f5cdcb6e4" />

There is a large difference in gene expression between the BHI and serum groups, with a clear separation of samples.


<img width="800" height="515" alt="VO" src="https://github.com/user-attachments/assets/b3d3a1ad-ace2-424a-a7ea-f35f16e57ce0" />



Red points are genes significantly upregulated in serum, including the pur operon (purD, purH, purL, purC, purQ, purM), pyrimidine synthesis genes (pyrK_2, pyrF, pyrD), and PTS sugar transporters (manY_2, manZ_3, ptsL).

This volcano plot confirms that E. faecium E745 strongly upregulates nucleotide biosynthesis (purine/pyrimidine) and sugar transport (PTS system) genes to survive and grow in human serum, which matches the key findings from Zhang et al. (2017).

---

## 8. Tn-seq Analysis (Essential Genes)

### Load required modules

```bash
module load Bowtie2/2.5.4
module load SAMtools/1.22
module load BEDTools/2.31.1
```

### Build index

```bash
bowtie2-build E745.contigs.fasta E745_index_tn
```

### Align all Tn-seq samples

```bash
# BHI
bowtie2 -p 4 -x E745_index_tn \
-U ../raw_data/Tn-Seq_BHI/*.fastq.gz | \
samtools sort -@4 -o Tn_BHI.bam

samtools index Tn_BHI.bam

# Serum
bowtie2 -p 4 -x E745_index_tn \
-U ../raw_data/Tn-Seq_Serum/*.fastq.gz | \
samtools sort -@4 -o Tn_Serum.bam

samtools index Tn_Serum.bam

# HSerum
bowtie2 -p 4 -x E745_index_tn \
-U ../raw_data/Tn-Seq_HSerum/*.fastq.gz | \
samtools sort -@4 -o Tn_HSerum.bam

samtools index Tn_HSerum.bam
```

### Alignment rates

- BHI: 1.01%
- Serum: 1.07%
- HSerum: 1.28%

### Note

- Low alignment rates are expected for Tn-seq because reads are short and transposon-derived.

### Count insertion sites

```bash
cat E745.contigs.fasta | \
awk '/^>/ {if (seq!="") {print seq; seq=""}; print; next} {seq=seq$0} END {print seq}' | \
grep -v "^>" | tr -d "\n" | \
grep -a -bo "TA" | \
awk '{print $1"\t"$1+2}' > all_TA_sites.bed

coverageBed -a all_TA_sites.bed -b Tn_BHI.bam | \
awk '{print $1":"$2"-"$3"\t"$5}' > Tn_BHI_insert.txt

coverageBed -a all_TA_sites.bed -b Tn_Serum.bam | \
awk '{print $1":"$2"-"$3"\t"$5}' > Tn_Serum_insert.txt

coverageBed -a all_TA_sites.bed -b Tn_HSerum.bam | \
awk '{print $1":"$2"-"$3"\t"$5}' > Tn_HSerum_insert.txt
```

### Build final count matrix

```bash
paste Tn_BHI_insert.txt Tn_Serum_insert.txt Tn_HSerum_insert.txt | \
awk 'BEGIN{print "TA_site\tBHI\tSerum\tHSerum"} \
{print $1"\t"$2"\t"$4"\t"$6}' > TN_SEQ_FINAL_MATRIX.txt
```
The majority of zeros indicate essential genes (no viable insertions in serum), while rare counts of 1–2 mark non-essential loci where insertions were tolerated.

These results align with Zhang et al. (2017), which identified nucleotide biosynthesis and sugar transport genes as key serum fitness determinants.

Both this matrix and the RNA-seq count matrix are available as supplementary files uploaded alongside the README in the GitHub repository.

---
