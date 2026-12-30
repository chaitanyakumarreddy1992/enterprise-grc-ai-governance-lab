
markdown
# Enterprise GRC & AI Governance Lab (ISO/IEC 27001 & ISO/IEC 42001)

## 1. Organization Context
* **Company:** ApexFin Technologies Pvt. Ltd. (Cloud-Native B2B/B2C FinTech)
* **Infrastructure:** 100% hosted on AWS (`ap-south-1`), zero on-premises data centers
* **Employees:** ~150 staff (Hybrid/Remote)

## 2. Governance Scope (ISMS & AIMS)
* **Core Information Security (ISO/IEC 27001:2022):** Customer PII databases, payment APIs, corporate IAM (Okta), and AWS cloud production workloads.
* **AI Management System (ISO/IEC 42001:2023 & NIST AI RMF 1.0):**
  1. **ApexCredit Scorer (`AI-01`):** In-house ML credit-risk scoring model (EU AI Act High-Risk).
  2. **ApexAssist Support Bot (`AI-02`):** Customer-facing GenAI RAG support chatbot (EU AI Act Limited-Risk).

## 3. Repository Structure
* `01_ISO27001_SoA.md` — ISO/IEC 27001:2022 Statement of Applicability
* `02_Core_GRC_Risk_Register.md` — Enterprise IT & Security Risk Register
* `03_Third_Party_Vendor_TPRM.md` — Vendor Risk Management & DPA Register
* `04_ISO42001_AI_SoA.md` — AI Inventory & ISO/IEC 42001:2023 SoA
* `05_AI_Impact_Assessment_AIIA.md` — AI Impact Assessment & AI Risk Register
* `06_AI_Acceptable_Use_Policy.md` — Enterprise AI Governance Policy
