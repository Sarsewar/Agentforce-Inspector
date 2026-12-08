# SF AI Inspector (v1.0.0)

[![Version](https://img.shields.io/badge/version-1.0.0-2f6bff.svg)](https://github.com/Sarsewar/SF-AI-Inspector)
[![License: MIT](https://img.shields.io/badge/license-MIT-6366f1.svg)](LICENSE.txt)
[![Manifest](https://img.shields.io/badge/Chrome-Manifest%20V3-0d9488.svg)](https://developer.chrome.com/docs/extensions/mv3/)
[![Privacy](https://img.shields.io/badge/processing-100%25%20Local-15803d.svg)](#9-privacy--security-architecture)
[![Issues](https://img.shields.io/badge/report%20issues-GitHub%20Issues-ea580c.svg)](https://github.com/Sarsewar/SF-AI-Inspector/issues)

**Developed & Maintained by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)**  
**Repository & Issue Tracker:** [github.com/Sarsewar/SF-AI-Inspector](https://github.com/Sarsewar/SF-AI-Inspector) · **Privacy Policy:** [PRIVACY.md](PRIVACY.md) · **License:** [MIT License](LICENSE.txt)

**SF AI Inspector** is a **100% local, browser-only Chrome Extension** for Architects, Admins, Developers, and AI leads to inspect **Agentforce** and **Agentforce Coworker** sessions, reconcile **Flex Credits** across **Production + Sandbox** orgs, track **Coworker Insights (`afcw_*`)** telemetry and written feedback, visualize **Consumption Analytics**, explore **Live Interactive ERDs**, audit **STDM topics/steps/guardrails**, investigate **Background / Sessionless AI Calls**, and export **PII-masked user prompts** — either **Online** directly against your logged-in org or **Offline** via multi-GB CSV/TSV uploads.

---

> ### ⚠️ Accuracy Warning & Independent Community Tool Disclaimer
>
> **SF AI Inspector is an independent, open-source community tool (MIT License) and is NOT affiliated with, endorsed by, sponsored by, or officially supported by Salesforce, Inc.**
>
> It has been built independently based on personal learning and publicly available documentation.
>
> - **May Not Be 100% Accurate:** Metrics, Flex Credit estimates, and session attributions depend on org schema variations, query row caps, rate-card updates, and platform metering rules. **Always cross-verify credit balances, consumption, and billing figures against your official Digital Wallet and monthly billing statements/invoices.**
> - **100% Local — Zero Server-Side Processing:** Everything runs strictly inside your browser's volatile RAM. Zero data, prompts, or credentials ever leave your browser except direct HTTPS requests to your own logged-in org in Online Mode.
> - **Data 360 Query Credits:** Running queries in Online Mode uses your logged-in browser session and consumes standard Data 360 Query credits (minimized through 0-credit metadata discovery, 0-credit Core SOQL user lookups, 30-minute in-memory caching, and single-session lazy loading).
> - **No Warranty:** Provided "as is" under the MIT License for observability, adoption measurement, and cost-estimation workflows.

---

## Table of Contents

1. [Why SF AI Inspector?](#1-why-sf-ai-inspector)
2. [Key Features](#2-key-features)
3. [Installation](#3-installation)
4. [Org Setup & Prerequisites](#4-org-setup--prerequisites)
5. [How to Use (Online & Offline Modes)](#5-how-to-use-online--offline-modes)
6. [Tab-by-Tab Walkthrough](#6-tab-by-tab-walkthrough)
7. [Flex Credits, Coworker Insights & Prod + Sandbox Reconciliation Logic](#7-flex-credits-coworker-insights--prod--sandbox-reconciliation-logic)
8. [Known Limitations & Platform Notes](#8-known-limitations--platform-notes)
9. [Privacy & Security Architecture](#9-privacy--security-architecture)
10. [Reporting Issues & Feedback](#10-reporting-issues--feedback)

---

## 1. Why SF AI Inspector?

| Challenge with Native Reports / Raw Queries | How SF AI Inspector Solves It |
| :--- | :--- |
| **Opaque 15/18-char User IDs (`005...`)** | Automatically normalizes 15/18-char IDs and resolves them to real **User Names** via 0-DC-credit Core SOQL (`User` / `Contact`) across STDM, AI Usage, and Coworker Insights (`afcw_*`). |
| **15+ Fragmented DMOs & DLOs** | Automatically stitches STDM (`Session`, `Participant`, `Interaction`, `Message`, `Step`), Einstein Audit (`GatewayRequest`, `Response`, `Generation`, `Feedback`, `ContentQuality`), Coworker Telemetry (`afcw_QueryEvent`, `afcw_ResultEvent`, `afcw_ResultInteractionEvent`), `AiAgentGenerativeAiUsage_std__dlm`, and Digital Wallet DLOs into one cohesive workspace. |
| **Metered vs. Seat ROI vs. Platform-Bundled Ambiguity** | Cleanly separates **Metered Billed**, **Unmetered User Seat ROI** (e.g., `PUPM_WITH_HUMAN_USE`), and **Platform-Bundled (Non-Billed)** skips (internal Atlas planner tokens & Feature-ID exclusions), and alerts when seat-licensed users lack the `Unmetered User-Based AI` PSL. |
| **`Unattributed` / `SYSTEM_UNMAPPED` Coworker Credits** | Implements the official `GenAIGatewayRequest.CreatedById` session-join fallback (quote-stripped `sessionId`, 15/18-char canonicalized) so `AiSearch__SearchAgent` usage attributes to the right user. |
| **Hidden Background / Sessionless Calls** | Surfaces `copilot-p13n`, `PromptTemplateBatch`, `PromptBuilderPreview`, Flows, and `SYSTEM_UNMAPPED` calls with trigger context (Feature, Prompt Template, `UserContext__c`, Trace ID) and lazy prompt inspection. |
| **Native Coworker Insights Gaps** | Adds real User Names, written feedback session deep-links (`afcw_ResultEvent__dlm.agentSessionId`), answer engagement badges inside Session Explorer, and CSV exports on top of all native Insights metrics. |
| **Pilot & Prompt Quality Evaluation** | Scores Prompt Sophistication, segments Power Users, and exports clean PII-masked user prompts (`.txt` / `.json`) filtered by User, Cohort, or Week. |

---

## 2. Key Features

### ⚡ Dual-Mode Architecture (Online + Offline Parity)
- **Online Mode (Direct to Your Org):** Automatically detects active org browser sessions (RAM-only cookie pattern — no Connected App or external OAuth required) with multi-org switching, Data Space selection, and **8/8 credit-smart Data Layers**.
- **Offline CSV / TSV Mode:** Multi-GB streaming CSV/TSV parser (8 MB chunks) for air-gapped environments or orgs with strict API Access Control, paired with a built-in **12 SOQL + 5 Data Cloud SQL Query Pack**.
- **Graceful Session Expiry Handling:** If your org session expires mid-analysis, all already-fetched data is preserved so you can continue exploring, filtering, and exporting offline — or log back in and click **↻ Reconnect Session**.
- **Modern Workspace UX:** Collapsible left navigation rail, **6 color themes** (*Daylight, Arctic, Sandstone, Cobalt, Obsidian, Evergreen*), Quick Command Palette (`Ctrl+K` / `⌘K`), collapsible card/table sections (*Collapse All / Expand All* per view), and a non-intrusive floating launcher on org pages.

### 🔐 Automatic 0-Credit Permission & Readiness Pre-Check
Immediately upon connecting to an org (before spending any Data Cloud credits), automatically verifies:
1. Org Session & **API Enabled** (`UserPermissionAccess`)
2. **Data 360 / Data Cloud Query Access** (via `PermissionSetAssignment` + 0-credit `/ssot/metadata` discovery)
3. **AI Usage DMO** (`AiAgentGenerativeAiUsage_std__dlm`)
4. **STDM Session Tracing & Einstein Audit DMOs**
5. **Optional Production Digital Wallet DLOs** (`TenantEnrichedUsageEvent__dll`, `TenantUsageTypeMultiplier__dll`)

### 💳 Production + Sandbox Digital Wallet Reconciliation
- **Exact Prod + Sandbox Matching (TEUE):** Auto-resolves Sandbox Org IDs (`usagereportingorgid__c`) to human-readable Sandbox Names via 0-credit Tooling SOQL (`SandboxProcess`) and displays both an **Org & Environment Breakdown** (Production vs. Sandbox visual split bar) and **Consumption By Type**.
- **⚡ Pull Open Sandbox Tab(s) & ➕ Add Sandbox Usage:** Pull live metered consumption from other open Sandbox tabs in Chrome or manually add Sandbox Org ID / Name / Units directly on **System Overview**.
- **3-Way Financial Clarity:** Separates **Metered Billed**, **Unmetered User Seat ROI**, and **Platform-Bundled (Non-Billed)** volume with a live visual Donut chart and editable Rate Card / Multipliers registry.

### ⭐ Agentforce Coworker Insights (`afcw_*` Telemetry)
- Queries `afcw_QueryEvent__dlm`, `afcw_ResultEvent__dlm`, and `afcw_ResultInteractionEvent__dlm` (Online optional layer or Offline Data Cloud SQL 3–5):
  - **Headline Adoption & Usage:** Distinct **Active Users** across all surfaces, **Total Queries**, **Avg Queries / Active User**, and **Median Query Length** (exact Ask-Mode `Surface_q = Conversational` word-count formula).
  - **Surface & Engagement Analytics:** Breakdown by `Surface_q`, `queryOrigin`, `experience`, `applicationName`, `clientSource`, plus answer engagement (**Clicks, Citations, Copies**) and **Positive Feedback Rate (%)**.
  - **Top Coworker Consumers:** Ranks users by `AiSearch__SearchAgent` tokens/credits & query activity — resolving blank `UserId__c` via `GenAIGatewayRequest.CreatedById` and showing real **User Names**.
  - **Written Feedback Messages (`feedbackMessage__c`):** Displays feedback source, user name, timestamp, and one-click **Open Session** deep links bridged through `afcw_ResultEvent__dlm.agentSessionId`.

### 📊 Burn & Consumption Analytics
- Y-axis scaled charts with gridlines & legends for **Daily Token Burn**, **Daily / Weekly / Monthly Flex Credits**, and full **Consumption Analytics** with **Scope** (*Metered Only*, *All*, *Unmetered / Skipped Only*) and **Feature Focus** (*All Features*, **`AgentforceCoworker Only (DW Tag)`**, *Non-Coworker Only*):
  - **Period Trend KPIs** (2nd-half vs. 1st-half comparison)
  - **Top Sources**, **Top Usage Types**, **Consumption by Feature**, **Flex Credits by Agent**, **Flex Credits by Agent Action**, and **Metering & Skip Reason Breakdown**
  - Inline Digital Wallet guidance highlighting seat-based CRM/Slack search exclusions, prompt-only tag scope, and separate Data 360 query usage types.

### 🔍 Deep Session Explorer & Lazy Loading
- Paginated session browser filtered by **User**, **Week**, and **Search**; heavy prompts, responses, masked Trust Layer payloads, and STDM step I/O are **lazy-loaded only when you click a session**.
- **Bridged Coworker Engagement Badges:** Displays Clicks, Citations, Copies, Thumbs Up/Down, and Feedback Note counts directly in the Session Explorer header via `afcw_ResultEvent__dlm`.
- **Direct Org Domain Links:** Relative record links inside prompts and agent responses (e.g., `/lightning/r/Account/001.../view`) automatically open on your connected Lightning / My Domain.
- **Context Growth Waterfall:** Tracks token growth per call (`Δ Tokens`) and flags high context bloat or retry loops.

### 🗺️ Interactive Architecture & Data Model ERDs
- **Live Interactions & Billing ERD:** Models STDM, Einstein Audit & Trust Layer, AI Usage + Digital Wallet TEUE, and **Zone 4 — Agentforce Coworker Telemetry (`afcw_*`)** overlaid with live row counts and Data Space availability dots.
- **AI Agent Metadata ERD:** Models `BotDefinition`, `BotVersion`, `GenAiPlannerDefinition`, `GenAiPluginDefinition`, `GenAiFunctionDefinition`, `GenAiPromptTemplate`, Flows, Apex, Retrievers, and Trust Layer config.
- **Animated Execution Pipeline:** End-to-end live telemetry trace from User Utterance → Atlas Planner → Trust Layer → LLM Gateway → Metering Skip Rules → Digital Wallet.
- Auto-fits your viewport with Fit / Zoom / Detail drawer controls and one-click copyable SQL/SOQL for every entity.

### 🛡️ STDM Observability, Guardrails, Feedback & Background Calls
- Topic distribution, Action execution reliability, Step Error triage, Guardrail flags, Session Abandonment rate, and clickable **Einstein Audit Feedback (👍/👎) & Trust Layer Toxicity** prompt/response inspection.
- **Background Calls & `SYSTEM_UNMAPPED` Drill-Down:** Shows **Metered vs. Unmetered** status, skip reason, Prompt Template, `UserContext__c`, and full prompt downloads.

### 📤 Exports, Built-in PII Redaction & Update Alerts
- **Built-in PII Redaction Engine:** Masks emails, phone numbers, credit cards (Luhn-validated), IBANs, government IDs, IPs, JWTs, API keys, and URL tokens before exporting prompts or feedback messages.
- **Complete Export Suite:** Printable Landscape Executive Briefing PDF, Financial CSV, Calculation Audit Log (CSV/JSON), Consumption Analytics CSV, Coworker Insights Summary CSV, Coworker Feedback CSV, Weekly User Adoption CSV, Prompt Sophistication CSV, Filtered User Prompts (TXT/JSON), and All-Metrics JSON.
- **Chrome Web Store Update Alerts:** Uses native MV3 `chrome.runtime.onUpdateAvailable` and on-demand update checks (click the `v1.0` badge).

---

## 3. Installation

### Option A: Chrome Web Store *(Recommended)*
1. Install **SF AI Inspector** from the Chrome Web Store.
2. Chrome automatically checks for updates and displays an in-app **Update & Reload Now** banner when new versions are published.

### Option B: Load Unpacked (Developer / Local Testing)
1. Clone this repository or download and unzip the latest release bundle:
   ```bash
   git clone https://github.com/Sarsewar/SF-AI-Inspector.git
   ```
2. Open `chrome://extensions/` in Chrome, Edge, or Brave.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the folder containing `manifest.json`.
5. Log into any org and click either the **SF AI Inspector** toolbar icon or the floating side tab on your org page.

---

## 4. Org Setup & Prerequisites

Verify the following in your org before using **Online Mode** (or running exports for **Offline Mode**):

| Area | What Must Be Enabled in Setup | Required Permissions & Notes |
| :--- | :--- | :--- |
| **1. Edition & Data 360 (Data Cloud)** | Enterprise, Unlimited, or Agentforce 1 Edition with **Data Cloud (Data 360)** provisioned and active. | Target Data Space (usually `default`) must be active. |
| **2. Einstein Audit & Feedback** | *Setup → Einstein Setup* (Turn On) → *Einstein Audit, Analytics, and Monitoring Setup* → Turn On **Audit and Feedback**. | Populates `GenAIGatewayRequest__dlm`, `GenAIGatewayResponse__dlm`, `GenAIGeneration__dlm`, `GenAIFeedback__dlm`, and `GenAIContentQuality__dlm`. Also required for **Coworker Insights**. |
| **3. AI Session Tracing (STDM)** | *Setup → Einstein Audit, Analytics, and Monitoring Setup* → Turn On **AI Session Tracing** (SSOT package ≥ `1.130`). | Populates `ssot__AiAgentSession__dlm`, `Participant`, `Interaction`, `Message`, and `Step`. Applies to new conversations after enablement. |
| **4. Agentforce Coworker & Insights *(Optional)*** | *Setup → Agentforce Coworker → Get Started → Turn On*. Assign end users the `Access_Ai_Search` Permission Set Group. | **Important for Seat-Based Pricing:** Users on Agentforce 1 or Sales/Service/Industries seat licenses MUST also be assigned the **`Unmetered User-Based AI`** Permission Set License — otherwise their prompts consume Flex Credits! Telemetry DMOs (`afcw_*`) populate automatically when Audit & Feedback is enabled (~1-hour refresh in native Insights). |
| **5. User Permissions (Online Mode)** | Active org user with API + Data 360 SQL query permissions. | • Profile/PS: **API Enabled**<br>• Data 360: **Data Cloud Architect** (formerly *Data Cloud Admin*), **Data Cloud Data Aware Specialist**, or **Data Cloud User** with **Data Cloud Query Access**<br>• Data Governance: Read access to Audit, Session Tracing, and Coworker Insights DMOs<br>*(Note: Activation-only roles cannot execute Data Cloud SQL queries.)* |
| **6. Digital Wallet DLOs *(Production Only, Optional)*** | *Data Cloud → Data Spaces → default → Add Data Lake Objects* → Add `TenantUsageTypeMultiplier__dll` & `TenantEnrichedUsageEvent__dll`. | Available in **Production** orgs only. Auto-skipped at 0 credit cost when absent, falling back to the editable Published Rate Card. |
| **7. API Access Control** | Reuses your active browser session cookie (no Connected App required). | If your org blocks browser session REST APIs via API Access Control, use **Offline CSV / TSV Mode**. |

---

## 5. How to Use (Online & Offline Modes)

### Option 1: Online Mode (Direct to Your Connected Org)
1. Log into any Production or Sandbox org in Chrome.
2. Click the **SF AI Inspector** toolbar icon (or the floating side launcher on your org page) and choose **Open in Tab** or **🪟 Pop-out**.
3. Review the **Home** tab's automatic **0-Credit Permission Pre-Check** banner to verify your org & Data Space readiness.
4. Select a **Date Range** (start with *Last 7 Days* to keep Data 360 query scans small), optionally filter by **User**, adjust **Cap**, and configure **Layers (8/8)** (*Usage & Sessions, Multipliers DLO, STDM Topics & Errors, Background Calls, Feedback & Toxicity, Digital Wallet TEUE, Gateway Metadata, Coworker Insights `afcw_*`*).
5. Click **⚡ Fetch Metrics** — all dashboards populate automatically.
6. Open **Session Explorer** and click any session to lazy-load its full prompts, responses, masked Trust Layer payloads, STDM steps, and token waterfall.
7. Click **Query Log** at any time to inspect the exact SQL/SOQL queries executed, row counts, and 0-credit local cache hits.

### Option 2: Offline CSV / TSV Mode (Zero Org API Access Needed)
1. Open **SF AI Inspector** and click **SQL Pack** in the top header.
2. Run **SOQL 1–12** in your SOQL export tool (e.g., *Data Export*) and export as CSV/TSV.
3. Run **Data Cloud SQL 1–5** in *Data Cloud → Query Editor*:
   - **SQL 1–2:** Production Digital Wallet DLOs (`TenantUsageTypeMultiplier__dll`, `TenantEnrichedUsageEvent__dll`)
   - **SQL 3–5:** Agentforce Coworker Insights DMOs (`afcw_QueryEvent__dlm`, `afcw_ResultEvent__dlm`, `afcw_ResultInteractionEvent__dlm`)
4. Click **Upload CSV** in the top-right corner and select all exported files at once (supports multi-GB streaming offline).
5. *(Optional)* To include Sandbox usage alongside Production offline, upload `TenantEnrichedUsageEvent__dll` or click **➕ Add Sandbox Usage** on **System Overview**.

---

## 6. Tab-by-Tab Walkthrough

| Tab | Purpose |
| :--- | :--- |
| **Home** | Quick-start onboarding, live execution pipeline strip, automatic 0-credit Permission Pre-Check, safe diagnostic export, and GitHub links. |
| **System Overview** | **Digital Wallet Reconciliation (Prod + Sandbox)** by Org & Consumption Type, seat adoption checks, Model Utilization & Latency, Feature Distribution, and Top 8 Token-Burning Sessions. |
| **Flex Credits & Cost** | 3-way breakdown (**Metered Billed**, **Unmetered User Seat ROI**, **Platform-Bundled Non-Billed**) with visual Donut chart, Feature & User/System attribution, Calculation Breakdown, TEUE Variance, Editable Rate Card, CSV & Landscape Executive PDF export. |
| **Burn & Analytics** | Daily Token Burn, Daily/Weekly/Monthly Flex Credits, and **Consumption Analytics** (Top Sources, Usage Types, Feature, Agent, Agent Action, Skip Reasons, and **`AgentforceCoworker`** Digital Wallet Focus Filter). |
| **Session Explorer** | Lazy-loaded conversation inspector showing User Messages, STDM Steps/Topics/Errors, bridged Coworker engagement/feedback badges, LLM Traces (raw + Trust Layer masked), Feedback (👍/👎), Toxicity badges, Token & Credit Waterfall, Context Growth, and Session Variables JSON. |
| **User Utilization** | Filtered PII-masked Prompt Mining (by User, Cohort, Week), Weekly User Adoption trends, Power User Segmentation & Prompt Sophistication Matrix, and **Gateway Telemetry Breakdown (By Date & User)** with Trigger Context & Inspect modal. |
| **Coworker Insights** | All-surface `afcw_*` telemetry (Active Users, Queries/User, Median Ask-Mode Word Length, Clicks/Citations/Copies, Feedback Rate, Top Coworker Consumers with `CreatedById` attribution, and Written Feedback Messages with one-click Session deep links) + CSV exports. |
| **STDM & Guardrails** | Topic distribution, Action failure rates, Step Execution Errors, Guardrail steps, Session Abandonment rate, and clickable Feedback & Toxicity prompt/response inspection. |
| **Background Calls** | Sessionless AI calls (`copilot-p13n`, `PromptTemplateBatch`, `PromptBuilderPreview`, Flows) with Feature & Metering filters (`Metered`, `Unmetered`, `Est.`), prompt viewer, and CSV/JSON/TXT exports. |
| **Data Model & ERDs** | Responsive, live-annotated Interactive ERDs (*Interactions & Billing + `afcw_*`*, *AI Metadata ERD*, *Live Execution Pipeline*) with auto-fit, zoom, detail drawer, and copyable SQL/SOQL queries. |
| **Diagnostics** | Raw row ingestion counts (including `afcw_*` DMOs), relational link health ring, auto-healed call counts, session abandonment rate, and 0-credit Data Cloud schema availability table. |
| **How to Use** | Accuracy & privacy notice, live Permission Pre-Check, step-by-step guide, org prerequisites, supported objects matrix, Flex Credits formula & Data 360 rate card reference, and official documentation links. |

---

## 7. Flex Credits, Coworker Insights & Prod + Sandbox Reconciliation Logic

### Token Block Formula (GenAI)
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

### Metering Categories (`IsBillableIndicator__c` vs. `IsMeteredIndicator__c` vs. `MeteringSkipReasonCode__c`)
- **Metered (Billed):** `IsMeteredIndicator__c = true` — billed as Flex Credits and reflected in Digital Wallet / Consumption Analytics.
- **Unmetered User Seat ROI:** `IsMeteredIndicator__c = false` with user-seat skip reasons (e.g., `PUPM_WITH_HUMAN_USE`, `UserContext__c = UP:UnmeteredUserBasedAI;UT:STANDARD`) — tracked as avoided cost ROI.
- **Platform-Bundled (Non-Billed):** `IsMeteredIndicator__c = false` due to platform architecture skips (internal Atlas planner reasoning tokens, Feature-ID action exclusions) — separated cleanly so avoided seat ROI is never overstated.

### Coworker Insights Attribution & Digital Wallet Reconciliation Rules
- **User Credit Ranking (`AiSearch__SearchAgent`):** When `UserId__c` is blank on `AiAgentGenerativeAiUsage_std__dlm`, SF AI Inspector joins to `GenAIGatewayRequest.CreatedById` (canonicalized 15/18-char) on quote-stripped `sessionId`, matching Salesforce's native Insights dashboard logic and resolving IDs to human names.
- **Median Query Length:** Computed on `afcw_QueryEvent__dlm.queryString__c` filtered to `Surface_q = 'Conversational'` (Ask mode) using word count `LEN(TRIM) - LEN(REPLACE(TRIM,' ','')) + 1`.
- **Digital Wallet Caveats:** Seat-based CRM/Slack searches consume 0 Flex Credits and are not tracked in Digital Wallet; the `AgentforceCoworker` feature tag reflects Agentforce prompt consumption only; downstream Data 360 queries appear under their own Data 360 usage types.

---

## 8. Known Limitations & Platform Notes

1. **Sandbox vs. Production Digital Wallet Cards:** Flex Credits are a single shared pool owned by Production — all Sandbox consumption rolls up to the **Production** Digital Wallet card. Connect to Production with **Digital Wallet Prod+Sandbox (TEUE)** enabled (or use *Pull Open Sandbox Tab(s)*) for an exact combined view.
2. **Digital Wallet Asynchronous Rollups & Data 360 Credits:** Digital Wallet applies org-specific contract rate cards, credit reimbursements, and asynchronous rollups. Downstream Data 360 consumption (*Data 360 Queries*, *Unstructured Processing*, *Intelligent Processing*) is metered under separate Data 360 usage types.
3. **Native Insights Refresh Latency:** Salesforce processes `afcw_*` Coworker Insights metrics hourly (~1-hour delay after activity).
4. **Row Cap Boundaries:** Online queries enforce a configurable **Row Cap** (default `5,000`, up to `100,000`) to prevent runaway Data Cloud query credit usage. Narrow the Date Range or filter by User for high-volume orgs, or use Offline CSV Mode for multi-GB datasets.
5. **Org Schema Variations:** Some orgs expose `std__`-prefixed fields on `AiAgentGenerativeAiUsage_std__dlm` or omit optional DLOs/DMOs (`Tenant*`, `afcw_*`). SF AI Inspector discovers available tables/columns at 0 credit cost via `/ssot/metadata` and adapts automatically.
6. **PII Redaction is Best-Effort:** The built-in regex + Luhn/IBAN PII redactor covers common identifiers and credentials, but free-text company names or custom internal identifiers should still be reviewed before sharing exported prompt or feedback files externally.
7. **Chrome Web Store Auto-Updates:** Automatic update banners (`chrome.runtime.onUpdateAvailable`) activate once the extension is installed from the Chrome Web Store; local unpacked installations must be updated manually.

---

## 9. Privacy & Security Architecture

Full policy: **[PRIVACY.md](PRIVACY.md)**

- **100% Local Browser Processing (Zero Backend Servers):** All CSV/TSV parsing, graph linking, Flex Credit math, Coworker Insights aggregations, PII redaction, and diagram rendering run exclusively in your browser's local RAM. Zero data, prompts, feedback messages, org IDs, or metrics are ever transmitted to any external server.
- **RAM-Only Session Token:** Your org `sid` cookie is kept strictly in volatile memory (`sfClient.state.sessionId`), is never exposed to content scripts, is never written to `localStorage`, `sessionStorage`, `IndexedDB`, or `chrome.storage`, and is sent only over HTTPS to your own logged-in org domain.
- **Minimal Manifest V3 Permissions:** Requests only `cookies` and `tabs`, scoped via `host_permissions` exclusively to official org domains.
- **Strict MV3 Content Security Policy:** `script-src 'self'; object-src 'self';` — zero external scripts, zero remote fonts, zero `eval()`, and zero inline JavaScript event handlers.

### 2-Minute Independent Security Self-Audit (For Admins & InfoSec)
1. **Network Isolation Check:** Open Chrome DevTools (`F12`) → **Network** tab while fetching metrics or uploading CSVs. Confirm 100% of outbound calls go exclusively to your logged-in org domain (`*.my.salesforce.com` / `*.salesforce.com`), and **0 requests** occur in Offline CSV Mode.
2. **Storage Check:** Open DevTools → **Application** tab and verify **Local Storage**, **Session Storage**, and **IndexedDB** remain completely empty.
3. **Static Analysis:** Run Mozilla's WebExtension linter locally:
   ```bash
   npx addons-linter ./
   ```
4. **Readable Open Source:** All code is shipped unminified and readable directly in Chrome DevTools and on GitHub.

---

## 10. Reporting Issues & Feedback

Found a bug, org-specific schema difference, or have a feature request?

1. Open **SF AI Inspector** and click **📋 Copy Safe Diagnostics** (copies extension version, mode, API version, Data Space, loaded counts, and permission check status — **zero PII, zero tokens, zero prompts**).
2. Submit an issue on GitHub: **[https://github.com/Sarsewar/SF-AI-Inspector/issues](https://github.com/Sarsewar/SF-AI-Inspector/issues)**
3. Connect with the creator on LinkedIn: **[Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)**

---

*Licensed under the [MIT License](LICENSE.txt). Agentforce, Data Cloud, Data 360, Digital Wallet, Einstein, and Salesforce are trademarks of Salesforce, Inc. This project is an independent community tool and is not affiliated with Salesforce, Inc.*
