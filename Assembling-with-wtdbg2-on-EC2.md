This page will help you if you would like to run Raven to assemble a genome in AWS.

Wtdbg2 on Ubuntu 20.04

Note: Using a Linux-based OS, we need to use an ‘x86’ architecture. And remember, if you ever have any questions that aren't answered on here, the softwares homepage/github will usually have documentation regarding its use. Wtdbg2 specifically has some great information on its github. There is a link in the resources at the bottom of this page. 

_If you are using an instance that is already assembled to run wtdbg2, start at step 7._ (04/16/21) The current custom EC2 wtdbg2 AMI for GBI has the ID `ami-06d73133d1e76ae21` and name `GBI_ wtdbg2Assembler_Ubuntu_x86_r5.xlarge`. To create an instance from this, follow the instructions on the [EC2 page](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-Elastic-Cloud-Computing-(EC2)-Instances).

If starting a brand new instance without wtdbg2 and its dependencies uploaded already, go the EC2 page to build and launch the new instance, then follow all of these steps:

1. Start Ubuntu Server 20.04 Instance with a 64-bit (x86) processor.
2. Log in through terminal: `ssh -i /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com`
  - Ex.: `ssh -i /Users/flintmitchell/AWS_keypairs/flints-keypair-1.pem ec2-user@ec2-54-215-243-118.us-west-1.compute.amazonaws.com`
3. Before downloading wtdbg2, update apt and some of wtdbg2's dependencies on the instance:
  - Update apt: `sudo apt update`
  - Upgrade apt: `sudo apt upgrade`
  - Install gcc: `sudo apt install gcc`
  - Install make: `sudo apt install make`
  - Install zlib: `sudo apt install zlib1g`
  - Update git: `sudo apt install git`
4. Download wtdbg2 using git and set it up
  - `git clone https://github.com/ruanjue/wtdbg2`
  - `cd wtdbg2 && make`
5. Make sure you are in the wtdbg2 folder (`cd wtdbg2`) and then add it to your path using:
  - PATH=$PATH:$(pwd)
  - Now you will be able to use the commands `wtdbg2` and `wtpoa-cns` to do assembly and consensus
6. Wtdbg2 will save the files wherever your command line interface currently is, so make a folder for the results and enter it:
  - `mkdir [result-foldername] && cd [result-foldername]`
7. To do an assembly you will invoke the `wtdbg2` command. To start, there are several command flags that we need to use to optimize the assembly. If you want a full list of them, simply type in `wtdbg2` with nothing after it. `-x ont` has some pre-set parameters, for us we will use `ont` for Oxford Nanopore data, but there are others for Pacbio reads. Next is `-g [genome length]` which gives the estimated genome size (use suffixes k, m, g for Kb, Mb, and Gb, respectively). `-t [# threads]` gives the number of threads available for the assembly or consensus (entering `0` will allocate all available threads, otherwise give the maximum allowed in your EC2 instance). `-i reads.fasta` gives wtdbg2 the location of your data file (this can also take gzipped files). `-fo [prefix]` gives the prefix for all the result filenames (if you put `ecoli-assembly`, all your result files will start with `ecoli-assembly`). So putting it all together you get:
  - wtdbg2 -x [pre-set parameters] -g [genome-size] -t [#threads] -i [path/to/filename.filetype] -fo [prefix-for-results]
    - ex for ONT sequencing data for an ecoli assembly (approximately 4.6Mb) long using an EC2 instance with 32 threads: `wtdbg2 -x ont -g 4.6m -t 32 -i ~/data/my-ont-ecoli-data/ecoli-sequencing-data.fasta -fo my-ecoli-assembly`




 
