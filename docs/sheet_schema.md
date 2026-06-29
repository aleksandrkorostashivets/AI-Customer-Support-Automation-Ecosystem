# Google Sheets Schema

This document describes the Google Sheets database used by the **AI Customer Support Automation Ecosystem**.

The spreadsheet serves as the centralized data source for AI automation, reporting, and analytics.

---

# Worksheet: Support_Requests

| Column         | Type     | Description                     |
| -------------- | -------- | ------------------------------- |
| Request ID     | String   | Unique request identifier       |
| Received At    | DateTime | Email received timestamp        |
| Customer Name  | String   | Sender name                     |
| Customer Email | String   | Sender email                    |
| Subject        | String   | Email subject                   |
| Message        | Text     | Original customer message       |
| Category       | String   | AI-classified support category  |
| Priority       | String   | P1–P4                           |
| Sentiment      | String   | Positive / Neutral / Negative   |
| Requires Human | Boolean  | Manual handling required        |
| Response Type  | String   | Auto Reply / Draft / Escalation |
| AI Response    | Text     | Generated response              |
| Status         | String   | Open / Completed                |
| Processed At   | DateTime | Workflow completion timestamp   |

---

# AI Classification Fields

| Column         | Description                       |
| -------------- | --------------------------------- |
| Category       | AI-generated issue category       |
| Priority       | Business priority level           |
| Sentiment      | Customer sentiment classification |
| Requires Human | Human review decision             |
| Response Type  | Workflow routing decision         |

---

# Supported Categories

* Delivery
* Payment
* Returns
* Refund
* Product Information
* Complaint
* Technical Issue
* General Inquiry
* Other

---

# Priority Values

| Priority | Meaning  |
| -------- | -------- |
| P1       | Critical |
| P2       | High     |
| P3       | Normal   |
| P4       | Low      |

---

# Sentiment Values

* Positive
* Neutral
* Negative

---

# Dashboard Metrics

The reporting workflows generate KPIs including:

* Total Requests
* Requests by Category
* Requests by Priority
* Sentiment Distribution
* Escalation Rate
* Auto Reply Rate
* Human Review Rate
* Daily Request Volume
* Weekly Trends
* Monthly Trends

---

# Reporting Workflows

The analytics agent uses this spreadsheet as the single source of truth.

Available reports include:

* Single Period Report
* Comparative Period Report
* Trend Analysis
* Category Breakdown
* Sentiment Analysis
* Executive Summary

---

# Notes

* One row represents one customer email.
* Rows are appended automatically by n8n.
* AI-generated metadata is stored together with the original email.
* The spreadsheet acts as the primary data layer for all reporting and analytics workflows.
