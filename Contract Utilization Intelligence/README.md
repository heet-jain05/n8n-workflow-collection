# Contract Utilization Intelligence

## TL;DR — Quick Setup Guide

This workflow automatically tracks contract utilization by combining contract and spend data from Google Sheets. It calculates utilization, identifies low or high usage, generates AI insights using Groq, updates records, and sends alerts via Gmail and Slack.

### Quick Implementation Steps

1. Connect Google Sheets (Contracts + Spend data)
2. Configure filtering for active contracts
3. Set up merge and utilization calculation
4. Connect Groq AI model for insights
5. Configure utilization thresholds:
   - Low: < 0.4
   - High: > 0.9
6. Connect Gmail and Slack for notifications
7. Activate the workflow (runs every 6 hours)

---

## What It Does

This workflow automates contract monitoring by continuously analyzing how much of each contract's value has been utilized. It fetches contract data and spend data from Google Sheets, merges them using contract IDs, and calculates utilization as a ratio of total spend to contract value.

For contracts with low utilization, the workflow uses AI (Groq model) to generate insights, assign risk levels, and recommend actions. These results are structured, stored back into Google Sheets, and shared with stakeholders via email and Slack alerts.

For contracts with high utilization, the workflow marks them as completed, updates their status, and notifies teams to review closure, renewal, or extension.

Contracts with normal utilization are simply updated without triggering alerts.

---

## Who's It For

- Procurement teams managing vendor contracts
- Finance teams tracking spend vs budget
- Operations teams monitoring contract efficiency
- Businesses using Google Sheets for contract management
- Teams looking to automate contract intelligence with AI

---

## Requirements

- n8n instance
- Google Sheets (Contracts + Spend data)
- Groq API credentials
- Gmail account
- Slack workspace

---

## How It Works & Setup Guide

1. Schedule Trigger runs every 6 hours
2. Fetch Contracts & Spend Data
3. Filter active contracts
4. Normalize and merge data
5. Calculate utilization
6. Apply conditions:
   - Low (< 0.4): AI + Alerts
   - High (> 0.9): Mark complete + Alerts
   - Normal: Update only
7. Update Google Sheets
8. Send notifications

---

## How To Customize Nodes

- Modify utilization thresholds
- Edit AI prompt
- Adjust Google Sheets mapping
- Customize email/Slack messages

---

## Add-Ons

- Dashboard integration
- SMS alerts
- Weekly reports
- Vendor scoring
- Contract expiry alerts

---

## Use Case Examples

- Detect underutilized contracts
- Track contract completion
- Automate procurement monitoring
- Optimize contract usage
- Enable real-time alerts

---

## Troubleshooting Guide

| Issue             | Possible Cause        | Solution              |
| ----------------- | --------------------- | --------------------- |
| No data processed | Contracts not active  | Check status field    |
| Utilization = 0   | Invalid number format | Ensure numeric values |
| Merge not working | Contract ID mismatch  | Verify field mapping  |
| No alerts         | Credential issues     | Reconnect apps        |

---

## Need Help?

For setup, customization, or implementation support for this workflow, feel free to reach out to **[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)** for assistance with n8n workflow development, automation solutions, API integrations, and business process optimization.

## Developed and Maintained By

**[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)**

Automation Developer | Backend Developer | n8n Workflow Creator

📧 **Email:** [heetjain034@gmail.com](mailto:heetjain034@gmail.com)  
🔗 **LinkedIn:** [linkedin.com/in/heet-jain-36b948331](https://www.linkedin.com/in/heet-jain-36b948331)
