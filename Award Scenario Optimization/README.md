# Award Scenario Optimization

---

## TL;DR — Smart RFx Automation (Quick Start Guide)

This workflow automates supplier evaluation after an RFx event. It receives supplier data via webhook, validates inputs, scores suppliers based on cost, risk, lead time, and rating, generates decision scenarios, uses AI for insights, stores results in Notion, and sends notifications via Slack.

### ⚡ Quick Implementation Steps

1. Import workflow into n8n
2. Configure Webhook (/rfx-complete)
3. Connect Slack credentials
4. Connect Notion database
5. Set up Groq LLM credentials
6. Send test RFx request with supplier data
7. Verify Slack + Notion outputs

---

## What It Does

This workflow automates supplier evaluation after an RFx (Request for X) process. It collects supplier data, applies validation, filters based on constraints, and evaluates suppliers using a weighted scoring system.

It generates three decision scenarios:

- Best Cost Supplier
- Lowest Risk Supplier
- Balanced Supplier (best overall score)

An AI model then analyzes the results and provides business insights such as executive summary, cost insights, risk analysis, trade-offs, and final recommendation.

The final output is stored in Notion and shared via Slack. If errors occur, failure alerts and responses are triggered.

---

## Who’s It For

- Procurement teams
- Supply chain managers
- Vendor evaluation teams
- Operations managers
- Businesses automating RFx decisions

---

## Requirements

- n8n instance
- Slack API credentials
- Notion API + database
- Groq API credentials
- Webhook testing tool (Postman / API client)
- Supplier data in JSON format

---

## How It Works & Setup

### 1. Webhook

- Endpoint: `/rfx-complete`
- Method: POST

Example Input:

```json
{
  "rfx_id": "RFX123",
  "suppliers": [
    {
      "name": "Supplier A",
      "cost": 100,
      "risk": 2,
      "lead_time": 5,
      "rating": 4
    }
  ],
  "constraints": {
    "max_risk": 5,
    "max_lead_time": 10,
    "min_rating": 2
  }
}
```

---

### 2. Validation

- Ensures suppliers exist
- If invalid → Slack alert + failure response

---

### 3. Supplier Scoring

Weights:

- Cost → 50%
- Risk → 20%
- Lead Time → 20%
- Rating → 10%

Generates:

- Ranked suppliers
- Best cost
- Lowest risk
- Balanced

---

### 4. AI Analysis

- Generates:
  - Executive summary
  - Cost insight
  - Risk insight
  - Trade-offs
  - Final recommendation

---

### 5. Storage

- Saves results to Notion database

---

### 6. Notifications

- Success → Slack message
- Failure → Slack alert

---

## Customization

- Change scoring weights in code node
- Add new constraints (e.g., location, certifications)
- Modify AI prompt
- Customize Slack message format
- Extend Notion fields

---

## Add-ons

- Email alerts
- ERP integration
- Approval workflows
- Historical supplier tracking
- Dashboard reporting

---

## Use Cases

1. RFQ supplier selection
2. Vendor comparison automation
3. Risk-based sourcing
4. Procurement analytics
5. AI-driven decision making

---

## Troubleshooting Guide

| Issue                      | Possible Cause          | Solution                                   |
| -------------------------- | ----------------------- | ------------------------------------------ |
| No suppliers processed     | Empty suppliers array   | Ensure suppliers are passed correctly      |
| Workflow stops early       | Validation failure      | Check webhook payload                      |
| Incorrect scoring          | Missing supplier fields | Ensure cost, risk, lead_time, rating exist |
| AI output invalid          | Improper JSON response  | Adjust AI prompt formatting                |
| Slack not sending messages | Invalid credentials     | Reconnect Slack API                        |
| Notion not saving data     | Wrong database mapping  | Verify database fields                     |
| API returns error          | AI validation failed    | Check AI output node                       |
| Unexpected results         | Constraints too strict  | Relax constraints                          |

---

## Need Help?

For setup, customization, or implementation support for this workflow, feel free to reach out to **[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)** for assistance with n8n workflow development, automation solutions, API integrations, and business process optimization.

## Developed and Maintained By

**[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)**

Automation Developer | Backend Developer | n8n Workflow Creator

📧 **Email:** [heetjain034@gmail.com](mailto:heetjain034@gmail.com)  
🔗 **LinkedIn:** [linkedin.com/in/heet-jain-36b948331](https://www.linkedin.com/in/heet-jain-36b948331)