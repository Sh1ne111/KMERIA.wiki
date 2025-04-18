
**__```````````````NAME```````````````__**
    **__```````````````kmeria_wrapper.pl - A parallel wrapper for KMERIA pipeline.```````````````__**

**__```````````````SYNOPSIS```````````````__**
    **__```````````````kmeria_wrapper.pl --step <step> [options]```````````````__**

     **__```````````````Steps:```````````````__**
        **__```````````````count            Count k-mers from FASTA/FASTQ files```````````````__**
        **__```````````````kctm             Build a population-level k-mer matries```````````````__**
        **__```````````````flt              Filter the raw k-mer matries```````````````__**
        **__```````````````m2b              Convert k-mer count matries to dosage (BIMBAM) format```````````````__**
        **__```````````````asso             Conduct a k-mer association study```````````````__**
        **__```````````````all              Run the complete KMERIA pipeline```````````````__**

     **__```````````````Global Options:```````````````__**
       **__```````````````--help|-h                    Show detailed help message```````````````__**
       **__```````````````--threads|-t      [INT]      Number of threads per job [default: 16]```````````````__**
       **__```````````````--step            [STR]      Pipeline step to run (required)```````````````__**
       **__```````````````--scheduler|-s    [STR]      Job scheduler (local, slurm, sge, pbs) [default: local]```````````````__**
       **__```````````````--samples         [FILE]     File containing list of samples (one per line)```````````````__**
       **__```````````````--queue|-q        [STR]      Queue/Partition for job submission [default: normal]```````````````__**
       **__```````````````--memory|-m       [STR]      Memory per job [default: 32G]```````````````__**
       **__```````````````--time            [STR]      Time limit for job [default: 720:00:00]```````````````__**

    **__```````````````Command-specific options:```````````````__**

     **__```````````````For 'count':   ```````````````__**
       **__```````````````--input|-i        [DIR]       Directory with FASTQ files or a list file of samples```````````````__**
       **__```````````````--output|-o       [DIR]       Output directory [default: current directory]```````````````__**
       **__```````````````--kmer|-k         [INT]       K-mer size [default: 31]```````````````__**
       **__```````````````--min-abund|-c    [INT]       Minimum k-mer abundance [default: 5]```````````````__**
       **__```````````````--max-abund|-C    [INT]       Maximum k-mer abundance [default: 1000]```````````````__**
       **__```````````````--batch_size|-b   [INT]       Number of samples to process in each batch (default: 50)```````````````__**
       **__```````````````--use-kmc                     Use KMC instead of KMERIA for k-mer counting```````````````__**
       **__```````````````--kmc-memory      [INT]       Memory allocation for KMC in GB [default: 32]```````````````__**
 
     **__```````````````For 'kctm' or 'kctm2':```````````````__**
       **__```````````````--input|-i        [DIR]       Directory with k-mer count files```````````````__**
       **__```````````````--output|-o       [DIR]       Output directory for k-mer matrices```````````````__**
       **__```````````````--min-recur       [INT]       Minimum recurrence number of k-mer [1], common recurrence ratio: 20-50%```````````````__**
       **__```````````````--use-kctm2                   Same function as kctm but faster```````````````__**

     **__```````````````For 'flt':```````````````__**
       **__```````````````--input|-i        [DIR]       Directory with k-mer abundance matrices```````````````__**
       **__```````````````--output|-o       [DIR]       Output directory for filtered matrices```````````````__**
       **__```````````````--max-abund|-C    [INT]       Maximum k-mer abundance [default: 1000]```````````````__**
       **__```````````````--missing         [FLOAT]     Missing ratio for kctm [default: 0.8]```````````````__**
       **__```````````````--ploidy|-p       [INT]       Genome ploidy [default: 4]```````````````__**
       **__```````````````--depth-file|-d   [FILE]      Sample depth file```````````````__**

     **__```````````````For 'm2b'```````````````__**
       **__```````````````--input|-i        [DIR]       Directory with filtered k-mer matrices```````````````__**
       **__```````````````--output|-o       [DIR]       Output directory```````````````__**

     **__```````````````For 'asso' ```````````````__**
       **__```````````````--input|-i        [DIR]       Directory with BIMBAM files```````````````__**
       **__```````````````--output|-o       [DIR]       Output directory for association results```````````````__**
       **__```````````````--covar|-c        [FILE]      Covariate file for association testing```````````````__**
       **__```````````````--kinship|-k      [STR]       Kinship matrix file```````````````__**
       **__```````````````--pheno|-s        [FILE]      Phenotype file```````````````__**
       **__```````````````--pheno-col|-n    [INT]       Phenotype column [default: 1]```````````````__**

