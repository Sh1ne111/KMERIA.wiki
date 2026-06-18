#### Post-GWAS analyses

KMERIA provides several post-GWAS analysis functionalities. These include:

* Mapping k-mers to a reference genome (Naive Approach).

* Identifying and mapping the source reads (from raw FASTQ or aligned BAMs) containing those k-mers.

* Aligning these extracted reads to either a linear reference or a graph-based pangenome.

When a k-mer is found to be associated with a phenotype, a common next step is to identify the original short reads it came from. This process helps pinpoint the genomic context. KMERIA simplifies this:

First, you identify the k-mers of interest (e.g., from an association test results file).

Then, you use the **kmeria fkr** command to scan the raw read files (FASTQ) for the samples. This command efficiently extracts the read pairs containing one or more k-mers of interest.

For detailed usage and additional functionalities, please refer to the **kmeria --help** documentation.


#### BLAST-based Mapping of Associated k-mers (Naive Approach)
This method provides a quick way to find the approximate genomic location of the k-mers themselves.
```
# ===================================================================================
# Define the association results file (assoc_file)
# This file is extracted from the full association output (e.g., from bimbamAsso
# or gemma) by filtering for significant k‑mers based on p‑value. To retain
# enough loci for a clear Manhattan plot, we recommend using a threshold of
# P-value < 1.0e‑4. The file should contain at least k‑mer identifier and its p‑value
# in the appropriate columns (see extraction examples below).
# ===================================================================================

assoc_file="asso_thres1e-4.txt"

# Create a FASTA file from significant k-mers (assumes header line)
# We extract the k-mer (column 1) and its p-value (column 3 in bimbamAsso result)
awk '$3 < 1e-4' all_assoc_results > $assoc_file
awk '{printf ">asso_kmer%d_%s\n%s\n", NR, $3, $1}' "$assoc_file" > sigkmer.assoc.fasta

# Or extract the k-mer (column 2) and its p-value (column 12 in GEMMA result)  
awk '$12 < 1e-4' all_assoc_results > $assoc_file
awk '{printf ">asso_kmer%d_%s\n%s\n", NR, $12, $2}' "$assoc_file" > sigkmer.assoc.fasta

# BLAST k-mers against the monoploid reference genome database
blastn -query sigkmer.assoc.fasta \
       -db dbname \
       -out sigkmer.assoc.blastn \
       -evalue 1e-3 \
       -word_size 9 \
       -outfmt 6 \
       -num_threads 8

# Filter BLAST results:
# 1. Remove hits to unplaced contigs/scaffolds (e.g., Chr00, tig, scaf)
grep -vE 'Chr00|tig|scaf' sigkmer.assoc.blastn | awk '!a[$1]++' > sigkmer.assoc.blastn.filter

# Reformat for plotting (example)
awk '{print $1"\t"$2"\t"$9"\t"$10}' sigkmer.assoc.blastn.filter | sort -k2,2 -k3,3n > sigkmer.blastn.genome.coord
awk -F '_|\t' '{print $1"_"$2"\t"$4"\t"$5"\t"$3}' sigkmer.blastn.genome.coord > sigkmer.assoc.blastn.plot.txt
```

#### Pangenome Graph-based Read Mapping
This approach uses the reads containing the associated k-mers to achieve more precise mapping on a pangenome graph.
```
# Define the association results file
assoc_file="asso_thres1e-4.txt"

# Create a FASTA file from significant k-mers (assumes header line)
# We extract the k-mer (column 1) and its p-value (column 3 in bimbamAsso result)
awk '{printf ">asso_kmer%d_%s\n%s\n", NR, $3, $1}' "$assoc_file" > sigkmer.assoc.fasta

# Or extract the k-mer (column 2) and its p-value (column 12 in GEMMA result)
awk '{printf ">asso_kmer%d_%s\n%s\n", NR, $12, $2}' "$assoc_file" > sigkmer.assoc.fasta


# Extract reads containing significant k-mers from each sample using 'kmeria fkr'
# Usage: kmeria fkr <reads1.fq.gz> <reads2.fq.gz> <kmer.fasta> <kmer_size> <output_prefix>

kmeria fkr Reseq/sample1_r1.fq.gz Reseq/sample1_r2.fq.gz sigkmer.assoc.fasta 31 sample1_sigkmer_asso
kmeria fkr Reseq/sample2_r1.fq.gz Reseq/sample2_r2.fq.gz sigkmer.assoc.fasta 31 sample2_sigkmer_asso
...
kmeria fkr Reseq/sampleN_r1.fq.gz Reseq/sampleN_r2.fq.gz sigkmer.assoc.fasta 31 sampleN_sigkmer_asso

#Merge all extracted read files
cat *_sigkmer_asso_r1.fastq > trait_assoc_r1.fastq
cat *_sigkmer_asso_r2.fastq > trait_assoc_r2.fastq

# Map the associated reads to the graph-based pangenome
minigraph -x sr -t $threads pangenome.gfa trait_assoc_r1.fastq trait_assoc_r2.fastq -o trait_aln.gaf

#Process the GAF output to generate files for a Manhattan plot.

 ```

#### Linear Reference Genome Read Mapping
This strategy uses the associated k-mer-linked reads for high-accuracy alignment to a standard linear reference genome.
```
# Define the association results file
assoc_file="asso_thres1e-4.txt"

# Create a FASTA file from significant k-mers (assumes header line)
# We extract the k-mer (column 1) and its p-value (column 3 in bimbamAsso result)
awk '{printf ">asso_kmer%d_%s\n%s\n", NR, $3, $1}' "$assoc_file" > sigkmer.assoc.fasta

# Or extract the k-mer (column 2) and its p-value (column 12 in GEMMA result)
awk '{printf ">asso_kmer%d_%s\n%s\n", NR, $12, $2}' "$assoc_file" > sigkmer.assoc.fasta

# Extract reads containing significant k-mers from each sample using 'kmeria fkr'
# Usage: kmeria fkr <reads1.fq.gz> <reads2.fq.gz> <kmer.fasta> <kmer_size> <output_prefix>
kmeria fkr Reseq/sample1_r1.fq.gz Reseq/sample1_r2.fq.gz sigkmer.assoc.fasta 31 sample1_sigkmer_asso
kmeria fkr Reseq/sample2_r1.fq.gz Reseq/sample2_r2.fq.gz sigkmer.assoc.fasta 31 sample2_sigkmer_asso
# ... repeat for all samples ...
kmeria fkr Reseq/sampleN_r1.fq.gz Reseq/sampleN_r2.fq.gz sigkmer.assoc.fasta 31 sampleN_sigkmer_asso

# Merge all extracted read files
# Note: Ensure the glob '*' only matches the intended files
cat *_sigkmer_asso_r1.fastq > trait_assoc_r1.fastq
cat *_sigkmer_asso_r2.fastq > trait_assoc_r2.fastq

# Map the associated reads to the linear monoploid genome
minimap2 -x sr -t $threads "$reference_genome" trait_assoc_r1.fastq trait_assoc_r2.fastq -o trait_aln.paf

# Process the PAF output to generate files for a Manhattan plot.
 ```
