This page will help you if you would like to run Canu to assemble a genome in AWS.

**Canu on Ubuntu**

_If you are using an instance that is already assembled to run Canu, start at step 7_. (04/02/21) The current custom EC2 Canu AMI for GBI has the  ID `ami-0cb69f700338c6750` and name `GBI_CanuAssembler_Ubuntu_Arm_r6g.xlarge`. To create an instance from this, follow the instructions on the [EC2 page](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-Elastic-Cloud-Computing-(EC2)-Instances).

If starting a brand new instance without Canu and its dependencies uploaded already, go the [EC2 page](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-Elastic-Cloud-Computing-(EC2)-Instances) to build and launch the new instance, then follow all of these steps: 

1. Start Ubuntu Instance with a 64-bit (ARM) processor
2. Log in through terminal: `ssh -i /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com`
  - example: `ssh -i /Users/flintmitchell/AWS_keypairs/flints-keypair-1.pem ec2-user@ec2-54-215-243-118.us-west-1.compute.amazonaws.com`
3. Upgrade apt-get: `sudo apt-get update`
4. Install Canu dependencies
  - GCC-7 or newer: `sudo apt-get install -y gcc-7`
  - Check that you have perl 5.12 or newer downloaded: `perl -v`
  - Install java SE 8: `sudo apt install openjdk-8-jre-headless`
  - Install gnuplot 5.2: `sudo apt install gnuplot`
5. Download Canu itself: `sudo apt install canu`
6. Download awscli to gain access to S3 storage buckets: `sudo apt install awscli`
7. Make a folder to organize your data and the results that will come from the assembly: `mkdir data_folder_name`
  - example: `mkdir my_genome_assembly`
8. Copy the data to this new folder 
  - From the S3 storage bucket to this data folder: `aws s3 cp s3://path/to/S3/data /path/to/ec2/data_folder_name`
    - example: `aws s3 cp s3://lambda-phage-data-from-randy/lambda_26620_read_11_ch_126d.fast5 ~/my_genome_assembly`
  - From your local computer using scp: `scp -i /path/to/keypairs/keypair.pem local/path/to/data/filename.fastq ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com:~/data_folder_name`
    - example: `scp -i /Users/flintmitchell/AWS_keypairs/flints-keypair-1.pem local_path_to_data_files/sequencing_files.fastq ec2-user@ec2-54-215-243-118.us-west-1.compute.amazonaws.com:~/my_genome_assembly`
9. Assemble your genome with Canu! Here's an example for oxford nanopore data of Lambda Phage: `canu -p lambda -d lambda-phage-ont genomesize=.485m -nanopore-raw lambda_26620_read_11_ch_126d.fast5`
10. Downloading your results. The results and all information produced by canu (logs, documentation, etc.) is put into a folder that you name in the above command (`lambda-phage-ont` in that example) wherever the data is stored. So if the data is stored in `~/sequencing-data-folder` then it will create a new folder within that `~/sequencing-data-folder/data-results-folder`. We can once again use the scp command from step 8 (with a slight change) to copy the results to our local storage. We will also use the flag `-r`, which will copy through all the files in a given folder recursively (2 flags can be sent together, so `-r` and `-i` will be `-ri` [note, _not_ `-ir`, order matters]) scp -ir keypair results-on-ec2-instance local file:
  - `scp -ri /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com:~/data_folder_name/results_folder_name local/path/to/results_folder`
    - Example: `scp -ri /Users/flintmitchell/Desktop/GBI/AWS_keypairs/flints-keypair-1.pem ubuntu@ec2-44-242-148-188.us-west-2.compute.amazonaws.com:~/lambda-phage-data/lambda-phage-ont /Users/flintmitchell/Desktop/GBI/Results`

I will be updating this page with more information on how Canu actually works and the parameters that we can change to optimize our assemblies. For now, if you would like more information, check out the Canu documentation and github. They have a lot of great, pretty clear information: 
[https://canu.readthedocs.io/en/latest/tutorial.html#outputs](https://canu.readthedocs.io/en/latest/tutorial.html#outputs) 
[https://github.com/marbl/canu](https://github.com/marbl/canu)


***


Resources for the above steps that may help you:

[https://github.com/marbl/canu/releases](https://github.com/marbl/canu/releases)

Canu quick start
[https://canu.readthedocs.io/en/latest/quick-start.html](https://canu.readthedocs.io/en/latest/quick-start.html)

Apt-get (pre-installed on Ubuntu)
[https://help.ubuntu.com/community/AptGet/Howto](https://help.ubuntu.com/community/AptGet/Howto)

Install gcc
[https://askubuntu.com/questions/859256/how-to-install-gcc-7-or-clang-4-0](https://askubuntu.com/questions/859256/how-to-install-gcc-7-or-clang-4-0)
`apt-get install -y gcc-7`

Check if perl is installed
[https://www.perl.org/get.html#unix_like](https://www.perl.org/get.html#unix_like)
`perl -v`

Install java SE 8
[https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04)
`java -version`
`sudo apt install openjdk-8-jre-headless`

Install gnuplot
[https://www.howtoinstall.me/ubuntu/18-04/gnuplot/](https://www.howtoinstall.me/ubuntu/18-04/gnuplot/)
`sudo apt install gnuplot`
Since gnuplot takes quite a bit of storage (almost a GB), there is the possibility of not downloading it in order to save some room in the mounted EBS volumes. It's relatively inconsequential (1GB/month = $0.08), but a possibility if we are running lots of instances. The results, once taken off the cloud after assembly can be graphed on a local computer.

Download canu
`sudo apt install canu`

Download awscli so I can use S3 buckets
`sudo apt install awscli`

Number of cores = number of threads
[https://forums.aws.amazon.com/thread.jspa?threadID=25011](https://forums.aws.amazon.com/thread.jspa?threadID=25011)

