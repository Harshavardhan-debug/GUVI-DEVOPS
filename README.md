# GUVI-DEVOPS
#PROJECT 1 IS AWS 3 TIER ARCHITECTURE 
AWS 3-tier application project, these are all the AWS services and resources involved, including the optional Auto Scaling implementation.
AWS services used in the project
Amazon VPC	Create isolated network infrastructure
Amazon EC2	Host Web Tier and Application Tier servers
Amazon VPC – Internet Gateway	Allow internet communication for public resources
Amazon VPC – NAT Gateway	Allow private EC2 instances to access the internet outbound
Amazon VPC – Elastic IP	Provide a static public IP for NAT Gateway
Amazon VPC – Route Tables	Control network traffic routing
Amazon VPC – Subnets	Separate public, application and database tiers
Amazon VPC – Security Groups	Control inbound and outbound traffic
Elastic Load Balancing (ALB)	Distribute incoming traffic across EC2 instance
Amazon RDS (MySQL)	Host the application's relational database
AWS Identity and Access Management (IAM)	Manage EC2 roles and permissions
AWS Systems Manager (SSM)	Connect to private EC2 instances using Session Manager
# Here is the actual architecture resource inventory.
VPC	Production-VPC	1
Internet Gateway	1
NAT Gateway		1
Elastic IP		1
Public Subnets	2
Private App Subnets	2
Private DB Subnets	2
Route Tables	3
Route Table Associations	6
Web EC2 Instances		2
Application EC2 Instances	2
Security Groups	5
Public Application Load Balancer	1
Internal Application Load Balancer	1
Target Groups	2
RDS DB Subnet Group	1
RDS MySQL Instance	1
IAM Role	1
