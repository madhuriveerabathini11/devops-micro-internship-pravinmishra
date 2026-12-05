# Assignment 4 — Deploy EpicBook on Ubuntu VM + MySQL RDS with Secure Cloud Network

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will deploy the EpicBook web application in AWS using a secure two-tier architecture: an Ubuntu EC2 instance with Nginx in a public subnet, and a private MySQL RDS database with restricted security-group access. The completed deployment must prove that the frontend, backend, and private database communicate successfully end to end.

---

# Task 1 — Create VPC + Public/Private Subnets + Routing

## Goal

Create `epicbook-vpc` (10.0.0.0/16) with a public subnet (10.0.1.0/24) and a private subnet (10.0.2.0/24), attach an Internet Gateway, and route only the public subnet to it.

### Evidence

#### Screenshot 1 — VPC details showing CIDR 10.0.0.0/16

<img width="1908" height="607" alt="Screenshot 2026-10-30 211849" src="https://github.com/user-attachments/assets/c30e9dfd-047e-40b8-bd26-24ed0a4720d8" />

---

#### Screenshot 2 — Subnets list showing both subnets and their CIDRs

<img width="1917" height="493" alt="Screenshot 2026-10-30 212646" src="https://github.com/user-attachments/assets/7531ab4a-e77d-4aff-a484-d0bcb2f6eb6e" />
<img width="1552" height="126" alt="Screenshot 2026-10-30 213933" src="https://github.com/user-attachments/assets/3fc826e1-3683-403a-894a-fab60ee3d49f" />



---

#### Screenshot 3 — Route table showing 0.0.0.0/0 → IGW and association with the public subnet

<img width="1892" height="651" alt="image" src="https://github.com/user-attachments/assets/08467375-59e2-414e-990d-d93872efba0f" />


---

# Task 2 — Create Security Groups (EC2 + RDS) with Least Privilege

## Goal

Create `epicbook-ec2-sg` (SSH from your IP, HTTP/HTTPS public) and `epicbook-rds-sg` (MySQL 3306 only from `epicbook-ec2-sg`).

### Evidence

#### Screenshot 4 — EC2 security-group inbound rules showing ports and sources

<img width="1903" height="816" alt="Screenshot 2026-10-30 220350" src="https://github.com/user-attachments/assets/22f3e9db-d2ca-483f-830d-e04898f363bb" />

---

#### Screenshot 5 — RDS security-group inbound rule showing MySQL 3306 allowed from the EC2 security group

<img width="1908" height="787" alt="image" src="https://github.com/user-attachments/assets/56f8ef14-f40d-4c4b-a467-136ba7926e65" />


---

# Task 3 — Launch Ubuntu EC2 in Public Subnet

## Goal

Launch an Ubuntu 20.04 instance in the public subnet with `epicbook-ec2-sg` attached, and connect to it over SSH.

### Evidence

#### Screenshot 6 — EC2 instance summary showing the public IPv4 address, subnet, and security group

<img width="1916" height="390" alt="Screenshot 2026-10-31 154238" src="https://github.com/user-attachments/assets/22e7943b-c381-4a75-8f98-d4f55c727fd9" />


---

#### Screenshot 7 — Terminal showing a successful SSH login with the `ubuntu@...` prompt

<img width="1902" height="938" alt="Screenshot 2026-11-22 132544" src="https://github.com/user-attachments/assets/cdc8f960-e934-4ee7-9e91-520017a9db3e" />


---

# Task 4 — Install Required Software on EC2

## Goal

Install Node.js, npm, Nginx, and the MySQL client on the instance, and confirm Nginx is running.

### Evidence

#### Screenshot 8 — Output of `node -v` and `npm -v`

<img width="317" height="97" alt="Screenshot 2026-11-22 133239" src="https://github.com/user-attachments/assets/732a80c4-47fc-4856-8333-cec747eb3977" />

---

#### Screenshot 9 — Output of `systemctl status nginx`

<img width="1122" height="361" alt="Screenshot 2026-11-22 133305" src="https://github.com/user-attachments/assets/3214794d-9a74-4f04-926d-80a73e4f872d" />


---

#### Screenshot 10 — Output of `mysql --version`

<img width="712" height="96" alt="Screenshot 2026-11-22 133324" src="https://github.com/user-attachments/assets/983518eb-c903-415d-8311-611d33cc0c68" />


---

# Task 5 — Create RDS MySQL in Private Subnet (No Public Access)

## Goal

Create a private MySQL RDS instance in `epicbook-vpc` using a DB Subnet Group over the private subnet, with `epicbook-rds-sg` attached and public access disabled.

### Evidence

#### Screenshot 11 — RDS instance summary showing Publicly accessible: No

<img width="1912" height="642" alt="Screenshot 2026-12-05 155713" src="https://github.com/user-attachments/assets/e28c4eee-2f2b-403d-a057-41d5e4333ef4" />


