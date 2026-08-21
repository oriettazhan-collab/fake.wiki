# Analysis Pipeline

This workflow was used to re-analyse the genomic and transcriptomic data from Zhang et al. (2017). The main analyses include genome assembly, assembly quality assessment, genome annotation, synteny comparison, RNA-seq quality control and preprocessing, RNA-seq mapping, read counting, differential expression analysis, and Tn-seq analysis.

---

# 1. Genome Assembly (Canu + PacBio)

## Methods

PacBio reads were assembled using Canu. The expected genome size was set to 3.0 Mb.

```bash
module load bioinfo-tools
module load canu/2.2

canu \
-p E745 \
-d 02_assembly/canu \
genomeSize=3m \
maxThreads=4 \
-pacbio raw_data/PacBio/*.fastq.gz
```

## Results

The assembly produced the following statistics:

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

The paper reported a complete chromosome of 2,765,010 bp together with six plasmids. My largest contig was 2,763,566 bp, which is very close to the chromosome size reported in the paper. However, my assembly still contained 9 contigs and had a total size of 3.14 Mb, because my assembly was not completely closed like the published genome.

---

# 2. Assembly Quality Control (QUAST)

## Methods

Assembly quality was evaluated using QUAST to obtain basic statistics describing assembly size and contiguity.

```bash
module load bioinfo-tools
module load quast

quast.py \
02_assembly/canu/E745.contigs.fasta \
-o 02_assembly/quast
```

## Results

QUAST reported:

| Metric | Result |
|---|---:|
| Number of contigs | 9 |
| Total assembly length | 3.14 Mb |
| Largest contig | 2,763,566 bp |
| N50 | 2,763,566 bp |
| L50 | 1 |

The largest contig represents a substantial proportion of the complete 3.14 Mb assembly.

## Discussion

The large N50 and L50 of 1 indicate that most of the assembled genome is contained in one major contig, supporting a highly contiguous assembly.

---

# 3. Genome Annotation (Prokka)

## Methods

The assembled E745 genome was annotated using Prokka.

```bash
module load bioinfo-tools
module load prokka

prokka \
--outdir 03_annotation/prokka \
--prefix E745 \
02_assembly/canu/E745.contigs.fasta
```

The resulting GFF annotation was also used for downstream RNA-seq read counting.

## Results

Prokka identified:

| Feature | Number |
|---|---:|
| CDS | 3,118 |
| tRNA | 70 |
| tmRNA | 1 |

The main annotation file used for downstream analysis was:

`E745.gff`

## Discussion

The annotation identified 3,118 protein-coding sequences together with 70 tRNAs and one tmRNA.

The paper reported 3,095 predicted coding sequences for E745. My result of 3,118 CDS is therefore very close, although not identical. The small difference may result from differences in the assembly and annotation workflow.

The resulting annotation provided the gene coordinates and identifiers required for downstream RNA-seq quantification.
---

# 4. Synteny & Genome Comparison (MUMmer)

## Methods

Genome structure was examined using MUMmer.

First, the assembled E745 genome was aligned against itself to evaluate the overall structure of the assembly.

```bash
module load bioinfo-tools
module load MUMmer

nucmer \
--prefix=e745_self \
02_assembly/canu/E745.contigs.fasta \
02_assembly/canu/E745.contigs.fasta

mummerplot \
--png \
--prefix=e745_self \
--layout \
e745_self.delta
```

The E745 assembly was then compared with an *E. faecium* reference genome.

```bash
nucmer \
--prefix=e745_vs_ef \
reference_genome.fasta \
02_assembly/canu/E745.contigs.fasta

mummerplot \
--png \
--prefix=e745_vs_ef \
--layout \
e745_vs_ef.delta
```

## Results

<img width="400" height="400" alt="e745_self" src="https://github.com/user-attachments/assets/b603dc26-a097-425e-8cff-6b9529f2209c" />
<img width="400" height="400" alt="e745_vs_ef" src="https://github.com/user-attachments/assets/4f9ab563-c45e-4aa2-8510-4d864ddfd215" />

