## SECTION 6. Special ISSUE 2

### •	What happens when you reboot an instance and what can you do?
Solution –
When we reboot an EC2 instance, the EC2 instance's allocated IP is lost, and a new IP is assigned to it automatically following the reboot. We are unable to share the IP address as a result of this. AWS provides elastic IPs that can be connected with an EC2 instance to alleviate this problem. Even after a reboot, the elastic IP will not be modified or lost. One Elastic IP (EIP) address can be paired with a running instance for free. If you associate more EIPs with that instance, you will be paid on a prorated basis for each new EIP connected with that instance.

The instructions below describe how to assign and associate Elastic IPs to an EC2 instance.

# Step 1:
Selecting Elastic IPs menu under Network & Security from AWS console.

![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%202%20-%201.jpg?raw=true)

# Step 2:
Click on Allocating Elastic IP address to allocate an IP from AWS pool of IPs.

![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%202%20-%202.jpg?raw=true)

# Step 3:
Allocated elastic IP.

![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%202%20-%203.jpg?raw=true)

# Step 4:
Select Associate Elastic IP Address from Actions To associate an allocated Elastic IP to an EC2 instance.

![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%202%20-%204.jpg?raw=true)

# Step 5:
Choose the EC2 instance and an IP from the list and Elastic IP will be associated to the selected instance.

![](https://github.com/pravesh009/R-AWS-Photo-Site/blob/master/screenshot/Special%20Issue%202%20-%205.jpg?raw=true)