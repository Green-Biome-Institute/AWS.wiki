## What is this page?

This page will include the documentation I am recording as I install softwares onto the AMI. It includes the date I verified the successful installation of the software, the version of the software installed, the process for installation (this will be a copy of the commands I entered to install the software and either simulink it to usr/lib add it to the PATH if necessary), example of the software use (this will be either the generic command syntax or an example command, some of which are copied from the user guides or manuals), and a brief description of the software, including links to manuals, Githubs, or other relevant repositories.


## The Softwares

### Jellyfish
Date: 11.01.2021

**Location of installation:**

/usr/bin/jellyfish

**Version of the software on the AMI and date installed:**
```
(base) ubuntu@ip-172-31-52-167:~$ jellyfish --version
jellyfish 2.3.0
```

**Process for Installation:**
```
sudo apt update
sudo apt install jellyfish
```

**Software Example of Use:**

Example command from the manual to count k-mers:

`jellyfish count -m 22 -o output -c 3 -s 10000000 -t 32 input.fasta`

Description of the above command:
  “This will count the the 22-mers in input.fasta with 32 threads. The counter field in the hash uses only 3 bits and the hash has at least 10 million entries.
  The output files will be named output 0, output 1, etc. (the prefix is specified with the -o switch). If the hash is large enough (has specified by the -s switch) to fit all the k-mers, there will be only one output file named output 0. If the hash filled up before all the mers were read, the hash is dumped to disk, zeroed out and reading in mers resumes. Multiple intermediary files will be present on the disks, named output 0, output 1, etc”

**Description of Software:**

From the README:
	“Jellyfish is a tool for fast, memory-efficient counting of k-mers in DNA. A k-mer is a substring of length k, and counting the occurrences of all such substrings is a central step in many analyses of DNA sequence.” The Github and further information can be found at: [https://github.com/gmarcais/Jellyfish](https://github.com/gmarcais/Jellyfish). The last release was in 2019, but it has an active community still engaging questions and issues on the Github.
	In order to execute a certain function within jellyfish, enter that function name after jellyfish like:
`jellyfish count`
Or 
`jellyfish merge`
  A helpful manual for jellyfish, which includes information on how to execute the command, relevant and required options, and recommendations for use can be found at:
[https://www.cbcb.umd.edu/software/jellyfish/jellyfish-manual-1.1.pdf](https://www.cbcb.umd.edu/software/jellyfish/jellyfish-manual-1.1.pdf)



### TrimGalore
Date: 11.01.2021

Location of installation:
```
(base) ubuntu@ip-172-31-52-167:~$ which trim_galore 
/usr/local/bin/trim_galore
```
Version of the software on the AMI and date installed:
```
(base) ubuntu@ip-172-31-52-167:~$ trim_galore --version

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.6

                               Last update: 11 05 2020
```
**Process for Installation:**
```
(base) ubuntu@ip-172-31-52-167:~/GBI-software$ curl -fsSL https://github.com/FelixKrueger/TrimGalore/archive/0.6.6.tar.gz -o trim_galore.tar.gz
(base) ubuntu@ip-172-31-52-167:~/GBI-software$ tar -xzvf trim_galore.tar.gz 
(base) ubuntu@ip-172-31-52-167:~/GBI-software$ rm trim_galore.tar.gz 
(base) ubuntu@ip-172-31-52-167:~/GBI-software$ mkdir TrimGalore
(base) ubuntu@ip-172-31-52-167:~/GBI-software$ mv TrimGalore-0.6.6/ TrimGalore
(base) ubuntu@ip-172-31-52-167:~/GBI-software/TrimGalore/TrimGalore-0.6.6$ sudo ln -s "$(pwd)/trim_galore" ~/../../usr/local/bin/trim_galore
```

**Software Example of Use:**

Basic command usage:
`trim_galore [options] <filename(s)>`

There are a lot of options for this software because of the scope of things that it can do. For a full list, check out the user guide link below.

**Description of Software:**

From the README: 
“Trim Galore is a Perl wrapper around two tools: Cutadapt and FastQC.” This means that it is a software which contains and builds upon two legacy softwares (which are included on this AWS AMI): Cutadapt and FastQC. TrimGalore is intended to be used for quality control checks and trimming of sequencing data. The Github for TrimGalore can be found here: https://github.com/FelixKrueger/TrimGalore
The command takes in fastq files. The README has a brief introduction to the software, but a more helpful documentation of it can be found in the user guide. To find information on how to to use the trim_galore command and command options that you can use with it, look at the user guide here:
https://github.com/FelixKrueger/TrimGalore/blob/master/Docs/Trim_Galore_User_Guide.md



### BLAST
Date: 11.01.2021

**Verification of installation:**

For the time being,I only linked `blastn` and `blastp` into the PATH of this instance, but not the rest (because there are quite a few of them). 

In order to use the BLAST commands, simple go into the bin folder using this command from the directory this readme is in:

`$ cd ncbi-blast-2.12.0+/bin/`

Then, you can run any of the blast commands, for example blastn:

`$ ./blastn [options]`

**Version of the software on the AMI and date installed:**

DESCRIPTION
   Nucleotide-Nucleotide BLAST 2.12.0+


**Process for Installation:**
Blast software and executables:
[https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download)

Download the linux executable from the BLAST FTP database:
[https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)
```
(base) ubuntu@ip-172-31-52-167:~/GBI-software/BLAST$ wget https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.12.0+-x64-linux.tar.gz
(base) ubuntu@ip-172-31-52-167:~/GBI-software/BLAST$ tar -zxvf ncbi-blast-2.12.0+-x64-linux.tar.gz 
(base) ubuntu@ip-172-31-52-167:~/GBI-software/BLAST/ncbi-blast-2.12.0+/bin$ sudo ln -s "$(pwd)/blastn" ~/../../usr/local/bin/blastn
(base) ubuntu@ip-172-31-52-167:~/GBI-software/BLAST/ncbi-blast-2.12.0+/bin$ sudo ln -s "$(pwd)/blastp" ~/../../usr/local/bin/blastp

```

**Software Example of Use:**
There are two main functions within BLAST: `blastp` and `blastn`. These are for protein and nucleotide sequences, respectively. For the `blastn` command, there are sub-functions:
* `blastn` : Traditional BLASTN requiring an exact match of 11
* `blastn-short` : BLASTN program optimized for sequences shorter than 50 bases
* `megablast` : Traditional megablast used to find very similar (e.g., intraspecies or closely related species) sequences
* `dc-megablast` : Discontiguous megablast used to find more distant (e.g., interspecies) sequences

The basic `blastn` command syntax is:

`blastn -query fasta.file -db database_name `

However there are lots of options that are useful like `-out` for outputting the results to a file. For a full list, check out the manual linked below.

**Description of Software:**

BLAST web application: [https://blast.ncbi.nlm.nih.gov/Blast.cgi.](https://blast.ncbi.nlm.nih.gov/Blast.cgi.) 

  BLAST stands for Basic Local Alignment Search tool. From the above website: “BLAST finds regions of similarity between biological sequences. The program compares nucleotide or protein sequences to sequence databases and calculates the statistical significance.” This is usually done to try and ascertain important functional or evolutionary information about a nucleotide or protein sequence. 

  This is probably one of the most documented bioinformatics search tools available. To find out information regarding using the command line BLAST tool, check out the manual here: https://www.ncbi.nlm.nih.gov/books/NBK279690/. 

