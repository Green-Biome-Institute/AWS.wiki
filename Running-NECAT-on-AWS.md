**Using NECAT to assemble a genome on an EC2 instance**

_Note: this software must be run on an x86 infrastructure. It will not work using ARM._ 

Most of the following instructions are from the following link:
[https://github.com/xiaochuanle/necat](https://github.com/xiaochuanle/necat)
NECAT Documentation

1. Make sure perl is newer than 5.24 

- `perl -v`

2. Download NECAT, extract, unzip, add the /bin folder within NECAT to the PATH

- `wget https://github.com/xiaochuanle/NECAT/releases/download/v0.0.1_update20200803/necat_20200803_Linux-amd64.tar.gz`

- `tar xzvf necat_20200803_Linux-amd64.tar.gz`

- `cd NECAT/Linux-amd64/bin`

- `export PATH=$PATH:$(pwd)`

3. Create a directory to contain the assembly

- `mkdir my-assembly`

4. Create a config file template using the following command:

- `necat.pl config my-assembly-config.txt`

5. Modifying the relative information:

- `vim my-assembly-config.txt`. Press `i` to insert text into:

`PROJECT= your assembly project name`

`ONT_READ_LIST=read_list.txt`

`GENOME_SIZE=`

`THREADS=`

`MIN_READ_LENGTH=`

- Press `escape` then type `-wq` and press `enter` to save the file and exit.

6. Assembly time! Correct raw reads:

- `necat.pl correct ecoli_config.txt`

7. Assemble the corrected raw reads:

- `necat.pl assemble ecoli_config.txt`

8. Bridge the newly-created contigs:

- `necat.pl bridge ecoli_config.txt`

Your results will be in the file `./project-name/6-bridge_contigs/bridged_contigs.fasta`



