## Welcome to the GBI AWS wiki!

### Here you will find information on the following:
1) Using Amazon Web Services for the purpose of genome assembly,
2) Plant de novo genome assembly using short read, long read, and hybrid short/long read genome assemblers,
3) Genome assembly QC softwares and metrics,
4) Comparisons of a variety of genome assemblers,
5) Tutorials for the command line and implementing genome assembly,
6) Literature related to plant genetics, de novo genome assembly, assembly in the cloud, and assembly QC!

### Tutorials / Trainings:

- [Command Line Tutorials!](https://github.com/Green-Biome-Institute/AWS/wiki/The-Command-Line-Tutorial-(For-Scientists!))
- [Amazon Web Services Tutorials!](https://github.com/Green-Biome-Institute/AWS/wiki/Amazon-Web-Services-Tutorials-(For-Scientists)!)
- [Assembly Tutorial (Using a Chloroplast Genome)!](https://github.com/Green-Biome-Institute/AWS/wiki/Assembly-Tutorial-(Using-a-Chloroplast-Genome)!)
- [Trimming, Filtering, Genome Size Estimation!](https://github.com/Green-Biome-Institute/AWS/wiki/Trimming,-Filtering,-Genome-Size-Estimation)
### Informational Content:

- [Introduction to Amazon Web Services (AWS)](https://github.com/Green-Biome-Institute/AWS/wiki/Introduction-to-Amazon-Web-Services-(AWS)) 
- [Identity and Account Management (IAM) users and logging into the Green Biome Institute AWS account](https://github.com/Green-Biome-Institute/AWS/wiki/Identity-and-Account-Management-(IAM)-users-and-logging-into-the-Green-Biome-Institute-AWS-account)
  - Organizing users
  - Budgeting resources
- [Navigating the AWS Website](https://github.com/Green-Biome-Institute/AWS/wiki/Logging-In-and-Navigating-the-AWS-website)
- [Tagging resources](https://github.com/Green-Biome-Institute/AWS/wiki/Resource-Tags)
  - Metadata of AWS resources
  - Cost allocation / monitoring
- [Billing, cost monitoring, and budgets](https://github.com/Green-Biome-Institute/AWS/wiki/Billing,-Cost-Monitoring,-and-Budgets)
- [AWS Elastic Cloud Computing (EC2) Instances](https://github.com/Green-Biome-Institute/AWS/wiki/AWS-Elastic-Cloud-Computing-(EC2)-Instances)
  - Creating a new instance, reviewing the existing instances
  - Connecting to an instance
    - EC2 Connect
    - SSH / CLI (Command Line Interface)
  - Uploading software to an AWS Instance
  - Running software in an AWS Instance
  - Connecting to the S3 bucket with the relevant data
  - Where to find/download the results
  - Allocating more EBS storage to an existing EC2 instance
- [Data Storage with AWS S3](https://github.com/Green-Biome-Institute/AWS/wiki/Data-Storage-with-AWS-S3)
  - Creating S3 buckets
  - Uploading data
  - CLI commands
  - How do we store data at the GBI?
- [Recording time, CPU, and memory usage while running a program](https://github.com/Green-Biome-Institute/AWS/wiki/Recording-time,-cpu,-and-memory-usage-while-running-a-program)
- [Filetypes and File Compression](https://github.com/Green-Biome-Institute/AWS/wiki/Filetypes-and-File-Compression)
- [Having processes continue to run after leaving the command line interface / terminal.](https://github.com/Green-Biome-Institute/AWS/wiki/Multiplexing-terminals-so-that-programs-run-in-the-background)
- [Using the SRA toolkit for downloading SRA files](https://github.com/Green-Biome-Institute/AWS/wiki/Using-the-SRA-toolkit-for-downloading-SRA-files)
- [SNS messages for alerts](https://github.com/Green-Biome-Institute/AWS/wiki/SNS-messages)
- [Walkthrough of assembly pipeline](https://github.com/Green-Biome-Institute/AWS/wiki/Analysis-pipeline:-From-scratch-to-assembled-genome-on-AWS)
- [Estimating what k-mer parameter to use for a de bruijn graph based assembly (ABySS, Soapdenovo, Velvet)](https://github.com/Green-Biome-Institute/AWS/wiki/Estimating-what-k-mer-parameter-to-use-for-a-de-bruijn-graph-based-assembly-(ABySS,-Soapdenovo,-Velvet))
- [Checking what old AWS EBS snapshots contain (and deleting them)](https://github.com/Green-Biome-Institute/AWS/wiki/Checking-to-see-what-is-in-old-AWS-EBS-Snapshots)
- [Chloroplast and Mitochondrial Assemblies from reads](https://github.com/Green-Biome-Institute/AWS/wiki/Chloroplast-and-Mitochondrial-Assemblies-from-reads)


### Genome Assembly! 

Per Assemblathon 2(1), _"An assembler may produce an excellent assembly when judged by one approach, but a much poorer assembly when judged by another... Even when an assembler performs well across a range of metrics in one species, it is no guarantee that this assembler will work as well with a different genome... Comparisons between the performance of the same assembler in different species are confounded by the different nature of the input sequence data that was provided for each species."_ Therefore it is important that we gain experience with multiple different assemblers and find areas they work and benefit each other - this being especially true in plant genomics where there is substantially less information to go off of than other fields of genomics. Here are pages for implementing a variety of different _de novo_ genome assemblers in AWS (Note, there are many more assemblers on the GBI AMI and documentation for them on this github, but to make it simpler, these appear to me the ones we are most likely going to use):
- Short read:
  - [SOAPdenovo](https://github.com/Green-Biome-Institute/AWS/wiki/Assembling-with-SOAPdenovo2-on-EC2)
  - [ABySS](https://github.com/Green-Biome-Institute/AWS/wiki/Assembling-with-ABySS-on-EC2)
- Long read:
  - [Canu](https://github.com/Green-Biome-Institute/AWS/wiki/Assembling-with-Canu-on-EC2)
  - [Flye](https://github.com/Green-Biome-Institute/AWS/wiki/Assembling-with-Flye-on-EC2)
- Mixed short/long read
  - [MaSuRCA](https://github.com/Green-Biome-Institute/AWS/wiki/Assembling-with-MaSuRCA-on-EC2)
  - [WENGAN](https://github.com/Green-Biome-Institute/AWS/wiki/Assembling-with-WENGAN-on-EC2)
- Assembly Polishing
  - Racon
  - Medaka
- Assembly QC tools
  - [BUSCO](https://github.com/Green-Biome-Institute/AWS/wiki/Assembly-QC-with-BUSCO)
  - [QUAST](https://github.com/Green-Biome-Institute/AWS/wiki/Assembly-QC-with-Quast)
- [Annotation tools](https://github.com/Green-Biome-Institute/AWS/wiki/Genome-Annotation-Tools)
  - RepeatMasker
  - Augustus
  - MAKER
  - BLAST
- [Final Checks](https://github.com/Green-Biome-Institute/AWS/wiki/Finishing-up-after-an-assembly)
  - Stopping instances and unmounting storage
  - Deleting S3 buckets
  - Making sure nothing is running/being paid for


[Relevant softwares, papers, and resources](https://github.com/Green-Biome-Institute/AWS/wiki/Links-to-relevant-softwares,-papers,-and-resources)


***

(1) Bradnam, K. R., Fass, J. N., Alexandrov, A., Baranay, P., Bechner, M., Birol, I., Boisvert, S., Chapman, J. A., Chapuis, G., Chikhi, R., Chitsaz, H., Chou, W. C., Corbeil, J., Fabbro, C. Del, Docking, R. R., Durbin, R., Earl, D., Emrich, S., Fedotov, P., … Korf, I. F. (2013). Assemblathon 2: Evaluating de novo methods of genome assembly in three vertebrate species. GigaScience, 2(1), 1–31. [https://doi.org/10.1186/2047-217X-2-10](https://doi.org/10.1186/2047-217X-2-10)