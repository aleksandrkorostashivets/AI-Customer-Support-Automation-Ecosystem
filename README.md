# AI Customer Support Automation Ecosystem

> AI-powered customer support automation ecosystem for email classification, response generation, structured logging, and natural-language analytics built with **n8n**, **OpenAI**, **Gmail**, and **Google Sheets**.

[![n8n](https://img.shields.io/badge/n8n-workflow-FF6D5A?logo=n8n\&logoColor=white)](https://n8n.io)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1--mini-412991?logo=openai\&logoColor=white)](https://openai.com)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

# Table of Contents

* [Overview](#overview)
* [Problem](#problem)
* [Solution](#solution)
* [Repository Structure](#repository-structure)
* [Workflows](#workflows)
* [Priority Rules](#priority-rules)
* [Analytics Layer](#analytics-layer)
* [Setup](#setup)
* [Configuration](#configuration)
* [Results](#results)
* [Tech Stack](#tech-stack)
* [License](#license)

---

# Overview

BookSpace is an e-commerce company selling books, board games, and educational products. As customer demand increased, the support inbox became difficult to manage manually. Incoming emails had to be reviewed, categorized, prioritized, and answered individually, creating delays and inconsistent handling.

This project automates the entire support pipeline using AI. Every incoming email is classified, prioritized, analyzed for sentiment, and either answered automatically or routed for manual review. All interactions are stored in a centralized Google Sheets database, while managers can query support performance through an AI-powered analytics assistant using natural language.

---

# Problem

The manual support workflow created several operational bottlenecks:

* Manual review of every incoming email
* No consistent prioritization process
* Large amount of repetitive customer requests
* No centralized structured support database
* Limited reporting and operational visibility
* Slow identification of negative customer sentiment
* Manual preparation of support reports

---

# Solution

The automation ecosystem consists of two primary workflows and two reusable reporting tools.

Incoming emails are automatically classified by GPT-4.1-mini using structured output parsing. Each request receives a category, priority, sentiment, and recommended handling action before being logged into Google Sheets.

Managers can then interact with the support database through an AI analytics assistant capable of generating KPI reports, comparing date ranges, identifying trends, and providing operational insights using natural language.

---

# Repository Structure

```text
.
├── README.md
├── workflows/
│   ├── WF#1 - Support Email Automation.json
│   ├── WF#2 - Customer Support Analyst.json
│   ├── TOOL - Create report for date period.json
│   └── TOOL - Compare Periods Report.json
├── docs/
│   └── sheet_schema.md
└── LICENSE
```

> **Note:** Import each JSON workflow into your n8n instance using **Workflows → Import from File**.

---

# Workflows

## 1. `WF#1 - Support Email Automation.json`

| Step              | Node                | Description                                                           |
| ----------------- | ------------------- | --------------------------------------------------------------------- |
| Trigger           | Gmail Trigger       | Monitors incoming support emails                                      |
| Parse             | Set / Code          | Extracts sender, subject and message                                  |
| AI Classification | OpenAI GPT-4.1-mini | Returns structured category, priority, sentiment and routing decision |
| Decision          | IF / Switch         | Determines whether to reply automatically or create a draft           |
| Storage           | Google Sheets       | Logs every interaction                                                |
| Email             | Gmail               | Sends response or saves draft                                         |

---

## 2. `WF#2 - Customer Support Analyst.json`

| Step              | Node          | Description                                       |
| ----------------- | ------------- | ------------------------------------------------- |
| Trigger           | Chat Trigger  | Receives manager requests                         |
| Intent Detection  | OpenAI        | Understands analytical request                    |
| Tool Selection    | AI Agent      | Chooses the appropriate reporting tool            |
| Report Generation | Tool Workflow | Produces KPI or comparison report                 |
| Response          | OpenAI        | Formats insights into a natural-language response |

---

## TOOL — `Create report for date period.json`

Generates KPI reports for a selected date range.

Includes:

* Total support requests
* Category distribution
* Priority breakdown
* Sentiment analysis
* Escalation rate
* Average response metrics
* AI-generated operational insights

---

## TOOL — `Compare Periods Report.json`

Compares two different reporting periods.

Includes:

* Ticket volume comparison
* Sentiment changes
* Priority distribution changes
* Category growth/decline
* Trend analysis
* AI-generated recommendations

---

# Priority Rules

| Priority | Description                                                              |
| -------- | ------------------------------------------------------------------------ |
| **P1**   | Critical issues, legal requests, payment failures, high financial impact |
| **P2**   | Delayed deliveries, complaints, escalation cases                         |
| **P3**   | Standard customer support requests                                       |
| **P4**   | Feedback, product inquiries and low-priority messages                    |

---

# Analytics Layer

The analytics assistant supports natural-language queries such as:

* "Generate today's support report"
* "Compare this week with last week"
* "Which issue category increased the most?"
* "Show negative sentiment trends"
* "Summarize support performance this month"

All reports are generated directly from the centralized Google Sheets dataset.

---

# Setup

1. Import all workflows into n8n.
2. Connect credentials for:

   * Gmail
   * OpenAI
   * Google Sheets
3. Create the spreadsheet described in `docs/sheet_schema.md`.
4. Update Sheet IDs and node references.
5. Activate all workflows.

---

# Configuration

Configure the following values:

* `GOOGLE_SHEET_ID`
* `OPENAI_MODEL` (default: GPT-4.1-mini)
* Gmail credentials
* Support email address
* AI classification prompt
* Reporting date format

---

# Results

* **85–90%** of customer emails processed automatically
* **70–80%** reduction in manual support workload
* Standard requests answered in **under 1–2 minutes**
* **100%** structured logging of customer interactions
* Negative sentiment detected **60–70% faster**
* Eliminated manual reporting (**10–15 hours/week saved**)
* Real-time support analytics available through AI chat
* Scalable support operations without proportional headcount growth

---

# Tech Stack

* n8n
* OpenAI GPT-4.1-mini
* Gmail API
* Google Sheets
* Structured Output Parsing
* AI Agent
* Webhooks

---

# License

This project is licensed under the MIT License.