**Observation:** The E745 self-alignment is dominated by a clear diagonal pattern. In contrast, comparison with the reference genome shows additional alignment patterns and changes in orientation.

The left self-alignment plot’s clean purple diagonal confirms that the E745 genome assembly is structurally sound and highly contiguous.

The right synteny plot shows large inversions and rearrangements compared with the reference strain.

## Discussion

The self-alignment is consistent with the high contiguity indicated by the assembly statistics.

The comparison against the reference genome suggests that E745 contains structural differences relative to the comparison strain, including possible large-scale rearrangements.

---

# 5. RNA-seq Analysis

## 5.1 RNA-seq Quality Control & Trimming

### Methods

FastQC was first used to assess the quality of the raw paired-end RNA-seq reads from the BHI and serum conditions.

```bash
module load FastQC/0.12.1-Java-17
module load Trimmomatic

mkdir -p qc_raw
mkdir -p trimmed_reads_trimmomatic
mkdir -p qc_trimmed_trimmomatic

fastqc raw_data/RNA-Seq_BH/*.fastq.gz -o qc_raw/
fastqc raw_data/RNA-Seq_Serum/*.fastq.gz -o qc_raw/
```

The raw FastQC reports were inspected for per-base sequence quality and adapter contamination.

Reads were then trimmed using Trimmomatic. Low-quality bases were removed from both ends, a sliding-window quality filter was applied, and very short reads were discarded.

```bash
for condition in RNA-Seq_BH RNA-Seq_Serum; do
    for f1 in raw_data/${condition}/*_1.fastq.gz; do

        f2=${f1/_1.fastq.gz/_2.fastq.gz}
        base=$(basename "$f1" _1.fastq.gz)

        trimmomatic PE \
        -threads 2 \
        "$f1" "$f2" \
        trimmed_reads_trimmomatic/${base}_1_paired.fastq.gz \
        trimmed_reads_trimmomatic/${base}_1_unpaired.fastq.gz \
        trimmed_reads_trimmomatic/${base}_2_paired.fastq.gz \
        trimmed_reads_trimmomatic/${base}_2_unpaired.fastq.gz \
        LEADING:20 \
        TRAILING:20 \
        SLIDINGWINDOW:4:20 \
        MINLEN:50
    done
done
```

The parameters were chosen to remove low-quality sequence while keeping reads of sufficient length for downstream mapping.

FastQC was repeated on the paired trimmed reads after preprocessing.

```bash
fastqc \
trimmed_reads_trimmomatic/*_paired.fastq.gz \
-o qc_trimmed_trimmomatic/
```

### Results

#### Before and after trimming

| Quality metric | Before trimming | After trimming |
|---|---:|---:|
| Total reads | 46,480,354 | 41,080,716 |
| Q20 rate | 97.03% | 98.62% |
| Q30 rate | 92.80% | 95.29% |

The number of retained reads decreased after filtering, while both Q20 and Q30 increased.

For the representative sample ERR1797972, post-trimming FastQC reported:

- Total sequences: 23,711,726
- Total bases: 2 Gbp
- Poor quality sequences: 0
- Sequence length: 50–100 bp
- GC content: 41%

### Per-base sequence quality

**Before → After**

<img width="425" height="300" alt="ERR1797972_before_per_base_quality" src="https://github.com/user-attachments/assets/7ffb5a6f-b8f0-459c-b832-572d99980a99" />

<img width="425" height="300" alt="ERR1797972_after_per_base_quality" src="https://github.com/user-attachments/assets/15679fc5-8dcb-4990-abda-3f01ea122fe2" />

**Observation:** Per-base sequence quality was generally high in the raw reads, although quality gradually decreased towards the 3' end. The retained reads remained predominantly within the high-quality range after trimming.

The overall per-base sequence quality remained high after trimming, while lower-quality bases towards the 3' end were reduced.

---

### Adapter content

**Before → After**

