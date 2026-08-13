# Grade 4 Questions

### 1. How is the quality of your data?

The raw RNA-seq data had generally good quality. In the representative fastp result, 97.03% of bases were Q20 and 92.80% were Q30 before trimming. FastQC mainly showed problems towards the 3' end and clear adapter contamination.

### 2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

The clearest problem in my FastQC result was adapter contamination. The Illumina Universal Adapter signal increased towards the 3' end and reached about 44% in the representative sample. If these sequences are kept, they can reduce mapping accuracy or produce incorrect alignments.

### 3. How many reads have been discarded after trimming?

In the representative fastp result, the number of reads decreased from 46,480,354 to 41,080,716.

Therefore, 5,399,638 reads were removed, which is about 11.6% of the original reads.

### 4. How can this affect your future analyses and results?

Trimming removes low-quality and adapter-containing sequence, which can improve mapping. However, trimming also removes some data, so using very strict filtering could reduce coverage. In my data, about 88.4% of the reads were retained.

### 5. How is the quality of your data after trimming?

The quality improved after trimming. Q20 increased from 97.03% to 98.62% and Q30 increased from 92.80% to 95.29%. The FastQC plots also showed a strong reduction in adapter content.

### 6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?

I did not use the LEADING, TRAILING or SLIDINGWINDOW parameters because I used fastp rather than Trimmomatic.

For fastp, I used a minimum Phred quality threshold of 20 and a minimum read length of 50 bp:

`--qualified_quality_phred 20 --length_required 50`

I chose Q20 to remove lower-quality sequence without making the filtering too strict.

### 7. What information can you get from the plots and reports given by the assembler?

The assembly reports give information about genome size, number of contigs and assembly contiguity. My assembly contained 9 contigs with a total length of 3.14 Mb. The N50 was 2,763,566 bp and L50 was 1.

### 8. What intermediate steps generate informative output about the assembly?

Canu produces logs and intermediate files during correction, trimming and assembly. I also used QUAST after assembly to obtain statistics such as total length, number of contigs, N50 and L50.

### 9. How many contigs do you expect? How many do you obtain?

For a bacterial genome I expected a small number of large contigs, ideally approaching a complete chromosome and possible plasmids. My Canu assembly produced 9 contigs. One contig was much larger than the others at 2,763,566 bp.

### 10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?

I would not expect exactly the same result because assemblers use different algorithms and parameters for read correction and assembly.

In this project I used Canu for the final PacBio assembly, so I did not make a direct numerical comparison between different assemblers.

### 11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?

A k-mer is a sequence of length *k* taken from a sequencing read.

Small k-mers give more overlaps and can help connect reads, but repeats can make the assembly ambiguous. Large k-mers are more specific, but they require enough read length and coverage and are more sensitive to sequencing errors.

### 12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Read correction tries to identify and correct sequencing errors before the final assembly. This is especially useful for long reads because errors in the reads can otherwise make correct overlaps harder to identify.

### 13. How does your assembly compare with the reference assembly? What could have caused the differences?

My MUMmer comparison showed overall similarity but also possible large inversions or rearrangements compared with the reference genome.

These differences could represent real differences between strains, but assembly errors or differences in the reference sequence could also contribute. Therefore, I would not interpret every difference in the dot plot as a biological rearrangement without further validation.

### 14. Do you think your assembly is better/worse than the public one?

I cannot say that it is better than the public reference only from these results. My assembly is quite contiguous, with N50 = 2,763,566 bp and L50 = 1, but it still contains 9 contigs.

I would describe it as a good draft assembly rather than claim that it is better than the public genome.

### 15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?

Prokka detected protein-coding sequences and RNA features. In my assembly it identified 3,118 CDS, 70 tRNAs and 1 tmRNA.

I would be more careful with predicted protein functions than with simply identifying conserved RNA features, because automatic functional annotation depends on similarity to existing database entries.

### 16. How can you evaluate the quality of the obtained functional annotation?

I can compare the predicted genes with known proteins and conserved genes from related *E. faecium* genomes. I can also check whether the number and types of annotated features are reasonable for this organism.

Automatic annotation is useful as a starting point, but uncertain genes may require additional database searches or manual checking.

### 17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

My Prokka annotation detected 3,118 CDS, 70 tRNAs and 1 tmRNA.

These are the values obtained from my own assembly. A direct comparison with the exact annotation numbers reported by Zhang et al. should use the same feature definitions and annotation method, since different genome versions or annotation pipelines can produce somewhat different numbers.

### 18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

I did not calculate the exact number of hypothetical proteins in my current analysis, so I cannot give a reliable number here.

A protein is often labelled as hypothetical when a coding sequence can be predicted but there is not enough evidence to assign a specific function. I could investigate these proteins further using sequence similarity and conserved-domain databases.

### 19. What percentage of your reads map back to your contigs? Why do you think that is?

RNA-seq mapping was high in all six samples:

- BHI: 94.82%, 95.96%, 95.58%
- Serum: 95.96%, 95.58%, 93.92%

This means that most RNA-seq reads could be aligned to my E745 assembly, which supports a good match between the RNA-seq data and the assembled genome.

