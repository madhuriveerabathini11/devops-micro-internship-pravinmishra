# Assignment 7 — AI-Assisted Azure Security Posture Audit

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will build a read-only Bash script that audits the Azure resources you deployed earlier this week — a virtual machine, a three-tier network with a Load Balancer, a Storage Account, and an Azure Database for MySQL server — for common security misconfigurations. You will connect that script to Claude Code as a reusable `/azure-audit` skill that explains findings and recommends a fix without ever running it, then fix one real finding yourself and prove the fix with a second audit run. This is the same read-only-evidence-then-human-fixes discipline from Week 3, now applied to Azure with the `az` CLI instead of Linux commands — and the cloud-agnostic counterpart to the AWS audit you built in Week 6.

---

# Task 1 — Confirm Your Resources and Create the Workspace

## Goal

Confirm your Azure CLI is authenticated and can see the VM, network, storage account, and MySQL server you built this week, then set up a workspace folder for the audit.

### Evidence

#### Screenshot 1 — `az account show` and `az vm list -d -o table` confirming your subscription and running VM (subscription ID partially blurred)

<img width="1060" height="372" alt="image" src="https://github.com/user-attachments/assets/b650f9fb-a03a-412a-8ac0-c20c9b84bc45" />


---

# Task 2 — Create Project Context and Safety Rules in CLAUDE.md

## Goal

Create a `CLAUDE.md` for this workspace that tells Claude what the audit covers and the safety rules it must follow: never run a mutating `az` command, never claim a finding without report evidence, and always let the human review and run any remediation.

### Evidence

#### Screenshot 2 — `CLAUDE.md` open in your editor showing the project overview, audit workflow, and safety rules

<img width="1151" height="397" alt="image" src="https://github.com/user-attachments/assets/5128c36a-d74e-4ce2-979d-eaecdbbe397d" />


---

# Task 3 — Use Agentic AI to Plan the Audit Before Writing the Script

## Goal

Ask Claude Code to read `CLAUDE.md` and propose a read-only, four-check audit plan (NSG rules open to `0.0.0.0/0` on port 22 or 3389, storage account public blob access, VM disk encryption status, and Azure Database for MySQL public network access) — without creating or editing any file yet.

### Evidence

#### Screenshot 3 — Claude Code showing the four-check plan, with no files created or modified

<img width="1077" height="485" alt="image" src="https://github.com/user-attachments/assets/30aee5fe-d86a-495b-b08b-d2385f5a1aee" />


---

# Task 4 — Build the Azure Audit Bash Script

## Goal

Write a Bash script that runs the four checks from Task 3 using read-only `az` commands, writes a PASS/WARN/FAIL report with your Full Name, and exits with a different code for a healthy, warning, or failing result. Validate it with `bash -n` and make it executable.

### Evidence

#### Screenshot 4 — Your script open in your editor, showing the check functions and the `az` commands they call

<img width="1096" height="492" alt="image" src="https://github.com/user-attachments/assets/5eeab926-fc7b-48ec-bdff-25d327b6a3a7" />


---

#### Screenshot 5 — Output of `bash -n` (no syntax errors) and `ls -l` showing the script is executable

<img width="671" height="486" alt="image" src="https://github.com/user-attachments/assets/ef373da3-389b-4df3-8cc3-fa693fbeaf2e" />


---

# Task 5 — Run the Script and Review the Baseline Report

## Goal

Run the script against your live resources and read the report honestly, even if it shows a real finding — do not fix anything yet.

### Evidence

#### Screenshot 6 — Script output showing your Full Name and all four checks with a PASS, WARN, or FAIL result

<img width="760" height="487" alt="Screenshot 2026-12-13 154737" src="https://github.com/user-attachments/assets/79ed0e22-9823-4fbb-9ee0-06d1f496b127" />



---

# Task 6 — Create and Run the /azure-audit Skill

## Goal

Create a Claude Code skill restricted to read-only tools (no `Write`) that runs your script, reads the report, and explains every finding with the risk of leaving it unresolved — without ever running a remediation command itself.

