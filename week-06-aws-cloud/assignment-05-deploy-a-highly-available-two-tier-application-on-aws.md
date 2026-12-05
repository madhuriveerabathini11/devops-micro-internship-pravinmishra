# Assignment 5 — Deploy a Highly Available Two-Tier Application on AWS (VPC + ALB + ASG + Multi-AZ RDS)

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will design and deploy a highly available two-tier web application on AWS: highly available networking across two Availability Zones, an Application Load Balancer, an Auto Scaling Group for the web tier, and a private Multi-AZ RDS database. You must prove high availability with real failure tests.

---

# Task 1 — Create HA Networking (VPC + 4 Subnets + IGW + NAT + Route Tables)

## Goal

Build a VPC (10.0.0.0/16) with two public and two private subnets across two Availability Zones, an Internet Gateway, a NAT Gateway, and the matching public/private route tables.

### Evidence

#### Screenshot 1 — VPC details showing CIDR 10.0.0.0/16

<img width="1911" height="601" alt="image" src="https://github.com/user-attachments/assets/7e1fb155-b3f0-4e48-96e6-6aecfdbde528" />

---

#### Screenshot 2 — Subnets list showing four subnets and their Availability Zones

<img width="915" height="97" alt="image" src="https://github.com/user-attachments/assets/3f624ea7-d2d8-4f06-b2d2-a73d06f65aff" />


---

#### Screenshot 3 — Public route table showing the Internet Gateway route and both public-subnet associations
<img width="987" height="642" alt="image" src="https://github.com/user-attachments/assets/8da94af1-6813-41db-93b4-8908f7e39247" />


---

#### Screenshot 4 — Private route table showing the NAT Gateway route and both private-subnet associations

<img width="1542" height="756" alt="image" src="https://github.com/user-attachments/assets/3995dab7-49e4-48c0-a6b3-bf8e2a5c4b0a" />


---

#### Screenshot 5 — NAT Gateway status showing Available and the Elastic IP

<img width="1102" height="215" alt="image" src="https://github.com/user-attachments/assets/c85fe58a-64d4-4c60-aaf6-75f817f318d1" />


---

# Task 2 — Create Security Groups (ALB, EC2, RDS) with Least Privilege

## Goal

Create `ha-alb-sg` (HTTP public), `ha-web-sg` (HTTP only from `ha-alb-sg`, SSH from your IP), and `ha-db-sg` (database port only from `ha-web-sg`).

### Evidence

#### Screenshot 6 — ALB Security Group inbound rules

<img width="1147" height="282" alt="Screenshot 2026-12-05 165103" src="https://github.com/user-attachments/assets/b14257a7-f040-4322-85c2-2cbc547ec11f" />


---

#### Screenshot 7 — EC2 Security Group inbound rules showing the ALB Security Group reference and SSH from your IP

<img width="563" height="268" alt="Screenshot 2026-12-05 165125" src="https://github.com/user-attachments/assets/4e88f8f6-a368-4db1-a983-9750e43f74da" />


---

#### Screenshot 8 — RDS Security Group inbound rule showing the database port allowed only from the EC2 Security Group

<img width="572" height="257" alt="Screenshot 2026-12-05 165136" src="https://github.com/user-attachments/assets/c916f3e3-53a0-4ee4-9cf5-b895d313d1b9" />

---

# Task 3 — Deploy Database Tier (RDS Multi-AZ in Private Subnets)

## Goal

Launch a private, Multi-AZ RDS database (MySQL or PostgreSQL) using the private DB Subnet Group and `ha-db-sg`.

### Evidence

#### Screenshot 9 — RDS summary showing Multi-AZ = Yes and Publicly accessible = No

<img width="1282" height="592" alt="image" src="https://github.com/user-attachments/assets/6072be9b-d505-416f-b63c-d8b82d1ee334" />


---

#### Screenshot 10 — RDS connectivity section showing the DB Subnet Group and Security Group

<img width="987" height="627" alt="image" src="https://github.com/user-attachments/assets/16028bd7-5d0f-4b49-b1eb-5f10e94027a3" />

