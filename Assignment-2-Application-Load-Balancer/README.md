# Assignment 2 – AWS Application Load Balancer

## Objective

Deploy a highly available web application across multiple Availability Zones using an Application Load Balancer, private EC2 instances and secure network configurations.

## AWS Services Used

- Amazon VPC
- Amazon EC2
- Application Load Balancer (ALB)
- Target Groups
- Security Groups
- AWS Certificate Manager (ACM)
- Amazon EC2 Auto Scaling
- Amazon CloudWatch

## Additional Technologies Used

- NGINX
- Linux
- Bash
- Cloudflare DNS
- HTTPS
- curl

## Tasks Completed

### 1. Multi-Availability Zone Networking

- Extended the existing VPC infrastructure.
- Configured two public subnets across separate Availability Zones.
- Configured two private subnets across separate Availability Zones.
- Associated the subnets with their respective route tables.
- Used eu-north-1a and eu-north-1b Availability Zones.

| Subnet | CIDR Block | Availability Zone |
|---|---|---|
| Public Subnet 1 | 10.0.1.0/24 | eu-north-1a |
| Public Subnet 2 | 10.0.3.0/24 | eu-north-1b |
| Private Subnet 1 | 10.0.2.0/24 | eu-north-1a |
| Private Subnet 2 | 10.0.4.0/24 | eu-north-1b |

### 2. EC2 Instance Deployment

- Launched two Amazon Linux 2023 EC2 instances.
- Used the t3.micro instance type.
- Deployed each instance in a separate private subnet.
- Disabled public IP addresses on both instances.
- Used EC2 user data to automate NGINX installation.
- Configured web pages to identify the backend servers.

### 3. Target Group Configuration

- Created a target group named web-server-tg.
- Configured the target type as Instance.
- Configured HTTP traffic on port 80.
- Registered both EC2 instances with the target group.
- Configured health checks using the root path (/).
- Verified that both instances reported a healthy status.

### 4. Application Load Balancer

- Created an internet-facing Application Load Balancer named devops-alb.
- Deployed the load balancer across two public subnets.
- Configured an HTTP listener on port 80.
- Configured the listener to forward requests to the target group.
- Distributed incoming web traffic across the backend EC2 instances.

### 5. Security Groups

- Created a dedicated security group for the Application Load Balancer.
- Allowed inbound HTTP traffic from the internet.
- Created a separate security group for the backend EC2 instances.
- Restricted inbound HTTP traffic on the EC2 instances to the ALB security group.
- Prevented direct public access to the backend servers.

### 6. Custom Domain and DNS

- Configured a custom subdomain using Cloudflare DNS.
- Created a CNAME record pointing to the Application Load Balancer DNS name.
- Learnt how DNS records route users to AWS-hosted infrastructure.

### 7. HTTPS and AWS Certificate Manager

- Requested an SSL/TLS certificate using AWS Certificate Manager.
- Configured DNS validation through Cloudflare.
- Learnt how HTTPS encrypts communication between clients and the load balancer.

### 8. Auto Scaling

- Explored EC2 Auto Scaling to support application availability and scalability.
- Learnt how Auto Scaling Groups maintain desired instance capacity.
- Learnt how Auto Scaling integrates with Application Load Balancers and target groups.

### 9. CloudWatch Monitoring

- Explored CloudWatch monitoring for the Application Load Balancer.
- Reviewed infrastructure health and performance metrics.
- Learnt the importance of monitoring request counts, healthy hosts and response times.

### 10. Testing and Troubleshooting

- Accessed the application using the load balancer DNS name.
- Used curl to send repeated HTTP requests.
- Verified that requests were distributed across both backend servers.
- Troubleshot unhealthy target group instances.
- Reviewed security group configurations and network connectivity.
- Verified that both backend instances were healthy.

## Example NGINX Installation Script

```bash
#!/bin/bash

dnf update -y
dnf install nginx -y

systemctl enable nginx
systemctl start nginx

echo "<h1>Web Server 1</h1>" > /usr/share/nginx/html/index.html
```

## Load Balancer Testing

```bash
curl http://<ALB-DNS-NAME>
```

Repeated request testing:

```bash
for i in {1..10}; do
    curl http://<ALB-DNS-NAME>
    echo
done
```

## Network Architecture

```text
                   Internet
                       |
                 Cloudflare DNS
                       |
          Application Load Balancer
              (Public Subnets)
                       |
                  Target Group
                  /          \
                 /            \
        Private Subnet 1   Private Subnet 2
             EC2 1              EC2 2
             NGINX              NGINX
          eu-north-1a        eu-north-1b
```

## Key Concepts Learnt

- Application Load Balancing.
- High availability across Availability Zones.
- Target groups and health checks.
- Public and private subnet architecture.
- Security group referencing.
- Automated EC2 configuration using user data.
- NGINX web server deployment.
- DNS and custom domain configuration.
- SSL/TLS certificates and HTTPS.
- Horizontal scaling and Auto Scaling Groups.
- Infrastructure monitoring and troubleshooting.

## Outcome

Successfully deployed and tested a multi-Availability Zone
web application using an Application Load Balancer and two
private EC2 instances.

Verified that both backend instances were healthy and that
incoming requests were distributed across the infrastructure.

## Skills Developed

- AWS Cloud Infrastructure
- Load Balancing
- High Availability
- Cloud Networking
- Network Security
- Linux Administration
- Bash Scripting
- DNS Management
- SSL/TLS
- Infrastructure Monitoring
- Cloud Troubleshooting
