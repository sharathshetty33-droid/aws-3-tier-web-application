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
![Uploading Screenshot 2026-12-21 202240.png…]()
<img width="1919" height="518" alt="Screenshot 2026-12-21 201908" src="https://github.com/user-attachments/assets/6f7c90aa-e262-4130-af40-60558f88776f" />
<img width="1916" height="546" alt="Screenshot 2026-12-21 201741" src="https://github.com/user-attachments/assets/7952590c-685c-4b54-8b9a-d4ef69f78014" />
<img width="1187" height="712" alt="Screenshot 2026-12-21 201730" src="https://github.com/user-attachments/assets/f10efef7-9961-4fe8-93b2-8900cfc98504" />
<img width="1919" height="273" alt="Screenshot 2026-12-21 200915" src="https://github.com/user-attachments/assets/92b9aa47-2050-4149-8a5d-093e562f131d" />
<img width="1917" height="818" alt="Screenshot 2026-12-21 200854" src="https://github.com/user-attachments/assets/308ab6f8-dc39-4976-b34a-ec3e6f1d6555" />
<img width="1670" height="643" alt="Screenshot 2026-12-21 200214" src="https://github.com/user-attachments/assets/7ebc2054-bebd-498e-a3a6-8c73ddee62fd" />
<img width="1916" height="708" alt="Screenshot 2026-12-21 200043" src="https://github.com/user-attachments/assets/f3cc15f2-d1d2-45e1-8edd-c1213fb89fc3" />
<img width="1915" height="263" alt="Screenshot 2026-12-21 200014" src="https://github.com/user-attachments/assets/5f9ff79b-fd4c-452d-98f1-33ec4f454567" />
<img width="1910" height="227" alt="Screenshot 2026-12-21 195940" src="https://github.com/user-attachments/assets/f6360d55-3c62-48da-a334-384b300a55a6" />
<img width="79" height="21" alt="Screenshot 2026-12-21 195929" src="https://github.com/user-attachments/assets/5eaa6f71-7a63-44ae-b876-5b98214cd670" />
<img width="1913" height="256" alt="Screenshot 2026-12-21 195917" src="https://github.com/user-attachments/assets/5a03cee1-0b02-4f35-8281-e6c935c95b6b" />
<img width="1916" height="258" alt="Screenshot 2026-12-21 195858" src="https://github.com/user-attachments/assets/efbf704d-9448-41a7-8f43-057d488e8b6b" />
<img width="1901" height="229" alt="Screenshot 2026-12-21 195832" src="https://github.com/user-attachments/assets/1b1d7809-c509-49c4-96a9-e7b9d53a9368" />
<img width="1918" height="543" alt="Screenshot 2026-12-21 195802" src="https://github.com/user-attachments/assets/2abf6a09-f3b3-4ee3-894c-700250152c66" />
<img width="1919" height="880" alt="Screenshot 2026-12-21 194411" src="https://github.com/user-attachments/assets/ec298230-e122-4d6a-b007-52fb947073cc" />
<img width="1919" height="907" alt="Screenshot 2026-12-21 194338" src="https://github.com/user-attachments/assets/8fb7205c-997e-43a3-a398-e0ecb995bbbb" />
<img width="1919" height="850" alt="Screenshot 2026-12-21 194305" src="https://github.com/user-attachments/assets/162b6366-b096-44bb-9df5-72e802ce00f9" />
<img width="1918" height="243" alt="Screenshot 2026-12-21 192054" src="https://github.com/user-attachments/assets/277d875d-6c95-4bd3-86b7-b9aef1815557" />
<img width="1654" height="704" alt="Screenshot 2026-12-21 190651" src="https://github.com/user-attachments/assets/6d993ff1-53c0-42a5-abef-4323bad438f7" />
<img width="1652" height="236" alt="Screenshot 2026-12-21 182454" src="https://github.com/user-attachments/assets/f3f3bdcc-c442-438b-9ab5-6c39f191fbb9" />


