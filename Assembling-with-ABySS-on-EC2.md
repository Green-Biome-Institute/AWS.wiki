This page will help you if you would like to run ABySS to assemble a genome using short-read Illumina data in AWS.

**ABySS on Ubuntu**


***


If you are using an instance that is already assembled to run ABySS, start at step 7. (06/12/2021) The current custom EC2 ABySS AMI for GBI has the ID ami-06ea06aaeef961320 and name GBI-ABySS. To create an instance from this, follow the instructions on the EC2 page.

If starting from a brand new instance with no previously installed software, then follow all of these steps (further help can be found on [EC2 page](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-Elastic-Cloud-Computing-(EC2)-Instances):

1. Start Ubuntu Instance with a 64-bit (ARM) processor
2. Log in through terminal: 
```
$ ssh -i /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com
```
  - example:
```
ssh -i /Users/flintmitchell/AWS_keypairs/flints-keypair-1.pem ec2-user@ec2-54-215-243-118.us-west-1.compute.amazonaws.com
```
3. Set up the basics and dependencies:
  - Update/upgrade apt-get, download the build-essentials for building/installing new softwares, and clang: 
```
  - $ sudo apt-get update &&  sudo apt-get upgrade
  - $ sudo apt-get install build-essential
  - $ sudo apt-get install clang libboost-all-dev libopenmpi-dev
```
  - Download and set up Google SparseHash Library
```
    - $ git clone https://github.com/sparsehash/sparsehash.git
    - $ cd sparsehash/
    - /sparsehash$ ./configure./configure
    - /sparsehash$ make
    - /sparsehash$ make check
    - /sparsehash$ sudo make install
    - /sparsehash$ make installcheck
    - /sparsehash$ cd
# add Sparsehash to the PATH
    - $ cd ../../usr/local/include
    - /usr/local/include$ export PATH=$PATH:$(pwd)
```
4. Install ABySS
```
    - $ git clone https://github.com/bcgsc/abyss.git
    - 
    - 
    - 
    - 

