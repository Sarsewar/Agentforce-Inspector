# Privacy Policy — SF AI Inspector

**Last Updated:** December 8, 2026  
**Developer:** Ankush Sarsewar ([GitHub](https://github.com/Sarsewar/SF-AI-Inspector) · [LinkedIn](https://www.linkedin.com/in/ankush-sarsewar/))  
**License:** MIT License

---

## 1. Zero Data Collection & 100% Local Processing

**SF AI Inspector** operates **100% locally inside your web browser's memory (RAM)**. There is **no backend server, no analytics, no telemetry, no crash reporting, and no third-party data transmission** of any kind.

* **No Server-Side Processing:** Every CSV/TSV parse, Flex Credit calculation, token aggregation, Coworker Insights (`afcw_*`) query/feedback metric, prompt export, PII redaction pass, and interactive diagram runs exclusively in client-side JavaScript on your device.
* **No External Network Requests:** In Online Mode, the extension communicates **solely over HTTPS with your own logged-in CRM org domain** (e.g., `*.my.salesforce.com`, `*.salesforce.com`, `*.cloudforce.com`, `*.salesforce.mil`). Zero bytes are ever sent to the developer or any third party.
* **No Persistent Storage:** The extension does **not** use `localStorage`, `sessionStorage`, `IndexedDB`, or `chrome.storage` to persist session cookies, tokens, prompts, written feedback messages (`feedbackMessage__c`), or org records. All data lives strictly in volatile browser RAM and is cleared automatically when the Inspector tab is closed.

---

## 2. Permissions & Why They Are Required

* **`cookies` (read-only):** Used solely to read the active `sid` session cookie for your already logged-in CRM org so the Inspector page can execute read-only SOQL / Data Cloud SQL queries directly against your org. The `sid` cookie is restricted strictly to trusted extension pages (never exposed to content scripts) and is never stored or transmitted outside your org.
* **`tabs`:** Used solely to detect the hostname of your active org tab when opening the Inspector and to reuse an existing Inspector tab for the same org.
* **`host_permissions` (CRM org domains only):** Required so the extension can send authenticated HTTPS REST API / Data Cloud SQL requests directly to your org and render the passive Quick Launcher button.

---

## 3. Chrome Web Store Limited Use Disclosure

The use of information received from browser APIs and org sessions adheres strictly to the **Chrome Web Store User Data Policy**, including the **Limited Use** requirements:

* Data is accessed only to provide the single user-facing observability, audit, Coworker Insights, and PII-maskable export features explicitly initiated by the user.
* Data is never sold, rented, transferred to third parties, used for advertising, or used to train AI/ML models.

---

## 4. Accuracy & Independence Disclaimer

SF AI Inspector is an **independent, open-source community tool** licensed under the MIT License and is not affiliated with, endorsed by, or supported by any CRM vendor. Calculations, Flex Credit estimates, and telemetry summaries **may not be 100% accurate** due to schema variations, row caps, rate-card changes, or metering nuances. Always cross-verify credit balances, usage, and financial figures against your official **Digital Wallet** and billing statements.

---

## 5. Self-Audit & Independent Verification

Users and InfoSec teams can independently verify our privacy guarantees in under 2 minutes:

1. Open Chrome DevTools (`F12`) → **Network** tab while using Online or Offline Mode and confirm zero requests are sent to any non-org domain.
2. Open Chrome DevTools → **Application** tab and verify `Local Storage`, `Session Storage`, and `IndexedDB` remain completely empty.
3. Inspect the readable, unminified source code directly in DevTools or on [GitHub](https://github.com/Sarsewar/SF-AI-Inspector).

For security questions or bug reports, open an issue at [GitHub Issues](https://github.com/Sarsewar/SF-AI-Inspector/issues).