<img width="425" height="300" alt="ERR1797972_before_adapter_content" src="https://github.com/user-attachments/assets/67620295-4018-48b7-827b-5715da74ab2e" />

<img width="425" height="300" alt="ERR1797972_after_adapter_content" src="https://github.com/user-attachments/assets/2478fcfe-8763-49dd-a574-d833621e1c2f" />

**Observation:** Illumina Universal Adapter content increased strongly towards the 3' end of the raw reads, reaching approximately 44%. After trimming, only a small residual adapter signal remained.

Adapter contamination was strongly reduced after trimming. Illumina Universal Adapter content reached approximately 44% towards the 3' end before trimming, but only a small residual signal remained after trimming.

### Discussion

The comparison of FastQC results before and after trimming showed that preprocessing improved the RNA-seq reads.

The Q20 rate increased from 97.03% to 98.62% and the Q30 rate increased from 92.80% to 95.29%. The adapter-content comparison also shows a substantial reduction in adapter-associated sequence after trimming.

The processed reads were therefore suitable for subsequent RNA-seq alignment.

---

## 5.2 RNA-seq Mapping (HISAT2)

### Methods

HISAT2 was selected because the input data were RNA-seq reads and HISAT2 is commonly used for RNA-seq alignment. I therefore considered it a suitable tool for mapping the RNA-seq reads against the assembled E745 genome.

A HISAT2 index was first constructed from the assembled E745 genome.

```bash
module load bioinfo-tools
module load HISAT2

hisat2-build \
02_assembly/canu/E745.contigs.fasta \
E745_index
```

Trimmed paired-end reads from the three BHI replicates were aligned against the assembled genome.

```bash
for sample in ERR1797972 ERR1797973 ERR1797974; do

    hisat2 \
    -x E745_index \
    -1 raw_data/RNA-Seq_BH/trimmed/trim_paired_${sample}_pass_1.fastq.gz \
    -2 raw_data/RNA-Seq_BH/trimmed/trim_paired_${sample}_pass_2.fastq.gz \
    -S ${sample}.sam

done
```

The three serum replicates were aligned in the same way.

```bash
for sample in ERR1797969 ERR1797970 ERR1797971; do

    hisat2 \
    -x E745_index \
    -1 raw_data/RNA-Seq_Serum/trimmed/trim_paired_${sample}_pass_1.fastq.gz \
    -2 raw_data/RNA-Seq_Serum/trimmed/trim_paired_${sample}_pass_2.fastq.gz \
    -S ${sample}.sam

done
```

The resulting SAM files were converted into sorted and indexed BAM files.

```bash
module load samtools

for sample in \
ERR1797969 ERR1797970 ERR1797971 \
ERR1797972 ERR1797973 ERR1797974; do

    samtools view -bS ${sample}.sam | \
    samtools sort -o ${sample}.sorted.bam

    samtools index ${sample}.sorted.bam

done
```

### Results

| Condition | Replicate | Alignment rate |
|---|---|---:|
| BHI | 1 | 94.82% |
| BHI | 2 | 95.96% |
| BHI | 3 | 95.58% |
| Serum | 1 | 95.96% |
| Serum | 2 | 95.58% |
| Serum | 3 | 93.92% |

**Observation:** Alignment rates were consistently high across all six samples and ranged from 93.92% to 95.96%.

All six RNA-seq samples achieved alignment rates above 93%.

### Discussion

The consistently high alignment rates indicate that the RNA-seq reads mapped well to the assembled E745 genome.

Mapping performance was also similar between the BHI and serum samples, with no major condition-specific difference in overall alignment success.

---

*As an additional validation, BWA, the aligner recommended in the course manual, was also tested on ERR1797972. The same assembled E745 genome was used as the reference.*

```bash
module load BWA/0.7.19-GCCcore-13.3.0
module load SAMtools

bwa index E745.contigs.fasta

bwa mem -t 2 \
E745.contigs.fasta \
../../trimmed_reads/ERR1797972_1_trim.fastq.gz \
../../trimmed_reads/ERR1797972_2_trim.fastq.gz | \
samtools sort -@ 2 -o BWA_ERR1797972.bam

samtools index BWA_ERR1797972.bam
samtools flagstat BWA_ERR1797972.bam
```

