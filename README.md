# Talk-to-Your-Data Analyst Agent (n8n + Groq + Supabase)  .

An end-to-end, production-grade AI Data Analyst system deployed on **Telegram** that translates natural language business questions (Arabic & English, Text & Voice) into validated, read-only PostgreSQL queries, renders dynamic charts, and delivers automated executive KPI digests and anomaly alerts.

> **Capstone Project #14** — AI & Automation Program (Advanced Level)

---

## Key Capabilities

* **Bilingual Natural Language & Voice Interface:** Supports both **Arabic** (including Egyptian business dialect terms) and **English** via Telegram text messages or voice notes (transcribed via Groq `whisper-large-v3`).
* **Conversational Memory:** Maintains per-user session context (`Window Buffer Memory`) for natural follow-up questions.
* **Deterministic Security & Privacy Guardrails:**
  * **Access & Rate Control:** Whitelist-based `Access Gate` with a 8 requests/minute sliding-window rate limiter protecting voice and LLM quotas.
  * **Strict Read-Only SQL Guard:** Blocks DDL/DML statements (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`), prevents stacked queries, and automatically enforces `LIMIT 100` on non-aggregated outputs.
  * **PII Protection:** Direct access to the raw `customers` table is blocked; demographic queries route exclusively through the anonymized `v_safe_customers` view.
* **Self-Healing SQL Execution:** Automatically feeds PostgreSQL execution errors back to the SQL Generator Agent (`openai/gpt-oss-120b` via Groq) for up to **2 corrective retries** using workflow `StaticData`.
* **Dynamic Visualization Engine:** Automatically classifies query outputs (`Bar`, `Line`, `Pie`, `Scatter`) and renders 800×450 PNG charts via **QuickChart.io**.
* **Full Auditability & Transparency:** Every response displays the exact `Data Period`, attaches an interactive **`Show SQL`** inline button, and logs execution metadata to `audit_logs`.
* **Automated Reporting & Anomaly Detection (Stretch Goal):**
  * **Monday Weekly KPI Digest (09:00 AM):** Summarizes orders, revenue (WoW growth), net profit, top category, and low-stock alerts (`< 15` units).
  * **Daily Anomaly Alerts (09:30 AM):** Detects $\ge 30\%$ daily deviations against the 30-day baseline and generates an AI root-cause analysis.
* **Global Error & Health Monitoring:** Real-time error alerts via n8n `Error Trigger` plus a daily 08:00 AM 24-hour incident scan.

---

## Repository Structure

```text
Talk-to-Your-Data-Analyst-Agent/
├── workflows/
│   ├── 01_text_to_sql_telegram_agent.json        # Main Telegram agent, voice pipeline, SQL guard & retries
│   ├── 02_visualization_chart_generator.json      # Sub-workflow for chart classification & QuickChart PNGs
│   ├── 03_scheduled_kpi_and_anomaly_alerts.json   # Weekly Monday KPI digest & daily ±30% anomaly alerts
│   └── 04_global_error_and_audit_monitor.json     # Global Error Trigger & daily 8 AM audit health check
├── docs/
│   ├── 01_system_blueprint.md                     # Architecture diagram, DB schema, business case & roadmap
│   └── 02_prompt_ops_and_ethics_pack.md           # Prompt library, operations runbook & 3 ethics guardrails
├── evaluation/
│   └── test_set_20_questions.md                   # 20-question benchmark (15 analytics + 5 adversarial tests)
├── screenshots/                                   # Live execution & Telegram demo captures
└── README.md
```

---

## Architecture Overview

```text
[Authorized Manager (Telegram: Text / Voice / Inline Buttons)]
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 01 - Text-to-SQL Data Analyst Agent (Telegram)              │
│ ├── Access Gate (Whitelist + Rate Limiter)                  │
│ ├── Groq Whisper-large-v3 (Voice Transcription)             │
│ ├── SQL Generator Agent (Groq openai/gpt-oss-120b)          │
│ ├── SQL Guard (Read-Only, No raw customers, Auto LIMIT 100) │
│ ├── Self-Healing Retry Loop (Max 2 Corrective Attempts)     │
│ └── Answer Explainer Agent + Audit Logger (Supabase)        │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
               ▼ (Chartable Data)             ▼ (Runtime Failure)
┌─────────────────────────────┐  ┌────────────────────────────┐
│ 02 - Visualization Engine   │  │ 04 - Global Error & Audit  │
│ ├── Chart Type Classifier   │  │ ├── Error Trigger Alert    │
│ ├── QuickChart API (PNG)    │  │ └── Daily 8 AM Health Scan │
│ └── Telegram Photo Reply    │  └────────────────────────────┘
└─────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 03 - Scheduled KPI Digest & Anomaly Detection               │
│ ├── Every Monday 9 AM: Weekly KPIs & Low-Stock Digest       │
│ └── Daily 9:30 AM: ±30% Anomaly Detection + AI Root-Cause   │
└─────────────────────────────────────────────────────────────┘
```

---

## Setup & Deployment Guide

1. **Database Setup (Supabase / PostgreSQL):**
   * Ensure tables `products`, `orders`, `order_items`, `audit_logs`, and the anonymized view `v_safe_customers` exist.
   * Grant `SELECT` permissions on business tables/views and `INSERT` permissions on `audit_logs` to the n8n database role.
2. **Import Workflows into n8n:**
   * Import all four JSON files from `workflows/` in numerical order (`01` through `04`).
3. **Configure Credentials:**
   * Bind your **Telegram Bot API**, **Groq API**, and **PostgreSQL** credentials in n8n.
4. **Update User Whitelist & Chat IDs:**
   * In `01` (`Access Gate` node), add authorized Telegram `chat_id` values to `ALLOWED`.
   * In `03` (`Send Monday KPI Digest`, `Send Anomaly Alert`) and `04` (`Send Real-Time Alert`, `Send Daily Issues Alert`), set the recipient `chatId`.
5. **Link Sub-Workflow & Error Handler:**
   * Verify `Execute Visualization` and `Run Chart Again` in `01` point to workflow `02`.
   * Set workflow `04` as the **Error Workflow** in the settings of `01`, `02`, and `03`, then **Publish** all workflows.

---

## Evaluation & Deliverables

* **System Blueprint & Business Case:** [`docs/01_system_blueprint.md`](docs/01_system_blueprint.md)
* **Prompt Library, Runbook & Ethics Review:** [`docs/02_prompt_ops_and_ethics_pack.md`](docs/02_prompt_ops_and_ethics_pack.md)
* **20-Question Evaluation Benchmark (20/20 Passed):** [`evaluation/test_set_20_questions.md`](evaluation/test_set_20_questions.md)

---

* **Capstone Presentation Deck:** [`presentation/Bayan_AI_Capstone_Presentation.pptx`](presentation/Bayan_AI_Data_Analyst_Agent.pptx)
