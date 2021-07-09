
early documentation on WENGAN use, still updating this page

following the wengan instructions:
```
    - $ wget https://github.com/adigenova/wengan/releases/download/v0.2/wengan-v0.2-bin-Linux.tar.gz
    - $ tar zxvf wengan-v0.2-bin-Linux.tar.gz
    - $ rm wengan-v0.2-bin-Linux.tar.gz 
    - $ export WG=$PWD/wengan-v0.2-bin-Linux/wengan.pl
    - $ 
    - $ 
    - $ 

example command for arabidopsis thaliana assembly using 
short reads: SRR1946554_1.fastq.gz, SRR1946554_2.fastq.gz
long reads: SRR11968809.fastq.gz
-p =prefix
-t = threads
-x = mode (nanopore, pacbio, etc)
-a = short-read assembly (DiscovarDenovo 'D', ABySS 'A', Minia3 'M')
-s = short read input data
-l = long read input data
-g = [estimated] genome length

    - $ perl ${WG} -x pacraw -a A -s ../data/short-read/SRR1946554_1.fastq.gz,../data/short-read/SRR1946554_2.fastq.gz -l ../data/long-read/SRR11968809.fastq.gz -p athal-assem1 -t 4 -g 135
    - $ 
```



***


Resources:

[https://github.com/adigenova/wengan](https://github.com/adigenova/wengan)

[https://github.com/adigenova/wengan_demo#running-the-ecoli-demo](https://github.com/adigenova/wengan_demo#running-the-ecoli-demo)