**__```````````````DESCRIPTION```````````````__**
    **__```````````````kmeria_wrapper.pl is a wrapper script for generating job scripts for the```````````````__**
    **__```````````````KMERIA pipeline, with support for various job schedulers (SLURM, SGE,```````````````__**
    **__```````````````PBS). These scripts need to be manually submitted to the cluster system.```````````````__**

**__```````````````EXAMPLES```````````````__**
  **__```````````````Generate scripts for the complete pipeline using KMERIA```````````````__**
    **__```````````````perl /path/to/kmeria_wrapper.pl --step all \ ```````````````__**
          **__```````````````--input /path/to/fastq_files \ ```````````````__**
          **__```````````````--output /path/to/kmeria_results \ ```````````````__**
          **__```````````````--samples sample.list \ ```````````````__**
          **__```````````````--threads 32 \ ```````````````__**
          **__```````````````--memory 32G \ ```````````````__**
          **__```````````````--kmer 31 \ ```````````````__**
          **__```````````````--min-abund 5 \ ```````````````__**
          **__```````````````--max-abund 1000 \```````````````__**
          **__```````````````--batch_size 2 \ ```````````````__**
          **__```````````````--use-kmc \ ```````````````__**
          **__```````````````--use-kctm2 \ # Optional ```````````````__**
          **__```````````````--kmc-memory 32 \ # Optional ```````````````__**
          **__```````````````--ploidy 4 \ ```````````````__**
          **__```````````````--depth-file /path/to/sample_depths.txt \ ```````````````__**
          **__```````````````--pheno /path/to/phenotypes.txt \ ```````````````__**
          **__```````````````--pheno-col 1 \ ```````````````__**
          **__```````````````--scheduler slurm \ ```````````````__**
          **__```````````````--queue hebhcnormal01```````````````__**

  **__```````````````Count k-mers for multiple samples in parallel using KMERIA```````````````__**
    **__```````````````perl /path/to/kmeria_wrapper.pl --step count \ ```````````````__**
          **__```````````````--input/path/to/fastq_files \ ```````````````__**
          **__```````````````--output /path/to/output/kmer_counts \ ```````````````__**
          **__```````````````--threads 32 \ ```````````````__**
          **__```````````````--memory 32G \ ```````````````__**
          **__```````````````--kmer 31 \ ```````````````__**
          **__```````````````--min-abund 5 \ --max-abund 1000 \```````````````__**
          **__```````````````--batch_size 2 \ ```````````````__**
          **__```````````````--use-kmc \ Optional ```````````````__**
          **__```````````````--kmc-memory 32 \ ```````````````__**
          **__```````````````--scheduler slurm \ ```````````````__**
          **__```````````````--queue hebhcnormal01 # queue name```````````````__**

**__```````````````REQUIREMENTS```````````````__**
    **__```````````````- KMERIA (https://github.com/Sh1ne111/KMERIA) - KMC```````````````__**
    **__```````````````(https://github.com/refresh-bio/KMC) - optional, for KMC counting mode -```````````````__**
    **__```````````````Perl modules: Getopt::Long, File::Basename, File::Path, Cwd, Pod::Usage -```````````````__**
    **__```````````````Job schedulers (optional): SLURM, SGE, or PBS - pigz (for parallel```````````````__**
    **__```````````````compression)```````````````__**

**__```````````````AUTHOR```````````````__**
    **__```````````````KMERIA by Chen Shuai (chensss1209@gmail.com)* * ```````````````__**