### 20. What do you interpret from your read coverage differences across the genome?

Read coverage is not expected to be uniform for RNA-seq because different genes have different expression levels.

Regions with high RNA-seq coverage can represent highly expressed genes, while low or absent coverage can represent genes with low expression under that condition. Therefore, RNA-seq coverage should not be interpreted simply as genome assembly coverage.

### 21. Do you see big differences between replicates?

I did not see a major mapping-rate difference between replicates: all six samples were between 93.92% and 95.96%.

The PCA is more informative for expression differences. Replicates from the same condition group together, while BHI and serum samples separate clearly.

### 22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?

The read counts are not evenly distributed because some genes have many reads while others have few or zero reads.

I did not include a read-count histogram in my current analysis, so I cannot give an exact percentage of expressed genes from that plot. I would also avoid using one arbitrary raw-count cutoff because read count depends on sequencing depth and gene length.

### 23. If your expression results differ from those in the published article, why could it be?

Differences can come from the analysis pipeline, genome assembly, annotation, filtering and statistical thresholds.

For example, my analysis used my own Canu assembly, Prokka annotation, fastp preprocessing, HISAT2 mapping and DESeq2 analysis. These choices do not necessarily reproduce every step of the published pipeline exactly.

### 24. How do the different samples and replicates cluster together?

The PCA shows a clear separation between the BHI and serum groups. Replicates from the same condition are closer to each other than to samples from the other condition.

This suggests that growth condition is an important source of variation in the expression data.

### 25. How did you sort your differential expression results? Why?

I focused on both statistical significance and fold change.

I used adjusted p-value < 0.05 and |log2 fold change| > 1 to identify significant genes. This avoids selecting genes only because they have a large fold change but weak statistical support.

### 26. Do you need a normalization step? What would you normalize against? Does DESeq do it?

Yes. The samples can have different library sizes, so raw counts should not be compared directly.

DESeq2 performs normalization using size factors estimated from the count data before differential expression testing.

### 27. What would you do to increase the statistical power of your expression analysis?

I would mainly increase the number of biological replicates. More biological replicates give a better estimate of biological variation and therefore improve statistical power.

Higher sequencing depth can also help, especially for genes with low read counts.

---

# Grade 5 Questions

## Assembly evaluation extra methods (MUMmerplot / Synteny)

### 1. Which BUSCO dataset did you use in your analysis and why?

I did not run BUSCO in my final analysis. I used QUAST for assembly statistics and MUMmer for genome comparison.

Therefore, I should not claim a BUSCO dataset or BUSCO completeness result that I did not obtain.

### 2. Identify one BUSCO gene marked as “Fragmented”. Why do you think it was marked as fragmented?

I cannot identify a fragmented BUSCO gene because BUSCO was not run in my analysis.

In general, a BUSCO can be classified as fragmented when only part of the expected conserved gene is found, for example because the gene lies near an assembly break or because the sequence is incomplete.

### 3. Identify one BUSCO gene marked as “Multi-copy.” How many copies are present, and what is the function of this gene?

I cannot give a gene name or copy number from my own results because I did not run BUSCO.

A duplicated BUSCO result would mean that more than one sufficiently complete copy of an ortholog expected to be single-copy was detected.

### 4. How did you filter the alignments for your synteny plot?

I generated the whole-genome alignment with `nucmer` and plotted the resulting delta file with `mummerplot --layout`.

I did not apply an additional `delta-filter` step, so the plot represents the nucmer alignments rather than a separately filtered set.

### 5. What type of rearrangements can you see in your synteny plot?

The E745 self-alignment mainly shows a clean diagonal.

Compared with the reference genome, the dot plot contains alignment blocks with different orientations. These patterns are consistent with possible large inversions or other genome rearrangements, although additional analysis would be needed to confirm their exact breakpoints.

---

## Identify essential genes for growth in human serum based on the Tn-Seq data analysis

### 1. How did the authors get the data from the Tn-Seq analysis? What type of data is it?

Tn-seq uses a population containing transposon insertions at many genomic positions. After growth under a condition, sequencing is used to measure the abundance of insertion mutants.

The resulting data are read counts associated with transposon insertion sites, which can then be compared between conditions.

### 2. What is the goal of the Tn-Seq analysis?

The goal is to find genes in which disruption reduces bacterial fitness under a particular condition.

For this project, the biological question is which genes contribute to *E. faecium* growth or survival in human serum.

### 3. Which genes seem to be important for E. faecium to grow in human serum? Attach a plot that supports your conclusion, analyze it and explain briefly your workflow.

My current Tn-seq workflow mapped the BHI, serum and human-serum reads and generated the insertion-site count matrix `TN_SEQ_FINAL_MATRIX.txt`.

However, I have not yet performed a gene-level statistical comparison that would allow me to reliably call specific genes essential for growth in human serum. Therefore, the current matrix alone is not enough to conclude that a particular gene is essential.

The RNA-seq analysis separately showed increased expression of several nucleotide-biosynthesis genes (`purD`, `purH`, `purL`, `purC`, `purQ`, `purM`) and PTS-associated genes in serum, but increased RNA expression is not the same evidence as Tn-seq essentiality.