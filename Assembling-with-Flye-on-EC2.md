[Go back to GBI AWS Wiki](https://github.com/Green-Biome-Institute/AWS/wiki)

This page will help you if you would like to run Flye to assemble a genome in AWS.

## Flye on Ubuntu

_Note: Flye runs using Anaconda. One a Linux-based OS, we need to use an ‘x86’ system, since Anaconda is not supported on ARM processors (at least not for our purposes)._

_If you are using an instance that is already assembled to run Flye, start at step 7._
(04/06/21) The current custom EC2 Flye AMI for GBI has the ID `	
ami-0aac70556c389dab1` and name `GBI_FlyeAssembler_Ubuntu_x86_r5.xlarge`. To create an instance from this, follow the instructions on the [EC2 page](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-Elastic-Cloud-Computing-(EC2)-Instances).

If starting a brand new instance without Flye and its dependencies uploaded already, go the [EC2 page](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-Elastic-Cloud-Computing-(EC2)-Instances) to build and launch the new instance, then follow all of these steps:
1. Start Ubuntu Instance with a 64-bit (ARM) processor
2. Log in through terminal: 
```
$ ssh -i /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com
```
example:
```
ssh -i /Users/flintmitchell/AWS_keypairs/flints-keypair-1.pem ec2-user@ec2-54-215-243-118.us-west-1.compute.amazonaws.com
```
3. Set up the basics and dependencies:
```
  - $ sudo apt update &&  sudo apt-get upgrade
  - $ sudo apt install build-essential g++ make zlib1g zlib1g-dev
```
4. Download miniconda (Anaconda Python but without unnecessary packages since this instance will only need certain packages). 
```
  - $ cd
  - $ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
  - $ bash Miniconda3-latest-Linux-x86_64.sh
Press enter to scroll down the license agreement
Enter ‘yes’ for the default settings
Next
  - $ rm Miniconda3-latest-Linux-x86_64.sh
[ #
If you accidentally did not enter yes for the miniconda assembly to initialize conda (this sets the correct PATH for your conda environment), use the following: 
  - $ conda init bash
  - $ source ~/.bashrc
 # ]
Lastly
  - $ conda update --name base conda --yes
```

5. Install Flye
```
  - $ cd
  - $ git clone https://github.com/fenderglass/Flye
  - $ cd Flye
  - $ python setup.py install
```

6. Make a folder to organize your data and the results that will come from the assembly: `mkdir data_folder_name`
example: 
```
mkdir my_genome_assembly
```
7. Copy the data to this new folder 
  - From your local computer using scp: 
```
scp -i /path/to/keypairs/keypair.pem local/path/to/data/filename.fastq ec2-user@ec2-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com:~/data_folder_name
```
example: 
```
scp -i /Users/flintmitchell/AWS_keypairs/flints-keypair-1.pem local_path_to_data_files/sequencing_files.fastq ec2-user@eec2-54-215-243-118.us-west-1.compute.amazonaws.com:~/my_genome_assembly
```
8. Assemble your genome with Flye! Here's an example for oxford nanopore data of Lambda Phage: 
```
flye --nano-raw /home/ubuntu/lambda-ont-data/fastq_runid_5dd3f31631aaf8b094e6dfd522b916c92d81e5a c_0.fastq --genome-size 48502 --out-dir ~/lambda-ont-flye-results/ --threads 4 
```
9. Downloading your results.
  - Results from Flye are saved in the folder that you direct it to with the flag `--out-dir [folder-name]`. We can once again use the scp command from step 8 (with a slight change) to copy the results to our local storage. We will also use the flag `-r`, which will copy through all the files in a given folder recursively (2 flags can be sent together, so `-r` and `-i` will be `-ri` [note, not `-ir`, order matters]) scp, -ir, keypair, results-on-ec2-instance, local file:
```
scp -ri /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com:~/data_folder_name/results_folder_name local/path/to/results_folder
```
example: 
```
scp -ri /Users/flintmitchell/Desktop/GBI/AWS_keypairs/flints-keypair-1.pem ubuntu@ec2-44-242-148-188.us-west-2.compute.amazonaws.com:~/lambda-phage-data/lambda-phage-ont /Users/flintmitchell/Desktop/GBI/Results
```


Just like with the other assemblers, I will be updating this page with more information on how Flye actually works and the parameters that we can change to optimize our assemblies. For now, if you would like more information, check out the Flye github: [https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md#examples](https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md#examples)

______
Resources for the above steps that may help you:

Flye GitHub/documentation: [https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md#examples](https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md#examples)

Install gcc and G++: [https://linuxize.com/post/how-to-install-gcc-on-ubuntu-20-04/](https://linuxize.com/post/how-to-install-gcc-on-ubuntu-20-04/)
sudo apt install gcc
sudo apt install g++
sudo apt install make

Download miniconda (Anaconda Python but without unnecessary packages since this instance will only need very specific requirements). Follow these instructions:
[https://towardsdatascience.com/managing-project-specific-environments-with-conda-b8b50aa8be0e](https://towardsdatascience.com/managing-project-specific-environments-with-conda-b8b50aa8be0e)

Number of cores = number of threads
[https://forums.aws.amazon.com/thread.jspa?threadID=25011](https://forums.aws.amazon.com/thread.jspa?threadID=25011)


[Go back to GBI AWS Wiki](https://github.com/Green-Biome-Institute/AWS/wiki)