*BWA validation result:*

| Metric | Result |
|---|---:|
| Total reads | 47,454,828 |
| Mapped reads | 46,347,945 (97.67%) |
| Properly paired reads | 45,747,742 (96.47%) |
| Singletons | 1,343 (0.00%) |

*The BWA test also produced a high mapping rate (97.67%), supporting that the RNA-seq reads map well to the assembled E745 genome. The mapping percentages from HISAT2 and BWA should not be interpreted as a direct measure of which aligner is better, since the programs use different alignment and reporting rules.*

---

# 6. Read Counting (HTSeq-count)

## Methods

Gene-level read counts were generated using HTSeq-count and the Prokka-generated GFF annotation.

```bash
module load bioinfo-tools
module load htseq

for sample in \
ERR1797969 ERR1797970 ERR1797971 \
ERR1797972 ERR1797973 ERR1797974; do

    htseq-count \
    -f bam \
    -r pos \
    -s no \
    -t CDS \
    -i ID \
    ${sample}.sorted.bam \
    03_annotation/prokka/E745.gff \
    > ${sample}.counts.txt

done
```

The individual count files were combined into a single matrix containing three BHI and three serum replicates.

```bash
paste \
ERR1797972.counts.txt \
ERR1797973.counts.txt \
ERR1797974.counts.txt \
ERR1797969.counts.txt \
ERR1797970.counts.txt \
ERR1797971.counts.txt \
> combined_counts.txt
```

The final matrix was formatted for downstream analysis in R.

## Output

The resulting count matrix contained:

- Gene ID
- BHI replicate 1
- BHI replicate 2
- BHI replicate 3
- Serum replicate 1
- Serum replicate 2
- Serum replicate 3

The final count matrix used for differential expression analysis was:

`final_count_matrix_for_R.txt`

The file is also available in the GitHub repository.

---

# 7. Differential Expression Analysis (DESeq2)

## Methods

Differential expression between the BHI and serum conditions was analysed using DESeq2 in R.

Three biological replicates were included for each condition.

The experimental design was:

`condition = BHI / Serum`

The DESeq2 comparison was:

`Serum vs BHI`

Genes were considered significantly differentially expressed when:

- adjusted p-value < 0.05
- |log2 fold change| > 1

PCA was used to examine the overall relationship between samples, while a volcano plot was generated to visualise both the magnitude and statistical significance of differential expression.

Gene information from the E745 GFF annotation was used to label selected strongly differentially expressed genes.

### Analysis code

The complete R script used for DESeq2 analysis, PCA generation, volcano plotting and gene annotation is available in the GitHub repository:

