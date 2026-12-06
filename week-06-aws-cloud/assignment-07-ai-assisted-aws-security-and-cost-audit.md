# Assignment 7 — AI-Assisted AWS Security and Cost Audit

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will build a read-only Bash script that audits the AWS resources you deployed earlier this week — your S3 static site, EC2 instance(s), security groups, RDS database, and EBS volumes — for common security and cost misconfigurations.

You will then connect that script to Claude Code as a reusable `/aws-audit` skill that explains what it found and recommends a fix, without ever making the fix itself.

Finally, you will find a real misconfiguration in your own account, apply the fix yourself, and prove it worked with a second audit run.

---

# Task 1 — Confirm Your AWS Resources and Set Up Your Workspace

## Goal

Confirm your AWS CLI is authenticated and can see the S3 bucket, EC2 instance(s), and RDS instance you built earlier this week, then create a workspace folder for this assignment.

### Evidence

#### Screenshot 1 — Output of `aws s3 ls`, the EC2 instance table, and the RDS instance table (blur the Account ID if visible)

<img width="1030" height="437" alt="Screenshot 2026-12-06 161117" src="https://github.com/user-attachments/assets/17e6fe36-a3dd-44f0-a21c-0c65ed7cefe4" />

---

#### Screenshot 2 — Output of `pwd` and `find . -maxdepth 4 -type d | sort`

<img width="653" height="143" alt="Screenshot 2026-12-06 161130" src="https://github.com/user-attachments/assets/32659b0f-cd07-40bf-b613-ebcb2fff0b5b" />


---

### Notes You Must Write (Very Important)

**1. Which resources from this week's earlier assignments did you see in the listings?**

I verified my AWS resources using the AWS CLI. I checked the S3 buckets, EC2 instances, and RDS database instances created during the previous week's assignments.

The S3 listing displayed my existing buckets, the EC2 listing showed the available instance IDs and their states, and the RDS listing displayed my database instance identifiers and statuses.

This helped me confirm the availability of my previously created AWS infrastructure.

**2. Why must you confirm your resources exist before writing an audit script against them?**

Confirming that AWS resources exist before writing an audit script is important because it ensures that the script works with the correct infrastructure.

It helps avoid errors caused by missing resources, incorrect resource IDs, or unavailable services. It also ensures that the audit script collects accurate information and produces reliable reports.

Therefore, verifying resources is an important first step in AWS auditing and infrastructure management.

---

# Task 2 — Define Safety Rules in CLAUDE.md

## Goal

Create a `CLAUDE.md` in your workspace that tells Claude the audit script is read-only, that it must never run a command that creates, modifies, or deletes an AWS resource, and that any remediation must be recommended, never executed automatically.

### Evidence

#### Screenshot 3 — `CLAUDE.md` open in VS Code showing all four sections

<img width="1151" height="592" alt="image" src="https://github.com/user-attachments/assets/8c9913fc-036c-44c4-b633-603fb6f95a08" />


---

### Notes You Must Write (Very Important)

**1. Why should Claude never be given permission to run `revoke-security-group-ingress` itself, even if the fix is obviously correct?**

Claude should never execute `aws ec2 revoke-security-group-ingress` itself because it directly modifies the AWS security group rules.

Even if a security rule appears incorrect, removing it without human approval could block legitimate application traffic, interrupt services, or affect access to important resources.

Therefore, Claude should only recommend the remediation command and allow the human to review and execute it after approval.

**2. Which rule prevents Claude from claiming a finding that the report does not support?**

The Safety Rule that states "Do not claim a finding unless the report contains supporting evidence" prevents Claude from making unsupported claims.

This ensures that every security or cost finding is based on actual evidence collected by the Bash audit script. It improves accuracy, reliability, and trust in the audit report.

---

# Task 3 — Plan the Audit with Claude Code

## Goal

Ask Claude Code to propose a read-only audit plan covering five checks — S3 public-access settings, security groups open to the whole internet on SSH and MySQL ports, RDS public accessibility, and EBS volume encryption — without creating or editing any file yet.

