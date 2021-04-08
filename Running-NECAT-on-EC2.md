**Using NECAT to assemble a genome on an EC2 instance**

_Note: this software must be run on an x86 infrastructure. It will not work using ARM._ 

Most of the following instructions are from the following link:
[https://github.com/xiaochuanle/necat](https://github.com/xiaochuanle/necat)
NECAT Documentation

The current custom EC2 NECAT AMI for GBI has the ID `________` and name `___________` To create an instance from this, follow the instructions on the EC2 page.

1. Start Ubuntu Instance with a 64-bit (ARM) processor
2. Log in through terminal: ssh -i /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com
example: ssh -i /Users/flintmitchell/AWS_keypairs/flints-keypair-1.pem ec2-user@ec2-54-215-243-118.us-west-1.compute.amazonaws.com

3. Make sure perl is newer than 5.24 

- `perl -v`

4. Download NECAT, extract, unzip, add the /bin folder within NECAT to the PATH

- `wget https://github.com/xiaochuanle/NECAT/releases/download/v0.0.1_update20200803/necat_20200803_Linux-amd64.tar.gz`

- `tar xzvf necat_20200803_Linux-amd64.tar.gz`

- `cd NECAT/Linux-amd64/bin`

- `export PATH=$PATH:$(pwd)`

5. Create a directory to contain the assembly

- `mkdir my-assembly`

6. Create a config file template using the following command:

- `necat.pl config my-assembly-config.txt`

7. Modifying the relative information:

- `vim my-assembly-config.txt`. Press `i` to insert text into:

`PROJECT= your assembly project name`

`ONT_READ_LIST=read_list.txt`

`GENOME_SIZE=`

`THREADS=`

`MIN_READ_LENGTH=`

- Press `escape` then type `-wq` and press `enter` to save the file and exit.

8. Assembly time! Correct raw reads:

- `necat.pl correct ecoli_config.txt`

9. Assemble the corrected raw reads:

- `necat.pl assemble ecoli_config.txt`

10. Bridge the newly-created contigs:

- `necat.pl bridge ecoli_config.txt`

Your results will be in the file `./project-name/6-bridge_contigs/bridged_contigs.fasta`



