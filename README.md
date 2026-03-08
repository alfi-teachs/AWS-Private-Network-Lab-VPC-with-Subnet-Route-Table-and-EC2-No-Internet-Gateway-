# AWS-Private-Network

Lab-VPC-with-Subnet-Route-Table-and-EC2-No-Internet-Gateway-


# Step 1: Login to AWS

Open AWS Management Console.

Login with your IAM user / root account.

Search VPC in the AWS search bar and open VPC Dashboard.

# Step 2: Create VPC

Click Create VPC.

Select VPC only.

Enter:

Name: my-private-vpc

IPv4 CIDR block: 10.0.0.0/16

Tenancy: Default

Click Create VPC.

This creates your private network space.

# Step 3: Create Subnet

In the VPC dashboard, click Subnets.

Click Create subnet.

Enter:

VPC: my-private-vpc

Subnet name: private-subnet

Availability Zone: ap-south-1a (or any)

IPv4 CIDR block: 10.0.1.0/24

Click Create subnet.

# Step 4: Create Route Table

Go to Route Tables.

Click Create route table.

Enter:

Name: private-route-table

VPC: my-private-vpc

Click Create route table.

# Step 5: Associate Subnet with Route Table

Select private-route-table.

Open Subnet Associations tab.

Click Edit subnet associations.

Select private-subnet.

Click Save associations.

# Step 6: Check Route Table

Click Routes tab.

You will see the default route:

Destination      Target
10.0.0.0/16      local


This means:

Traffic inside the VPC is allowed

No internet access because there is no Internet Gateway

# Step 7: Launch EC2 Instance

Go to EC2 Dashboard.

Click Launch Instance.

Enter:

Name: private-ec2

AMI: Amazon Linux

Instance type: t2.micro

Network settings:

VPC: my-private-vpc

Subnet: private-subnet

Auto Assign Public IP: Disable

Create/select Key Pair.

Click Launch Instance.

# Step 8: Observe the Result

Your instance will have:

Private IP: Yes

Public IP: No

Internet access: No
