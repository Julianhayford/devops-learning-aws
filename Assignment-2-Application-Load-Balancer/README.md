# Assignment 1 – AWS VPC and Networking

## Objective

Build a custom AWS network infrastructure with public and private subnets, secure connectivity and controlled internet access.

## AWS Services Used

- Amazon VPC
- Amazon EC2
- Internet Gateway
- NAT Gateway
- Elastic IP
- Route Tables
- Security Groups
- Amazon CloudWatch

## Tasks Completed

### 1. VPC Configuration

- Created a custom VPC named Devops-vpc.
- Configured the IPv4 CIDR block as 10.0.0.0/16.
- Used the Europe (Stockholm) eu-north-1 region.

### 2. Public and Private Subnets

- Created a public subnet with CIDR 10.0.1.0/24.
- Created a private subnet with CIDR 10.0.2.0/24.
- Separated publicly accessible resources from private infrastructure.

### 3. Internet Gateway

- Created an Internet Gateway.
- Attached the Internet Gateway to the VPC.
- Configured internet connectivity for the public subnet.

### 4. NAT Gateway

- Created a NAT Gateway within the public subnet.
- Allocated and associated an Elastic IP address.
- Enabled outbound internet connectivity for private resources without assigning them public IP addresses.

### 5. Route Tables

- Created public and private route tables.
- Configured the public route table with a 0.0.0.0/0 route through the Internet Gateway.
- Configured the private route table with a 0.0.0.0/0 route through the NAT Gateway.
- Associated each subnet with its respective route table.

### 6. EC2 Instances

- Launched an EC2 instance within the public subnet.
- Launched an EC2 instance within the private subnet.
- Assigned a public IP address to the public instance.
- Ensured the private instance had no public IP address.

### 7. Security Groups

- Configured security groups to control inbound and outbound traffic.
- Restricted SSH and HTTP access to the public instance to my IP address.
- Restricted access to the private instance to internal traffic.

### 8. Bastion Host

- Deployed a bastion host within the public subnet.
- Configured a controlled access point for private EC2 infrastructure.
- Learnt how bastion hosts provide administrative access without exposing private instances directly to the internet.

### 9. CloudWatch Monitoring

- Explored Amazon CloudWatch for EC2 monitoring.
- Learnt how infrastructure metrics can be used to monitor resource performance and availability.

## Network Architecture

Internet
    |
Internet Gateway
    |
Public Subnet
    |-- Public EC2 Instance
    |-- Bastion Host
    |-- NAT Gateway
            |
Private Subnet
    |-- Private EC2 Instance

## Key Concepts Learnt

- VPC architecture and network isolation.
- CIDR blocks and IP addressing.
- Public and private subnet configuration.
- Internet Gateway and NAT Gateway functionality.
- Route table configuration and traffic routing.
- Security groups and network access control.
- EC2 instance deployment.
- Bastion host access.
- Infrastructure monitoring using CloudWatch.

## Outcome

Successfully deployed a custom AWS VPC with public and private networking, controlled internet connectivity and security group restrictions.

## Skills Developed

- AWS Networking
- Cloud Infrastructure
- Network Security
- EC2 Administration
- Infrastructure Monitoring
- Cloud Architecture