---

# Task 4 — Build a Launch Template (User Data Installs App + Connects to DB)

## Goal

Create a Launch Template whose user data installs the web-server runtime, deploys the application, configures the database connection, and starts the required services.

### Evidence

#### Screenshot 11 — Launch Template details showing that user data exists, including a visible snippet

<img width="385" height="192" alt="image" src="https://github.com/user-attachments/assets/1cddb911-fb37-4ff0-a0d5-d47134e6619f" />


---

#### Screenshot 12 — A running instance created from the template showing that the application responds on port 80 through a local test or browser using its public IP

<img width="387" height="130" alt="image" src="https://github.com/user-attachments/assets/458fd835-b471-4519-adc5-8dbcb9d015d8" />

---

# Task 5 — Create an Application Load Balancer (ALB) Across 2 Public Subnets

## Goal

Create an internet-facing ALB across both public subnets with an HTTP listener and a healthy instance target group.

### Evidence

#### Screenshot 13 — ALB details showing two public subnets in two Availability Zones

<img width="485" height="182" alt="image" src="https://github.com/user-attachments/assets/8901a1bb-bf0d-4ae4-b443-eef15f0d54df" />


---

#### Screenshot 14 — Target group showing at least one healthy target

<img width="487" height="182" alt="image" src="https://github.com/user-attachments/assets/ace7320d-ff92-4667-81b5-8036ca2f5441" />

---

# Task 6 — Create Auto Scaling Group (ASG) in 2 Public Subnets

## Goal

Create an Auto Scaling Group from the Launch Template across both public subnets, with desired capacity 2, minimum 2, and maximum 4, registered to the ALB target group.

### Evidence

#### Screenshot 15 — Auto Scaling Group showing desired, minimum, and maximum capacity and the selected subnet Availability Zones

<img width="400" height="126" alt="image" src="https://github.com/user-attachments/assets/4d70c713-e8d2-4996-a327-552c88fbe484" />



---

#### Screenshot 16 — EC2 instances list showing two running instances in different Availability Zones

<img width="405" height="110" alt="image" src="https://github.com/user-attachments/assets/d7efcfe8-bbaf-412b-9ec9-a5f86284989b" />

---

# Task 7 — Configure App to Use RDS + Validate Read/Write

## Goal

Confirm the application communicates with the RDS database through the ALB DNS name with at least one read and one write operation.

### Evidence

#### Screenshot 17 — Browser showing the application loaded through the ALB DNS name with the URL visible

<img width="942" height="267" alt="image" src="https://github.com/user-attachments/assets/b4afc53f-6bd7-4371-92f7-12649116793d" />

---

#### Screenshot 18 — Proof of a database write through a UI message or database query output

<img width="992" height="167" alt="image" src="https://github.com/user-attachments/assets/471ce99e-6bc0-47e4-b4a0-5e08d5b8a8b1" />



---

# Task 8 — High Availability Tests (Must Do Both)

## Goal

Test A: terminate one web instance and confirm the Auto Scaling Group replaces it automatically without interrupting the ALB.

Test B: simulate an Availability Zone impact (stop, detach, or reduce desired capacity in one AZ) and confirm the application stays available.

### Evidence

#### Screenshot 19 — EC2 showing the terminated instance and the newly launched instance; timestamps are helpful

<img width="888" height="257" alt="image" src="https://github.com/user-attachments/assets/ef9010b3-5b5f-490b-9ec2-fbc98bdc3ce0" />


---

#### Screenshot 20 — Target group showing healthy targets after replacement

<img width="492" height="215" alt="image" src="https://github.com/user-attachments/assets/520036f6-fffc-4faf-8678-4cd323c24853" />


---

#### Screenshot 21 — Evidence that an instance was removed, detached, placed in Standby, or stopped in one Availability Zone

<img width="716" height="270" alt="image" src="https://github.com/user-attachments/assets/94416c32-f409-4218-9932-38c183f3614c" />


---

#### Screenshot 22 — Browser showing that the ALB DNS endpoint still works during the change

