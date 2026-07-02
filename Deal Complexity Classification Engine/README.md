# Deal Complexity Classification Engine

## Summary TL;DR + Quick Start Guide

This workflow automatically detects new Salesforce opportunities, evaluates deal complexity using AI, and creates actionable outputs like tasks and Slack notifications. It ensures every deal is analyzed consistently without manual effort.

### Quick Implementation Steps

1. Connect Salesforce credentials (Trigger + Data nodes)
2. Connect AI provider (Groq or any supported LLM)
3. Update Slack channel configuration
4. Ensure `Processed__c` field exists in Salesforce
5. Activate workflow in n8n
6. Create a new Opportunity → Watch automation run

---

## What It Does

This workflow automates the process of analyzing and classifying Salesforce deals based on their complexity. It fetches opportunity details, related contacts, and associated products.

It calculates key metrics and sends them to an AI model, which classifies the deal as Low, Medium, or High complexity with reasons and actions.

Finally, it updates Salesforce, creates a follow-up task, and sends a Slack notification.

---

## Who’s It For

- Sales Operations teams
- CRM administrators
- Revenue Operations teams
- Businesses using Salesforce automation

---

## Requirements

- n8n instance
- Salesforce account with `Processed__c` field (Boolean)
- AI provider (Groq or any LLM)
- Slack workspace
- API credentials configured

---

## How It Works

1. Trigger on new Opportunity
2. Fetch opportunity details
3. Check if already processed
4. Fetch contacts and products
5. Calculate deal metrics
6. AI classifies complexity
7. Parse and format output
8. Update Salesforce
9. Create follow-up task
10. Send Slack notification

---

## Customization

- Modify Salesforce query fields
- Adjust AI prompt logic
- Change metric calculations
- Customize Slack messages

---

## Add-Ons

- Email alerts
- CRM dashboards
- Google Sheets logging
- Risk scoring
- Reminder workflows

---

## Use Cases

- Enterprise deal prioritization
- Sales automation
- Deal risk analysis
- Revenue forecasting
- Customer onboarding planning

---

## Troubleshooting

| Issue             | Cause                   | Solution               |
| ----------------- | ----------------------- | ---------------------- |
| No data processed | Already processed deals | Reset `Processed__c`   |
| AI parsing fails  | Invalid JSON            | Fix prompt             |
| Slack not working | Wrong config            | Reconnect Slack        |
| Missing data      | Wrong IDs               | Verify Salesforce data |

---

## Need Help?

For setup, customization, or implementation support for this workflow, feel free to reach out to **[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)** for assistance with n8n workflow development, automation solutions, API integrations, and business process optimization.

## Developed and Maintained By

**[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)**

Automation Developer | Backend Developer | n8n Workflow Creator

📧 **Email:** [heetjain034@gmail.com](mailto:heetjain034@gmail.com)  
🔗 **LinkedIn:** [linkedin.com/in/heet-jain-36b948331](https://www.linkedin.com/in/heet-jain-36b948331)