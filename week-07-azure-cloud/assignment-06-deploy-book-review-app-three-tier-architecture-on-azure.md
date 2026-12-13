# Assignment 6 — Capstone: Deploy Book Review App (Three-Tier Architecture) on Azure

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

This is the most important assignment of the course. You will deploy the Book Review App in a production-ready, best-practice-compliant three-tier architecture on Azure: separated presentation, application, and database tiers, least-privilege network access, a controlled public entry point, protected secrets, and availability/monitoring evidence.

---

# Task 1 — Design the Azure Three-Tier Architecture

## Goal

Create an architecture diagram and implementation plan identifying the presentation, application, and database components, the chosen Azure services, the public entry point, and the internal traffic paths.

### Evidence

#### Screenshot 1 — Architecture diagram showing the public entry point, three tiers, network boundaries, and traffic flow

<img width="1192" height="572" alt="image" src="https://github.com/user-attachments/assets/4255f19b-3ed5-4195-b080-1ee3e03b7831" />


---

#### Screenshot 2 — Written architecture assumptions and selected Azure services

<img width="1232" height="512" alt="image" src="https://github.com/user-attachments/assets/a6d71b8c-7bbc-4142-8320-b1125dc803d4" />


---

# Task 2 — Create the Azure Network Foundation

## Goal

Create a dedicated Resource Group and VNet with separate subnets for the web, application, and database tiers, keeping the application and database tiers without direct public access.

### Evidence

#### Screenshot 3 — Resource Group overview showing the assignment resources

<img width="1210" height="672" alt="image" src="https://github.com/user-attachments/assets/7fbf81b0-16d8-45de-b34a-07673aeb6a69" />


---

#### Screenshot 4 — VNet overview showing the address space and all required subnets

<img width="1211" height="641" alt="image" src="https://github.com/user-attachments/assets/41e230cc-7262-41a0-ac5f-07f15b52c832" />


---

#### Screenshot 5 — Route-table or Private DNS evidence where applicable

<img width="767" height="698" alt="image" src="https://github.com/user-attachments/assets/2641f1b3-e772-48a2-a307-67d6457f5556" />


---

# Task 3 — Configure Security and Secret Management

## Goal

Apply least-privilege NSG rules so traffic flows Internet → public entry point → web tier → application tier → database tier, and store credentials in Azure Key Vault or another approved secure mechanism.

### Evidence

#### Screenshot 6 — NSG rules proving least-privilege access between the tiers

<img width="1217" height="670" alt="image" src="https://github.com/user-attachments/assets/df042e03-ba03-4a82-8fe1-bf2949f82262" />


---

#### Screenshot 7 — Key Vault or approved secret-management configuration (without displaying secret values)

<img width="1218" height="652" alt="image" src="https://github.com/user-attachments/assets/94f935cb-b728-4dec-bde8-509c0d33f7f7" />


---

# Task 4 — Deploy the Presentation (Web) Tier

## Goal

Deploy the Book Review App presentation layer on the approved web-tier compute service, configured to route requests to the internal application-tier endpoint, and not directly exposed except through the public entry service.

### Evidence

#### Screenshot 8 — Web-tier compute overview showing subnet and availability configuration

<img width="1217" height="680" alt="image" src="https://github.com/user-attachments/assets/944c5244-7d1a-432e-8b88-e1b651a1ec61" />


---

#### Screenshot 9 — Terminal or service output proving the presentation layer is running

<img width="1065" height="492" alt="image" src="https://github.com/user-attachments/assets/297193b4-ad96-49d6-b9e6-1f03a8dfbb8b" />

---

# Task 5 — Deploy the Business (Application) Tier

## Goal

Deploy the Book Review App backend privately in the application subnet, configured to use the private database endpoint and secured environment values, reachable only through its internal endpoint.

### Evidence

#### Screenshot 10 — Application-tier compute overview showing private subnet placement

<img width="1252" height="642" alt="image" src="https://github.com/user-attachments/assets/c8e122f3-6af7-4a79-8c0d-81c579b87ba0" />

---

#### Screenshot 11 — Backend process, service, or listening-port evidence

<img width="1021" height="492" alt="image" src="https://github.com/user-attachments/assets/81b61a1f-aa66-4e40-9552-8bd947d2085f" />


---

#### Screenshot 12 — Internal health-check or API response (without exposing secrets)

<img width="1062" height="486" alt="image" src="https://github.com/user-attachments/assets/5ba42e45-9323-4443-b85e-ef02808b601c" />


---

# Task 6 — Deploy the Managed Database Tier

## Goal

Create a private Azure managed database (public access disabled), with availability/backup/retention settings, the Book Review App schema imported, and access restricted to the application tier only.

### Evidence

#### Screenshot 13 — Database overview showing private connectivity and public access disabled

<img width="1246" height="592" alt="image" src="https://github.com/user-attachments/assets/54e5dbb4-8690-4361-88b2-7f806a0c885a" />


---

#### Screenshot 14 — Availability, backup, and retention configuration

<img width="1165" height="726" alt="image" src="https://github.com/user-attachments/assets/6e9a058b-cd2f-4346-ae9b-824f3e35e4e6" />


---

#### Screenshot 15 — Successful schema or connectivity verification (without exposing credentials)

<img width="1067" height="466" alt="image" src="https://github.com/user-attachments/assets/5c2e6512-fb06-40d7-ae96-8c6511652e01" />


---

# Task 7 — Configure Traffic Management, Availability, and Monitoring

## Goal

