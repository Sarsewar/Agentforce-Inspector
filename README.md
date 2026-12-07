# Agentforce Inspector — Chrome Extension (v1.0.0)

**Developed & Maintained by [Ankush Sarsewar](https://www.linkedin.com/in/ankush-sarsewar/)**

> **Unofficial Community Tool Disclaimer:** Agentforce Inspector is an independent, unofficial tool and is **not** affiliated with, endorsed by, or sponsored by Salesforce, Inc. It is built independently based on personal learning and understanding of publicly available Salesforce documentation and online resources. Always rely on Salesforce's official **Digital Wallet** and contractual monthly invoice for official credit balances and billing commitments.

---

## 1. Quick Start — How to Use
### Option A: Online Mode (Direct to Your Logged-In Salesforce Org)
1. Install **Agentforce Inspector** from the Chrome Web Store (or load unpacked via `chrome://extensions/`).
2. Log into any Salesforce Lightning or Classic org tab (Production or Sandbox).
3. Click the **Agentforce Inspector** toolbar icon (or the blue **`AF`** side tab on your Salesforce page).
4. Review the automatic **0-Credit User Permission & Readiness Pre-Check** banner.
5. Select a **Date Range** (start with *Last 7 Days* to minimize Data 360 query credits) and click **⚡ Fetch Metrics**.
6. Explore **System Overview** (including **Digital Wallet Prod + Sandbox Reconciliation**), **Flex Credits & Cost**, **Burn & Credits**, **User Utilization**, **Session Explorer** (lazy-loaded full & masked prompts/responses), **STDM & Guardrails** (with clickable Feedback & Toxicity inspection), and **Background Calls**.

### Option B: Offline CSV / TSV Mode (Zero Org API Access Required)
1. Click **SQL Queries** in the top header to copy the 12 SOQL + 2 Data Cloud SQL queries.
2. Export CSVs from *Salesforce Inspector Reloaded → Data Export* (SOQL 1–12) and *Data Cloud → Query Editor* (Production Digital Wallet DLOs).
3. Click **Upload CSV / TSV** to analyze multi-GB files 100% locally offline.

## 2. Production + Sandbox Digital Wallet Reconciliation
In Salesforce, Production Digital Wallet pools **Production + Sandbox + Scratch** org consumption onto the same card. Agentforce Inspector supports accurate combined reconciliation in three ways:
- **Automatic via `TenantEnrichedUsageEvent__dll` (Recommended in Production):** Auto-resolves Sandbox Org IDs (`usagereportingorgid__c`) to real Sandbox Names via 0-credit Tooling SOQL (`SandboxProcess`) and displays both an **Org & Environment Breakdown** and **Consumption By Type** matching Production Digital Wallet.
- **⚡ Pull Open Sandbox Tab(s):** If you have Sandbox orgs open in other Chrome tabs, pull their metered AI Usage DMO consumption directly into Production's reconciliation table.
- **➕ Add Sandbox Usage:** Manually add any Sandbox Name, Org ID, Consumption Type, and Units/Credits.

## 3. Prerequisites & Automatic Permission Pre-Check
On connect, Agentforce Inspector automatically checks (at **0 Data Cloud credits**):
1. **API Enabled** & active Salesforce session.
2. **Data 360 / Data Cloud Query Access** (*Data Cloud Architect* or *Data Cloud User* with *Data Cloud Query Access*).
3. **`AiAgentGenerativeAiUsage_std__dlm`** (Flex Credits & unmetered tracking).
4. **STDM Session Tracing & Einstein Audit DMOs** (`ssot__AiAgentSession__dlm`, `GenAIGatewayRequest__dlm`, etc.).
5. **Optional Digital Wallet DLOs** (`TenantEnrichedUsageEvent__dll`, `TenantUsageTypeMultiplier__dll` — Production only).

## 4. Reporting Issues & Feedback
Click **Copy Safe Diagnostics (No PII)** inside the extension and message **Ankush Sarsewar** on LinkedIn: https://www.linkedin.com/in/ankush-sarsewar/ (or submit a ticket via the Chrome Web Store **Support** tab).

## 5. Privacy & Security
- **100% Local Processing:** Zero external servers, zero analytics/tracking, zero third-party scripts.
- **Strict MV3 Permissions:** Only `cookies`, `tabs`, `activeTab`.
- **Strict MV3 CSP:** `script-src 'self'; object-src 'self'` with zero inline JavaScript handlers.
- **RAM-Only Session Token:** Your Salesforce `sid` cookie stays strictly in browser memory and is never persisted.
