# AWS Secure VPC Setup with EC2 Instances

## 📌 Project Overview
This repository documents the hands-on implementation of a secure, tiered AWS network architecture. The project demonstrates the deployment of a **Virtual Private Cloud (VPC)** designed with high security and scalability in mind, separating public-facing resources from private backend workloads.

By building this, I gained practical experience in **Network Partitioning**, **Identity and Access Management (IAM)**, and **Stateful/Stateless traffic filtering**.

---

## 🏗️ Phase 1: VPC Design and Network Partitioning

The foundation of this project is a custom VPC configured with isolated subnets across multiple Availability Zones to ensure high availability.

### 1. VPC Creation
First, I created a custom VPC named `vpc-project-vpc` with an IPv4 CIDR block of `10.0.0.0/16` to provide a dedicated private network.
![VPC Dashboard](<assets/Screenshot 2026-03-03 at 3.57.34 PM.png>)

### 2. Subnet Architecture
The VPC is partitioned into four subnets spread across two Availability Zones (`us-east-1a` and `us-east-1b`). This includes two public subnets for internet-facing resources and two private subnets for isolated backend workloads.
![VPC Resource Map Overview](<assets/Screenshot 2026-03-03 at 3.58.02 PM.png>)

---

## 🌐 Phase 2: Routing and Internet Connectivity

To control traffic flow, I implemented separate routing strategies for the public and private subnets.

### 3. Public Route Table & Internet Gateway
I attached an Internet Gateway (`vpc-project-igw`) to the VPC and configured the public route table (`vpc-project-rtb-public`) to route external traffic to it. This allows resources in the public subnets to communicate directly with the internet.
![Public Route Table](<assets/Screenshot 2026-03-03 at 3.58.18 PM.png>)

### 4. Private Route Table Configuration
For the private subnets, outbound traffic is routed to NAT Gateways rather than the Internet Gateway. This ensures private instances can reach the internet (e.g., for downloading security patches) without being exposed to incoming internet traffic.
![Private Route Table](<assets/Screenshot 2026-03-03 at 3.58.32 PM.png>)

### 5. NAT Gateways
I provisioned two public NAT Gateways (`vpc-project-nat-public...`) residing in the public subnets to facilitate secure outbound internet access for the private subnets.
![NAT Gateways](<assets/Screenshot 2026-03-03 at 3.59.12 PM.png>)

---

## 🔒 Phase 3: Security Groups and Access Control

Security Groups act as stateful firewalls at the instance level. I implemented strict rules based on the Principle of Least Privilege.

### 6. Security Group Inventory
I created multiple specialized security groups, including `vpc-project-lb-sg` for the load balancer, `vpc-project` for the backend application servers, and `launch-wizard-1` for the bastion host.
![Security Groups List](<assets/Screenshot 2026-03-03 at 4.00.21 PM.png>)

### 7. Bastion Host Security Rules
The public Bastion host is secured to only allow inbound SSH traffic (TCP port 22). *(Note: In a production environment, the source `0.0.0.0/0` should be restricted to a specific administrator IP address)*.
![Bastion Security Rules](<assets/Screenshot 2026-03-03 at 4.03.54 PM.png>)

### 8. Private App Server Security Rules
The private App Servers are strictly isolated. They are configured to only accept HTTP traffic (Port 8000) originating from the Load Balancer's specific Security Group (`sg-047a...`), and SSH traffic (Port 22) originating specifically from the Bastion Host's Security Group (`sg-07de...`).
![App Server Security Rules](<assets/Screenshot 2026-03-03 at 4.04.20 PM.png>)

---

## 💻 Phase 4: Compute Provisioning

With the network and security infrastructure in place, I deployed the EC2 instances.

### 9. Launch Templates
I created a launch template (`vpc-project-launch-template`) to define the standard configuration for my application servers, specifying the `t3.micro` instance type and associating it with the secure `vpc-project` security group and `vpc-project-key-pair` for SSH access.
![Launch Template Details](<assets/Screenshot 2026-03-03 at 4.04.50 PM.png>)

### 10. EC2 Instances Deployment
The infrastructure runs three compute instances: one `bastion host` residing in a public subnet for management access, and two backend `App servers` operating securely within the private subnets.
![EC2 Instances Dashboard](<assets/Screenshot 2026-03-03 at 4.03.38 PM.png>)

---

## ⚖️ Phase 5: High Availability and Load Balancing

To ensure the application is scalable and fault-tolerant, I implemented Auto Scaling and an Application Load Balancer (ALB).

### 11. Auto Scaling Group Configuration
I deployed an Auto Scaling Group (`vpc-project-asg`) using the custom launch template, setting the desired capacity to 2 instances to maintain high availability. 
![Auto Scaling Configuration](<assets/Screenshot 2026-03-03 at 4.01.01 PM.png>)

### 12. Instance Management
The Auto Scaling Group successfully manages the backend compute layer, ensuring that two application instances are `InService` and completely `Healthy` at all times.
![Auto Scaling Instance Management](<assets/Screenshot 2026-03-03 at 4.01.13 PM.png>)

### 13. Application Load Balancer Rules
I set up an internet-facing Application Load Balancer (`vpc-project-load-balancer`) configured with a listener on HTTP port 80. The default rule actively forwards all incoming web traffic to my target group.
![Load Balancer Listeners](<assets/Screenshot 2026-03-03 at 4.02.11 PM.png>)

### 14. Load Balancer Resource Flow
The Load Balancer's resource map provides a clear visualization of the traffic flow: external requests arrive on HTTP:80, match the listener rule, and are forwarded seamlessly to the target group consisting of the private instances.
![Load Balancer Resource Map](<assets/Screenshot 2026-03-03 at 4.02.48 PM.png>)

### 15. Target Group Health Checks
The target group (`vpc-project-tg`) continuously monitors the application instances on Port 8000. The dashboard confirms that both registered targets (App server 1 and App server 2) are reporting as `Healthy` and are actively receiving distributed traffic from the ALB.
![Target Group Health Checks](<assets/Screenshot 2026-03-03 at 4.01.47 PM.png>)

---

## 🛠️ Tools Used
* **Platform:** Amazon Web Services (AWS)
* **Services:** VPC, EC2, IAM, NAT Gateway, IGW, Route Tables, Application Load Balancer (ALB), Auto Scaling Groups (ASG).
* **Security:** SSH, Network ACLs, Security Groups.
