**kmeria_wrapper.pl** is a wrapper script for generating job scripts for the KMERIA pipeline,
with support for various job schedulers (SLURM, SGE, PBS). These scripts need to be manually
submitted to the cluster system. 
```
perl /KMERIA/scripts/kmeria_wrapper.pl --step all \
  --input /path/to/fastq_files \
  --output /path/to/kmeria_results \
  --samples sample.list \
  --threads 32 \
  --kmer 31 \
  --min-abund 5 \
  --max-abund 1000 \
  --batch-size 2 \
  # Optional, default: kmeria count
  --use-kmc \
  --kmc-memory 32 \
  --ploidy 4 \
  --depth-file /path/to/sample_depths.txt \
  --pheno /path/to/phenotypes.txt \
  --pheno-col 1 \
  # Optional: Use built-in 'bimbamAsso' instead of 'gemma'
  --use-bimbam-tools \
  --scheduler slurm \
  --queue hebhcnormal01
```