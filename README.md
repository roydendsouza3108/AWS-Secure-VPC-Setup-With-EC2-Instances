# AWS Secure VPC Setup with EC2 Instances

## 📌 Project Overview
This repository documents the hands-on implementation of a secure, tiered AWS network architecture. The project demonstrates the deployment of a **Virtual Private Cloud (VPC)** designed with high security and scalability in mind, separating public-facing resources from private backend workloads.

By building this, I gained practical experience in **Network Partitioning**, **Identity and Access Management (IAM)**, and **Stateful/Stateless traffic filtering**.



---

## 🏗️ Architecture Components

### 1. Networking & Connectivity
* **Custom VPC:** Defined with a custom CIDR block to provide a dedicated private network.
* **Subnet Partitioning:** * **Public Subnet:** Hosts the Internet Gateway (IGW) for direct web access.
    * **Private Subnet:** Isolated from the internet, accessible only via the internal network.
* **NAT Gateway:** Configured in the public subnet to allow instances in the private subnet to download updates securely without being exposed to inbound internet traffic.
* **Routing Tables:** Custom route tables associated with specific subnets to control traffic flow (**IGW** for public, **NAT** for private).

### 2. Security & Access Control
* **Network ACLs (Stateless):** Implemented at the subnet level as a first line of defense.
* **Security Groups (Stateful):** Implemented at the instance level, following the **Principle of Least Privilege** (e.g., allowing port 22/80 only from specific sources).
* **IAM Roles:** Assigned to EC2 instances to allow secure interaction with other AWS services without the need for hardcoded credentials.
* **SSH Key Management:** Secure access via RSA key pairs with restricted inbound rules.

---

## 🚀 Implementation Workflow

### Phase 1: Infrastructure Setup
1.  Created the VPC and subnets.
2.  Attached the **Internet Gateway** to the VPC.
3.  Provisioned an **Elastic IP** and attached it to a **NAT Gateway**.
4.  Configured and associated Public and Private Route Tables.

### Phase 2: Compute & Security
1.  Launched an EC2 instance in the **Public Subnet** (Bastion/Web Host).
2.  Launched an EC2 instance in the **Private Subnet** (App/Database Host).
3.  Defined Security Group rules:
    * **Public SG:** Allow SSH (22) from my IP and HTTP (80) from anywhere.
    * **Private SG:** Allow SSH and internal traffic **only** from the Public Subnet's Security Group.
4.  Created and attached **IAM Policies** to provide required permissions.

### Phase 3: Testing & Validation
1.  **External Access:** Successfully SSH’d into the public instance using the private key.
2.  **Internal Connectivity:** Verified connectivity from the public instance to the private instance using private IP addresses.
3.  **Outbound Access:** Verified that the private instance could reach the internet for updates (via NAT) while remaining unreachable from the outside.
4.  **Security Audit:** Confirmed that unauthorized ports were blocked by both Security Groups and NACLs.

---

## 🛠️ Tools Used
* **Platform:** Amazon Web Services (AWS)
* **Services:** VPC, EC2, IAM, NAT Gateway, IGW, Route Tables.
* **Security:** SSH, NACLs, Security Groups.

---

## 📖 Key Takeaways
* Understanding the difference between **Stateful** (Security Groups) and **Stateless** (NACLs) traffic filtering.
* The importance of using a **NAT Gateway** for patching private resources.
* How to use **Bastion Hosts** or jump boxes to manage private infrastructure securely.