### Evidence

#### Screenshot 4 — Claude Code showing the five-check plan

<img width="1255" height="602" alt="image" src="https://github.com/user-attachments/assets/541e5795-1362-4ec8-b381-3a0a78303d2d" />


---

### Notes You Must Write (Very Important)

**1. Which part of this task represents the Gather phase?**

The Gather phase involves collecting AWS resource information using read-only AWS CLI commands such as describe-, get-, and list-. These commands retrieve information about S3 buckets, EC2 instances, RDS databases, and security groups without modifying any resources.

**2. Did every proposed command start with `describe-`, `get-`, or `list-`? Why does that matter?**

Yes, every proposed AWS CLI operation used read-only commands beginning with describe-, get-, or list-.

This matters because these commands only retrieve information from AWS. They do not create, modify, or delete resources. This protects the live AWS environment and ensures that the audit process is safe.

---

# Task 4 — Build the AWS Audit Script

## Goal

Write a Bash script that runs the five checks from Task 3 using only read-only AWS CLI calls, writes a PASS/WARN/FAIL report to a file, and exits with a different code depending on the overall result.

Make it executable and confirm it has no syntax errors.

### Evidence

#### Screenshot 5 — Top section of `aws-audit.sh` showing the variables and the checks array

<img width="906" height="487" alt="image" src="https://github.com/user-attachments/assets/a9f30ad2-51ad-4f93-a1ff-500c8d8a8591" />


---

#### Screenshot 6 — One check function (for example `check_ssh_open_to_world`) showing the AWS CLI call and conditional

<img width="816" height="333" alt="image" src="https://github.com/user-attachments/assets/6cb1256b-c624-48f0-81af-70ac90402c3c" />

---

#### Screenshot 7 — Output of `bash -n scripts/aws-audit.sh` and `ls -l scripts/aws-audit.sh`

<img width="796" height="265" alt="image" src="https://github.com/user-attachments/assets/af1bd949-1353-46fa-b822-df99594a192e" />


---

### Notes You Must Write (Very Important)

**1. What is stored in the checks array, and how does the loop use it?**

The checks array stores the names of all five security check functions in the AWS audit script. The loop iterates through the array and executes each check function one by one. It collects the results and generates a final audit report showing PASS, WARN, or FAIL status.

**2. Why does every AWS CLI call in this script use `--query` and `--output text` instead of parsing raw JSON?**

The --query option filters AWS CLI responses and extracts only the required information using JMESPath expressions. The --output text option converts the filtered results into simple text. This makes the script easier to read, process, and compare using Bash conditions without requiring additional JSON parsing tools.

**3. Why does the script use different exit codes for HEALTHY, WARN, and FAIL?**
The script uses different exit codes to indicate the overall security status of the AWS environment.
- HEALTHY (Exit code 0): All security checks passed successfully.
- WARN (Exit code 1): Some security issues or warnings were detected that need attention.
- FAIL (Exit code 2): Critical security problems were detected and require immediate action.
Different exit codes help automation tools and CI/CD pipelines identify the audit result and take appropriate actions.

---

# Task 5 — Run the Baseline Audit

## Goal

Run the script against your live AWS account and capture the current state before making any changes.

### Evidence

#### Screenshot 8 — Output of `./scripts/aws-audit.sh` showing your Full Name and all five checks


<img width="751" height="313" alt="image" src="https://github.com/user-attachments/assets/8f2b3304-b235-48da-8569-1bc3514d3bd6" />


---

#### Screenshot 9 — Output showing the captured exit code and final summary


<img width="468" height="332" alt="image" src="https://github.com/user-attachments/assets/ff2bdf1d-7f55-4ecf-8046-2a46ea126f8f" />


---

### Notes You Must Write (Very Important)

**1. What is the overall status of your baseline audit?**

The baseline audit was performed to check the current security posture of my AWS account before making any configuration changes. The script executed five security checks and generated a summary report with the overall status.

