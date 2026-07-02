# Master Data Deduplication & Cleansing Workflow using n8n, Google Sheets, Groq AI & Gmail

## 1. TL;DR

This workflow automatically scans supplier and item master data stored in Google Sheets, removes exact duplicates, identifies potential duplicate supplier records, uses AI to generate merge justifications, updates the supplier master repository, writes audit logs, and sends email notifications. It helps maintain clean procurement master data with minimal manual effort.

### Quick Implementation Steps

1. Import the workflow into n8n.
2. Connect Google Sheets, Gmail, and Groq credentials.
3. Configure Supplier, Item, and Audit Google Sheets.
4. Review duplicate detection logic in the Code node.
5. Test the workflow with sample supplier data.
6. Enable the schedule trigger.
7. Monitor audit logs and email notifications.

---

## 2. What It Does

The workflow performs automated master data cleansing for supplier records. It retrieves supplier and item master data from Google Sheets, consolidates the records, standardizes names, and removes exact duplicates.

Supplier records are then evaluated using custom duplicate detection logic. Potential duplicates receive a confidence score based on matching criteria such as supplier names and GST values.

When a duplicate pair exceeds the configured confidence threshold, an AI model generates a merge justification. The workflow logs all merge decisions, updates the supplier repository with master/merged status mappings, and notifies stakeholders through email.

---

## 3. Who's It For

- Procurement teams
- Master data management teams
- ERP administrators
- Supply chain operations teams
- Data governance teams
- Organizations maintaining supplier master records in Google Sheets

---

## 4. Requirements

### n8n Components
- Schedule Trigger
- Google Sheets Nodes
- Merge Node
- Set Node
- Remove Duplicates Node
- IF Nodes
- Code Nodes
- AI Agent Node
- Gmail Node

### External Services
- Google Sheets account
- Gmail account
- Groq API account

### Google Sheets Structure

#### Supplier Sheet
Recommended fields:
- supplier_name
- gst
- merge_status
- master_supplier

#### Item Sheet
Recommended field:
- item_name

#### Audit Sheet
- timestamp
- master_supplier
- duplicate_supplier
- confidence
- merge_reason
- merge_status

---

## 5. How It Works & Setup Instructions

### Step 1: Configure Schedule Trigger
The workflow starts from **Scheduled Master Data Scan** and runs at the configured time.

### Step 2: Configure Google Sheets
Update the Google Sheet IDs and Sheet Names for:
- Supplier Master Data
- Item Master Data
- Audit Log

### Step 3: Connect Credentials
Configure:
- Google Sheets OAuth2
- Gmail OAuth2
- Groq API

### Step 4: Consolidate Data
The workflow merges supplier and item records into a unified dataset.

### Step 5: Normalize Records
The workflow creates a lowercase normalized version of supplier/item names to improve matching accuracy.

### Step 6: Remove Exact Duplicates
Records with identical normalized names are automatically removed.

### Step 7: Detect Supplier Duplicates
The custom code compares supplier records and generates confidence scores.

Current logic:
- Matching supplier names containing "abc" = 95 confidence
- Matching GST = additional 5 confidence points

### Step 8: Confidence Evaluation
Only duplicate candidates with confidence greater than 90 continue for AI review.

### Step 9: AI Merge Analysis
Groq AI generates a short business justification explaining why suppliers should be merged.

### Step 10: Audit Logging
Approved merge decisions are appended to the Audit Sheet.

### Step 11: Update Supplier Repository
Supplier records are updated with:
- MASTER status
- MERGED status
- ACTIVE status
- Master supplier mapping

### Step 12: Email Notification
An email notification is sent after successful auto-merge processing.

---

## 6. How To Customize Nodes

### Supplier Duplicate Detection Engine
Modify matching logic:
- Supplier name matching
- GST matching
- Phone matching
- Address matching
- Email matching

### Evaluate Duplicate Confidence Score
Adjust threshold values:
- Lower threshold = more aggressive merging
- Higher threshold = more conservative merging

### AI Merge Decision Analyzer
Customize:
- Prompt structure
- Business rules
- Compliance requirements
- Merge explanations

### Gmail Notification
Add:
- Multiple recipients
- HTML formatting
- Escalation workflows

---

## 7. Add-Ons

Possible enhancements:

- Human approval workflow
- Slack notifications
- Microsoft Teams notifications
- ERP integration
- Vendor onboarding validation
- Advanced fuzzy matching
- Duplicate dashboard reporting
- Weekly data quality reports
- Multi-source master data ingestion
- Automated rollback capability

---

## 8. Use Case Examples

### Use Case 1
Automatically merge duplicate supplier records created by different procurement users.

### Use Case 2
Identify duplicate vendors using GST validation before ERP synchronization.

### Use Case 3
Maintain a clean supplier repository for reporting and compliance.

### Use Case 4
Create auditable merge history for governance and regulatory requirements.

### Use Case 5
Standardize supplier records across multiple operational teams.

Additional use cases can be implemented by extending the matching logic and integrations.

---

## 9. Troubleshooting Guide

| Issue | Possible Cause | Solution |
|---------|----------------|----------|
| No data returned from Google Sheets | Incorrect Sheet ID or permissions | Verify Sheet ID and sharing permissions |
| Workflow does not trigger | Schedule disabled | Enable workflow and verify trigger settings |
| AI node fails | Invalid Groq credentials | Reconnect Groq API credentials |
| Email not sent | Gmail authentication issue | Reauthorize Gmail credentials |
| No duplicates detected | Matching logic too strict | Update confidence logic in Code node |
| Too many duplicates detected | Matching logic too broad | Increase confidence threshold |
| Audit records not written | Audit sheet configuration issue | Verify sheet mapping and permissions |
| Supplier repository not updating | Matching column mismatch | Ensure supplier_name exists and is unique |

---

## Need Help?

For setup, customization, or implementation support for this workflow, feel free to reach out to **[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)** for assistance with n8n workflow development, automation solutions, API integrations, and business process optimization.

## Developed and Maintained By

**[Heet Jain](https://www.linkedin.com/in/heet-jain-36b948331)**

Automation Developer | Backend Developer | n8n Workflow Creator

📧 **Email:** [heetjain034@gmail.com](mailto:heetjain034@gmail.com)  
🔗 **LinkedIn:** [linkedin.com/in/heet-jain-36b948331](https://www.linkedin.com/in/heet-jain-36b948331)
