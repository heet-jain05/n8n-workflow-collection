# Adaptive Supplier Tiering using n8n, Google Sheets, AI (Groq), Gmail & Slack

## Summary TL;DR
This workflow automates supplier evaluation and classification into Strategic, Preferred, and Transactional tiers using data from Google Sheets. It calculates a weighted score based on spend, performance, and risk, generates AI-based justifications, updates records, logs audit history, and notifies stakeholders via email and Slack.

### Quick Start Guide
1. Connect Google Sheets, Gmail, Slack, and Groq credentials  
2. Ensure your Google Sheet has required supplier fields  
3. Activate the workflow  
4. Let the scheduled trigger run daily  
5. Monitor updates, audit logs, and notifications  

---

## What It Does
This workflow performs automated supplier tiering based on predefined business logic. It retrieves supplier data from Google Sheets and processes only unprocessed records. The data is cleaned, validated, and standardized before being evaluated.

A scoring mechanism calculates supplier value using weighted factors such as annual spend, performance score, and risk score. Based on this score, suppliers are classified into tiers. AI is then used to generate a professional justification for each classification.

If a supplier’s tier changes, the system updates records, logs the change in an audit sheet, and notifies stakeholders via email and Slack. If no change occurs, the record is marked as reviewed with a standard message.

---

## Who’s It For
- Procurement teams  
- Supply chain managers  
- Operations teams  
- Businesses managing multiple suppliers  
- Organizations seeking automated supplier evaluation  

---

## Requirements
- n8n instance (self-hosted or cloud)  
- Google Sheets account with supplier data  
- Gmail account configured in n8n  
- Slack workspace configured in n8n  
- Groq API credentials for AI node  

---

## How It Works & Setup

### 1. Schedule Trigger
Runs daily at a defined time.

### 2. Fetch Supplier Data
Reads supplier records from Google Sheets.

### 3. Filter Unprocessed Suppliers
Processes only records where:
- processed is empty  
- supplier_id exists  

### 4. Normalize Supplier Data
Assigns default values:
- annual_spend → 0  
- risk_score → 50  
- performance_score → 50  

### 5. Validate Supplier Data
Ensures annual_spend > 0.

### 6. Calculate Score & Tier
Weighted scoring:
- 50% Spend  
- 30% Performance  
- 20% Risk (negative impact)

Tier logic:
- ≥ 0.7 → Strategic  
- ≥ 0.4 → Preferred  
- < 0.4 → Transactional  

### 7. Generate AI Justification
Uses Groq model to generate explanation.

### 8. Extract Tier Reason
Parses JSON output from AI.

### 9. Check Tier Change
Compares current tier vs new tier.

### 10A. If Tier Changed
- Update Google Sheet  
- Append audit log  
- Send email  
- Send Slack notification  

### 10B. If No Change
- Mark as reviewed  
- Send summary email  
- Send Slack notification  

---

## How To Customize Nodes

### Modify Scoring Logic
Edit "Calculate Supplier Score & Tier" code node:
- Change weights  
- Adjust thresholds  

### Update AI Prompt
Modify "Generate Tier Justification (AI)" node:
- Change tone  
- Add more context  

### Change Notification Content
Edit Gmail and Slack nodes:
- Customize subject/message  
- Add recipients  

### Adjust Trigger Timing
Update Schedule Trigger node.

---

## Add-ons
- Add dashboard reporting (Power BI / Looker)  
- Integrate ERP systems  
- Add approval workflow before tier update  
- Add alerts for high-risk suppliers  
- Store historical trends  

---

## Use Case Examples
1. Supplier performance monitoring  
2. Risk-based supplier segmentation  
3. Procurement decision support  
4. Vendor consolidation strategy  
5. Compliance and audit tracking  

There can be many more similar use cases depending on business needs.

---

## Troubleshooting Guide

| Issue | Possible Cause | Solution |
|------|--------------|---------|
| No data processed | processed field not empty | Clear processed column |
| Workflow fails at validation | Missing or invalid data | Ensure annual_spend > 0 |
| AI output parsing error | Invalid JSON response | Check prompt formatting |
| Emails not sent | Gmail not configured | Verify credentials |
| Slack notification fails | Invalid channel ID | Check Slack setup |
| Sheet not updating | Row matching issue | Ensure row_number exists |

---

## Need Help?

For setup, customization, or implementation support for this workflow, feel free to reach out to **[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)** for assistance with n8n workflow development, automation solutions, API integrations, and business process optimization.

## Developed and Maintained By

**[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)**

Automation Developer | Backend Developer | n8n Workflow Creator

📧 **Email:** [heetjain034@gmail.com](mailto:heetjain034@gmail.com)  
🔗 **LinkedIn:** [linkedin.com/in/heet-jain-36b948331](https://www.linkedin.com/in/heet-jain-36b948331)

