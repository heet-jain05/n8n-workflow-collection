# AI Supplier Diversity Classification & Recommendation Workflow

## TL;DR – Quick Start Guide

This workflow automatically analyzes suppliers for diversity, flags low-diversity vendors, recommends better alternatives using AI, stores results in Notion, and sends alerts via Email and Slack.

### Quick Implementation Steps

1. Import the workflow into n8n
2. Configure credentials (Groq, Notion, Gmail, Slack)
3. Activate webhook `/supplier-onboarding`
4. Send supplier data via POST request
5. Get automated classification, recommendations, and alerts

---

## What It Does

This workflow automates supplier diversity evaluation using AI. It receives supplier data via a webhook, processes each supplier individually, and classifies them into diversity categories such as Minority Owned, Women Owned, Small Business, or Not Diverse.

For suppliers that do not meet diversity criteria or have a low diversity score, the workflow automatically generates a better alternative supplier recommendation. This ensures organizations can improve inclusive sourcing without manual effort.

The results are structured, stored in Notion, and shared with stakeholders through Email and Slack notifications, enabling faster and smarter procurement decisions.

---

## Who’s It For

- Procurement teams
- Supply chain managers
- ESG & compliance teams
- Enterprises focusing on diversity & inclusion
- Automation engineers using n8n

---

## Requirements

- n8n instance (self-hosted or cloud)
- Groq API credentials (for AI models)
- Notion account + database setup
- Gmail OAuth2 credentials
- Slack API credentials
- Basic knowledge of APIs & JSON

---

## How It Works & Setup

### 1. Webhook Setup

- Node: **Supplier Data**
- Method: POST
- Endpoint: `/supplier-onboarding`
- Accepts JSON input:

```
{
  "suppliers": [
    {
      "supplier_name": "",
      "supplier_id": "",
      "category": "",
      "country": ""
    }
  ]
}
```

### 2. Extract & Split Data

- Extract supplier array
- Split into individual supplier items

### 3. AI Classification

- Node: **Diversity Classification AI**
- Uses Groq model `openai/gpt-oss-120b`
- Outputs:
  - diversity_status
  - certification
  - diversity_score
  - reasoning

### 4. Merge Data

- Combines original supplier data with AI output
- Adds timestamp

### 5. Filter Low Diversity

- Conditions:
  - diversity_status = Not Diverse OR
  - diversity_score < 50

### 6. Recommendation AI

- Node: **Supplier Recommendation AI**
- Uses model `openai/gpt-oss-20b`
- Returns one alternative supplier

### 7. Format Output

- Cleans and structures recommendation JSON

### 8. Store in Notion

- Saves:
  - Supplier details
  - Diversity score
  - Recommended replacement

### 9. Notifications

- Gmail: Sends email alert
- Slack: Sends channel alert

### 10. API Response

Returns:

```
{
  "status": "success",
  "supplier": "",
  "recommendation": ""
}
```

---

## How To Customize Nodes

- **AI Prompts**: Modify classification or recommendation logic
- **Filter Logic**: Change diversity threshold
- **Notion Mapping**: Adjust fields as per your database
- **Email/Slack Messages**: Customize notification format
- **Webhook Input**: Extend supplier attributes

---

## Add-ons

- Add Google Sheets logging
- Integrate ERP systems
- Add approval workflow before replacement
- Add dashboard visualization
- Multi-country compliance rules

---

## Use Case Examples

1. Automated supplier onboarding validation
2. ESG compliance monitoring
3. Vendor replacement suggestions
4. Diversity reporting automation
5. Procurement decision support

_There can be many more use cases based on business needs._

---

## Troubleshooting Guide

| Issue                   | Possible Cause           | Solution                       |
| ----------------------- | ------------------------ | ------------------------------ |
| Webhook not triggered   | Incorrect URL or method  | Use POST with correct endpoint |
| AI not responding       | Invalid Groq credentials | Reconnect API credentials      |
| JSON parsing error      | AI response format issue | Ensure strict JSON in prompt   |
| Notion not storing data | Wrong database mapping   | Verify field mapping           |
| Email not sent          | Gmail auth issue         | Reconnect Gmail OAuth          |
| Slack message failed    | Wrong channel ID         | Check Slack configuration      |

---

## Need Help?

For setup, customization, or implementation support for this workflow, feel free to reach out to **[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)** for assistance with n8n workflow development, automation solutions, API integrations, and business process optimization.

## Developed and Maintained By

**[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)**

Automation Developer | Backend Developer | n8n Workflow Creator

📧 **Email:** [heetjain034@gmail.com](mailto:heetjain034@gmail.com)  
🔗 **LinkedIn:** [linkedin.com/in/heet-jain-36b948331](https://www.linkedin.com/in/heet-jain-36b948331)

---
