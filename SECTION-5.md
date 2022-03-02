## SECTION 5. Special ISSUE 1
### •	What happens when an instance stops running?
Solution –
When we stop an instance, all of its data as well as its running state are lost. Back up your data and running instances to persistent storage to avoid losing them. For this type of storage, AWS offers the S3 persistent storage capability. If necessary, we'll be able to restore using the backed-up image. When the instance is paused, we can make changes to it. We will be charged based on the alterations we make.

Follow the instructions below to produce a backup/AMI image from an EC2 instance.

# Step 1:
Create an image, choose the EC2 instance and then select the option "Create Image" from Actions.
![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%201%20-%201.jpeg?raw=true)

# Step 2:
Create the image in the next screen.
![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%201%20-%202.jpeg?raw=true)

# Step 3:
Go ahead and copy the AMI
![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%201%20-%203.jpeg?raw=true)

# Step 4:
You'll receive a message that the request is initialised.
![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%201%20-%204.jpeg?raw=true)