### Evidence

#### Screenshot 7 — Your skill file's frontmatter showing `allowed-tools` without `Write`

<img width="1148" height="487" alt="image" src="https://github.com/user-attachments/assets/dc1273b6-4cb5-4f32-8050-3b85139fdfd8" />


---

#### Screenshot 8 — `/azure-audit` output showing the baseline findings and Claude's explanation

<img width="1052" height="461" alt="image" src="https://github.com/user-attachments/assets/4996e9c3-b642-4257-a608-89cd55b64fd4" />


---

# Task 7 — Fix a Real Finding and Re-Verify

## Goal

Pick one WARN or FAIL finding (or deliberately open an NSG rule to port 22 from `0.0.0.0/0` if your baseline was already clean), save that failing report, run the remediation command yourself — scoped to your own IP, not left open — and confirm the second audit run shows it resolved.

### Evidence

#### Screenshot 9 — Saved report showing the original finding before the fix

<img width="1167" height="471" alt="image" src="https://github.com/user-attachments/assets/e57672f5-6d8f-46da-8a7a-818dcbd2eb6f" />


---

#### Screenshot 10 — Terminal output of the remediation command you ran yourself

<img width="1078" height="463" alt="image" src="https://github.com/user-attachments/assets/533195b8-b1fb-451b-abbd-dd79f2a20023" />


---

#### Screenshot 11 — Second `/azure-audit` run (or report) showing the finding resolved

<img width="1137" height="427" alt="image" src="https://github.com/user-attachments/assets/6a724d85-4374-4ac9-bdf9-f0211bccb696" />

---

### Notes

Compare this assignment to the AWS audit you built in Week 6: which finding categories map to each other across the two clouds, and what stayed exactly the same about the workflow even though the `az`/`aws` commands are completely different?

The Azure assignment and the Week 6 AWS Security and Cost Audit covered similar cloud security and management concepts.

Finding categories that map across both clouds:

Network Security: AWS Security Groups map to Azure Network Security Groups (NSGs). Both control inbound and outbound traffic.
Storage Security: AWS S3 bucket permissions map to Azure Storage account access settings. Both require proper access restrictions.
Compute Security: AWS EC2 instance security maps to Azure Virtual Machine security, including SSH access and exposed ports.
Cost Management: AWS resource and usage checks map to Azure Cost Management and budget monitoring.
Availability: AWS availability configurations map to Azure VM availability options and network architecture.
Secrets Management: Both clouds require secure handling of passwords, API keys, and credentials. What stayed exactly the same about the workflow:
Even though AWS CLI uses aws commands and Azure CLI uses az commands, the audit workflow remained the same:

Identify the cloud resources.
Collect configuration details using CLI commands.
Check security and cost-related settings.
Compare configurations against best practices.
Classify findings as HEALTHY, WARN, or FAIL.
Generate a clear audit report.
Recommend corrective actions without making unauthorized changes.


---

# Submission Instructions

Complete all tasks in sequence.

Your submission must include:
- All 11 required screenshots
- Do not expose your Azure subscription ID, tenant ID, client secrets, or connection strings

---

# Completion Checklist

- [✅] Task 1: Azure resources confirmed and workspace created (Screenshot 1)
- [✅] Task 2: `CLAUDE.md` created with project context and safety rules (Screenshot 2)
- [✅] Task 3: Claude produced a read-only four-check plan before any script existed (Screenshot 3)
- [✅] Task 4: Audit script built, syntax-checked, and executable (Screenshots 4–5)
- [✅] Task 5: Baseline audit run and reviewed honestly (Screenshot 6)
- [✅] Task 6: `/azure-audit` skill created with no `Write` permission and run successfully (Screenshots 7–8)
- [✅] Task 7: A real finding fixed by you (not Claude) and re-verified as resolved (Screenshots 9–11)
- [✅] Notes comparing this to the Week 6 AWS audit completed
- [✅] No subscription IDs, tenant IDs, or credentials exposed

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
