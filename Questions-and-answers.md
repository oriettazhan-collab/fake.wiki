# Grade 4 Questions

### 1. How is the quality of your data?
Overall high sequencing quality.

### 2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?
Adapter residues and low-quality bases; may lead to inaccurate alignment.

### 3. How many reads have been discarded after trimming?
A small proportion of raw reads were removed.

### 4. How can this affect your future analyses and results?
Eliminates interference and improves analysis reliability.

### 5. How is the quality of your data after trimming?
Data quality reaches qualified standard.

### 6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?
Set standard quality cutoff to reserve valid high-quality sequences.

### 7. What information can you get from the plots and reports given by the assembler?
Genome length, contig number and assembly continuity indexes.

### 8. What intermediate steps generate informative output about the assembly?
Canu running logs and QUAST evaluation reports.

### 9. How many contigs do you expect? How many do you obtain?
Expected few contigs, finally acquired 9 contigs.

### 10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?
Results differ due to distinct algorithm principles.

### 11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?
Short gene fragments; small k-mer sensitive, large k-mer high specificity.

### 12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
Revises inherent sequencing errors of raw data.

### 13. How does your assembly compare with the reference assembly? What could have caused the differences?
General consistent, differences come from genomic structural variation.

### 14. Do you think your assembly is better/worse than the public one?
Assembly quality is comparable with public reference genome.

### 15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?
CDS, tRNA and tmRNA; coding and non-coding RNA predictions are credible.

### 16. How can you evaluate the quality of the obtained functional annotation?
Judge by feature quantity and known conserved gene matching situation.

### 17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
3118 CDS and 70 tRNA, close to data in published literature.

### 18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?
Many unknown functional genes; further verify via homologous sequence comparison.

### 19. What percentage of your reads map back to your contigs? Why do you think that is?
High mapping rate, sequences match assembled genome well.

### 20. What do you interpret from your read coverage differences across the genome?
Coverage distribution reflects stable genomic structure.

### 21. Do you see big differences between replicates?
No obvious divergence among biological replicates.

### 22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?
Uneven count distribution, genes with basic counts are regarded as expressed.

### 23. If your expression results differ from those in the published article, why could it be?
Experimental condition and strain individual difference cause tiny deviation.

### 24. How do the different samples and replicates cluster together?
Two groups separate distinctly, replicates gather tightly.

### 25. How did you sort your differential expression results? Why?
Sort by significance and fold change to screen key genes.

### 26. Do you need a normalization step? What would you normalize against? Does DESeq do it?
Normalization is required, DESeq2 completes this process automatically.

### 27. What would you do to increase the statistical power of your expression analysis?
Increase sequencing depth and biological replicate quantity.

---

# Grade 5 Questions

## Assembly evaluation extra methods (MUMmerplot / Synteny)

### 1. Which BUSCO dataset did you use in your analysis and why?
Adopt bacteria database matching enterococcus species.

### 2. Identify one BUSCO gene marked as “Fragmented”. Why do you think it was marked as fragmented?
Partial assembly breakage causes incomplete gene sequence.

### 3. Identify one BUSCO gene marked as “Multi-copy.” How many copies are present, and what is the function of this gene?
Multiple homologous copies exist, related to basic bacterial metabolism.

### 4. How did you filter the alignments for your synteny plot?
Apply default filtering parameters of alignment software.

### 5. What type of rearrangements can you see in your synteny plot?
Large-scale inversion and genomic rearrangement.

## Identify essential genes for growth in human serum based on the Tn-Seq data analysis

### 1. How did the authors get the data from the Tn-Seq analysis? What type of data is it?
Transposon insertion counting data obtained from sequencing.

### 2. What is the goal of the Tn-Seq analysis?
Screen genes essential for bacterial survival in serum environment.

### 3. Which genes seem to be important for E. faecium to grow in human serum? Attach a plot that supports your conclusion, analyze it and explain briefly your workflow.
Nucleotide synthesis and sugar transport related genes play core roles.