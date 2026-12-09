# System Blueprint & Business Case
## Project 14: Talk-to-Your-Data Analyst Agent

---

### 1. Problem Statement & Target Users
* **The Problem:** Non-technical managers and operations leads rely on data analysts for routine ad-hoc business questions (revenue breakdowns, profit margins, stock levels, and order trends). This creates reporting bottlenecks and delays operational decisions.
* **Target Users:** Store Managers, Operations Leads, Finance Teams, and Executive Stakeholders.
* **Value Proposition:** Delivers instant, conversational, read-only natural language access (Arabic & English, Text & Voice) to company PostgreSQL data via Telegram—complete with automated QuickChart visualizations, transparent SQL auditing, and scheduled executive alerts.

---

### 2. High-Level System Architecture

```text
[Authorized Manager (Telegram: Text / Voice / Inline Buttons)]
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 01 - Text-to-SQL Data Analyst Agent (Telegram)              │
│ ├── Route by Update (Message vs. Callback Query)            │
│ ├── Access Gate (Whitelist & 8 req/min Rate Limiter)        │
│ ├── Voice Pipeline (Get Voice -> Rename -> Groq Whisper v3) │
│ ├── Window Buffer Memory (Per-Chat Session Context)         │
│ ├── SQL Generator Agent (Groq openai/gpt-oss-120b)          │
│ ├── SQL Guard (Read-Only, No raw customers, Auto LIMIT 100) │
│ ├── Self-Healing Retry Loop (StaticData, Max 2 Retries)     │
│ ├── Answer Explainer Agent + Audit Logger (audit_logs)      │
│ └── Callback Handler (Interactive "Show SQL" Inspection)    │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
               ▼ (If >= 2 Data Points)        ▼ (On Runtime Error)
┌─────────────────────────────┐  ┌────────────────────────────┐
│ 02 - Dynamic Chart &        │  │ 04 - Global Error Handler  │
│      Visualization Engine   │  │      & Audit Monitor       │
│ ├── Choose Chart Classifier │  │ ├── Error Trigger Alert    │
│ ├── QuickChart API (PNG)    │  │ ├── Error Categorization   │
│ └── Send Photo to Telegram  │  │ └── Daily 8 AM Health Scan │
└─────────────────────────────┘  └────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 03 - Scheduled KPI Digest & Anomaly Detection               │
│ ├── Every Monday 9 AM: Weekly KPIs & Low-Stock Digest       │
│ └── Daily 9:30 AM: ±30% Anomaly Detection + AI Root-Cause   │
└─────────────────────────────────────────────────────────────┘
```

---

### 3. Database Schema & Security Boundary (Supabase PostgreSQL)
* **`products`:** Product catalog (`product_id`, `product_name`, `category`, `unit_cost`, `unit_price`, `stock_quantity`).
* **`v_safe_customers` (Anonymized View):** Exposes only `customer_id`, `city`, `segment` (`B2B`/`B2C`), and `created_at`. Direct access to the raw `customers` table (names, phones, emails) is strictly blocked.
* **`orders`:** Order headers (`order_id`, `customer_id`, `order_date`, `status`, `payment_method`, `total_amount`).
* **`order_items`:** Order line items (`item_id`, `order_id`, `product_id`, `quantity`, `unit_price_at_sale`).
* **`audit_logs`:** Immutable audit trail (`log_id`, `user_question`, `generated_sql`, `execution_status` [`success`, `blocked`, `error`], `error_message`, `created_at`).

---

### 4. Business Case & Phased Adoption Roadmap

| Phase | Timeline | Key Activities | Target Success Metrics (KPIs) |
| :--- | :--- | :--- | :--- |
| **Phase 1: Pilot** | Weeks 1–2 | Deploy to authorized managers on Telegram; validate against 20-question benchmark; monitor `audit_logs`. | $\ge 85\%$ query accuracy; 0 PII leaks; $< 8\text{s}$ avg latency. |
| **Phase 2: Scaling** | Weeks 3–6 | Onboard department leads; enable Monday 9 AM KPI Digests & Daily 9:30 AM Anomaly Alerts; expand read-only views. | ~60% reduction in ad-hoc analyst ticket requests. |
| **Phase 3: Governance** | Ongoing | Review daily 8 AM Health Check reports, maintain prompt versions, isolate dev/prod workflows, and track token usage. | 100% query audit coverage; zero unauthorized write attempts. |

---

### 5. Model & Stack Justification
* **SQL Generation, Explanation & Anomaly RCA (`openai/gpt-oss-120b` via Groq):** Provides strong reasoning for schema-grounded PostgreSQL generation, error self-correction, and bilingual Arabic/English synthesis at low latency.
* **Voice Transcription (`whisper-large-v3` via Groq):** Accurately transcribes Arabic and English voice notes into clean business queries after passing the Access Gate.
* **Visualization (`QuickChart.io`):** Renders Chart.js configurations (Bar, Line, Pie, Scatter) into 800×450 PNG binary files delivered directly to Telegram.