# Sunrise Multispeciality Hospital — 48-Hour AI Challenge

Author - Sanskruti Pradhan



This repository contains the evaluation workbook and findings from the **48-Hour AI Challenge** conducted for **Sunrise Multispeciality Hospital** (including pre-operative patient communication workflows for **Dr. Kavita Bedi** / CEO briefing and hospital operations in Ludhiana/Punjab). The project evaluates large language models (LLMs) and prompting strategies across clinical literature verification, structured prompt engineering, and patient complaint classification—emphasizing human-in-the-loop clinical and operational governance.

---

## Repository Contents

* **`Sunrise Hospital - 48-Hour AI Challenge (Combined Workbook).xlsx`** — Combined evaluation workbook organized into four worksheets:
  1. `1. My AI Diary` — Prompt log, refined prompts, 1–5 prompt scores, and Google Scholar verification audit for Mission 1 studies.
  2. `2. Mission 2 Comparison` — Side-by-side evaluation, 50-point rubric scoring, workflow shifts, and clinical safety notes comparing a Basic prompt (Response 1) vs. an **R-T-C-F-C** prompt (Response 2) for bilingual (English & Punjabi) pre-operative fasting instructions.
  3. `3. Mission 3 Zero vs Few Shot` — Classification comparison across 10 patient complaints using Zero-Shot vs. Few-Shot (3 solved examples) prompting, agreement vs. accuracy analysis, category distribution, and Complaint #9 ambiguity diagnostics.
  4. `4. Executive Summary` — Challenge KPI scorecard, mission takeaways, clinical governance safeguards, and AI diary prompt scores.

---

## Challenge Scorecard & Key KPIs

| KPI / Metric | Result | Target / Benchmark | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **Average AI Diary Prompt Score (Missions 1–3)** | **4.33 / 5.00** | 4.5 / 5.0 | Structured prompts (R-T-C-F-C & Few-Shot) consistently achieved **5/5**. |
| **Mission 1: Verified Accurate Studies** | **4 / 6 (66.7%)** | 100% Verified | ChatGPT & Claude AI matched 4/4 on Google Scholar; Gemini had 2 partial year/journal errors. |
| **Mission 2: Basic vs. R-T-C-F-C Score** | **34/50 → 50/50** | 50 / 50 (100%) | R-T-C-F-C improved score by **+16 points (+47.1%)**, adding KPIs, rollout steps, and CEO briefing. |
| **Mission 3: Zero-Shot vs. Few-Shot Agreement** | **10 / 10 (100%)** | 100% Agreement | Identical labels across 5 categories; **Agreement ≠ Accuracy** without ground-truth labels. |
| **Clinical & Operational Readiness** | **Human-in-the-Loop Required** | 100% Sign-off | Requires Anaesthesia sign-off, Punjabi clinical review, and ground-truth validation. |

---

## Mission Breakdown

### Mission 1: Literature Verification & Google Scholar Audit
* **Tools Tested:** ChatGPT, Gemini, and Claude AI (prompted for two published Indian studies on dialysis patient outcomes with authors, year, and journal).
* **Audit Findings (6 Studies Audited on Google Scholar):**
  * **ChatGPT (2/2 fully verified):** *Comparison of Outcomes and Quality of Life between Hemodialysis and Peritoneal Dialysis Patients in Indian ESRD Population* (Vikas Makkar et al., 2015, *JCDR*) and *Centre-level Variation in the Survival of Patients Receiving Haemodialysis in India: Findings from a Nationwide Private Haemodialysis Network* (Carinna Hockham et al., 2024, *The Lancet Regional Health – Southeast Asia*).
  * **Claude AI (2/2 fully verified):** *Centre-level variation in the survival of patients receiving haemodialysis in India...* (Carinna Hockham et al., 2024, *The Lancet Regional Health – Southeast Asia*, vol. 23) and *Profiling mortality patterns and place of death in patients on maintenance hemodialysis...* (Surya Gayathri M et al., April 2025, *BMC Palliative Care*, vol. 24, no. 1).
  * **Gemini (0/2 fully accurate; 2 partly wrong):** *Long-Term Survival on Hemodialysis: A Multicenter Cohort Study From India* (incorrect year `2026` vs. `2025`, journal mismatch vs. *Official Journal of the International Society of Nephrology*, and partial author discrepancy) and *Risk Factors for Mortality Among Patients on Hemodialysis in India: A Case-Control Study* (incorrect year `2024` vs. `2025`).
