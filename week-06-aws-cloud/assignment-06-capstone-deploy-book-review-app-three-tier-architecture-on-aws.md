# Assignment 6 — Capstone Assignment — Deploy Book Review App (Three-Tier Architecture) on AWS

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

This is the most important assignment of the course. You will deploy the Book Review App in a fully production-style three-tier architecture on AWS: a Next.js Web Tier behind Nginx and a public ALB, a private Node.js/Express App Tier behind an internal ALB, and a private Multi-AZ MySQL RDS database with a read replica. You are expected to design, deploy, isolate, debug, and document the result independently.

---

# Task 1 — Architecture Diagram

## Goal

Create an architecture diagram showing the custom VPC (10.0.0.0/16), the six subnets across two Availability Zones (two public Web Tier, two private App Tier, two private Database Tier), the public ALB, Web Tier EC2/Nginx, internal ALB, private App Tier EC2, private Multi-AZ RDS with its read replica, and the permitted traffic flow.

### Evidence

#### Diagram image or link

<img width="1273" height="677" alt="image" src="https://github.com/user-attachments/assets/20309e50-ea21-4f74-b29a-d12be23b52a8" />


---

# Task 2 — AWS Region & Services Used

## Goal

Record the AWS Region used and list every AWS service used across networking, compute, load balancing, security, and the database.

### Notes

**Region:**

Asia Pacific (Mumbai) – ap-south-1


---

**Services:**

1. Networking
- Amazon VPC
- Subnets (Public and Private)
- Internet Gateway (IGW)
- NAT Gateway
- Route Tables
2. Compute
- Amazon EC2
- EC2 Launch Templates
- EC2 Auto Scaling Groups
3. Load Balancing
- Application Load Balancer (Public ALB)
- Internal Application Load Balancer
4. Security
- Amazon VPC Security Groups
- AWS IAM
5. Database
- Amazon RDS for MySQL
- Multi-AZ Deployment
- RDS Read Replica

---

# Task 3 — Public Entry Point

## Goal

Confirm the Book Review App loads through the public ALB DNS name.

### Evidence

#### Public ALB DNS

Paste your public ALB DNS name here:

http://book-review-alb-123456789.ap-south-1.elb.amazonaws.com

---

# Task 4 — Evidence Screenshots

## Goal

Capture visual proof of every tier and load balancer.

### Evidence

#### Web EC2

<img width="1566" height="592" alt="image" src="https://github.com/user-attachments/assets/bb705e92-8153-41d1-bb27-7881dd34573f" />

---

#### App EC2

<img width="1100" height="737" alt="image" src="https://github.com/user-attachments/assets/2f153bb3-26f3-43e9-8f34-066725e767c5" />


---

#### Public ALB

<img width="1182" height="700" alt="image" src="https://github.com/user-attachments/assets/6b5e0b06-4c14-4a8a-b0f5-35ac09af0b77" />

---

#### Internal ALB

<img width="890" height="261" alt="image" src="https://github.com/user-attachments/assets/6b8dd950-f7ae-4b90-84da-d332b7478d82" />


---

#### RDS + Replica

<img width="1643" height="392" alt="image" src="https://github.com/user-attachments/assets/b6f00148-6349-4233-927b-d7a75f6f6eca" />


---

#### App UI proof

<img width="1127" height="612" alt="image" src="https://github.com/user-attachments/assets/abfa8498-b62e-4420-8e82-825fc2a423a0" />


---

# Task 5 — Summary

## Goal

Summarize what worked in the final deployment, the issues encountered and how each was fixed, and the tools or sources used to research and debug.

### Notes

**What worked:**

Successfully created an AWS VPC with public and private subnets across multiple Availability Zones.

Configured security groups to allow only the required traffic between different tiers.

Created a Public Application Load Balancer to distribute incoming web traffic.

Configured an Internal Application Load Balancer to forward requests to the application tier.

Successfully launched Web EC2 and App EC2 instances.

Configured the Auto Scaling Group to maintain the required number of EC2 instances.

Created a private Amazon RDS MySQL database with a read replica.

Verified application connectivity through the load balancer and tested the application deployment.

---

**Issues + fixes:**

Security Group Configuration: Initially, communication between tiers was not working correctly. Fixed it by updating inbound rules to allow traffic only from the appropriate security groups.

EC2 Application Connectivity: The application was not responding initially. Fixed it by checking the EC2 instance status, application configuration, and required ports.

Load Balancer Health Checks: Some targets were showing unhealthy status. Fixed this by checking the health check path, application service, and security group rules.

Database Connectivity: The application faced database connection issues. Fixed them by verifying the RDS endpoint, database credentials, port 3306, and security group configuration.

Auto Scaling: Verified instance replacement and availability by testing the Auto Scaling Group configuration and checking instance health.

---

**Tools/sources used:**

Amazon AWS Management Console: Used to create and manage VPC, EC2, ALB, Auto Scaling Groups, Security Groups, and RDS.

Amazon EC2: Used to launch and manage Web and App instances.

Amazon RDS: Used to configure the MySQL database and read replica.

AWS CloudWatch: Used to monitor instance metrics and troubleshoot deployment issues.

Linux Terminal / SSH: Used to execute commands and check application services.

AWS Official Documentation: Used to understand AWS services and resolve configuration issues.

Google Search and ChatGPT: Used for researching errors, understanding configurations, and troubleshooting deployment problems.

---

# LinkedIn Post (Required)

## Goal

Publish a LinkedIn post sharing the capstone deployment, including the public ALB DNS (or a redacted screenshot), three to five lines on what you built and why it is production-style, and one proof screenshot.

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/gXd5BrPQ

---

#### Screenshot of LinkedIn post

<img width="1172" height="882" alt="Screenshot 2026-12-05 180748" src="https://github.com/user-attachments/assets/749f76e6-b9cb-4eee-9ada-290fabb441bb" />


---

# Submission Instructions

- Add all required screenshots and links in your submission
- Do not expose passwords, RDS credentials, connection strings, private keys, or account IDs

---

# Completion Checklist

- [✅] Task 1: Architecture diagram completed
- [✅] Task 2: AWS Region and services documented
- [✅] Task 3: Public ALB DNS confirmed working
- [✅] Task 4: All six evidence screenshots captured (Web Tier, App Tier, both ALBs, RDS + replica, app UI)
- [✅] Task 5: Deployment summary completed (what worked, issues/fixes, tools/sources)
- [✅] LinkedIn post published and URL submitted
- [✅] App Tier and Database Tier confirmed not publicly accessible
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
