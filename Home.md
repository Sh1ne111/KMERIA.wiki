NAME
    kmeria_wrapper.pl - A parallel wrapper for KMERIA pipeline.

SYNOPSIS
    kmeria_wrapper.pl --step <step> [options]

     Steps:
        count            Count k-mers from FASTA/FASTQ files
        kctm             Build a population-level k-mer matries
        flt              Filter the raw k-mer matries
        m2b              Convert k-mer count matries to dosage (BIMBAM) format
        asso             Conduct a k-mer association study
        all              Run the complete KMERIA pipeline

     Global Options:
       --help|-h                    Show detailed help message
       --threads|-t      [INT]      Number of threads per job [default: 16]
       --step            [STR]      Pipeline step to run (required)
       --scheduler|-s    [STR]      Job scheduler (local, slurm, sge, pbs) [default: local]
       --samples         [FILE]     File containing list of samples (one per line)
       --queue|-q        [STR]      Queue/Partition for job submission [default: normal]
       --memory|-m       [STR]      Memory per job [default: 32G]
       --time            [STR]      Time limit for job [default: 720:00:00]

    Command-specific options:

     For 'count':   
       --input|-i        [DIR]       Directory with FASTQ files or a list file of samples
       --output|-o       [DIR]       Output directory [default: current directory]
       --kmer|-k         [INT]       K-mer size [default: 31]
       --min-abund|-c    [INT]       Minimum k-mer abundance [default: 5]
       --max-abund|-C    [INT]       Maximum k-mer abundance [default: 1000]
       --batch_size|-b   [INT]       Number of samples to process in each batch (default: 50)
       --use-kmc                     Use KMC instead of KMERIA for k-mer counting
       --kmc-memory      [INT]       Memory allocation for KMC in GB [default: 32]
 
     For 'kctm' or 'kctm2':
       --input|-i        [DIR]       Directory with k-mer count files
       --output|-o       [DIR]       Output directory for k-mer matrices
       --min-recur       [INT]       Minimum recurrence number of k-mer [1], common recurrence ratio: 20-50%
       --use-kctm2                   Same function as kctm but faster

     For 'flt':
       --input|-i        [DIR]       Directory with k-mer abundance matrices
       --output|-o       [DIR]       Output directory for filtered matrices
       --max-abund|-C    [INT]       Maximum k-mer abundance [default: 1000]
       --missing         [FLOAT]     Missing ratio for kctm [default: 0.8]
       --ploidy|-p       [INT]       Genome ploidy [default: 4]
       --depth-file|-d   [FILE]      Sample depth file

     For 'm2b'
       --input|-i        [DIR]       Directory with filtered k-mer matrices
       --output|-o       [DIR]       Output directory

     For 'asso' 
       --input|-i        [DIR]       Directory with BIMBAM files
       --output|-o       [DIR]       Output directory for association results
       --covar|-c        [FILE]      Covariate file for association testing
       --kinship|-k      [STR]       Kinship matrix file
       --pheno|-s        [FILE]      Phenotype file
       --pheno-col|-n    [INT]       Phenotype column [default: 1]

DESCRIPTION
    kmeria_wrapper.pl is a wrapper script for generating job scripts for the
    KMERIA pipeline, with support for various job schedulers (SLURM, SGE,
    PBS). These scripts need to be manually submitted to the cluster system.

EXAMPLES
  Generate scripts for the complete pipeline using KMERIA
    perl /path/to/kmeria_wrapper.pl --step all \ --input /path/to/fastq_files
    \ --output /path/to/kmeria_results \ --samples sample.list \ --threads 32
    \ --memory 32G \ --kmer 31 \ --min-abund 5 \ --max-abund 1000 \
    --batch_size 2 \ --use-kmc \ --use-kctm2 \ # Optional --kmc-memory 32 \ #
    Optional --ploidy 4 \ --depth-file /path/to/sample_depths.txt \ --pheno
    /path/to/phenotypes.txt \ --pheno-col 1 \ --scheduler slurm \ --queue
    hebhcnormal01

  Count k-mers for multiple samples in parallel using KMERIA
    perl /path/to/kmeria_wrapper.pl --step count \ --input
    /path/to/fastq_files \ --output /path/to/output/kmer_counts \ --threads 32
    \ --memory 32G \ --kmer 31 \ --min-abund 5 \ --max-abund 1000 \
    --batch_size 2 \ --use-kmc \ Optional --kmc-memory 32 \ --scheduler slurm
    \ --queue hebhcnormal01 # queue name

