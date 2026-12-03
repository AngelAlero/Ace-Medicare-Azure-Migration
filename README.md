# Healthcare Cloud Migration Architecture: Mapping Ace Medicare Clinics On-Premises Scenarios to Microsoft Azure

## Executive Summary & Financial Snapshot
Transitioning Ace Medicare Clinics' physical servers to **Microsoft Azure** reduces 3-year TCO from $550,000 to $344,000, delivering a net savings of **$206,000 (37.5%)** while maintaining regulatory compliance. 

### Deliverables Overview
* **Architecture & Business Case (`README.md`):** Maps 6 clinical workloads across the **5 Rs of Cloud Migration** (Rehost, Refactor, Rearchitect, Rebuild, Replace) with Azure SKUs, a 4-stage workflow, and HIPAA/NDPR controls.
* **Financial & TCO Model (`tco-calculation-sheet.txt`):** Comparative breakdown of historical, projected on-premises, and Azure OpEx spend.
* **Post-Migration Governance (`optimization-roadmap.txt`):** 4-phase FinOps and compliance roadmap covering healthcare optimization use cases.

---

## 1. Core Azure Fundamentals & Governance
* **CapEx to OpEx:** Replaces upfront hardware refreshes with consumption-based billing using Azure Hybrid Benefit and Reserved Instances.
* **Shared Responsibility:** Microsoft secures physical data centers and hardware, while Ace Medicare Clinics manages identities, access controls, and patient data encryption.
* **High Availability:** Resources deploy across Availability Zones under logical Resource Groups with high uptime SLAs.

---

## 2. On-Premises Scenarios & Azure Service Mapping (The "5 Rs")

* **Scenario 1 (Main EHR System) — REHOST:** Migrates server workloads via **Azure Virtual Machines (`Standard_E8s_v5`)** and **Azure Site Recovery**.
* **Scenario 2 (Appointment Portal) — REFACTOR:** Migrates web portals to **Azure App Service (Premium v3)** fronted by **Azure Application Gateway (WAF v2)**.
* **Scenario 3 (Patient & Billing DB) — REFACTOR:** Moves databases to **Azure SQL Managed Instance (Business Critical Tier)** with automated backups and point-in-time restore.
* **Scenario 4 (Radiology Image Archive) — REARCHITECT:** Replaces local SAN storage with **Azure Health Data Services (DICOM)** and **Azure Blob Storage (GRS)** tiered via lifecycle policies.
* **Scenario 5 (Triage Intake Tool) — REBUILD:** Replaces legacy databases with **Azure Static Web Apps**, **Azure Functions**, and **Azure Cosmos DB (Serverless)**.
* **Scenario 6 (Staff Email & Messaging) — REPLACE:** Retires physical servers in favor of **Microsoft 365 E3 (Exchange Online & Teams SaaS)**.

---

## 3. Step-by-Step Migration Execution Workflow
1. **Stage 1 (Weeks 1–2):** Inventory CPU, RAM, and IOPS across servers using the **Azure Migrate Appliance**.
2. **Stage 2 (Weeks 3–4):** Provision Hub-and-Spoke **Azure VNets**, site-to-site **VPN Gateway**, **Azure Key Vault**, and **Microsoft Entra ID** RBAC.
3. **Stage 3 (Weeks 5–8):** Replicate VMs, migrate SQL databases via **Azure Database Migration Service**, transfer DICOM images via **AzCopy**, and switch to M365.
4. **Stage 4 (Weeks 9–10):** Run **Microsoft Defender for Cloud** audits, validate Private Endpoints, conduct UAT, and decommission legacy hardware.

---

## 4. Healthcare Compliance (HIPAA & NDPR) and Hybrid Boundaries
* **Compliance Controls:** HIPAA BAA signed with Microsoft; AES-256 encryption at rest via **Azure Key Vault** and TLS in transit; **Private Endpoints** and **Entra ID MFA/Conditional Access**; immutable audit logging via **Microsoft Defender for Cloud**.
* **Hybrid & Sustainability:** Consolidating local servers cuts IT carbon emissions significantly while local imaging consoles remain on-premises, governed centrally through **Azure Arc**.