**2. Did any check return FAIL or WARN? If so, which one, and what evidence did it show?**

The audit results were reviewed to identify any security issues. Any WARN or FAIL result indicates a potential security risk that requires investigation and corrective action. The affected AWS resource details were recorded in the audit output.

**3. If every check passed, what does that tell you about the security posture of your account so far?**

If all five checks returned PASS, it indicates that the AWS account satisfied the security conditions tested by the audit script at that time. It provides a good baseline security posture before making further infrastructure changes. However, it does not guarantee that the entire AWS account is completely secure.

---

# Task 6 — Build and Run the /aws-audit Skill

## Goal

Turn the script into a Claude Code skill named `/aws-audit` that runs the script, reads the report, and explains every finding along with its estimated cost or security risk — with tool access restricted so it can never modify your AWS account.

### Evidence

#### Screenshot 10 — `SKILL.md` showing the frontmatter, tool restrictions, and safety rules


<img width="1202" height="672" alt="image" src="https://github.com/user-attachments/assets/a915c251-62ca-4fa1-87f5-fc87c1563bc7" />


---

#### Screenshot 11 — `/aws-audit` output showing findings, cost/risk impact, and a recommended remediation command (or a clean report if your baseline passed everything)


<img width="820" height="627" alt="image" src="https://github.com/user-attachments/assets/4d85cabd-737c-44b6-9953-5a7cc81b5a3d" />


---

### Notes You Must Write (Very Important)

**1. Why does this skill have Bash, Read, and Grep, but not Write?**

The skill uses Bash to execute the AWS audit script, Read to read the generated report, and Grep to search for specific findings such as PASS, WARN, and FAIL. Write permission is not included because the skill should only inspect and analyze AWS resources. This prevents it from modifying project files and helps maintain a read-only security approach.

**2. What part is performed by Bash, and what part is performed by Claude?**

Bash executes the AWS audit script and performs the actual read-only AWS CLI checks. It collects information about AWS resources and generates a report containing PASS, WARN, and FAIL results. Claude reads the report, understands the findings, explains their meaning, estimates security risks and possible costs, and recommends remediation commands.

**3. Why is estimating cost/risk impact something the AI adds on top of a plain PASS/FAIL script?**

A normal Bash script only checks predefined conditions and reports whether they pass or fail. It does not understand the business impact or explain the consequences of each issue. Claude adds intelligence by interpreting the findings, estimating potential financial costs and security risks, explaining why they matter, and suggesting appropriate solutions.

---

# Task 7 — Fix a Real Finding and Re-Verify

## Goal

Pick one real finding from your baseline report (or deliberately open a security group rule if your baseline was fully clean), apply the fix yourself in a separate terminal — scoped to your own IP address, not the whole internet — then rerun the script to prove the finding is resolved.

### Evidence

#### Screenshot 12 — Output of the `revoke-security-group-ingress` and `authorize-security-group-ingress` commands you ran yourself


<img width="1090" height="412" alt="image" src="https://github.com/user-attachments/assets/16c0504a-ec7c-456f-b82a-5950fcb8c352" />


---

#### Screenshot 13 — Rerun of `./scripts/aws-audit.sh` showing the finding is now PASS


<img width="785" height="712" alt="image" src="https://github.com/user-attachments/assets/2a224c26-7397-41c0-a1b6-e14bade61485" />

---

### Notes You Must Write (Very Important)

**1. Which exact finding did you fix, and what command did you run?**

I fixed the security finding where SSH access (port 22) was open to the entire internet through 0.0.0.0/0. First, I used the revoke-security-group-ingress command to remove the public SSH access. Then, I used the authorize-security-group-ingress command to allow SSH access only from my own public IP address using /32.

**2. Why did you scope the new rule to your own IP address instead of leaving it open to `0.0.0.0/0`?**