<img width="655" height="237" alt="image" src="https://github.com/user-attachments/assets/e848e3d4-943c-4a79-bdfe-2dacff409176" />


---

# Task 9 — Architecture and Test-Results Summary

## Goal

Summarize the VPC/subnet layout, the ALB and Auto Scaling Group setup, the private Multi-AZ RDS setup, and the results of both high-availability tests.

### Evidence

#### Screenshot 23 — A simple architecture diagram, which may be hand-drawn, or an AWS console overview showing the components

<img width="1257" height="620" alt="image" src="https://github.com/user-attachments/assets/16311291-9c60-4699-a132-0ac9e66ef258" />


---

### Notes

Summarize the VPC and subnets across the two Availability Zones.

Created a VPC named epicbook-vpc with CIDR block 10.0.0.0/16. Configured subnets across two Availability Zones to provide high availability.
- Public Subnet 1: 10.0.1.0/24 in AZ-1.
- Private DB Subnet 1: 10.0.2.0/24 in AZ-1.
- Private DB Subnet 2: 10.0.3.0/24 in AZ-2.
The public subnet supports the Application Load Balancer, while private subnets provide isolation for database resources.
  
Summarize the ALB and Auto Scaling Group setup.

Created an Application Load Balancer (ALB) to distribute incoming HTTP traffic across EC2 instances. Configured an Auto Scaling Group across two Availability Zones using a Launch Template.

The Launch Template contains user data to install the web server, deploy the application, and configure database connectivity. The Auto Scaling Group maintains the required number of EC2 instances and automatically replaces unhealthy instances.

Summarize the private Multi-AZ RDS setup.

Created an Amazon RDS MySQL database named epicbook-db inside the private DB subnet group. The subnet group includes private subnets from two different Availability Zones.

Enabled private access by disabling public accessibility. Configured the RDS security group to allow MySQL traffic on port 3306 only from the EC2 security group. This improves database security and availability.

Summarize the results of both high-availability tests.

Test A – EC2 Instance Failure:

Terminated one EC2 instance to simulate an instance failure. The Auto Scaling Group detected the missing instance and automatically launched a replacement instance. The application continued to remain accessible through the Application Load Balancer.

Test B – Availability Zone Failure:

Simulated an Availability Zone impact by reducing or removing capacity in one AZ. The application remained accessible through the healthy Availability Zone, demonstrating the high-availability configuration.

Conclusion: The EpicBook application architecture provides high availability through an Application Load Balancer, Auto Scaling Group, multiple Availability Zones, and a private RDS database.
---

# LinkedIn Post (Required)

## Goal

Publish a LinkedIn post about the high-availability build, including the ALB URL (or a redacted screenshot), three to five lines on what you built and how you tested high availability, and one proof screenshot.

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/gzXRBGNw

---

#### Screenshot of LinkedIn post

<img width="1041" height="896" alt="image" src="https://github.com/user-attachments/assets/89ed9bec-3c33-463b-90c0-789f83b2b0a3" />


---

# Submission Instructions

- Add all required screenshots in your submission
- Do not expose passwords, connection strings, private keys, or account IDs

---

# Completion Checklist

- [✅] Task 1: VPC, four subnets, IGW, NAT Gateway, and route tables created (Screenshots 1–5)
- [✅] Task 2: Least-privilege ALB, EC2, and RDS security groups created (Screenshots 6–8)
- [✅] Task 3: Private Multi-AZ RDS created (Screenshots 9–10)
- [✅] Task 4: Self-configuring Launch Template created and tested (Screenshots 11–12)
- [✅] Task 5: ALB created across both public subnets (Screenshots 13–14)
- [✅] Task 6: Auto Scaling Group running two instances across two AZs (Screenshots 15–16)
- [✅] Task 7: Application verified through the ALB with a database read and write (Screenshots 17–18)
- [✅] Task 8: Both high-availability tests completed (Screenshots 19–22)
- [✅] Task 9: Architecture and test-results summary completed (Screenshot 23 & Notes)
- [✅] LinkedIn post published and URL submitted
- [✅] No sensitive data exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
