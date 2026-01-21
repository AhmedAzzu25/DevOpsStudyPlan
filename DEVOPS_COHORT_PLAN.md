# The DevOps Arch-Ops Cohort: H1 2026 Initiative

**Goal:** Master 6 industry-standard certifications and build one evolving, enterprise-grade cloud-native project.
**Duration:** February 1, 2026 – June 30, 2026 (21 Weeks)
**Team Size:** 4 Members (Suggested)

---

## 1. The Strategy

We are bridging the gap between passive learning and real-world engineering. We will not just watch videos; we will build a complex system and certify our skills along the way.

* **Parallel Study Tracks:**
    * **Primary Spine:** *Mastering Microsoft DevOps Solutions* (17 Records) - Approx. 1 record/week.
    * **Review & Reinforce:** *Advanced Introduction to DevOps* (13 Records) - Used for recapitulation and alternative demo perspectives.
* **Single Evolving Project:** We will build **"MediCorp SaaS"**, one application that evolves through architectural stages—from a local monolith to a containerized, multi-tenant microservices platform on Azure Kubernetes Service (AKS).
* **AI-First Workflow:** GitHub Copilot will be integrated into our daily workflow for coding, testing, and infrastructure automation.

---

## 2. Prerequisites & Tooling ("Rules of Engagement")

Before Week 1 (Feb 1st), every member must confirm the following:

### **Knowledge Base**
* **Required:** Strong working knowledge of **.NET (C#)** for backend APIs and basic frontend (e.g., React/Vite) concepts. We are learning *how to deploy and manage* code, not how to write loops and controllers.
* **Recommended (Optional):** If you are new to cloud concepts, watch a free **AZ-900 (Azure Fundamentals)** course on YouTube over a weekend before we start to understand basic terminology (IaaS vs PaaS, Regions, etc.).

### **Required Tooling (Individual Responsibility)**
1.  **GitHub Account with Copilot Pro Subscription:** Essential for productivity and applying modern AI-assisted development practices.
2.  **Azure Subscription (Free Tier/Pay-As-You-Go):** Essential for deploying resources. The free tier credits are usually sufficient for our learning purposes if resources are managed carefully (destroyed after use).

---

## 3. The Master Roadmap Visuals


### High-Level Certification Timeline
A view of our certification targets mapped across the 5-month period.

![Certification Path Timesheet](.docs/images/image_5.png)

| Month   | Certification Target         |
|---------|-----------------------------|
| Feb     | GitHub Foundations          |
| Mar     | GitHub Actions              |
| Apr     | AZ-204 (Azure Dev)          |
| May     | GitHub Admin, Terraform Assoc|
| Jun     | AZ-400 (Expert)             |

### Certification Dependency Path
How earlier certifications unlock the final expert level.

![Certification Dependencies](.docs/images/image_11.png)

| Certification         | Prerequisite(s)           |
|-----------------------|--------------------------|
| GitHub Actions        | GitHub Foundations        |
| AZ-204 (Azure Dev)    | GitHub Actions            |
| GitHub Admin          | GitHub Foundations        |
| Terraform Assoc       | GitHub Actions            |
| AZ-400 (Expert)       | AZ-204, Terraform Assoc   |

### Detailed 18-Week Execution Plan
The complete view integrating weekly dates, holidays (Eid al-Fitr & Eid al-Adha), course records, project phases, and exam targets.

![18-Week Detailed Plan](.docs/images/image_plan_allin3stages.jpg)
*(Update path to your uploaded image_13.png)*

---

## 4. Detailed Certification & Mocking Guide

We aim for 6 certifications. Below is the strategy for each, including official study links and how we apply it to our project.

*Tip for Mock Exams: Search Udemy for highly-rated courses marked "Updated" with good reviews confirming similarity to the actual exam.*

### **Phase 1: The GitHub Foundation (Feb - Mid-Mar)**

#### **🏆 Cert 1: GitHub Foundations**
* **Target:** Week 3 (Feb 21)
* **Focus:** Git basics, collaboration (Issues/PRs), GitHub interface.
* **📘 Study:** [Official MS Learn Study Guide (GH-900)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-900)
* **🎯 Mock Strategy:** Focus on speed. Any highly-rated Udemy practice test course will suffice.
* **🏗️ Project Task:** Initialize the team repo. Establish contribution guidelines (`CONTRIBUTING.md`), issue templates, and a basic branching strategy (`main`/`develop`).

#### **🏆 Cert 2: GitHub Actions**
* **Target:** Week 6 (Mar 14)
* **Focus:** CI/CD pipeline syntax (YAML), runners, secrets, workflow automation.
* **📘 Study:** [Official MS Learn Study Guide (GH-200)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-200)
* **🎯 Mock Strategy:** Crucial for understanding tricky YAML syntax. Look for scenario-based practice questions.
* **🏗️ Project Task:** Create the first CI pipeline. Trigger on PRs to `develop` to build the .NET code and run unit tests automatically.

### **Phase 2: The Cloud & Dev Core (Mid-Mar - April)**

#### **🏆 Cert 3: AZ-204 Azure Developer Associate**
* **Target:** Week 12 (Apr 30)
* **Focus:** Heavy coding focus. Azure App Service, Functions, Cosmos DB, SQL, KeyVault, Service Bus.
* **📘 Study:** [Official MS Learn Exam Page (AZ-204)](https://learn.microsoft.com/en-us/credentials/certifications/azure-developer/?practice-assessment-type=certification)
* **🎯 Mock Strategy:** Difficult exam. Use high-quality, well-reviewed prep courses on Udemy (e.g., Scott Duffy or similar reputable instructors).
* **🏗️ Project Task:** The main dev phase. Build the microservices. Deploy containerized apps to Azure App Service. Use KeyVault for secrets and Azure SQL for data.

### **Phase 3: Governance & Infrastructure (May - Mid-June)**

#### **🏆 Cert 4: GitHub Administration**
* **Target:** Week 14 (May 16)
* **Focus:** Enterprise management, policies, security settings, team permissions.
* **📘 Study:** [Official MS Learn Study Guide (GH-100)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-100)
* **🎯 Mock Strategy:** Focus on scenario questions regarding policy enforcement and user management.
* **🏗️ Project Task:** Implement branch protection rules (require reviews, status checks). Enable and configure GitHub Advanced Security features on the repo.

#### **🏆 Cert 5: Terraform Associate (003)**
* **Target:** Week 16 (Jun 10)
* **Focus:** Infrastructure as Code (IaC) principles, Terraform workflow, HCL syntax, modules and state.
* **📘 Study:** [Official HashiCorp Tutorials](https://developer.hashicorp.com/terraform/tutorials/certification)
* **🎯 Mock Strategy:** Focus on understanding the core commands (`init`, `plan`, `apply`) and state management scenarios.
* **🏗️ Project Task:** "Destroy" the manual Azure resources. Write Terraform scripts using modules to re-provision the entire environment automatically.

### **Phase 4: The Expert Capstone (Late June - July)**

#### **🏆 Cert 6: AZ-400 DevOps Engineer Expert**
* **Prerequisite:** Must have passed AZ-204 first.
* **Target:** Post-Week 18 (July 15-20)
* **Focus:** Advanced strategy, SRE principles, monitoring, DevSecOps, advanced deployment patterns.
* **📘 Study:** [Official MS Learn Exam Page (AZ-400)](https://learn.microsoft.com/en-us/credentials/certifications/devops-engineer/?practice-assessment-type=certification)
* **🎯 Mock Strategy:** Scenario-heavy exam requiring deep strategic understanding. Utilize the time after Eid al-Adha for intensive practice tests.
* **🏗️ Final Capstone Project:** Containerize all services. Create Helm charts. Deploy the full application to an **Azure Kubernetes Service (AKS)** cluster via GitHub Actions. Implement monitoring with Application Insights.

---

## 5. Team Structure (Suggested Roles)

To ensure ownership, members can adopt primary "agent" roles, though everyone must learn all concepts.

| Role | Primary Focus Areas |
| :--- | :--- |
| **Lead Architect** | .NET Clean Architecture patterns, code structure, API design. |
| **DevOps Engineer** | CI/CD pipelines, GitHub Actions runners, Docker containerization. |
| **Cloud Engineer** | Azure resource configuration, Networking, Terraform (IaC). |
| **Sec/SRE Lead** | KeyVault, GitHub Security features, Monitoring (App Insights), FinOps. |