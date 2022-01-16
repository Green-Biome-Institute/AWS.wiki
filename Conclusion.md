What are cloud computing services?

What is Amazon Web Services?

What are AWS services?

What is Identity and Access Management?

What is the relationship between AWS account and AWS user?

What are user permissions?

How are costs monitored?

What is resource tagging?

Where can you find information regarding the costs of any resource before you use it?

What is an EC2 instance?

What is a vCPU on an EC2 instance?

What is Memory on an EC2 instance?

What does an EC2 instance’s cost scale with?

What is an EBS volume?

When you stop an EC2 instance, what costs associated with it are still accruing until they are terminated?

Where do you go to create your own customized EC2 instance?

Where do you find the information about your EC2 instance that is used to SSH into and work on it?

Which type of storage do we attach to EC2 instances?

Which types of storage is good for long-term storage?

What does the AWS CLI do?

Which can you upload data to S3 buckets from, the command line or the S3 dashboard on the AWS website?

What command do you use to interact with AWS from the CLI?

What is an Amazon Machine Image?

How do you build EC2 instances from an AMI?

What is on the GBI AMI?

What is on the GBI Github wiki?

What is an Amazon Machine Image?

Where do you find the pre-made Amazon Machine Images?

Where can you find further information about the softwares available on the GBI AMI?

What commands will you need to use to add and extend more EBS storage to your existing EC2 instance?

What command can you use to upload data from your local computer to your EC2 instance?

What do you use Jellyfish for?

What is the BLAST command and what do you use BLAST for?

What is MEGAN used for?

What is FastQC used for?

What does it mean to "trim" sequencing data?

What command do you use to create a new virtual terminal and how do you log out of it?

What is the command used to run the ABySS assembly program?

What does SOAPdenovo2 require to run, which ABySS does not?

How do you run a SOAPdenovo2 assembly?

What is the command for running QUAST?

Where are the QUAST result files and how do you read them?

What is a BUSCO?

How do you list all of the current BUSCO lineages?

How do you use the BUSCO program?

How do you download the result files to your local computer?

- _They are computation and storage resources that can be used pay-as-you-go through the internet._

- _Amazon Web Services (AWS) is Amazon’s cloud computing platform._

- _AWS services allow users to interact with and use different aspects of Amazons cloud service. For example S3 for storage and EC2 for computational work._

- _Identity and Access Management (IAM) is the AWS service used to manage access to services and resources on AWS._

- _Within one AWS account, there can be many users._

- _Each user has specific permissions that determine which services they can use._

- _Costs associated with used resources are monitored. Resources are paid for as you go, meaning every second of usage of any service used will be billed._

- _Resources can be tagged with labels and information about those labels for organization and cost tracking._

- _You can find the costs associated with any given resource through links on the GBI AWS Github page. (You can also google to find this information as well.)_

- _EC2 instances are virtual computers that you can create in the AWS cloud with different sizes, efficiencies, and computational power._

- _vCPUs are the virtual computer cores of an EC2 instance._

- _Memory is the RAM of an EC2 instance and large amounts of it are required for certain assembly softwares._

- _The cost of an EC2 instance scales with its memory size and vCPU number._

- _An EBS volume is like a hard drive attached to an EC2 instance with however much storage you want it to have._

- _When you stop an EC2 instance, it stops accumulating costs, but the EBS volume attached to it does not. An EBS volume only stops accruing costs when it is terminated._

- _The EC2 dashboard on the AWS web page._

- _The EC2 dashboard within that specific EC2 instance’s row._

- _EBS volumes._

- _S3 and S3 Glacier_

- _It allows us to interact with AWS services like our S3 buckets and EC2 instances from the command line._

- _Both!_

- _`aws`_

- _A snapshot of an EC2 instance that contains an operating system and pre-installed software/data._

- _When selecting the type of operating system for your EC2 instance during the first step of the normal "Launch EC2 Instance" process, instead of choosing an OS, you select the correct AMI you want from the "AMI" tab._

- _Over 60 bioinformatics softwares related to managing and analyzing sequencing data!_

- _Information regarding the GBI AMI and documentation regarding the important softwares most relevant to our work as well as for AWS itself!_

- _A snapshot of an EC2 instance that can be loaded with pre-installed software._

- _In the AMI tab on the left side of the EC2 dashboard._

-_ In the README pages within the GBI AMI or at the [GBI documentation page](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-GBI-AMI-Documentation) in this github._

- _`lsblk` and `df -h` for checking the current storage capacity, `growpart` and `resize2fs` for extending the EBS volume size._

- _the `scp` command._

- Fast, memory-efficient counting of k-mers in DNA

- `blastn`, it is used to compare nucleotide or protein sequences to a sequence database.

- MEGAN is used to analyze the taxonomic and functional content of large microbiome datasets.

- FastQC is used to look at NGS data and get quality control metrics.

- Sequence trimming is used to remove contaminating sequences from your data, for example adapter sequences on the end of NGS data.

- `tmux new -s [session-name]`. To log out of that terminal you press the 'control' button and then the letter 'B' button at the same time, and then release them. After releasing those buttons, press the letter 'D' button.

- `abyss-pe name=[assembly-name] j=[num-threads] v=-v k=53 in="fastq_1.fastq fastq_2.fastq" | tee filename.log`

- a configuration file

- `soapdenovo2-127mer all -s /path/to/config-file -K [k-mer-value] -p [num-threads] -o /path/to/assembly/directory/assembly-output-filename 1>assembly.log 2>assembly.err`

- `quast.py -o [output-name] -e -k --k-mer-size [k-mer-size-input] [input-data]`

- They are inside of the output folder that was generated with the name you gave `[output-name]` and to read them, you use the `cat` command on the report.txt files.

- A Benchmarking Universal Single-Copy Ortholog is a highly conserved gene that is expected to be in a specific clade.

- `busco --list-datasets`

- Using the BUSCO command: `busco -i [input-sequence.file] -l [busco-lineage] -o [output-prefix] -m [busco-analysis-mode] -c [num-cores]`

- Using the SCP command: `scp -ri /path/to/keypairs/keypair.pem 
ubuntu@ecx-xx-xxx-xxx-xxx.us-west-1.compute.amazonaws.com:~/path/to/results_folder_name local/path/to/results_folder`