**(https://github.com/oriettazhan-collab/fake/blob/main/code/07_differential_expression.R)**

### Main output files

- `PCA_plot.pdf`
- `Volcano_plot_publication.pdf`
- `DESeq2_all_genes.txt`
- `Extreme_volcano_genes.txt`

## Results

### PCA

<img width="800" height="220" alt="pca" src="https://github.com/user-attachments/assets/54cc7e55-a023-4586-8135-926f5cdcb6e4" />

**Observation:** The BHI and serum samples are clearly separated along PC1. PC1 explains 98% of the total variance, while PC2 explains only 1%.

The three BHI replicates cluster very closely together, showing little variation within the BHI group. The serum replicates also group together on PC1, although they show slightly more variation along PC2.
---

### Volcano plot

<img width="800" height="515" alt="VO" src="https://github.com/user-attachments/assets/b3d3a1ad-ace2-424a-a7ea-f35f16e57ce0" />

**Observation:** Significant genes are present on both sides of the volcano plot, indicating both increased and decreased expression in serum relative to BHI. Several strongly upregulated genes are associated with nucleotide biosynthesis and carbohydrate transport.

Red points are genes significantly upregulated in serum, including the pur operon (`purD`, `purH`, `purL`, `purC`, `purQ`, `purM`), pyrimidine synthesis genes (`pyrK_2`, `pyrF`, `pyrD`), and PTS sugar transporters (`manY_2`, `manZ_3`, `ptsL`).

## Discussion

The PCA shows that the main source of variation is the difference between growth in BHI and serum. PC1 explains 98% of the total variance and clearly separates the two conditions, while PC2 explains only 1% and mainly reflects smaller differences between replicates.

The BHI replicates are very tightly clustered, while the serum samples show slightly more variation along PC2. However, this within-group variation is much smaller than the difference between BHI and serum.

The differential expression analysis also shows changes in genes involved in nucleotide biosynthesis and carbohydrate transport. In particular, several purine and pyrimidine biosynthesis genes and PTS-related genes were upregulated in serum.

This agrees with Zhang et al. (2017), who also reported strong transcriptional changes between BHI and serum and found that purine biosynthesis genes such as `purD`, `purH` and `purL` were upregulated during growth in serum. :contentReference[oaicite:0]{index=0}

Overall, my results show the same main biological response as the published study, although the exact statistical values are not expected to be identical.

---

# 8. Tn-seq Analysis

## Methods

Tn-seq reads from BHI, serum and human serum conditions were aligned against the assembled E745 genome using Bowtie2.

First, a Bowtie2 index was generated:

```bash
module load bioinfo-tools
module load bowtie2

bowtie2-build \
02_assembly/canu/E745.contigs.fasta \
E745_tn_index
```

The Tn-seq reads were then aligned to the assembled genome.

```bash
bowtie2 \
-x E745_tn_index \
-U raw_data/Tn-Seq_BHI/*.fastq.gz \
-S TnSeq_BHI.sam

bowtie2 \
-x E745_tn_index \
-U raw_data/Tn-Seq_Serum/*.fastq.gz \
-S TnSeq_Serum.sam

bowtie2 \
-x E745_tn_index \
-U raw_data/Tn-Seq_HSerum/*.fastq.gz \
-S TnSeq_HSerum.sam
```

The SAM files were converted into sorted and indexed BAM files.

```bash
for sample in TnSeq_BHI TnSeq_Serum TnSeq_HSerum; do

    samtools view -bS ${sample}.sam | \
    samtools sort -o ${sample}.sorted.bam

    samtools index ${sample}.sorted.bam

done
```

TA insertion sites were identified in the assembled genome, and read coverage at these sites was extracted to construct the final Tn-seq matrix.

```bash
samtools faidx 02_assembly/canu/E745.contigs.fasta

# Identify TA sites and extract read coverage
# Counts from the three conditions were subsequently
# combined into the final Tn-seq matrix.
```

## Results

### Alignment rates

| Condition | Alignment rate |
|---|---:|
| BHI | 1.01% |
| Serum | 1.07% |
| Human serum | 1.28% |

**Observation:** Mapping rates were low in all three Tn-seq conditions and were similar across BHI, serum and human serum.

The final Tn-seq insertion-site matrix was saved as:

`TN_SEQ_FINAL_MATRIX.txt`

## Discussion

The Tn-seq analysis provided an additional dataset describing transposon insertion patterns under the three growth conditions.

Because this analysis was performed as an additional component of the project, the RNA-seq differential expression analysis remains the primary analysis used to investigate the transcriptional response to serum.

---

# Summary

The PacBio assembly produced a 3.14 Mb *E. faecium* E745 genome containing nine contigs, with an N50 of 2.76 Mb and L50 of 1. Genome annotation identified 3,118 CDS features.

RNA-seq preprocessing improved Q20 and Q30 rates and strongly reduced adapter contamination. All six RNA-seq samples subsequently achieved alignment rates above 93%.

PCA showed a clear separation between bacteria grown in BHI and serum. Differential expression analysis identified changes in genes associated with nucleotide biosynthesis and carbohydrate transport, indicating a substantial transcriptional response to growth in serum.

Further biological interpretation and comparison with the original Zhang et al. (2017) study are discussed separately.