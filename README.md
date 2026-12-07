# Agentforce Inspector (v1.0.0)

[![Version](https://img.shields.io/badge/version-1.0.0-2f6bff.svg)](https://github.com/Sarsewar/Agentforce-Inspector)
[![Manifest](https://img.shields.io/badge/Chrome-Manifest%20V3-0d9488.svg)](https://developer.chrome.com/docs/extensions/mv3/)
[![Privacy](https://img.shields.io/badge/processing-100%25%20Local-15803d.svg)](#privacy--security)
[![Issues](https://img.shields.io/badge/report%20issues-GitHub%20Issues-ea580c.svg)](https://github.com/Sarsewar/Agentforce-Inspector/issues)

**Developed & Maintained by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)**
**Documentation & Issue Tracker:** [github.com/Sarsewar/Agentforce-Inspector](https://github.com/Sarsewar/Agentforce-Inspector)

Agentforce Inspector is a **100% local Chrome Extension** for Salesforce Architects, Admins, Developers, and AI leads to inspect **Agentforce** and **Agentforce Coworker** sessions, reconcile **Flex Credits** across **Production + Sandbox** orgs, visualize **Consumption Analytics**, audit **STDM topics/steps/guardrails**, investigate **Background / Sessionless AI Calls**, and export **PII-masked user prompts** — either **Online** directly against your logged-in Salesforce org or **Offline** via multi-GB CSV/TSV uploads.

---

> ### ⚠️ Unofficial Community Tool Disclaimer
>
> **Agentforce Inspector is an independent, unofficial community tool and is NOT affiliated with, endorsed by, sponsored by, or officially supported by Salesforce, Inc.**
>
> It has been built independently based on personal learning and understanding of publicly available Salesforce documentation and online resources.
>
> - **Not a Replacement for Salesforce Digital Wallet or Invoices:** Always rely on Salesforce's official **Digital Wallet** and your contractual monthly Salesforce invoice for authoritative credit balances, overage tracking, volume tier discounts, and commitment drawdowns.
> - **Data 360 Query Credits:** Running queries in Online Mode uses your logged-in browser session and consumes standard Data 360 Query credits (minimized through 0-credit metadata discovery, 0-credit Core SOQL user lookups, 30-minute in-memory caching, and single-session lazy loading).
> - **No Warranty:** Provided "as is" for observability, adoption measurement, and cost-estimation workflows.

---

## Table of Contents

1. [Why Agentforce Inspector?](#1-why-agentforce-inspector)
2. [Key Features](#2-key-features)
3. [Installation](#3-installation)
4. [Salesforce Setup & Prerequisites](#4-salesforce-setup--prerequisites)
5. [How to Use (Online & Offline Modes)](#5-how-to-use-online--offline-modes)
6. [Tab-by-Tab Walkthrough](#6-tab-by-tab-walkthrough)
7. [Flex Credits & Prod + Sandbox Reconciliation Logic](#7-flex-credits--prod--sandbox-reconciliation-logic)
8. [Known Limitations & Salesforce Platform Notes](#8-known-limitations--salesforce-platform-notes)
9. [Privacy & Security Architecture](#9-privacy--security-architecture)
10. [Reporting Issues & Feedback](#10-reporting-issues--feedback)

---

## 1. Why Agentforce Inspector?

| Challenge with Native Tools / Raw Queries | How Agentforce Inspector Solves It |
| :--- | :--- |
| **Opaque 15/18-char User IDs (`005...`)** | Automatically normalizes 15/18-char Salesforce IDs and maps them to real **User Names** via 0-DC-credit Core SOQL (`User` / `Contact`). |
| **10+ Fragmented DMOs & DLOs** | Automatically stitches STDM (`Session`, `Participant`, `Interaction`, `Message`, `Step`), Einstein Audit (`GatewayRequest`, `Response`, `Generation`, `Feedback`, `ContentQuality`), and `AiAgentGenerativeAiUsage_std__dlm` into one chronological timeline. |
| **Metered vs. Unmetered Ambiguity** | Explicitly separates metered Flex Credits billed from unmetered avoided cost (`IsMeteredIndicator__c`, `MeteringSkipReasonCode__c`, `UserContext__c`) and alerts when seat-licensed Coworker users lack the `Unmetered User-Based AI` PSL. |
| **Hidden Background / Sessionless Calls** | Surfaces `copilot-p13n`, `PromptTemplateBatch`, `PromptBuilderPreview`, Flows, and `SYSTEM_UNMAPPED` calls with trigger context (Feature, Prompt Template, `UserContext__c`, Trace ID) and lazy prompt inspection. |
| **Pilot & Prompt Quality Evaluation** | Scores Prompt Sophistication, segments Power Users, and exports clean PII-masked user prompts (`.txt` / `.json`) filtered by User, Cohort, or Week. |

---

## 2. Key Features

### ⚡ Dual-Mode Architecture (Online + Offline Parity)
- **Online Mode (Direct to Salesforce):** Automatically detects active Salesforce browser sessions (same RAM-only cookie pattern as Salesforce Inspector Reloaded — no Connected App or external OAuth required) with multi-org switching and Data Space selection.
- **Offline CSV / TSV Mode:** Multi-GB streaming CSV/TSV parser (8 MB chunks) for air-gapped environments or orgs with strict API Access Control, paired with a built-in **12 SOQL + 2 Data Cloud SQL Query Pack**.
- **Non-Intrusive Launcher:** Clicking the floating icon on any Salesforce page opens a slide-out quick menu letting you choose **Floating Window**, **Full Workspace (New Tab)**, or **Offline Mode**.

### 🔐 Automatic 0-Credit Permission & Readiness Pre-Check
- Immediately upon connecting to an org (before spending any Data Cloud credits), verifies:
  1. Salesforce Session & **API Enabled** (`UserPermissionAccess`)
  2. **Data 360 / Data Cloud Query Access** (via `PermissionSetAssignment` + 0-credit `/ssot/metadata` discovery)
  3. **AI Usage DMO** (`AiAgentGenerativeAiUsage_std__dlm`)
  4. **STDM Session Tracing & Einstein Audit DMOs**
  5. **Optional Production Digital Wallet DLOs** (`TenantEnrichedUsageEvent__dll`, `TenantUsageTypeMultiplier__dll`)

### 💳 Production + Sandbox Digital Wallet Reconciliation
- **Exact Prod + Sandbox Matching (TEUE):** Auto-resolves Sandbox Org IDs (`usagereportingorgid__c`) to human-readable Sandbox Names via 0-credit Tooling SOQL (`SandboxProcess`) and displays both an **Org & Environment Breakdown** and **Consumption By Type (Production FC vs. Sandbox FC vs. Total)**.
- **⚡ Pull Open Sandbox Tab(s) & ➕ Add Sandbox Usage:** Pull live metered consumption from other open Sandbox tabs in Chrome or manually add Sandbox Org ID / Name / Units directly on **System Overview**.

### 📊 Consumption Analytics (Under *Burn & Credits*)
- Mirrors Salesforce Consumption Analytics with a **Scope selector** (*Metered Only*, *All*, *Unmetered / Skipped Only*) and CSV export:
  - **Period Trend KPIs** (2nd-half vs. 1st-half period comparison)
  - **Top Sources with Consumption** (`PromptTemplateDeveloperName__c`, Agent, or Feature)
  - **Top Usage Types with Consumption** (`UsageTypeCode__c`)
  - **Consumption by Feature** (`FeatureDescriptorName__c` / `GenAiGatewayFeatureName__c`)
  - **Flex Credits Consumption by Agent** (`AgentDeveloperName__c`)
  - **Flex Credits Consumption by Agent Action** (`AiAgentToolName__c`)
  - **Metering & Skip Reason Breakdown** (`IsMeteredIndicator__c`, `MeteringSkipReasonCode__c`, `UserContext__c`)

### 🔍 Deep Session Explorer & Lazy Loading
- Paginated session browser filtered by **User**, **Week**, and **Search**; heavy prompts, responses, masked payloads, and STDM step I/O are **lazy-loaded only when you click a session** (saving Data Cloud credits).
- **Direct Salesforce Domain Links:** Relative links inside prompts and agent responses (e.g., `/lightning/r/Account/001.../view`) automatically open on your connected Salesforce Lightning / My Domain.
- **Context Growth Waterfall:** Tracks token growth per call (`Δ Tokens`) and flags high context bloat or retry loops.

### 🛡️ STDM Observability, Guardrails, Feedback & Background Calls
- Topic distribution, Action execution reliability, Step Error triage, Guardrail flags, and clickable **Einstein Audit Feedback (👍/👎) & Trust Layer Toxicity** prompt inspection.
- **Background Calls & `SYSTEM_UNMAPPED` Drill-Down:** Explicitly shows **Metered vs. Unmetered** status, skip reason (`PUPM_WITH_HUMAN_USE`, `NOT_SKIPPED`), Prompt Template, `UserContext__c`, and full prompt downloads.

### 📤 Exports, Privacy & Auto-Update Notifications
- **Built-in PII Redaction Engine:** Masks emails, phone numbers, credit cards (Luhn-validated), IBANs, government IDs, IPs, JWTs, API keys, and URL tokens before exporting prompts.
- **Executive Exports:** Printable Landscape Executive Briefing PDF, Financial CSV, Calculation Audit Log (CSV/JSON), Consumption Analytics CSV, Weekly User Adoption CSV, Prompt Sophistication CSV, and All-Metrics JSON.
- **Chrome Web Store Update Alerts:** Uses native MV3 `chrome.runtime.onUpdateAvailable` and on-demand `requestUpdateCheck()` (click the `v1.0.0` badge) to alert users when a newer release is ready.

---

## 3. Installation

### Option A: Chrome Web Store *(Recommended)*
1. Install **Agentforce Inspector** from the Chrome Web Store.
2. Chrome automatically checks for updates and displays an in-app **Update & Reload Now** banner when new versions are published.

### Option B: Load Unpacked (Developer / Testing)
1. Download and unzip the latest release bundle.
2. Open `chrome://extensions/` in Chrome, Edge, or Brave.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the unzipped folder containing `manifest.json`.
5. Log into any Salesforce org and click either the **Agentforce Inspector** toolbar icon or the floating icon on the right edge of your Salesforce page.

---

## 4. Salesforce Setup & Prerequisites

Verify the following in your Salesforce org before using **Online Mode** (or running exports for **Offline Mode**):

| Area | What Must Be Enabled in Salesforce Setup | Required Permissions & Notes |
| :--- | :--- | :--- |
| **1. Edition & Data 360 (Data Cloud)** | Enterprise, Unlimited, or Agentforce 1 Edition with **Data Cloud (Data 360)** provisioned and active. | Target Data Space (usually `default`) must be active. |
| **2. Einstein Audit & Feedback** | *Setup → Einstein Setup* (Turn On) → *Einstein Audit, Analytics, and Monitoring Setup* → Turn On **Audit and Feedback**. | Populates `GenAIGatewayRequest__dlm`, `GenAIGatewayResponse__dlm`, `GenAIGeneration__dlm`, `GenAIFeedback__dlm`, and `GenAIContentQuality__dlm`. |
| **3. Agentforce Session Tracing (STDM)** | *Setup → Einstein Audit, Analytics, and Monitoring Setup* → Turn On **Agentforce Session Tracing** (SSOT package ≥ `1.130`). | Populates `ssot__AiAgentSession__dlm`, `Participant`, `Interaction`, `Message`, and `Step`. Applies to new conversations after enablement. |
| **4. Agentforce Coworker *(Optional)*** | *Setup → Agentforce Coworker → Get Started → Turn On*. Assign end users the `Access_Ai_Search` Permission Set Group. | **Important for Seat-Based Pricing:** Users on seat-based licenses MUST also be assigned the **`Unmetered User-Based AI`** Permission Set License — otherwise their prompts consume Flex Credits! |
| **5. User Permissions (Online Mode)** | Active Salesforce user with API + Data 360 SQL query permissions. | • Profile/PS: **API Enabled**<br>• Data 360: **Data Cloud Architect** (formerly *Data Cloud Admin*), **Data Cloud Data Aware Specialist**, or **Data Cloud User** with **Data Cloud Query Access**<br>• Data Governance: Read access to Audit & Session Tracing DMOs<br>*(Note: Activation-only roles cannot execute Data Cloud SQL queries.)* |
| **6. Digital Wallet DLOs *(Production Only, Optional)*** | *Data Cloud → Data Spaces → default → Add Data Lake Objects* → Add `TenantUsageTypeMultiplier__dll` & `TenantEnrichedUsageEvent__dll`. | Available in **Production** orgs only. Auto-skipped at 0 credit cost when absent, falling back to the editable Published Rate Card. |
| **7. API Access Control** | Reuses your active browser session cookie (no Connected App required). | If your org blocks browser session REST APIs via API Access Control, use **Offline CSV / TSV Mode**. |

---

## 5. How to Use (Online & Offline Modes)

### Option 1: Online Mode (Direct to Your Connected Salesforce Org)
1. Log into any Salesforce Production or Sandbox org in Chrome.
2. Click the **Agentforce Inspector** toolbar icon (or the floating side icon on your Salesforce page) and choose **Open in Floating Window** or **Open Full Workspace (New Tab)**.
3. Review the **Home** tab's automatic **0-Credit Permission Pre-Check** banner to verify your org & Data Space readiness.
4. Select a **Date Range** (start with *Last 7 Days* to keep Data 360 query scans small), optionally filter by **User**, adjust the **Row Cap**, and toggle any datasets you want to include.
5. Click **⚡ Fetch Metrics** — all dashboards populate automatically.
6. Click **Session Explorer** and select any session to lazy-load its full prompts, responses, masked Trust Layer payloads, STDM steps, and token waterfall.
7. Click **Query Log** at any time to inspect the exact SQL/SOQL queries executed, row counts, and 0-credit cache hits.

### Option 2: Offline CSV / TSV Mode (Zero Org API Access Needed)
1. Open Agentforce Inspector and click **SQL Queries** in the top header.
2. Run **SOQL 1–12** in *Salesforce Inspector Reloaded → Data Export* and export as CSV/TSV.
3. *(Optional, Production only)* Run **Data Cloud SQL 1–2** in *Data Cloud → Query Editor* to export `TenantUsageTypeMultiplier__dll` and `TenantEnrichedUsageEvent__dll`.
4. Click **Upload CSV / TSV** in the top-right corner and select all exported files at once.
5. *(Optional)* To include Sandbox usage alongside Production offline, upload `TenantEnrichedUsageEvent__dll` or click **➕ Add Sandbox Usage** on **System Overview**.

---

## 6. Tab-by-Tab Walkthrough

| Tab | Purpose |
| :--- | :--- |
| **Home** | Quick-start onboarding, live 0-credit Permission Pre-Check, safe diagnostic export, and GitHub issue links. |
| **System Overview** | **Salesforce Digital Wallet Reconciliation (Prod + Sandbox)** by Org & Consumption Type, Coworker Licensed Adoption %, Model Utilization & Latency, Feature Distribution, and Top 8 Token-Burning Sessions. |
| **Flex Credits & Cost** | Metered Flex Credits billed vs. Unmetered credits saved, Feature & User/System attribution (with `Inspect` + `Prompts` for `SYSTEM_UNMAPPED`), Calculation Breakdown, TEUE Variance, Editable Rate Card, CSV & Landscape Executive PDF export. |
| **Burn & Credits** | Daily Token Burn, Daily/Weekly/Monthly Flex Credits, and **Consumption Analytics** (Top Sources, Top Usage Types, Consumption by Feature, Agent, Agent Action, and Skip Reason Breakdown). |
| **User Utilization** | Filtered PII-masked Prompt Mining (by User, Cohort, Week), Weekly User Adoption trends, Power User Segmentation & Prompt Sophistication Matrix, and **Gateway Telemetry Breakdown (By Date & User)** with Trigger Context & Inspect modal. |
| **Session Explorer** | Lazy-loaded conversation inspector showing User Messages, STDM Steps/Topics/Errors, LLM Traces (raw + Trust Layer masked), Feedback (👍/👎), Toxicity badges, Token & Credit Waterfall, Context Growth, and Session Variables JSON. |
| **STDM & Guardrails** | Topic distribution, Action failure rates, Step Execution Errors, Guardrail steps, Session Abandonment rate, and clickable Feedback & Toxicity prompt/response inspection. |
| **Background Calls** | Sessionless AI calls (`copilot-p13n`, `PromptTemplateBatch`, `PromptBuilderPreview`, Flows) with Feature & Metering filters (`Metered`, `Unmetered`, `Est.`), prompt viewer, and CSV/JSON/TXT exports. |
| **Diagnostics** | Raw row ingestion counts, relational link health, auto-healed call counts, session abandonment rate, and 0-credit Data Cloud schema availability table. |
| **How to Use & Setup** | Unofficial disclaimer, live Permission Pre-Check, step-by-step guide, Salesforce prerequisites, Flex Credits formula & Data 360 rate card reference, and official Salesforce documentation links. |

---

## 7. Flex Credits & Prod + Sandbox Reconciliation Logic

### Token Block Formula (Agentforce GenAI)
```text
Total_Tokens       = Prompt_Tokens + Completion_Tokens (+ Separate Cache Tokens if reported)
Units (2k Blocks)  = UsageQuantity__c  (or Math.ceil(Total_Tokens / 2000) fallback)
Flex_Credits       = Units * Tier_Multiplier
Estimated_USD      = Flex_Credits * Contract_Rate_Per_Credit   (default: $0.005)
```

### Published Default Multipliers *(Overridden automatically if `TenantUsageTypeMultiplier__dll` is loaded)*

| Usage Tier | Unit | Production | Sandbox |
| :--- | :--- | :---: | :---: |
| Starter / Basic Prompts | 2k token blocks | 2 FC | 2 FC |
| Standard Prompts | 2k token blocks | 4 FC | 4 FC |
| Advanced Prompts | 2k token blocks | 16 FC | 16 FC |
| Agentforce Actions | per action | 20 FC | 16 FC |
| Voice Actions | per action | 30 FC | 24 FC |
| Help / Employee Resolutions | per resolution | 400 FC | 0 FC |
| Slackbot Standard / Advanced Action | per action | 40 / 200 FC | 40 / 200 FC |

### Understanding `IsBillableIndicator__c` vs. `IsMeteredIndicator__c`
- A record in `AiAgentGenerativeAiUsage_std__dlm` can have `IsBillableIndicator__c = true` **and** `IsMeteredIndicator__c = false` (for example, `MeteringSkipReasonCode__c = "PUPM_WITH_HUMAN_USE"` with `UserContext__c = "UP:UnmeteredUserBasedAI;UT:STANDARD"`).
- **Only rows with `IsMeteredIndicator__c = true` are billed as Flex Credits** and appear in Salesforce Consumption Analytics. Rows with `IsMeteredIndicator__c = false` are tracked cleanly as **Unmetered Credits Saved (Avoided Cost ROI)**.

---

## 8. Known Limitations & Salesforce Platform Notes

1. **Sandbox vs. Production Digital Wallet Cards:** In Salesforce, Flex Credits are a single shared pool owned by Production — all Sandbox consumption rolls up to the **Production** Digital Wallet card. As a result, Sandbox consumption matches Salesforce **Consumption Analytics** accurately, whereas the Sandbox org's own Flex Credits card does not maintain an independent balance. Connect to Production with **Digital Wallet Prod+Sandbox (TEUE)** enabled (or use *Pull Open Sandbox Tab(s)*) for an exact combined view.
2. **Digital Wallet Asynchronous Rollups & Data 360 Credits:** Digital Wallet applies org-specific contract rate cards, credit reimbursements, and asynchronous rollups. In addition, Data 360 consumption triggered by Agentforce Coworker (*Data 360 Queries*, *Unstructured Processing*, *Intelligent Processing*) is metered under separate Data 360 usage types.
3. **Row Cap Boundaries:** Online queries enforce a configurable **Row Cap** (default `5,000`, up to `100,000`) to prevent runaway Data Cloud query credit usage. Narrow the Date Range or filter by User for high-volume orgs, or use Offline CSV Mode for multi-GB datasets.
4. **Org Schema Variations:** Some Salesforce orgs expose `std__`-prefixed fields on `AiAgentGenerativeAiUsage_std__dlm` or omit optional DLOs (`Tenant*`). Agentforce Inspector discovers available tables/columns at 0 credit cost via `/ssot/metadata` and adapts automatically.
5. **PII Redaction is Best-Effort:** The built-in regex + Luhn/IBAN PII redactor covers common identifiers and credentials, but free-text company names or custom internal identifiers should still be reviewed before sharing exported prompt files externally.
6. **Chrome Web Store Auto-Updates:** Automatic update banners (`chrome.runtime.onUpdateAvailable`) activate once the extension is installed from the Chrome Web Store; local unpacked installations must be updated manually.

---

## 9. Privacy & Security Architecture

- **100% Local Browser Processing:** All parsing, graph linking, PII redaction, and chart rendering happen locally inside your browser. Zero data, prompts, org IDs, or metrics are ever transmitted to any external server.
- **RAM-Only Session Token:** Your Salesforce `sid` cookie is kept strictly in memory (`sfClient.state.sessionId`), is never written to `localStorage`, `chrome.storage`, or disk, and is sent only over HTTPS to your own Salesforce org domain.
- **Minimal Manifest V3 Permissions:** Uses only `cookies`, `tabs`, and `activeTab`, scoped exclusively to official Salesforce domains.
- **Strict MV3 Content Security Policy:** `script-src 'self'; object-src 'self';` — zero external scripts, zero remote fonts, zero `eval()`, and zero inline JavaScript event handlers.

---

## 10. Reporting Issues & Feedback

Found a bug, org-specific schema difference, or have a feature request?

1. Open **Agentforce Inspector** and click **📋 Copy Safe Diagnostics** (copies extension version, mode, API version, Data Space, loaded counts, and permission check status — **zero PII, zero tokens, zero prompts**).
2. Submit an issue on GitHub: **[https://github.com/Sarsewar/Agentforce-Inspector/issues](https://github.com/Sarsewar/Agentforce-Inspector/issues)**
3. Connect with the creator on LinkedIn: **[Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)**

---

*Agentforce, Data Cloud, Data 360, Digital Wallet, Einstein, and Salesforce are trademarks of Salesforce, Inc. This project is an independent community tool and is not affiliated with Salesforce, Inc.*
