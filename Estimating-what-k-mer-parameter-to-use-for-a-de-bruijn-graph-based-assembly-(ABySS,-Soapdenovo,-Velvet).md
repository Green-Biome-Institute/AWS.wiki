The following is the current method that we use in order to approximate the k-mer parameter that is required by most of the short-read assembler that we use to do genome assembly.

To do this, we will be using the following tool, called Velvet Advisor, which can be found at:

[https://dna.med.monash.edu/~torsten/velvet_advisor/](https://dna.med.monash.edu/~torsten/velvet_advisor/)

In order to use this tool, we need 5 pieces of information. This includes:

1. Total number of reads

On your EC2 instance with your files downloaded, we can use the following commands to determine the number of reads:

`zcat your-filename.fastq.gz | wc -l` 

will output the total number of lines within the uncompressed version of your `.fastq.gz` file (`zcat` is used to expand and view a compressed file without uncompressing it). If the files is not compressed, simply use: `wc your-filename.fastq`

If your file is a FASTQ file, then divide this number by 4 to get the total number of reads within that file. If it is a FASTA file, divide by 2 to get the total number of reads. (please refer [here](https://github.com/Green-Biome-Institute/AWS/wiki/Filetypes-and-File-Compression) for a description of different sequencing filetypes)

2. If the reads are paired-end or single-end
3. Read length
4. Estimated genome size
5. Desired k-mer coverage for your assembly