REQUIREMENTS
    - KMERIA (https://github.com/Sh1ne111/KMERIA) - KMC
    (https://github.com/refresh-bio/KMC) - optional, for KMC counting mode -
    Perl modules: Getopt::Long, File::Basename, File::Path, Cwd, Pod::Usage -
    Job schedulers (optional): SLURM, SGE, or PBS - pigz (for parallel
    compression)

AUTHOR
    Based on KMERIA by Chen Shuai (chensss1209@gmail.com)

[agis_chenshuai@login06 scripts]$ ^C
[agis_chenshuai@login06 scripts]$ perl kmeria_wrapper.pl -help
[agis_chenshuai@login06 scripts]$ perl kmeria_wrapper.pl -help|cat
NAME
    kmeria_wrapper.pl - A parallel wrapper for KMERIA pipeline.

SYNOPSIS
    kmeria_wrapper.pl --step <step> [options]

     Steps:
        count            Count k-mers from FASTA/FASTQ files
        kctm             Build a population-level k-mer matries
        flt              Filter the raw k-mer matries
        m2b              Convert k-mer count matries to dosage (BIMBAM) format
        asso             Conduct a k-mer association study
        all              Run the complete KMERIA pipeline

     Global Options:
       --help|-h                    Show detailed help message
       --threads|-t      [INT]      Number of threads per job [default: 16]
       --step            [STR]      Pipeline step to run (required)
       --scheduler|-s    [STR]      Job scheduler (local, slurm, sge, pbs) [default: local]
       --samples         [FILE]     File containing list of samples (one per line)
       --queue|-q        [STR]      Queue/Partition for job submission [default: normal]
       --memory|-m       [STR]      Memory per job [default: 32G]
       --time            [STR]      Time limit for job [default: 720:00:00]

    Command-specific options:

     For 'count':   
       --input|-i        [DIR]       Directory with FASTQ files or a list file of samples
       --output|-o       [DIR]       Output directory [default: current directory]
       --kmer|-k         [INT]       K-mer size [default: 31]
       --min-abund|-c    [INT]       Minimum k-mer abundance [default: 5]
       --max-abund|-C    [INT]       Maximum k-mer abundance [default: 1000]
       --batch_size|-b   [INT]       Number of samples to process in each batch (default: 50)
       --use-kmc                     Use KMC instead of KMERIA for k-mer counting
       --kmc-memory      [INT]       Memory allocation for KMC in GB [default: 32]
 
     For 'kctm' or 'kctm2':
       --input|-i        [DIR]       Directory with k-mer count files
       --output|-o       [DIR]       Output directory for k-mer matrices
       --min-recur       [INT]       Minimum recurrence number of k-mer [1], common recurrence ratio: 20-50%
       --use-kctm2                   Same function as kctm but faster

     For 'flt':
       --input|-i        [DIR]       Directory with k-mer abundance matrices
       --output|-o       [DIR]       Output directory for filtered matrices
       --max-abund|-C    [INT]       Maximum k-mer abundance [default: 1000]
       --missing         [FLOAT]     Missing ratio for kctm [default: 0.8]
       --ploidy|-p       [INT]       Genome ploidy [default: 4]
       --depth-file|-d   [FILE]      Sample depth file

     For 'm2b'
       --input|-i        [DIR]       Directory with filtered k-mer matrices
       --output|-o       [DIR]       Output directory

     For 'asso' 
       --input|-i        [DIR]       Directory with BIMBAM files
       --output|-o       [DIR]       Output directory for association results
       --covar|-c        [FILE]      Covariate file for association testing
       --kinship|-k      [STR]       Kinship matrix file
       --pheno|-s        [FILE]      Phenotype file
       --pheno-col|-n    [INT]       Phenotype column [default: 1]

DESCRIPTION
    kmeria_wrapper.pl is a wrapper script for generating job scripts for the
    KMERIA pipeline, with support for various job schedulers (SLURM, SGE,
    PBS). These scripts need to be manually submitted to the cluster system.

EXAMPLES
  Generate scripts for the complete pipeline using KMERIA
    perl /path/to/kmeria_wrapper.pl --step all \ --input /path/to/fastq_files
    \ --output /path/to/kmeria_results \ --samples sample.list \ --threads 32
    \ --memory 32G \ --kmer 31 \ --min-abund 5 \ --max-abund 1000 \
    --batch_size 2 \ --use-kmc \ --use-kctm2 \ # Optional --kmc-memory 32 \ #
    Optional --ploidy 4 \ --depth-file /path/to/sample_depths.txt \ --pheno
    /path/to/phenotypes.txt \ --pheno-col 1 \ --scheduler slurm \ --queue
    hebhcnormal01

  Count k-mers for multiple samples in parallel using KMERIA
   `` 
  perl /path/to/kmeria_wrapper.pl --step count \ --input
    /path/to/fastq_files \ --output /path/to/output/kmer_counts \ --threads 32
    \ --memory 32G \ --kmer 31 \ --min-abund 5 \ --max-abund 1000 \
    --batch_size 2 \ --use-kmc \ Optional --kmc-memory 32 \ --scheduler slurm
    \ --queue hebhcnormal01 # queue name
``
REQUIREMENTS
    - KMERIA (https://github.com/Sh1ne111/KMERIA) - KMC
    (https://github.com/refresh-bio/KMC) - optional, for KMC counting mode -
    Perl modules: Getopt::Long, File::Basename, File::Path, Cwd, Pod::Usage -
    Job schedulers (optional): SLURM, SGE, or PBS - pigz (for parallel
    compression)

AUTHOR
    Based on KMERIA by Chen Shuai (chensss1209@gmail.com)
