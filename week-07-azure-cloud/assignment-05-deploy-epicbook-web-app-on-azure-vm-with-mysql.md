# Assignment 5 — Deploy EpicBook Web App on Azure VM with Azure Database for MySQL

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will deploy the EpicBook web application on Azure using an Ubuntu Virtual Machine to host the frontend and backend, and Azure Database for MySQL Flexible Server (private access) to store user and product data. You will build the network, provision the resources, deploy the application, and prove that the complete user flow works through the VM's public IP.

---

# Task 1 — Create Network Infrastructure

## Goal

Create a VNet (10.0.0.0/16) with a public subnet (10.0.1.0/24) for the VM and a private subnet (10.0.2.0/24) for MySQL, with NSGs allowing HTTP (80)/SSH (22) publicly and MySQL (3306) only from the VM subnet, plus a Public IP and Network Interface for the VM.

### Evidence

#### Screenshot 1 — Virtual Network overview showing the 10.0.0.0/16 address space and both subnets

<img width="1232" height="740" alt="image" src="https://github.com/user-attachments/assets/9de18cb2-9bfb-470e-858a-ac55e2b75138" />


---

#### Screenshot 2 — Public and private NSG inbound rules showing ports 80, 22, and restricted 3306 access

<img width="1250" height="672" alt="image" src="https://github.com/user-attachments/assets/c6b87552-d167-4cf9-8313-592f36a2416c" />

---

#### Screenshot 3 — Public IP and Network Interface association for the Virtual Machine

<img width="1266" height="702" alt="image" src="https://github.com/user-attachments/assets/ce2b2eae-0baa-443a-a442-fd4aa7c895b2" />

---

# Task 2 — Provision Azure Virtual Machine

## Goal

Launch an Ubuntu 22.04 LTS VM (Standard B1s or equivalent) in the public subnet, and install Node.js, npm, Nginx, Git, and MySQL Client.

### Evidence

#### Screenshot 4 — Virtual Machine overview showing Ubuntu, size, public IP, and subnet

<img width="1257" height="692" alt="image" src="https://github.com/user-attachments/assets/38c2b110-457c-4420-8072-3ab5cc95f815" />


---

#### Screenshot 5 — Terminal showing successful software installation or installed-version checks

<img width="610" height="351" alt="image" src="https://github.com/user-attachments/assets/f0dc51af-b2b5-4ee8-a47f-59dea27e7194" />

---

# Task 3 — Deploy the EpicBook Application

## Goal

Clone the EpicBook repository, install dependencies, build the frontend, configure Nginx to serve it, and configure the Node.js/Express.js backend to connect to MySQL using environment variables.

### Evidence

#### Screenshot 6 — Terminal showing the EpicBook repository cloned and dependencies installed

<img width="487" height="215" alt="image" src="https://github.com/user-attachments/assets/db8b4087-0543-4aa5-8c71-2e8b1fe73af3" />


---

#### Screenshot 7 — Nginx configuration or service status proving the frontend is configured to be served

<img width="838" height="457" alt="image" src="https://github.com/user-attachments/assets/887d0531-94be-462f-8de4-2fb2dbd7f3d9" />


---

#### Screenshot 8 — Backend process or listening-port evidence (without exposing environment-variable secrets)

<img width="762" height="278" alt="image" src="https://github.com/user-attachments/assets/8e359831-8454-4614-87de-6fdb2d1add28" />

---

# Task 4 — Setup Azure Database for MySQL

## Goal

Create a private Azure Database for MySQL Flexible Server (VNet Integration) in the private subnet, create the database user and schema, import the SQL dump, and restrict access to the VM subnet only.

### Evidence

#### Screenshot 9 — MySQL Flexible Server overview showing Private access (VNet Integration)

<img width="1227" height="720" alt="image" src="https://github.com/user-attachments/assets/3f5c2a60-5ecf-43c9-a252-82a3521d63d0" />


---

#### Screenshot 10 — Networking configuration showing the private subnet and restricted access

<img width="1205" height="731" alt="image" src="https://github.com/user-attachments/assets/a908f0fd-c482-4692-9fe0-db2d7fef4b0a" />


---

#### Screenshot 11 — MySQL Client output showing the EpicBook database or imported tables (no password visible)

<img width="657" height="493" alt="image" src="https://github.com/user-attachments/assets/4310051d-2e60-4621-877b-7d87d4c5a92b" />


---

# Task 5 — Test End-to-End Functionality

## Goal

Confirm the EpicBook application loads through the VM's public IP and that viewing products, adding items to the cart, and placing orders all work.

### Evidence

#### Screenshot 12 — Browser showing the EpicBook application with the Virtual Machine public IP visible

<img width="1197" height="733" alt="image" src="https://github.com/user-attachments/assets/cd72e6cc-9e35-4deb-bb9a-ace865b3c2bb" />


---

#### Screenshot 13 — Proof of a successful database-backed action (viewing products, adding to cart, or placing an order)

<img width="1096" height="742" alt="image" src="https://github.com/user-attachments/assets/a85f5934-e037-4c86-81e6-e6b3ca50b491" />


---

#### Public IP URL

Paste the public IP URL of your Virtual Machine here:

http://20.219.145.67/

---

# Submission Instructions

- Add all required screenshots in your submission
- Include the Virtual Machine public IP URL
- Do not expose database passwords, connection strings, or subscription IDs

---

# Completion Checklist

- [✅] Task 1: Network foundation created with public/private subnets and NSGs (Screenshots 1–3)
- [✅] Task 2: VM provisioned and required software installed (Screenshots 4–5)
- [✅] Task 3: EpicBook frontend and backend deployed (Screenshots 6–8)
- [✅] Task 4: Private Azure Database for MySQL created and data imported (Screenshots 9–11)
- [✅] Task 5: End-to-end functionality validated (Screenshots 12–13, Public IP URL)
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