---

#### Screenshot 12 — Connectivity & security section showing the VPC and attached security group

<img width="1872" height="722" alt="Screenshot 2026-12-05 155840" src="https://github.com/user-attachments/assets/b9608eab-7bb5-4ed6-85a9-3514c302702c" />


---

# Task 6 — Initialize Database (SQL Dump Import)

## Goal

Connect to RDS from EC2, create the `epicbook` database, and import the provided SQL dump.

### Evidence

#### Screenshot 13 — Terminal showing successful `SHOW TABLES;` output with tables listed

<img width="812" height="72" alt="Screenshot 2026-12-05 160425" src="https://github.com/user-attachments/assets/0d278436-62d6-4ba8-a1dd-5b4d8ef22b3e" />

---

# Task 7 — Deploy EpicBook Backend and Configure Environment Variables

## Goal

Clone the EpicBook repository, install backend dependencies, configure `.env` with the RDS endpoint and credentials, and start the backend on port 3000.

### Evidence

#### Screenshot 14 — Terminal showing the repository cloned and the `ls` output

<img width="875" height="437" alt="Screenshot 2026-12-05 160444" src="https://github.com/user-attachments/assets/be481676-5cf3-4406-820d-73584f9dfb82" />


---

#### Screenshot 15 — Terminal showing the backend running, or `ss -tulpn` showing the port open

<img width="1067" height="432" alt="Screenshot 2026-12-05 160516" src="https://github.com/user-attachments/assets/f5a0c3c3-3d33-4a14-a65e-7746a6384fd8" />


---

#### Screenshot 16 — `curl` output proving the backend responds; a 200, 301, or 404 response is acceptable if the service responds

<img width="962" height="110" alt="Screenshot 2026-12-05 160537" src="https://github.com/user-attachments/assets/4b921c83-4172-4a20-a3f3-54ca42418cde" />

---

# Task 8 — Serve Frontend Using Nginx + Reverse Proxy to Backend

## Goal

Copy the frontend files to the Nginx web root and configure Nginx to reverse-proxy `/api/` to the Node backend.

### Evidence

#### Screenshot 17 — `nginx -t` success output

<img width="886" height="220" alt="Screenshot 2026-12-05 160557" src="https://github.com/user-attachments/assets/8c0c19b2-d7ba-4a42-ae3a-60b78a051e16" />


---

#### Screenshot 18 — Nginx configuration snippet showing the `/api/` reverse proxy

<img width="615" height="427" alt="Screenshot 2026-12-05 160611" src="https://github.com/user-attachments/assets/d7d74960-309e-4923-8349-0c67ac2903f8" />


---

# Task 9 — End-to-End Testing (Frontend ↔ Backend ↔ RDS)

## Goal

Verify the frontend loads publicly, the backend responds through Nginx, and EC2 can query the private RDS database.

### Evidence

#### Screenshot 19 — Browser showing the EpicBook application loaded with the public IP visible

<img width="1181" height="415" alt="Screenshot 2026-12-05 160636" src="https://github.com/user-attachments/assets/ea98fa6d-5529-4f6b-9590-5834f3989cf6" />


---

#### Screenshot 20 — Terminal showing a successful API call through the public endpoint, such as `curl http://<EC2_PUBLIC_IP>/api/...`

<img width="841" height="165" alt="Screenshot 2026-12-05 160738" src="https://github.com/user-attachments/assets/c548e508-1016-46bd-96c1-8b777d94d9d8" />

---

#### Screenshot 21 — Terminal showing the successful database connectivity test using `SELECT 1;` or similar

<img width="136" height="161" alt="Screenshot 2026-12-05 160812" src="https://github.com/user-attachments/assets/17c99d8c-a5d2-4fd3-aaa6-df829268d9dd" />

---

# Submission Instructions

- Add all required screenshots in your submission
- Do not expose PEM contents, passwords, `.env` values, or other secrets

---

# Completion Checklist

- [✅] Task 1: VPC, public/private subnets, IGW, and public routing created (Screenshots 1–3)
- [✅] Task 2: Least-privilege EC2 and RDS security groups created (Screenshots 4–5)
- [✅] Task 3: Ubuntu EC2 launched in the public subnet with SSH verified (Screenshots 6–7)
- [✅] Task 4: Node.js, npm, Nginx, and MySQL client installed (Screenshots 8–10)
- [✅] Task 5: Private MySQL RDS created with no public access (Screenshots 11–12)
- [✅] Task 6: Database initialized from the SQL dump (Screenshot 13)
- [✅] Task 7: Backend deployed and responding on port 3000 (Screenshots 14–16)
- [✅] Task 8: Nginx serving the frontend and reverse-proxying to the backend (Screenshots 17–18)
- [✅] Task 9: Frontend, backend, and RDS verified end to end (Screenshots 19–21)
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
