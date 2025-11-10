## 1. Binary K-mer Matrix to BGZIP Conversion 
First, convert the binary k-mer matrices to BGZF format using the **kbin2bgzf** program:
```
@Prog:              Binary K-mer Matrix to BGZIP Converter
 @Version:           v1.0.0

 Usage: 
             ./kbin2bgzf [options]

 Required options:
             --in  STR       Directory containing binary k-mer files (.bin)
             --out STR       Output directory for BGZIP files (.txt.gz)

 Optional parameters:
             --threads INT       Number of file processing threads (default: 8)
             --prefix STR        Input file prefix filter (default: no filter)

 BGZF Compression options:
             --level INT         Compression level 0-9 (default: 6)
                                 0=no compression, 1=fastest, 9=best compression
             --bgzf-threads INT  BGZF compression threads per file (default: 4)
             --buffer-size INT   Write buffer size in KB (default: 128)
                                 Recommended: 64-256 KB for best performance

 Other options:
             --verbose           Verbose output
             --help              Show this help message

 Examples:
             # Basic conversion
             ./kbin2bgzf --in binary_matrices/ --out bgzip_output/

             # High-speed conversion with lower compression
             ./kbin2bgzf --in data/ --out output/ --threads 16 --level 3

             # Maximum compression
             ./kbin2bgzf --in data/ --out output/ --level 9 --bgzf-threads 8

             # With file prefix filter
             ./kbin2bgzf --in data/ --out output/ --prefix filtered_ --verbose

 Output Format:
             Tab-separated format: kmer_sequence \t freq1 \t freq2 \t ... \t freqN
             Compressed with BGZF (compatible with tabix/bgzip)
```

## 2. K-mer Retrieval
After generating the BGZF format files, use the **retrieve_kmer** program:

```
Usage: retrieve_kmer search [options] kmer_matrix.gz <query_sequence(s)>

Description:
    Search for k-mers in the indexed matrix. Supports multiple queries
    and can extract all k-mers from longer sequences.

Options:
    -C          Use canonical k-mers (select lexicographically smaller
                between forward and reverse complement)
    -H          Suppress header output
    -v          Verbose output
    -h          Show this help message

Query Format:
    One or more DNA sequences (ACGT)
    If sequence is longer than k-mer size, all k-mers will be extracted

Output Format:
    If samples provided during indexing:
        kmer\tsample1\tsample2\t...\tsampleN
    Otherwise:
        kmer\tfreq1\tfreq2\t...\tfreqN

Examples:
    # Search single k-mer
    retrieve_kmer search matrix.gz ATCGATCG

    # Search with canonical k-mers
    retrieve_kmer search -C matrix.gz ATCGATCG

    # Extract all k-mers from a sequence
    retrieve_kmer search matrix.gz ATCGATCGATCGATCG

    # Multiple queries
    retrieve_kmer search matrix.gz ATCG GCTA TTAA
```