* **Diary Scores:** ChatGPT (`5/5`), Claude AI (`5/5`), Gemini (`3/5`).

### Mission 2: Prompt Engineering — Bilingual Pre-Operative Fasting Instructions
* **Comparison:** Evaluated **Response 1 (Basic)** against **Response 2 (R-T-C-F-C framework: Role, Task, Context, Format, Constraints)** for English and Punjabi patient fasting guidance and aspiration risk explanation.
* **Scoring Breakdown (10 criteria × 1–5 scale = 50 max):**
  * **Response 1 (Basic):** **34 / 50** (Avg: **3.4 / 5**). Strong bilingual clarity and patient-friendly tone (`5/5` each), but lacked hospital branding, rollout workflow, KPIs (`1/5`), and CEO briefing.
  * **Response 2 (R-T-C-F-C):** **50 / 50** (Avg: **5.0 / 5** across all 10 criteria). Reframed the deliverable from a standalone handout into a hospital quality-improvement workflow with Sunrise Multispeciality Hospital identity, patient fields, Anaesthesia approval safeguards, rollout steps, KPIs, and a CEO briefing for **Dr. Kavita Bedi**.

### Mission 3: Zero-Shot vs. Few-Shot Patient Complaint Classification
* **Task:** Classified **10 patient complaints** into five categories: `Billing`, `Waiting time`, `Cleanliness`, `Staff behaviour`, and `Clinical care`.
* **Results & Category Distribution (n = 10):**
  * **Waiting time:** 3 complaints (30%) — *#2 (10:00 AM appt seen at 1:15 PM), #7 (OPD token screen skipped numbers, 2-hr delay), #9 (7-hr cashless approval delaying discharge).*
  * **Billing:** 2 complaints (20%) — *#1 (double charge for blood test), #6 (final bill ₹18,000 above estimate, insurance desk explanation gap).*
  * **Cleanliness:** 2 complaints (20%) — *#3 (no water in 2nd-floor washroom), #8 (general ward bedsheets unchanged for 3 days).*
  * **Clinical care:** 2 complaints (20%) — *#5 (diabetes medication changed without explaining side effects), #10 (alleged inadequate child examination, sought care elsewhere).*
  * **Staff behaviour:** 1 complaint (10%) — *#4 (night-shift nurse shouted at patient's mother).*
* **Key Analytical Insights:**
  * **10/10 (100%) Agreement ≠ 100% Accuracy:** Both Zero-Shot and Few-Shot (3 solved examples) assigned identical labels to all 10 items, but independent ground-truth labels are required to measure true accuracy.
  * **Complaint #9 Ambiguity Diagnostic:** *"The receptionist was very polite but the cashless approval took 7 hours, so discharge was delayed."* Classified under `Waiting time` (primary category), while also warranting a secondary process tag (**Insurance / Cashless Processing**) and operational follow-up.

---

## Clinical Governance & Implementation Safeguards

AI outputs in healthcare administration and patient communication must never be deployed autonomously without human verification:

| Safeguard Area | Responsible Owner | Required Action | Priority |
| :--- | :--- | :--- | :--- |
| **Pre-Op Fasting Clinical Approval** | Anaesthesia Department | Approve final wording, permitted liquids, and exact fasting timings tailored by patient, procedure, age, and medical condition. | **Mandatory** |
| **Punjabi Translation Verification** | Fluent Punjabi Clinical Staff | Audit translated fasting instructions for medical accuracy, safety, and patient readability before release. | **Mandatory** |
| **Clinical Complaint Escalation** | Medical Superintendent / Clinical Lead | Manually review high-risk Clinical Care complaints (**#5, #10**) and multi-issue/insurance delays (**#9**). | **High Priority** |
| **Ground-Truth Classification Audit** | Quality & Operations Team | Assign independent ground-truth labels to benchmark Zero-Shot vs. Few-Shot accuracy on real complaint logs. | **Recommended** |
