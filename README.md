# aws-3-tier-web-application
Network Configuration
# AWS 3-Tier Web Application Architecture – Multi-AZ Network Configuration

## Project Overview

Designed and configured a highly available and secure 3-tier network architecture using Amazon Web Services (AWS).

The architecture separates the application into three layers: Web Tier, Application Tier and Database Tier.

The infrastructure is distributed across three Availability Zones to improve availability and fault tolerance.

## Architecture Components

- Amazon VPC
- Three Availability Zones
- 12 Public and Private Subnets
- Internet-facing Application Load Balancer
- Internal Application Load Balancer
- Amazon EC2
- Amazon RDS MySQL
- Multi-AZ Database Deployment
- Security Groups
- Route Tables
- Network ACLs

## Network Configuration

**VPC CIDR:** 10.0.0.0/16

### Subnet Allocation

| Subnet | CIDR |
|---|---|
| Public Web A | 10.0.0.0/20 |
| Public Web B | 10.0.16.0/20 |
| Public Web C | 10.0.32.0/20 |
| Private Web A | 10.0.48.0/20 |
| Private Web B | 10.0.64.0/20 |
| Private Web C | 10.0.80.0/20 |
| Private App A | 10.0.96.0/20 |
| Private App B | 10.0.112.0/20 |
| Private App C | 10.0.128.0/20 |
| Private DB A | 10.0.144.0/20 |
| Private DB B | 10.0.160.0/20 |
| Private DB C | 10.0.176.0/20 |

## Architecture Diagram

![AWS 3-Tier Architecture](architecture/aws-3-tier-architecture.png)

## Implementation Details

### 1. Amazon VPC
Created a custom VPC using CIDR 10.0.0.0/16 to provide an isolated network environment.

### 2. Subnet Configuration
Created separate public and private subnets across three Availability Zones for network segmentation.

### 3. Frontend Load Balancer
Configured an internet-facing Application Load Balancer to distribute incoming user requests across frontend servers.

### 4. Frontend Web Tier
Deployed EC2 instances in private web subnets to host the frontend application.

### 5. Backend Load Balancer
Configured an internal Application Load Balancer to distribute application traffic to backend servers.

### 6. Backend Application Tier
Deployed backend EC2 instances in private application subnets to process application requests and communicate with the database.

### 7. Database Tier
Configured Amazon RDS MySQL in private database subnets with Multi-AZ deployment for database availability.

### 8. Network Security
Used Security Groups and Network ACLs to control network traffic and restrict unauthorized access.

## Network Traffic Flow

Internet User → Frontend ALB → Frontend EC2 → Backend ALB → Backend EC2 → Amazon RDS

## Testing and Validation

- Verified IP addressing and subnet allocation.
- Checked load balancer health checks.
- Tested application connectivity.
- Verified security group rules.
- Checked backend-to-database connectivity.
- Validated database availability.

## Skills Demonstrated

- AWS Networking
- VPC and Subnet Configuration
- IPv4 and CIDR Addressing
- Application Load Balancer
- EC2 Instance Configuration
- Amazon RDS
- Multi-AZ Architecture
- Network Security
- Network Troubleshooting

## Project Outcome

Developed practical knowledge of designing and configuring a secure, scalable and highly available AWS network infrastructure using a three-tier architecture.
SCREENSHOTS OF AWS MANUAL WORKS:

<img width="1614" height="466" alt="Screenshot 2026-12-21 182359" src="https://github.com/user-attachments/assets/4f864e6b-bcbb-4ce5-892d-4a1cff4e4496" />

