[Go back to GBI AWS Wiki](https://github.com/Green-Biome-Institute/AWS/wiki)

## Data Storage with S3

As its title suggests, Amazon Simple Storage Service (S3) is a straightforward, robust utility for storing and retrieving data in the cloud. The basic building block of S3 is called an S3 bucket, which are the containers where we store information. You can create “prefixes” within buckets, which are like folders and used for organization. Finally, when you store a file in the cloud, maybe a fastq or fast5 file, it is called an "object." There should be no issue with file size as objects in S3 buckets can be up to 5 TB. However, like with computing power, every bit of storage used must be paid for so it is best to only have data in the cloud when it is being used.

There are two main methods for creating buckets, uploading data into them, and deleting them. First is from the AWS online interface and the second is from the command line.

## Creating a bucket from the AWS online interface_]

1. Type S3 in the search bar and navigate to the S3 dashboard, which should list all the S3 buckets in the account that you have permission to see. 
2. Click the orange button that says “_Create bucket._” You should see the Create bucket interface now. 
3. Come up with a simple name for your bucket describing who is using it and what you will be storing in it (name-genome-assembly). AWS S3 buckets must all have unique names, meaning that the name for every bucket on AWS (including ones from other peoples accounts) have to be different. They also cannot have spaces or uppercase letters. 
4. Use the AWS region "_US West (N. California) us-west-1_".
5. Keep “_Block all public access_” checked.
6. Keep “_Bucket Versioning_” disabled.
7. Add a cost-allocation tag (as described here) so that we can track the usage of this bucket.
8. Leave “_Default encryption_” on "_disable_"
9. Click “_Create bucket_.”

You’ll then be led back to the S3 dashboard where you can see your new bucket listed.

To upload data, click on your bucket from the S3 dashboard. It will take you to a new dashboard that shows all of the objects currently stored in the bucket. Click the orange “_Upload_” button, drag and drop your file from your computer or click “_Add files_” and navigate to the file you want to upload and click open. Once your file is listed, click “_Upload_” at the bottom of the dashboard and wait for the file to be uploaded. When the upload finishes (it will say “Upload succeeded”), you can click the orange “_Close_” button.

To delete data, click on your bucket from the S3 dashboard again. Check the box next to the file you want to delete and press the white/grey “_Delete_” button. You will have to confirm deleting the file by typing “_delete_” when prompted.

Lastly, to delete a bucket, go to the main S3 dashboard where all the buckets are listed. Check the box next to the bucket you want to delete (and make sure it is the correct one), and press the delete button at the top of the dashboard. It will prompt you to type the name of the bucket you are deleting before allowing you to delete it. 

That’s it!


 ## Interacting with S3 using the command line

In order to interface from the command line, you will have to be logged into an AWS EC2 instance with read/write access to S3 via ssh or AWS Instance connect (as described here). 

First, the instance needs to have the AWS CLI package:

`sudo apt install awscli`

If this is giving you trouble try (for Mac):

`curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg`

`sudo installer -pkg AWSCLIV2.pkg -target /`

Then you can use the following command to list all of the s3 buckets that you have access to on the account:

`aws s3 ls`

To create a new bucket:

`aws s3 mb s3://[bucket-name]  --region [region-name]`

For example to create the bucket my-first-bucket in the us-west-1 region, the command would be:

`aws s3 mb s3://my-first-bucket --region us-west-1`

Where [bucket-name] is the name of the bucket you want to create, which still must follow the naming rules from (3) above.

To list the objects (the files) that are in your bucket:

`aws s3 ls s3://[bucket-name]`

To upload a file to your bucket

`aws s3 cp [my-file] s3://[bucket-name]/[path-to-desired-location]`

To delete a file from your bucket:

`aws s3 rm s3://[bucket-name]/[path-to-file-you-want-to-delete]/[filename.filetype]`

Finally, to delete a bucket itself, it must be empty of all objects, then you can use:

`aws s3 rb s3://[bucket-name]`

In order to copy multiple files with similar names you can use wild cards and do:

`aws s3 cp s3://[bucket-name] ./ --recursive --exclude="*" --include="your_file_pattern*"`



***


### More information:

https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html

https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html

https://www.sqlshack.com/learn-aws-cli-interact-with-aws-s3-buckets-using-aws-cli/

https://www.youtube.com/watch?v=NHAuCWIHevk

[Go back to GBI AWS Wiki](https://github.com/Green-Biome-Institute/AWS/wiki)
