# n8n Workflow Collection

[![n8n](https://img.shields.io/badge/n8n-v1.0%2B-FF6D5A?logo=n8n&logoColor=white)](https://n8n.io/)
[![Workflows](https://img.shields.io/badge/Workflows-28-blue)](https://github.com/Manthanraut13/n8n-Workflows)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A collection of **28 n8n workflows** for common business tasks across sales, marketing, HR, finance, operations, IT, and research.

The workflows use n8n nodes, APIs, spreadsheets, email, messaging tools, and LLM services where they are useful. Each workflow folder contains an importable JSON file and setup documentation. Diagrams or screenshots are included where available.

> **Before using a workflow:** These files are starting points, not ready-to-run integrations for every account. You will need to add your own credentials, check node settings, adjust the workflow to your process, and test it in your n8n instance before using it with live data.

## Contents

- [Featured project: AI Lead Research & Outreach](#featured-project-ai-lead-research--outreach)
- [What's included](#whats-included)
- [Workflow catalog](#workflow-catalog)
  - [Sales and lead generation](#sales-and-lead-generation)
  - [Marketing and content](#marketing-and-content)
  - [HR and career workflows](#hr-and-career-workflows)
  - [Legal, finance, and procurement](#legal-finance-and-procurement)
  - [Operations, IT, and product](#operations-it-and-product)
  - [Research and reporting](#research-and-reporting)
- [Integration matrix](#integration-matrix)
- [Importing a workflow](#importing-a-workflow)
- [Credentials and services](#credentials-and-services)
- [Repository structure](#repository-structure)
- [Contributing](#contributing)
- [License](#license)

## Featured project: AI Lead Research & Outreach

I built an n8n workflow to help with the early stages of B2B lead research and outreach.

### The problem

Finding relevant business owners, collecting basic profile information, and preparing a tailored first message can take a lot of manual work.

### What the workflow does

1. Finds founders and business owners in a selected business niche.
2. Collects available profile details and LinkedIn profile URLs.
3. Uses an LLM to prepare an outreach draft based on the collected information.
4. Saves lead details and draft messages in Google Sheets for review.
5. Leaves the final decision and sending of messages to a person.

### Tools used

- **n8n** – workflow orchestration
- **Apify** – lead and profile data collection
- **OpenRouter / OpenAI** – message drafting
- **Google Sheets** – lead tracking and review

### Test result

I used the workflow to research approximately **50 leads** and received approximately **5 replies** after reviewing and manually sending connection requests and messages.

The result is from my own outreach test. It is not a promise of a particular reply rate or business outcome. The workflow prepares drafts; a person reviews them before sending.

> This is a separate project example. It is not listed as one of the 28 importable workflow folders below.

---

## What's included

The repository contains 28 workflow folders. Depending on the workflow, a folder may include:

- **Workflow JSON** – import this file into n8n.
- **Setup documentation** – notes about the workflow, required credentials, inputs, and configuration.
- **Diagram or screenshot** – a visual reference for the node layout, where available.

The workflows cover common tasks such as lead qualification, proposal preparation, email handling, document extraction, ticket triage, meeting summaries, research, and reporting.

## Workflow catalog

### Sales and lead generation

#### 1. AI Lead Qualification System

Scores incoming leads against Ideal Customer Profile (ICP) criteria, enriches company information, and routes qualified leads to the relevant sales channel.

- **Trigger:** Webhook / Schedule
- **Nodes:** 14
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail, Slack
- **Workflow:** [AI Lead Qualification System.json](./AI%20Lead%20Qualification%20System/AI%20Lead%20Qualification%20System.json)
- **Documentation:** [Markdown guide](./AI%20Lead%20Qualification%20System/n8n-lead-qualification-docs.md) · [Word guide](./AI%20Lead%20Qualification%20System/AI_Lead_Qualification_System_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![AI Lead Qualification System](./AI%20Lead%20Qualification%20System/AI%20Lead%20Qualification%20System.png)

</details>

#### 2. AI Proposal Generator

Uses information from an intake form or project brief to prepare a proposal draft, scope of work, and cost estimate for review.

- **Trigger:** Webhook
- **Nodes:** 15
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Telegram
- **Workflow:** [AI Proposal Generator.json](./AI%20Proposal%20Generator/AI%20Proposal%20Generator.json)
- **Documentation:** [Markdown guide](./AI%20Proposal%20Generator/AI-Proposal-Generator-workflow-documentation.md) · [Word guide](./AI%20Proposal%20Generator/AI_Proposal_Generator_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![AI Proposal Generator](./AI%20Proposal%20Generator/AI%20Proposal%20Generator.png)

</details>

#### 3. AI Sales Call Analyzer (Text-based)

Reads a sales call transcript and prepares an analysis of talk time, objections, and areas where the sales conversation could improve.

- **Trigger:** Webhook / Schedule
- **Nodes:** 37
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail, Telegram
- **Workflow:** [AI Sales Call Analyzer (Text-based).json](./AI%20Sales%20Call%20Analyzer%20%28Text-based%29/AI%20Sales%20Call%20Analyzer%20%28Text-based%29.json)
- **Documentation:** [Markdown guide](./AI%20Sales%20Call%20Analyzer%20%28Text-based%29/ai-sales-call-analyzer-workflow-documentation.md) · [Word guide](./AI%20Sales%20Call%20Analyzer%20%28Text-based%29/AI_Sales_Call_Analyzer_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![AI Sales Call Analyzer](./AI%20Sales%20Call%20Analyzer%20%28Text-based%29/AI%20Sales%20Call%20Analyzer%20%28Text-based%29.png)

</details>

#### 4. AI Webinar & Virtual Event Lifecycle Automation

Handles parts of an online event workflow, including registration follow-ups, attendee tracking, post-event feedback, and lead follow-up.

- **Trigger:** Webhook
- **Nodes:** 31
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail, Slack
- **Workflow:** [AI Webinar & Virtual Event Lifecycle Automation.json](./AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation/AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation.json)
- **Documentation:** [Markdown guide](./AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation/ai-webinar-lifecycle-workflow-documentation.md) · [Word guide](./AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation/AI_Webinar_n8n_Complete_Guide.docx)

<details>
<summary>View workflow diagram</summary>

![AI Webinar Lifecycle Automation](./AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation/AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation.png)

</details>

### Marketing and content

#### 5. AI Content Repurposing Engine

Turns a long article, transcript, or other source text into drafts for formats such as social posts, newsletter summaries, and short-video scripts.

- **Trigger:** Webhook / Manual
- **Nodes:** 14
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Airtable
- **Workflow:** [AI Content Repurposing Engine.json](./AI%20Content%20Repurposing%20Engine/AI%20Content%20Repurposing%20Engine.json)
- **Documentation:** [Markdown guide](./AI%20Content%20Repurposing%20Engine/AI-Content-Repurposing-Engine-workflow-documentation.md) · [Word guide](./AI%20Content%20Repurposing%20Engine/AI_Content_Repurposing_Engine_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![AI Content Repurposing Engine](./AI%20Content%20Repurposing%20Engine/AI%20Content%20Repurposing%20Engine.png)

</details>

#### 6. AI LinkedIn Post Generator

Uses a topic, URL, or rough notes to prepare a LinkedIn post draft with a hook, key points, and a closing call to action.

- **Trigger:** Schedule / Webhook
- **Nodes:** 12
- **Integrations:** OpenRouter / OpenAI, Google Sheets, LinkedIn
- **Workflow:** [AI LinkedIn Post Generator.json](./AI%20LinkedIn%20Post%20Generator/AI%20LinkedIn%20Post%20Generator.json)
- **Documentation:** [Markdown guide](./AI%20LinkedIn%20Post%20Generator/AI%20LinkedIn%20Post%20Generator%20documentation.md) · [Word guide](./AI%20LinkedIn%20Post%20Generator/AI_LinkedIn_Post_Generator_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![AI LinkedIn Post Generator](./AI%20LinkedIn%20Post%20Generator/AI%20LinkedIn%20Post%20Generator.png)

</details>

#### 7. AI Reels Script Generator

Creates a short-video script with scene suggestions, spoken lines, on-screen text, and audio suggestions.

- **Trigger:** Event / Gmail Trigger
- **Nodes:** 13
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail
- **Workflow:** [AI Reels Script Generator.json](./AI%20Reels%20Script%20Generator/AI%20Reels%20Script%20Generator.json)
- **Documentation:** [Markdown guide](./AI%20Reels%20Script%20Generator/n8n-workflow-documentation.md) · [Word guide](./AI%20Reels%20Script%20Generator/AI_Reels_Script_Generator_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![AI Reels Script Generator](./AI%20Reels%20Script%20Generator/AI%20Reels%20Script%20Generator.png)

</details>

#### 8. AI Website Copy Auditor & Conversion Advisor

Reads website landing-page content and prepares suggestions for improving page messaging, headlines, and calls to action.

- **Trigger:** Webhook
- **Nodes:** 9
- **Integrations:** OpenRouter / OpenAI, Google Sheets, HTTP Request
- **Workflow:** [AI Website Copy Auditor & Conversion Advisor.json](./AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor/AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor.json)
- **Documentation:** [Markdown guide](./AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor/AI-Website-Copy-Auditor-Conversion-Advisor-workflow-documentation.md) · [Word guide](./AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor/AI_Website_Copy_Auditor_Conversion_Advisor_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![AI Website Copy Auditor](./AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor/AI.png)

</details>

#### 9. Press Release and Journalist Outreach Automation

Takes company updates, prepares a press release draft, identifies media contacts, and drafts pitch emails for review.

- **Trigger:** Google Sheets Trigger
- **Nodes:** 22
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail
- **Workflow:** [Press release and journalist outreach automation.json](./AI%20press%20release%20and%20journalist%20outreach%20automation/AI%20press%20release%20and%20journalist%20outreach%20automation.json)
- **Documentation:** [Markdown guide](./AI%20press%20release%20and%20journalist%20outreach%20automation/ai-press-release-outreach-workflow-documentation.md) · [Word guide](./AI%20press%20release%20and%20journalist%20outreach%20automation/AI_Press_Release_Workflow_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Press Release and Journalist Outreach Automation](./AI%20press%20release%20and%20journalist%20outreach%20automation/AI%20press%20release%20and%20journalist%20outreach%20automation.webp)

</details>

#### 10. Competitor Monitoring & Insights Bot

Checks selected competitor websites, product updates, and industry news, then prepares a summary of the changes it finds.

- **Trigger:** Schedule
- **Nodes:** 16
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail, HTTP scraping
- **Workflow:** [Competitor Monitoring & Insights Bot.json](./Competitor%20Monitoring%20%26%20Insights%20Bot/Competitor%20Monitoring%20%26%20Insights%20Bot.json)
- **Documentation:** [Markdown guide](./Competitor%20Monitoring%20%26%20Insights%20Bot/competitor-monitoring-insights-bot-workflow-documentation.md) · [Word guide](./Competitor%20Monitoring%20%26%20Insights%20Bot/Competitor_Monitoring_Insights_Bot_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Competitor Monitoring and Insights Bot](./Competitor%20Monitoring%20%26%20Insights%20Bot/Competitor%20Monitoring%20%26%20Insights%20Bot.png)

</details>

### HR and career workflows

#### 11. Personal Career Intelligence & Skill Gap Agent

Collects job-posting information, compares requested skills with a person's current profile, and prepares a list of skills to work on.

- **Trigger:** Schedule
- **Nodes:** 13
- **Integrations:** OpenRouter / OpenAI, Apify, Airtable, Telegram, Gmail
- **Workflow:** [Personal Career Intelligence & Skill Gap Agent.json](./Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent/Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent.json)
- **Documentation:** [Markdown guide](./Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent/personal-career-intelligence-skill-gap-agent-documentation.md) · [Word guide](./Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent/Career_Intelligence_Agent_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Personal Career Intelligence and Skill Gap Agent](./Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent/Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent.webp)

</details>

#### 12. Smart Resume Screener Workflow

Reads resume attachments in PDF or DOCX format, compares candidate information with job requirements, and records the results in a candidate sheet.

- **Trigger:** Gmail Trigger
- **Nodes:** 20
- **Integrations:** OpenRouter / OpenAI, Gmail, Google Sheets, Telegram
- **Workflow:** [Smart Resume Screener Workflow.json](./Smart%20Resume%20Screener%20Workflow/Smart%20Resume%20Screener%20Workflow.json)
- **Documentation:** [Word guide](./Smart%20Resume%20Screener%20Workflow/Smart_Resume_Screener_Workflow_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Smart Resume Screener Workflow](./Smart%20Resume%20Screener%20Workflow/Smart%20Resume%20Screener%20Workflow%20picture.png)

</details>

#### 13. SOP Generator

Turns process notes, descriptions, or transcripts into a structured Standard Operating Procedure (SOP) draft.

- **Trigger:** Webhook
- **Nodes:** 11
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Telegram
- **Workflow:** [AI SOP Generator.json](./AI%20SOP%20Generator/AI%20SOP%20Generator.json)
- **Documentation:** [Markdown guide](./AI%20SOP%20Generator/ai-sop-generator-workflow-documentation.md) · [Word guide](./AI%20SOP%20Generator/AI_SOP_Generator_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![SOP Generator](./AI%20SOP%20Generator/AI%20SOP%20Generator.png)

</details>

### Legal, finance, and procurement

#### 14. Contract Review & Legal Risk Flagging

Reviews a supplied contract and highlights clauses or terms that may need attention from a qualified legal reviewer.

- **Trigger:** Webhook / File Upload
- **Nodes:** 16
- **Integrations:** OpenRouter / OpenAI, Google Drive, Slack, Email
- **Workflow:** [AI Contract Review & Legal Risk Flagging.json](./AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging/AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging.json)
- **Documentation:** [Markdown guide](./AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging/ai-contract-review-workflow-documentation.md) · [Word guide](./AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging/AI_Contract_Review_Legal_Risk_Flagging_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Contract Review and Legal Risk Flagging](./AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging/AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging.png)

</details>

#### 15. Financial Anomaly Detection & Expense Reconciliation

Checks expense records for unusual amounts, possible duplicate entries, and items that may need a finance team's review.

- **Trigger:** Schedule
- **Nodes:** 15
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail, Slack
- **Workflow:** [AI Financial Anomaly Detection & Expense Reconciliation.json](./AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation/AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation.json)
- **Documentation:** [Markdown guide](./AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation/ai-financial-anomaly-detection-workflow-documentation.md) · [Word guide](./AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation/AI_Financial_Anomaly_Detection_Workflow_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Financial Anomaly Detection and Expense Reconciliation](./AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation/AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation.webp)

</details>

#### 16. Tax Document Collector & Accountant Briefing Generator

Collects tax-related invoices and receipts from email or cloud storage, categorizes the files, totals recorded spend, and prepares an accountant briefing pack.

- **Trigger:** Schedule / Drive Monitor
- **Nodes:** 28
- **Integrations:** OpenRouter / OpenAI, Google Drive, Gmail, Google Sheets
- **Workflow:** [AI Tax Document Collector & Accountant Briefing Generator.json](./AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator/AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator.json)
- **Documentation:** [Markdown guide](./AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator/ai-tax-document-collector-workflow-documentation.md) · [Word guide](./AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator/AI_Tax_Workflow_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Tax Document Collector and Accountant Briefing Generator](./AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator/AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator.webp)

</details>

#### 17. Vendor Evaluation & RFP Response Scoring Engine

Reads vendor RFP responses, compares submitted features and pricing against requirements, and prepares a scored comparison for review.

- **Trigger:** Gmail / RFP Monitor
- **Nodes:** 14
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail, Slack
- **Workflow:** [AI Vendor Evaluation & RFP Response Scoring Engine.json](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine.json)
- **Documentation:** [Main Markdown guide](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/N8N_RFP_Workflow_Complete_Documentation.md) · [Additional guide](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/RFP_Workflow_Documentation.md) · [PDF guide](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/RPF%20workflow%20documentation.pdf)

<details>
<summary>View workflow diagram</summary>

![Vendor Evaluation and RFP Response Scoring Engine](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine.webp)

</details>

### Operations, IT, and product

#### 18. Churn Prediction & Customer Retention Engine

Reviews customer usage, support activity, and account data to flag customers who may need follow-up from the retention team.

- **Trigger:** Schedule / Webhook
- **Nodes:** 25
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Slack, Gmail
- **Workflow:** [AI Churn Prediction & Customer Retention Engine.json](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine.json)
- **Documentation:** [Markdown guide](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/ai-churn-prediction-workflow-documentation.md) · [Word guide 1](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/AI_Churn_Prediction_Customer_Retention_Engine_Documentation.docx) · [Word guide 2](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/AI_Churn_Prediction_Workflow_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Churn Prediction and Customer Retention Engine](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine.webp)

</details>

#### 19. Feedback Synthesis & Roadmap Prioritiser

Collects feedback from different sources, groups similar requests, and prepares a summary that can help a product team review roadmap priorities.

- **Trigger:** Schedule / Webhook
- **Nodes:** 18
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Airtable, Slack
- **Workflow:** [AI Feedback Synthesis & Roadmap Prioritiser.json](./AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser/AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser.json)
- **Documentation:** [Markdown guide](./AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser/AI-Feedback-Synthesis-Roadmap-Prioritiser-workflow-documentation.md) · [Word guide](./AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser/AI_Feedback_Workflow_Complete_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Feedback Synthesis and Roadmap Prioritiser](./AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser/AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser.webp)

</details>

#### 20. Inventory Demand Forecasting & Auto-Reorder System

Tracks stock levels and sales velocity to estimate when inventory may run low and prepare purchase-order information or alerts.

- **Trigger:** Schedule
- **Nodes:** 16
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail, Slack
- **Workflow:** [AI Inventory Demand Forecasting & Auto-Reorder System.json](./AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System/AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System.json)
- **Documentation:** [Markdown guide](./AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System/ai-inventory-demand-forecasting-workflow-documentation.md) · [Word guide](./AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System/AI_Inventory_Demand_Forecasting_Auto-Reorder_System_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Inventory Demand Forecasting and Auto-Reorder System](./AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System/AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System..png)

</details>

#### 21. IT Incident Triage & Auto-Escalation System

Classifies incoming IT tickets or error reports by severity (P1–P4) and sends notifications to the relevant support channel.

- **Trigger:** Webhook / Alert Trigger
- **Nodes:** 19
- **Integrations:** OpenRouter / OpenAI, Slack, Email, Jira
- **Workflow:** [AI IT Incident Triage & Auto-Escalation System.json](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System.json)
- **Documentation:** [Markdown guide](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI_Bug_Triage_n8n_Workflow.md) · [Word guide](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI_IT_Incident_Triage_System_Documentation.docx) · [Additional Word guide](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI_IT_Incident_Triage_System_Documentation_new.docx)

<details>
<summary>View workflow diagram</summary>

![IT Incident Triage and Auto-Escalation System](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System.webp)

</details>

#### 22. Product Review Aggregation & Auto-Response Engine

Collects product reviews, groups them by sentiment or topic, and prepares response drafts for a support team to review.

- **Trigger:** Schedule
- **Nodes:** 18
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Slack
- **Workflow:** [AI Product Review Aggregation & Auto-Response Engine.json](./AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine/AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine.json)
- **Documentation:** [Markdown guide](./AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine/ai-contract-review-workflow-documentation.md) · [Word guide](./AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine/AI_Product_Review_Engine_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Product Review Aggregation and Auto-Response Engine](./AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine/AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine.png)

</details>

#### 23. Task Prioritization Engine

Uses urgency, effort, and project importance to organize a task list and send a prioritized summary through Telegram or Slack.

- **Trigger:** Schedule
- **Nodes:** 12
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Telegram
- **Workflow:** [AI Task Prioritization Engine.json](./AI%20Task%20Prioritization%20Engine/AI%20Task%20Prioritization%20Engine.json)
- **Documentation:** [Markdown guide](./AI%20Task%20Prioritization%20Engine/AI_Task_Prioritization_Engine_DOCUMENTATION.md) · [Word guide](./AI%20Task%20Prioritization%20Engine/AI_Task_Prioritization_Engine_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Task Prioritization Engine](./AI%20Task%20Prioritization%20Engine/AI%20Task%20Prioritization%20Engine.png)

</details>

### Research and reporting

#### 24. Email Summarizer & Auto-Responder

Checks incoming Gmail messages, sorts them by priority, prepares a short summary, and drafts replies for review.

- **Trigger:** Gmail / Polling
- **Nodes:** 14
- **Integrations:** OpenRouter / OpenAI, Gmail, Slack
- **Workflow:** [AI Email Summarizer & Auto-Responder.json](./AI%20Email%20Summarizer%20%26%20Auto-Responder/AI%20Email%20Summarizer%20%26%20Auto-Responder.json)
- **Documentation:** [Markdown guide](./AI%20Email%20Summarizer%20%26%20Auto-Responder/email_workflow_docs.md)

<details>
<summary>View workflow diagram</summary>

![Email Summarizer and Auto-Responder](./AI%20Email%20Summarizer%20%26%20Auto-Responder/AI%20Email%20Summarizer%20%26%20Auto-Responder.png)

</details>

#### 25. Market Research & Insight Synthesizer

Collects information from web APIs and news feeds, then organizes the findings into a market research summary with sections such as competitor notes and SWOT analysis.

- **Trigger:** Webhook / Schedule
- **Nodes:** 15
- **Integrations:** OpenRouter / OpenAI, Google Sheets, HTTP Request
- **Workflow:** [AI Market Research & Insight Synthesizer.json](./AI%20Market%20Research%20%26%20Insight%20Synthesizer/AI%20Market%20Research%20%26%20Insight%20Synthesizer.json)
- **Documentation:** [Markdown guide](./AI%20Market%20Research%20%26%20Insight%20Synthesizer/AI-Market-Research-Insight-Synthesizer-Workflow-Documentation.md) · [Word guide](./AI%20Market%20Research%20%26%20Insight%20Synthesizer/AI_Market_Research_Insight_Synthesizer_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Market Research and Insight Synthesizer](./AI%20Market%20Research%20%26%20Insight%20Synthesizer/AI%20Market%20Research%20%26%20Insight%20Synthesizer.png)

</details>

#### 26. Meeting Intelligence

Processes a meeting transcript, extracts decisions and action items, and sends meeting notes to Notion and Slack.

- **Trigger:** Webhook
- **Nodes:** 11
- **Integrations:** OpenRouter / OpenAI, Notion, Slack
- **Workflow:** [AI Meeting Intelligence.json](./AI%20Meeting%20Intelligence/AI%20Meeting%20Intelligence.json)
- **Documentation:** [Markdown guide](./AI%20Meeting%20Intelligence/ai-meeting-intelligence-workflow-documentation.md) · [Word guide](./AI%20Meeting%20Intelligence/AI_Meeting_Intelligence_Documentation%20%281%29.docx)

<details>
<summary>View workflow diagram</summary>

![Meeting Intelligence](./AI%20Meeting%20Intelligence/AI%20Meeting%20Intelligence.png)

</details>

#### 27. Business Health Monitor

Checks selected business metrics such as revenue, churn, sales pipeline, and support volume, then sends a periodic summary of changes.

- **Trigger:** Schedule
- **Nodes:** 13
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail, Telegram
- **Workflow:** [AI_Business_Health_Monitor.json](./AI_Business_Health_Monitor/AI_Business_Health_Monitor.json)
- **Documentation:** [Word guide](./AI_Business_Health_Monitor/AI_Business_Health_Monitor_Documentation.docx)

#### 28. Multi-Agent Research Assistant

Uses separate planner, researcher, and synthesis steps to gather information and prepare a structured research report.

- **Trigger:** Webhook
- **Nodes:** 13
- **Integrations:** OpenRouter / OpenAI, Google Sheets, Gmail
- **Workflow:** [Multi-Agent AI Research Assistant.json](./Multi-Agent%20AI%20Research%20Assistant/Multi-Agent%20AI%20Research%20Assistant.json)
- **Documentation:** [Architecture reference](./Multi-Agent%20AI%20Research%20Assistant/ARCHITECTURE_REFERENCE.md) · [Quick start](./Multi-Agent%20AI%20Research%20Assistant/QUICK_START_GUIDE.md) · [Folder README](./Multi-Agent%20AI%20Research%20Assistant/README.md) · [Workflow documentation](./Multi-Agent%20AI%20Research%20Assistant/WORKFLOW_DOCUMENTATION.md) · [Word guide](./Multi-Agent%20AI%20Research%20Assistant/Multi-Agent_AI_Research_Assistant_Documentation.docx)

<details>
<summary>View workflow diagram</summary>

![Multi-Agent Research Assistant](./Multi-Agent%20AI%20Research%20Assistant/Multi-Agent%20AI%20Research%20Assistant.png)

</details>

## Integration matrix

The table lists the integrations shown for each workflow. Exact credentials and node configuration depend on the JSON file and your n8n setup.

| Workflow | AI / LLM | Gmail | Sheets / Drive | Slack | Telegram | Notion / Airtable | Apify / scraping |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Churn Prediction & Customer Retention | ✓ | ✓ | ✓ | ✓ | — | — | — |
| Content Repurposing Engine | ✓ | — | ✓ | — | — | ✓ | — |
| Contract Review & Legal Risk Flagging | ✓ | ✓ | ✓ | ✓ | — | — | — |
| Email Summarizer & Auto-Responder | ✓ | ✓ | — | ✓ | — | — | — |
| Feedback Synthesis & Roadmap Prioritiser | ✓ | — | ✓ | ✓ | — | ✓ | — |
| Financial Anomaly Detection & Expense Reconciliation | ✓ | ✓ | ✓ | ✓ | — | — | — |
| IT Incident Triage & Auto-Escalation | ✓ | ✓ | — | ✓ | — | — | — |
| Inventory Demand Forecasting & Auto-Reorder | ✓ | ✓ | ✓ | ✓ | — | — | — |
| Lead Qualification System | ✓ | ✓ | ✓ | ✓ | — | — | — |
| LinkedIn Post Generator | ✓ | — | ✓ | — | — | — | — |
| Market Research & Insight Synthesizer | ✓ | — | ✓ | — | — | — | ✓ |
| Meeting Intelligence | ✓ | — | — | ✓ | — | ✓ | — |
| Product Review Aggregation & Auto-Response | ✓ | — | ✓ | ✓ | — | — | — |
| Proposal Generator | ✓ | — | ✓ | — | ✓ | — | — |
| Reels Script Generator | ✓ | ✓ | ✓ | — | — | — | — |
| SOP Generator | ✓ | — | ✓ | — | ✓ | — | — |
| Sales Call Analyzer | ✓ | ✓ | ✓ | — | ✓ | — | — |
| Task Prioritization Engine | ✓ | — | ✓ | — | ✓ | — | — |
| Tax Document Collector | ✓ | ✓ | ✓ | — | — | — | — |
| Vendor Evaluation & RFP Scoring | ✓ | ✓ | ✓ | ✓ | — | — | — |
| Webinar & Virtual Event Lifecycle | ✓ | ✓ | ✓ | ✓ | — | — | — |
| Website Copy Auditor | ✓ | — | ✓ | — | — | — | ✓ |
| Press Release & Journalist Outreach | ✓ | ✓ | ✓ | — | — | — | — |
| Business Health Monitor | ✓ | ✓ | ✓ | — | ✓ | — | — |
| Competitor Monitoring & Insights | ✓ | ✓ | ✓ | — | — | — | ✓ |
| Multi-Agent Research Assistant | ✓ | ✓ | ✓ | — | — | — | — |
| Personal Career Intelligence & Skill Gap | ✓ | ✓ | — | — | ✓ | ✓ | ✓ |
| Smart Resume Screener | ✓ | ✓ | ✓ | — | ✓ | — | — |

## Importing a workflow

### Before you start

You will need:

1. An n8n instance (n8n Cloud or a self-hosted installation).
2. API access for any external services used by the selected workflow.
3. Credentials for the connected services, such as Google Workspace, Gmail, Slack, Telegram, Airtable, or Notion, where required.

### Import steps

1. Open the folder for the workflow you want to use.
2. Open the `.json` file and download it, or use the **Raw** view to access the JSON.
3. In n8n, create a new workflow and select the import option from the workflow menu.
4. Import the downloaded JSON file.
5. Open the nodes that require credentials and connect your own accounts or API keys.
6. Check the input fields, expressions, node versions, and output mappings.
7. Run the workflow with sample data and confirm that each step behaves as expected.
8. Activate it only after testing and reviewing how it handles errors and sensitive data.

Node names and menu labels can vary between n8n versions. Check the current n8n interface if a menu option has moved.

## Credentials and services

You only need credentials for the services used by the workflow you choose. Do not add every credential below unless your workflow requires it.

| Service | Credential | Used for |
| --- | --- | --- |
| OpenRouter / OpenAI | API key | LLM calls in workflows that use a language model. |
| Google Workspace | OAuth2 / Service Account | Google Sheets, Drive, and Docs access. |
| Gmail | OAuth2 | Reading or sending email and processing attachments. |
| Slack | Bot token / OAuth | Sending messages to selected Slack channels. |
| Telegram | Bot token | Sending alerts and workflow summaries. |
| Apify | API token | Data collection for workflows that use Apify actors. |
| Airtable / Notion | API token / OAuth | Storing or retrieving data where configured. |
| Other APIs | Provider-specific credentials | Any additional service connected in the workflow. |

**Credential safety:** Do not commit API keys, OAuth tokens, passwords, private customer data, or exported credentials to this repository. Use n8n credentials and environment variables where appropriate.

## Repository structure

Each workflow has its own folder. The exact files vary by workflow.

```text
n8n-Workflows/
├── README.md
├── AI Lead Qualification System/
│   ├── AI Lead Qualification System.json
│   ├── AI Lead Qualification System.png
│   └── workflow documentation (.md / .docx)
├── AI Content Repurposing Engine/
│   ├── AI Content Repurposing Engine.json
│   ├── AI Content Repurposing Engine.png
│   └── workflow documentation (.md / .docx)
├── AI Contract Review & Legal Risk Flagging/
│   ├── AI Contract Review & Legal Risk Flagging.json
│   ├── AI Contract Review & Legal Risk Flagging.png
│   └── workflow documentation (.md / .docx)
├── AI Email Summarizer & Auto-Responder/
│   ├── AI Email Summarizer & Auto-Responder.json
│   ├── AI Email Summarizer & Auto-Responder.png
│   └── workflow documentation (.md / .docx)
├── AI Feedback Synthesis & Roadmap Prioritiser/
│   ├── AI Feedback Synthesis & Roadmap Prioritiser.json
│   ├── AI Feedback Synthesis & Roadmap Prioritiser.webp
│   └── workflow documentation (.md / .docx)
├── AI Financial Anomaly Detection & Expense Reconciliation/
│   ├── AI Financial Anomaly Detection & Expense Reconciliation.json
│   ├── AI Financial Anomaly Detection & Expense Reconciliation.webp
│   └── workflow documentation (.md / .docx)
├── ... (remaining workflow folders)
└── LICENSE
```

## Contributing

Suggestions, bug reports, and improvements are welcome.

1. Fork the repository.
2. Create a branch for your change: `git checkout -b feature/your-change`.
3. Make and test the update.
4. Commit your changes: `git commit -m "Describe your change"`.
5. Push the branch and open a pull request.

When contributing a workflow, include its JSON file, setup instructions, required credentials, and a diagram or screenshot where useful. Remove credentials and private data before submitting.

## License

This repository is distributed under the MIT License. See [LICENSE](./LICENSE) for details.

---

Questions or suggestions? Open an issue in the repository.