Configure the approved public entry service with health probes and backend pools, internal routing for the application tier where required, and enable Azure Monitor/diagnostics/logs/alerts for the key resources.

### Evidence

#### Screenshot 16 — Public entry service showing listener, frontend endpoint, and healthy web targets

<img width="1107" height="627" alt="image" src="https://github.com/user-attachments/assets/5165e147-5297-4698-95f6-97c6c1eb2ac6" />


---

#### Screenshot 17 — Internal application-tier load-balancing or routing configuration where applicable

<img width="1232" height="672" alt="image" src="https://github.com/user-attachments/assets/181a338e-2104-4f00-a96f-07ff592cf420" />


---

#### Screenshot 18 — Azure Monitor, diagnostic settings, logs, metrics, or alert evidence

<img width="1257" height="680" alt="image" src="https://github.com/user-attachments/assets/36be07fd-41ef-4ee4-be7e-0a4b2e20f3f7" />


---

# Task 8 — Validate the Production-Style Deployment

## Goal

Confirm the Book Review App works end to end through the public endpoint, with at least one database read and one write, confirm private tiers are not internet-reachable, and complete a safe availability test.

### Evidence

#### Screenshot 19 — Browser showing the Book Review App through the public endpoint

<img width="1228" height="686" alt="image" src="https://github.com/user-attachments/assets/33cb83b7-1c99-4765-a1e4-4c76e6096838" />


---

#### Screenshot 20 — Proof of successful database-backed read and write operations

<img width="1053" height="492" alt="image" src="https://github.com/user-attachments/assets/a518c6c7-c3e0-41fc-8f3f-aee39e029887" />


---

#### Screenshot 21 — Evidence that private tiers are not publicly accessible

<img width="1075" height="255" alt="image" src="https://github.com/user-attachments/assets/0495277f-e8a6-4a99-abe6-0b7d16173c6f" />


---

#### Screenshot 22 — Availability-test and healthy-target evidence

<img width="1187" height="677" alt="image" src="https://github.com/user-attachments/assets/60807d06-614d-406f-bedc-dd0787e17bbd" />


---

#### Public Endpoint

Paste your public endpoint URL here:

http://20.219.145.67/

---

### Notes

Summarize what worked, issues encountered and how they were fixed, and the availability/security/secrets/monitoring/backup choices made.

### Notes

Summarize what worked, issues encountered and how they were fixed, and the availability/security/secrets/monitoring/backup choices made.

### Notes

Summarize what worked, issues encountered and how they were fixed, and the availability/security/secrets/monitoring/backup choices made.

1. What Worked
- Successfully installed and configured Ubuntu prerequisites.
- Connected to the server using SSH.
- Installed and configured Nginx to serve the React frontend.
- Successfully built and deployed the React application.
- Configured the backend service and verified its running status.
- Connected the application to the MySQL database.
- Verified the database and imported tables.
- Confirmed that the frontend was accessible through the web server.
2. Issues Encountered and Fixes
- Faced initial SSH connectivity issues, which were resolved by checking the server IP address, SSH configuration, and security group rules.
- Faced dependency installation issues, which were fixed by updating the package lists and installing the required packages.
- Resolved frontend deployment and Nginx configuration issues by checking the build directory and validating the Nginx configuration using sudo nginx -t.
- Fixed backend connectivity issues by checking service status, environment variables, and database connection settings.
- Resolved MySQL connection issues by verifying database credentials and permissions.
3. Availability Choices
- Used Nginx to serve the frontend efficiently.
- Kept application services running in the background.
- Used health checks and service-status commands to verify availability.
- Designed separate tiers to improve maintainability and scalability.
4. Security Choices
- Used SSH for secure server access.
- Restricted inbound traffic through security group rules.
- Followed the principle of least privilege.
- Avoided exposing database services directly to the public internet.
- Used separate application and database configurations.
5. Secrets Management
- Stored sensitive credentials in environment variables instead of hardcoding them.
- Avoided displaying passwords, API keys, and database secrets in screenshots or GitHub.
- Kept sensitive configuration files outside publicly accessible directories.
6. Monitoring Choices
- Used systemctl status to monitor Nginx and backend services.
- Checked application and server logs to identify errors.
- Used curl to verify frontend HTTP responses.
- Monitored database connectivity and service availability.
7. Backup Choices
- Planned regular MySQL database backups using mysqldump.
- Recommended storing backups securely outside the application server.
- Kept application source code in GitHub for version control and recovery.
- Recommended testing database restoration periodically.
This project helped me understand how to deploy a real-world three-tier application using Linux, React, Nginx, backend services, and MySQL. I also learned the importance of availability, security, secrets management, monitoring, and backup strategies in DevOps

---

# Submission Instructions

- Add all required screenshots and links in your submission
- Do not expose passwords, keys, connection strings, or subscription IDs

---

# Completion Checklist

- [✅] Task 1: Architecture diagram and assumptions documented (Screenshots 1–2)
- [✅] Task 2: Network foundation created with isolated tiers (Screenshots 3–5)
- [✅] Task 3: Least-privilege security and secret management configured (Screenshots 6–7)
- [✅] Task 4: Presentation tier deployed (Screenshots 8–9)
- [✅] Task 5: Application tier deployed privately (Screenshots 10–12)
- [✅] Task 6: Managed database tier deployed privately (Screenshots 13–15)
- [✅] Task 7: Public entry, internal routing, and monitoring configured (Screenshots 16–18)
- [✅] Task 8: End-to-end validation and availability test completed (Screenshots 19–22, Public Endpoint, Notes)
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
