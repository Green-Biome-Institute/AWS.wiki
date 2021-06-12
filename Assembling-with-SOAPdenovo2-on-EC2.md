This page will help you if you would like to run SOAPdenovo2 to assemble a genome using short-read Illumina data in AWS.

**SOAPdenovo2 on Ubuntu**


***


If you are using an instance that is already assembled to run SOAPdenovo2, start at step 7. (06/12/2021) The current custom EC2 SOAPdenovo2 AMI for GBI has the ID ami-0cb69f700338c6750 and name GBI_SOAPdenovo2_Ubuntu_Arm_r6g.xlarge. To create an instance from this, follow the instructions on the EC2 page.

If starting from a brand new instance with no previously installed software, then follow all of these steps (further help can be found on [EC2 page](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-Elastic-Cloud-Computing-(EC2)-Instances):

1. Start Ubuntu Instance with a 64-bit (ARM) processor
2. Log in through terminal: `ssh -i /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com`
  - example: `ssh -i /Users/flintmitchell/AWS_keypairs/flints-keypair-1.pem ec2-user@ec2-54-215-243-118.us-west-1.compute.amazonaws.com`
3. Set up the basics:
  - Upgrade apt-get: `sudo apt-get update`
  - Download the build-essentials for building/installing new softwares: `sudo apt-get install build-essential`
4. Download SOAPdenovo2: `sudo apt-get install soapdenovo2`
  - This will install 2 independent forms of the SOAPdenovo assembler, `soapdenovo2-127mer` and `soapdenovo2-63mer`. The numbers at the end, 127 and 63, respectively, correspond to the k-mer value used in assembly. For a better description of k-mers, go to the Assembly Basics page. Changing the k-mer value can dramatically change the amount of memory required by an assembly software to do the computation, so to the best of my knowledge the 127-mer software is written so that it needs/allocates more memory than the 63-mer software. Therefore implementing an assembly of the same Illumina data with all the same parameters including the k-mer value on both of the softwares should give the same result, but the 127-mer software will require more memory on the instance. If you are using a k-mer lower than 63 then you can use the `soapdenovo2-63mer` version.
5. Using SOAPdenovo2!
  - The basic command for SOAPdenovo2 looks like: ``










10. Downloading your results. The results and all information produced by SOAPdenovo2 (logs, documentation, etc.) is put into a folder that you name in the above command (`lambda-phage-ont` in that example) wherever the data is stored. So if the data is stored in `~/sequencing-data-folder` then it will create a new folder within that `~/sequencing-data-folder/data-results-folder`. We can once again use the scp command from step 8 (with a slight change) to copy the results to our local storage. We will also use the flag `-r`, which will copy through all the files in a given folder recursively (2 flags can be sent together, so `-r` and `-i` will be `-ri` [note, _not_ `-ir`, order matters]) scp -ir keypair results-on-ec2-instance local file:
  - `scp -ri /path/to/keypairs/keypair.pem ec2-user@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com:~/data_folder_name/results_folder_name local/path/to/results_folder`
    - Example: `scp -ri /Users/flintmitchell/Desktop/GBI/AWS_keypairs/flints-keypair-1.pem ubuntu@ec2-44-242-148-188.us-west-2.compute.amazonaws.com:~/lambda-phage-data/lambda-phage-ont /Users/flintmitchell/Desktop/GBI/Results`





***


Resources:
great documentation on using SOAPdenovo2 for genome assembly:
[http://manpages.ubuntu.com/manpages/xenial/man1/soapdenovo-63mer.1.html](http://manpages.ubuntu.com/manpages/xenial/man1/soapdenovo-63mer.1.html)