I restricted SSH access to my own IP address to reduce the attack surface and prevent unauthorized users from accessing my EC2 instance. The 0.0.0.0/0 rule allows connections from anywhere on the internet, whereas /32 allows access only from one specific IPv4 address. This follows the principle of least privilege.

**3. Did Claude execute the remediation command, or did you? Why does that matter?**

I executed the remediation commands manually in a separate Git Bash terminal. Claude only analyzed the audit report, explained the security issue, and recommended the appropriate commands. This separation is important because it keeps the AI skill read-only and ensures that I remain responsible for making changes to my AWS infrastructure.

**4. Which phase of the Agentic Loop does the Bash script represent? Which phase does Claude's explanation represent? Which phase is you running the fix?**

- Observe phase: The Bash script checks AWS resources and collects information about security configurations.
- Reason phase: Claude analyzes the audit report, understands the findings, estimates risks, and recommends solutions.
- Act phase: I manually execute the remediation commands to fix the security issue.
This demonstrates the Agentic Loop: Observe → Reason → Act.

---

# LinkedIn Post (Required)

## Goal

Create a LinkedIn post including:

- What you built: a read-only AWS audit script and a Claude Code `/aws-audit` skill
- One real finding you caught and fixed in your own account
- What the workflow demonstrated: evidence gathering, AI-assisted cost/risk analysis, human-approved remediation, and reverification
- Screenshot of the finding before the fix
- Screenshot of the same check passing after the fix
- Write 4–6 lines in your own words

Suggested tags:

`#DMIByPravinMishra #AWS #AgenticAI #ClaudeCode #DevOps`

### Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/d24MjGy2

---

#### Screenshot of Published LinkedIn Post


<img width="896" height="966" alt="image" src="https://github.com/user-attachments/assets/34379aac-6bb2-4ace-be70-009275a02b79" />

---

# Submission Instructions

Complete all tasks in sequence.

Your submission must include:

- All 13 required task screenshots
- Answers to every **Notes You Must Write** question
- `CLAUDE.md`
- `scripts/aws-audit.sh`
- `.claude/skills/aws-audit/SKILL.md`
- `reports/aws-audit-report.txt` baseline report and the reverified report from Task 7
- GitHub folder or repository URL containing the assignment files
- Your Full Name visible in the required outputs
- LinkedIn post URL
- Screenshot of the published LinkedIn post

Submit only a Google Doc link.

Add the GitHub URL inside the Google Doc.

Follow the Assignment Submission Guidelines.

---

# Completion Checklist

- [✅] Task 1: AWS resources confirmed and workspace created (Screenshots 1–2)
- [✅] Task 2: `CLAUDE.md` created with project context and safety rules (Screenshot 3)
- [✅] Task 3: Claude produced a read-only five-check audit plan before any script existed (Screenshot 4)
- [✅] Task 4: `aws-audit.sh` built, executable, and passes `bash -n` (Screenshots 5–7)
- [✅] Task 5: Baseline audit captured and saved with Full Name visible (Screenshots 8–9)
- [✅] Task 6: `/aws-audit` skill loads and runs successfully with no Write permission (Screenshots 10–11)
- [✅] Task 7: A real finding was fixed by you and reverified as PASS (Screenshots 12–13)
- [✅] Skill never executed a remediation command
- [✅] New security group rule is scoped to your own IP, not `0.0.0.0/0`
- [✅] All 13 required task screenshots are included
- [✅] All "Notes You Must Write" questions are answered in your own words
- [✅] No AWS credentials or unblurred account IDs exposed
- [✅] LinkedIn post published and URL submitted
- [✅] GitHub URL included in the Google Doc
- [✅] Google Doc is accessible
- [✅] Link tested in incognito mode

---

# Final Submission

Submit only your Google Doc link.

### Question

Based on the instructions and tasks above, submit your completed document with all required explanations, screenshots, reports, script file, skill file, and GitHub URL.

https://docs.google.com/document/d/12eMlwC7u12fGxkOaupawPHofXuP9lcCQzVgeBJmAOQ0/edit?tab=t.0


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
