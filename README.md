# 🚀 Enterprise n8n AI Automations & Workflows Suite

[![n8n Supported](https://img.shields.io/badge/n8n-v1.0%2B-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/) 
[![AI Powered](https://img.shields.io/badge/AI-OpenRouter%20%7C%20OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openrouter.ai/) 
[![Workflows Count](https://img.shields.io/badge/Workflows-28%20Production%20Ready-blue?style=for-the-badge)](https://github.com/Manthanraut13/n8n-Workflows) 
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

> **A comprehensive collection of 28 production-grade, AI-agent powered n8n workflows.** Automating mission-critical enterprise functions across Sales, Marketing, HR, Legal, Finance, Operations, IT, and Executive Intelligence.

## 📌 Overview

This repository hosts **28 fully structured enterprise n8n workflow automations**. Each automation directory contains:
- ⚙️ **Production-Ready JSON Workflow**: Ready to import directly into n8n.
- 🖼️ **Visual Architecture Diagram / Screenshot**: Visual representation of the node topology.
- 📄 **Comprehensive Documentation**: Complete setup guides, node descriptions, credentials requirements, and payload schemas (available in `.md` and `.docx` formats).

## 📑 Table of Contents

- [✨ Key Features & Architecture](#-key-features--architecture)
- [📂 Workflow Catalog (28 Automations)](#-workflow-catalog-28-automations)
  - [🎯 Sales & Lead Generation](#-sales--lead-generation)
  - [📢 Marketing, PR & Social Media](#-marketing-pr--social-media)
  - [💼 HR, Talent & Career Intelligence](#-hr-talent--career-intelligence)
  - [⚖️ Legal, Finance & Procurement](#-legal-finance--procurement)
  - [⚙️ Operations, IT & Product Management](#-operations-it--product-management)
  - [🧠 Executive Intelligence & Research](#-executive-intelligence--research)
- [📊 Integration Matrix](#-integration-matrix)
- [🚀 How to Import & Set Up Workflows](#-how-to-import--set-up-workflows)
- [🔑 Required Environment & Credentials](#-required-environment--credentials)
- [📁 Repository Structure](#-repository-structure)
- [🤝 Contributing](#-contributing)

## ✨ Key Features & Architecture

| Feature | Description |
| :--- | :--- |
| **🤖 AI Agent Integration** | Native integration with OpenRouter, OpenAI, LLM Agent nodes, and Structured Output Parsers for reasoning and decision-making. |
| **🔄 Multi-Channel Triggers** | Supports Webhooks, Scheduled Crons, Gmail Triggers, Google Sheets Triggers, and Drive Monitors. |
| **💬 Multi-Platform Notifications** | Seamless dispatching to Slack, Telegram, Gmail, Notion, and Airtable. |
| **📊 Enterprise Resiliency** | Features input validation, error handling, batch processing, and conditional routing logic. |
| **📚 Dual Documentation** | Provided with lightweight Markdown (`.md`) guides and formal Microsoft Word (`.docx`) briefs. |

## 📂 Workflow Catalog (28 Automations)

### 🎯 Sales & Lead Generation

#### 🔹 AI Lead Qualification System
Evaluates incoming sales leads based on Ideal Customer Profile (ICP) criteria, enriches company details, calculates lead qualification scores, and routes high-intent prospects directly to sales representatives.

- ⚡ **Trigger**: `Webhook / Scheduled` | 🧩 **Nodes**: `14` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`, `Slack`
- 📥 **JSON Workflow**: [AI Lead Qualification System.json](./AI%20Lead%20Qualification%20System/AI%20Lead%20Qualification%20System.json)
- 📚 **Documentation**: [`n8n-lead-qualification-docs.md`](./AI%20Lead%20Qualification%20System/n8n-lead-qualification-docs.md) • [`AI_Lead_Qualification_System_Documentation.docx`](./AI%20Lead%20Qualification%20System/AI_Lead_Qualification_System_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Lead Qualification System Diagram](./AI%20Lead%20Qualification%20System/AI%20Lead%20Qualification%20System.png)

</details>

---

#### 🔹 AI Proposal Generator
Automates client proposal creation by converting intake form responses or project briefs into customized, professional business proposals, scope of work documents, and cost estimates.

- ⚡ **Trigger**: `Webhook` | 🧩 **Nodes**: `15` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Telegram`
- 📥 **JSON Workflow**: [AI Proposal Generator.json](./AI%20Proposal%20Generator/AI%20Proposal%20Generator.json)
- 📚 **Documentation**: [`AI-Proposal-Generator-workflow-documentation.md`](./AI%20Proposal%20Generator/AI-Proposal-Generator-workflow-documentation.md) • [`AI_Proposal_Generator_Documentation.docx`](./AI%20Proposal%20Generator/AI_Proposal_Generator_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Proposal Generator Diagram](./AI%20Proposal%20Generator/AI%20Proposal%20Generator.png)

</details>

---

#### 🔹 AI Sales Call Analyzer (Text-based)
Parses sales call transcripts to evaluate talk-to-listen ratios, identify objection handling moments, grade pitch effectiveness, and deliver actionable coaching reports.

- ⚡ **Trigger**: `Webhook / Scheduled` | 🧩 **Nodes**: `37` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`, `Telegram`
- 📥 **JSON Workflow**: [AI Sales Call Analyzer (Text-based).json](./AI%20Sales%20Call%20Analyzer%20%28Text-based%29/AI%20Sales%20Call%20Analyzer%20%28Text-based%29.json)
- 📚 **Documentation**: [`ai-sales-call-analyzer-workflow-documentation.md`](./AI%20Sales%20Call%20Analyzer%20%28Text-based%29/ai-sales-call-analyzer-workflow-documentation.md) • [`AI_Sales_Call_Analyzer_Documentation.docx`](./AI%20Sales%20Call%20Analyzer%20%28Text-based%29/AI_Sales_Call_Analyzer_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Sales Call Analyzer (Text-based) Diagram](./AI%20Sales%20Call%20Analyzer%20%28Text-based%29/AI%20Sales%20Call%20Analyzer%20%28Text-based%29.png)

</details>

---

#### 🔹 AI Webinar & Virtual Event Lifecycle Automation
Manages end-to-end virtual event operations: pre-event registration follow-ups, live attendee tracking, post-event survey synthesis, and targeted lead nurturing sequences.

- ⚡ **Trigger**: `Webhook` | 🧩 **Nodes**: `31` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`, `Slack`
- 📥 **JSON Workflow**: [AI Webinar & Virtual Event Lifecycle Automation.json](./AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation/AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation.json)
- 📚 **Documentation**: [`ai-webinar-lifecycle-workflow-documentation.md`](./AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation/ai-webinar-lifecycle-workflow-documentation.md) • [`AI_Webinar_n8n_Complete_Guide.docx`](./AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation/AI_Webinar_n8n_Complete_Guide.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Webinar & Virtual Event Lifecycle Automation Diagram](./AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation/AI%20Webinar%20%26%20Virtual%20Event%20Lifecycle%20Automation.png)

</details>

---

### 📢 Marketing, PR & Social Media

#### 🔹 AI Content Repurposing Engine
Transforms long-form content, articles, or transcripts into multi-platform marketing assets: Twitter/X threads, LinkedIn posts, newsletter summaries, and short video scripts.

- ⚡ **Trigger**: `Webhook / Manual` | 🧩 **Nodes**: `14` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Airtable`
- 📥 **JSON Workflow**: [AI Content Repurposing Engine.json](./AI%20Content%20Repurposing%20Engine/AI%20Content%20Repurposing%20Engine.json)
- 📚 **Documentation**: [`AI-Content-Repurposing-Engine-workflow-documentation.md`](./AI%20Content%20Repurposing%20Engine/AI-Content-Repurposing-Engine-workflow-documentation.md) • [`AI_Content_Repurposing_Engine_Documentation.docx`](./AI%20Content%20Repurposing%20Engine/AI_Content_Repurposing_Engine_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Content Repurposing Engine Diagram](./AI%20Content%20Repurposing%20Engine/AI%20Content%20Repurposing%20Engine.png)

</details>

---

#### 🔹 AI LinkedIn Post Generator
Converts topic ideas, news URLs, or rough notes into formatted, high-converting LinkedIn posts complete with engaging hooks, structured key takeaways, and call-to-actions.

- ⚡ **Trigger**: `Schedule / Webhook` | 🧩 **Nodes**: `12` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `LinkedIn`
- 📥 **JSON Workflow**: [AI LinkedIn Post Generator.json](./AI%20LinkedIn%20Post%20Generator/AI%20LinkedIn%20Post%20Generator.json)
- 📚 **Documentation**: [`AI LinkedIn Post Generator documentation.md`](./AI%20LinkedIn%20Post%20Generator/AI%20LinkedIn%20Post%20Generator%20documentation.md) • [`AI_LinkedIn_Post_Generator_Documentation.docx`](./AI%20LinkedIn%20Post%20Generator/AI_LinkedIn_Post_Generator_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI LinkedIn Post Generator Diagram](./AI%20LinkedIn%20Post%20Generator/AI%20LinkedIn%20Post%20Generator.png)

</details>

---

#### 🔹 AI Reels Script Generator
Generates short-form video scripts (Instagram Reels, TikTok, YouTube Shorts) complete with scene-by-scene visual cues, spoken script, on-screen text overlays, and audio suggestions.

- ⚡ **Trigger**: `Event / Gmail Trigger` | 🧩 **Nodes**: `13` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`
- 📥 **JSON Workflow**: [AI Reels Script Generator.json](./AI%20Reels%20Script%20Generator/AI%20Reels%20Script%20Generator.json)
- 📚 **Documentation**: [`n8n-workflow-documentation.md`](./AI%20Reels%20Script%20Generator/n8n-workflow-documentation.md) • [`AI_Reels_Script_Generator_Documentation.docx`](./AI%20Reels%20Script%20Generator/AI_Reels_Script_Generator_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Reels Script Generator Diagram](./AI%20Reels%20Script%20Generator/AI%20Reels%20Script%20Generator.png)

</details>

---

#### 🔹 AI Website Copy Auditor & Conversion Advisor
Scrapes website landing pages, evaluates messaging against conversion rate optimization (CRO) heuristics, and delivers targeted suggestions for improving headlines and CTA conversion.

- ⚡ **Trigger**: `Webhook` | 🧩 **Nodes**: `9` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `HTTP Request`
- 📥 **JSON Workflow**: [AI Website Copy Auditor & Conversion Advisor.json](./AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor/AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor.json)
- 📚 **Documentation**: [`AI-Website-Copy-Auditor-Conversion-Advisor-workflow-documentation.md`](./AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor/AI-Website-Copy-Auditor-Conversion-Advisor-workflow-documentation.md) • [`AI_Website_Copy_Auditor_Conversion_Advisor_Documentation.docx`](./AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor/AI_Website_Copy_Auditor_Conversion_Advisor_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Website Copy Auditor & Conversion Advisor Diagram](./AI%20Website%20Copy%20Auditor%20%26%20Conversion%20Advisor/AI.png)

</details>

---

#### 🔹 AI press release and journalist outreach automation
Converts company news updates into AP-style press releases, identifies target media contacts, and drafts personalized pitch emails for PR media outreach.

- ⚡ **Trigger**: `Google Sheets Trigger` | 🧩 **Nodes**: `22` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`
- 📥 **JSON Workflow**: [AI press release and journalist outreach automation.json](./AI%20press%20release%20and%20journalist%20outreach%20automation/AI%20press%20release%20and%20journalist%20outreach%20automation.json)
- 📚 **Documentation**: [`ai-press-release-outreach-workflow-documentation.md`](./AI%20press%20release%20and%20journalist%20outreach%20automation/ai-press-release-outreach-workflow-documentation.md) • [`AI_Press_Release_Workflow_Documentation.docx`](./AI%20press%20release%20and%20journalist%20outreach%20automation/AI_Press_Release_Workflow_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI press release and journalist outreach automation Diagram](./AI%20press%20release%20and%20journalist%20outreach%20automation/AI%20press%20release%20and%20journalist%20outreach%20automation.webp)

</details>

---

#### 🔹 Competitor Monitoring & Insights Bot
Monitors competitor websites, product announcements, and industry news, extracting strategic insights and dispatching automated competitive intelligence digests.

- ⚡ **Trigger**: `Schedule` | 🧩 **Nodes**: `16` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`, `HTTP Scraping`
- 📥 **JSON Workflow**: [Competitor Monitoring & Insights Bot.json](./Competitor%20Monitoring%20%26%20Insights%20Bot/Competitor%20Monitoring%20%26%20Insights%20Bot.json)
- 📚 **Documentation**: [`competitor-monitoring-insights-bot-workflow-documentation.md`](./Competitor%20Monitoring%20%26%20Insights%20Bot/competitor-monitoring-insights-bot-workflow-documentation.md) • [`Competitor_Monitoring_Insights_Bot_Documentation.docx`](./Competitor%20Monitoring%20%26%20Insights%20Bot/Competitor_Monitoring_Insights_Bot_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![Competitor Monitoring & Insights Bot Diagram](./Competitor%20Monitoring%20%26%20Insights%20Bot/Competitor%20Monitoring%20%26%20Insights%20Bot.png)

</details>

---

### 💼 HR, Talent & Career Intelligence

#### 🔹 Personal Career Intelligence & Skill Gap Agent
Scrapes target job postings using Apify, analyzes market skill demand against current career profiles, and outputs tailored skill-upgrading action plans.

- ⚡ **Trigger**: `Schedule` | 🧩 **Nodes**: `13` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Apify`, `Airtable`, `Telegram`, `Gmail`
- 📥 **JSON Workflow**: [Personal Career Intelligence & Skill Gap Agent.json](./Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent/Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent.json)
- 📚 **Documentation**: [`personal-career-intelligence-skill-gap-agent-documentation.md`](./Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent/personal-career-intelligence-skill-gap-agent-documentation.md) • [`Career_Intelligence_Agent_Documentation.docx`](./Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent/Career_Intelligence_Agent_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![Personal Career Intelligence & Skill Gap Agent Diagram](./Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent/Personal%20Career%20Intelligence%20%26%20Skill%20Gap%20Agent.webp)

</details>

---

#### 🔹 Smart Resume Screener Workflow
Automatically parses resume attachments (PDF/DOCX) from job applicants, evaluates candidate qualifications against job specs, and populates ranked candidate logs.

- ⚡ **Trigger**: `Gmail Trigger` | 🧩 **Nodes**: `20` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Gmail`, `Google Sheets`, `Telegram`
- 📥 **JSON Workflow**: [Smart Resume Screener Workflow.json](./Smart%20Resume%20Screener%20Workflow/Smart%20Resume%20Screener%20Workflow.json)
- 📚 **Documentation**: [`Smart_Resume_Screener_Workflow_Documentation.docx`](./Smart%20Resume%20Screener%20Workflow/Smart_Resume_Screener_Workflow_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![Smart Resume Screener Workflow Diagram](./Smart%20Resume%20Screener%20Workflow/Smart%20Resume%20Screener%20Workflow%20picture.png)

</details>

---

#### 🔹 AI SOP Generator
Takes unstructured process descriptions, raw notes, or transcriptions and converts them into standardized, step-by-step Standard Operating Procedures (SOPs).

- ⚡ **Trigger**: `Webhook` | 🧩 **Nodes**: `11` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Telegram`
- 📥 **JSON Workflow**: [AI SOP Generator.json](./AI%20SOP%20Generator/AI%20SOP%20Generator.json)
- 📚 **Documentation**: [`ai-sop-generator-workflow-documentation.md`](./AI%20SOP%20Generator/ai-sop-generator-workflow-documentation.md) • [`AI_SOP_Generator_Documentation.docx`](./AI%20SOP%20Generator/AI_SOP_Generator_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI SOP Generator Diagram](./AI%20SOP%20Generator/AI%20SOP%20Generator.png)

</details>

---

### ⚖️ Legal, Finance & Procurement

#### 🔹 AI Contract Review & Legal Risk Flagging
Reviews legal contracts (NDAs, MSAs, SLAs), identifies high-risk clauses, highlights non-standard terms, and generates executive risk mitigation summaries.

- ⚡ **Trigger**: `Webhook / File Upload` | 🧩 **Nodes**: `16` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Drive`, `Slack`, `Email`
- 📥 **JSON Workflow**: [AI Contract Review & Legal Risk Flagging.json](./AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging/AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging.json)
- 📚 **Documentation**: [`ai-contract-review-workflow-documentation.md`](./AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging/ai-contract-review-workflow-documentation.md) • [`AI_Contract_Review_Legal_Risk_Flagging_Documentation.docx`](./AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging/AI_Contract_Review_Legal_Risk_Flagging_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Contract Review & Legal Risk Flagging Diagram](./AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging/AI%20Contract%20Review%20%26%20Legal%20Risk%20Flagging.png)

</details>

---

#### 🔹 AI Financial Anomaly Detection & Expense Reconciliation
Analyzes expense logs and bank transaction streams for unusual spending patterns, duplicate line-items, and policy violations, creating audit reports for finance teams.

- ⚡ **Trigger**: `Schedule` | 🧩 **Nodes**: `15` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`, `Slack`
- 📥 **JSON Workflow**: [AI Financial Anomaly Detection & Expense Reconciliation.json](./AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation/AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation.json)
- 📚 **Documentation**: [`ai-financial-anomaly-detection-workflow-documentation.md`](./AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation/ai-financial-anomaly-detection-workflow-documentation.md) • [`AI_Financial_Anomaly_Detection_Workflow_Documentation.docx`](./AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation/AI_Financial_Anomaly_Detection_Workflow_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Financial Anomaly Detection & Expense Reconciliation Diagram](./AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation/AI%20Financial%20Anomaly%20Detection%20%26%20Expense%20Reconciliation.webp)

</details>

---

#### 🔹 AI Tax Document Collector & Accountant Briefing Generator
Scans email attachments and cloud storage for tax invoices/receipts, categorizes document types, calculates spend totals, and compiles accountant briefing packets.

- ⚡ **Trigger**: `Schedule / Drive Monitor` | 🧩 **Nodes**: `28` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Drive`, `Gmail`, `Google Sheets`
- 📥 **JSON Workflow**: [AI Tax Document Collector & Accountant Briefing Generator.json](./AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator/AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator.json)
- 📚 **Documentation**: [`ai-tax-document-collector-workflow-documentation.md`](./AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator/ai-tax-document-collector-workflow-documentation.md) • [`AI_Tax_Workflow_Documentation.docx`](./AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator/AI_Tax_Workflow_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Tax Document Collector & Accountant Briefing Generator Diagram](./AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator/AI%20Tax%20Document%20Collector%20%26%20Accountant%20Briefing%20Generator.webp)

</details>

---

#### 🔹 AI Vendor Evaluation & RFP Response Scoring Engine
Ingests vendor RFP submissions, parses feature/pricing matrices, scores proposals against target technical requirements, and ranks vendor suitability.

- ⚡ **Trigger**: `Gmail / RFP Monitor` | 🧩 **Nodes**: `14` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`, `Slack`
- 📥 **JSON Workflow**: [AI Vendor Evaluation & RFP Response Scoring Engine.json](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine.json)
- 📚 **Documentation**: [`N8N_RFP_Workflow_Complete_Documentation.md`](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/N8N_RFP_Workflow_Complete_Documentation.md) • [`RFP_Workflow_Documentation.md`](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/RFP_Workflow_Documentation.md) • [`RPF workflow documentation.pdf`](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/RPF%20workflow%20documentation.pdf)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Vendor Evaluation & RFP Response Scoring Engine Diagram](./AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine/AI%20Vendor%20Evaluation%20%26%20RFP%20Response%20Scoring%20Engine.webp)

</details>

---

### ⚙️ Operations, IT & Product Management

#### 🔹 AI Churn Prediction & Customer Retention Engine
Analyzes customer usage metrics, support ticket volume, and account activity to calculate churn risk scores, triggering automated retention playbooks and alert notifications.

- ⚡ **Trigger**: `Schedule / Webhook` | 🧩 **Nodes**: `25` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Slack`, `Gmail`
- 📥 **JSON Workflow**: [AI Churn Prediction & Customer Retention Engine.json](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine.json)
- 📚 **Documentation**: [`ai-churn-prediction-workflow-documentation.md`](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/ai-churn-prediction-workflow-documentation.md) • [`AI_Churn_Prediction_Customer_Retention_Engine_Documentation.docx`](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/AI_Churn_Prediction_Customer_Retention_Engine_Documentation.docx) • [`AI_Churn_Prediction_Workflow_Documentation.docx`](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/AI_Churn_Prediction_Workflow_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Churn Prediction & Customer Retention Engine Diagram](./AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine/AI%20Churn%20Prediction%20%26%20Customer%20Retention%20Engine.webp)

</details>

---

#### 🔹 AI Feedback Synthesis & Roadmap Prioritiser
Aggregates user feedback from multiple channels, performs sentiment analysis, clusters feature requests by impact, and updates feature roadmap priority matrices.

- ⚡ **Trigger**: `Schedule / Webhook` | 🧩 **Nodes**: `18` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Airtable`, `Slack`
- 📥 **JSON Workflow**: [AI Feedback Synthesis & Roadmap Prioritiser.json](./AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser/AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser.json)
- 📚 **Documentation**: [`AI-Feedback-Synthesis-Roadmap-Prioritiser-workflow-documentation.md`](./AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser/AI-Feedback-Synthesis-Roadmap-Prioritiser-workflow-documentation.md) • [`AI_Feedback_Workflow_Complete_Documentation.docx`](./AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser/AI_Feedback_Workflow_Complete_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Feedback Synthesis & Roadmap Prioritiser Diagram](./AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser/AI%20Feedback%20Synthesis%20%26%20Roadmap%20Prioritiser.webp)

</details>

---

#### 🔹 AI Inventory Demand Forecasting & Auto-Reorder System
Monitors stock levels, calculates sales velocity, forecasts inventory depletion dates, and automatically generates purchase orders or low-stock alerts.

- ⚡ **Trigger**: `Schedule` | 🧩 **Nodes**: `16` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`, `Slack`
- 📥 **JSON Workflow**: [AI Inventory Demand Forecasting & Auto-Reorder System.json](./AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System/AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System.json)
- 📚 **Documentation**: [`ai-inventory-demand-forecasting-workflow-documentation.md`](./AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System/ai-inventory-demand-forecasting-workflow-documentation.md) • [`AI_Inventory_Demand_Forecasting_Auto-Reorder_System_Documentation.docx`](./AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System/AI_Inventory_Demand_Forecasting_Auto-Reorder_System_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Inventory Demand Forecasting & Auto-Reorder System Diagram](./AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System/AI%20Inventory%20Demand%20Forecasting%20%26%20Auto-Reorder%20System..png)

</details>

---

#### 🔹 AI IT Incident Triage & Auto-Escalation System
Triages IT support tickets and system error logs, assesses incident severity (P1-P4), identifies root cause patterns, and escalates critical alerts to on-call responders.

- ⚡ **Trigger**: `Webhook / Alert Trigger` | 🧩 **Nodes**: `19` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Slack`, `Email`, `Jira`
- 📥 **JSON Workflow**: [AI IT Incident Triage & Auto-Escalation System.json](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System.json)
- 📚 **Documentation**: [`AI_Bug_Triage_n8n_Workflow.md`](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI_Bug_Triage_n8n_Workflow.md) • [`AI_IT_Incident_Triage_System_Documentation.docx`](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI_IT_Incident_Triage_System_Documentation.docx) • [`AI_IT_Incident_Triage_System_Documentation_new.docx`](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI_IT_Incident_Triage_System_Documentation_new.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI IT Incident Triage & Auto-Escalation System Diagram](./AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System/AI%20IT%20Incident%20Triage%20%26%20Auto-Escalation%20System.webp)

</details>

---

#### 🔹 AI Product Review Aggregation & Auto-Response Engine
Collects customer product reviews, performs sentiment and topic classification, and generates polite, brand-aligned auto-responses for customer service teams.

- ⚡ **Trigger**: `Schedule` | 🧩 **Nodes**: `18` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Slack`
- 📥 **JSON Workflow**: [AI Product Review Aggregation & Auto-Response Engine.json](./AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine/AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine.json)
- 📚 **Documentation**: [`ai-contract-review-workflow-documentation.md`](./AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine/ai-contract-review-workflow-documentation.md) • [`AI_Product_Review_Engine_Documentation.docx`](./AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine/AI_Product_Review_Engine_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Product Review Aggregation & Auto-Response Engine Diagram](./AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine/AI%20Product%20Review%20Aggregation%20%26%20Auto-Response%20Engine.png)

</details>

---

#### 🔹 AI Task Prioritization Engine
Evaluates task backlogs based on urgency, effort, and strategic alignment using Eisenhower matrix logic, delivering prioritized daily task digests via Telegram/Slack.

- ⚡ **Trigger**: `Schedule` | 🧩 **Nodes**: `12` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Telegram`
- 📥 **JSON Workflow**: [AI Task Prioritization Engine.json](./AI%20Task%20Prioritization%20Engine/AI%20Task%20Prioritization%20Engine.json)
- 📚 **Documentation**: [`AI_Task_Prioritization_Engine_DOCUMENTATION.md`](./AI%20Task%20Prioritization%20Engine/AI_Task_Prioritization_Engine_DOCUMENTATION.md) • [`AI_Task_Prioritization_Engine_Documentation.docx`](./AI%20Task%20Prioritization%20Engine/AI_Task_Prioritization_Engine_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Task Prioritization Engine Diagram](./AI%20Task%20Prioritization%20Engine/AI%20Task%20Prioritization%20Engine.png)

</details>

---

### 🧠 Executive Intelligence & Research

#### 🔹 AI Email Summarizer & Auto-Responder
Scans inbox emails, categorizes message priority, synthesizes concise executive summaries, and drafts intelligent context-aware reply drafts for rapid review.

- ⚡ **Trigger**: `Gmail / Polling` | 🧩 **Nodes**: `14` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Gmail`, `Slack`
- 📥 **JSON Workflow**: [AI Email Summarizer & Auto-Responder.json](./AI%20Email%20Summarizer%20%26%20Auto-Responder/AI%20Email%20Summarizer%20%26%20Auto-Responder.json)
- 📚 **Documentation**: [`email_workflow_docs.md`](./AI%20Email%20Summarizer%20%26%20Auto-Responder/email_workflow_docs.md)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Email Summarizer & Auto-Responder Diagram](./AI%20Email%20Summarizer%20%26%20Auto-Responder/AI%20Email%20Summarizer%20%26%20Auto-Responder.png)

</details>

---

#### 🔹 AI Market Research & Insight Synthesizer
Conducts market and competitive research by querying web APIs and news feeds, compiling strategic market intelligence reports with SWOT analysis and trends.

- ⚡ **Trigger**: `Webhook / Schedule` | 🧩 **Nodes**: `15` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `HTTP Request`
- 📥 **JSON Workflow**: [AI Market Research & Insight Synthesizer.json](./AI%20Market%20Research%20%26%20Insight%20Synthesizer/AI%20Market%20Research%20%26%20Insight%20Synthesizer.json)
- 📚 **Documentation**: [`AI-Market-Research-Insight-Synthesizer-Workflow-Documentation.md`](./AI%20Market%20Research%20%26%20Insight%20Synthesizer/AI-Market-Research-Insight-Synthesizer-Workflow-Documentation.md) • [`AI_Market_Research_Insight_Synthesizer_Documentation.docx`](./AI%20Market%20Research%20%26%20Insight%20Synthesizer/AI_Market_Research_Insight_Synthesizer_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Market Research & Insight Synthesizer Diagram](./AI%20Market%20Research%20%26%20Insight%20Synthesizer/AI%20Market%20Research%20%26%20Insight%20Synthesizer.png)

</details>

---

#### 🔹 AI Meeting Intelligence
Processes video/audio meeting transcripts, extracts key decision logs, assigns action items with deadlines, and posts summarized meeting minutes to Notion and Slack.

- ⚡ **Trigger**: `Webhook` | 🧩 **Nodes**: `11` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Notion`, `Slack`
- 📥 **JSON Workflow**: [AI Meeting Intelligence.json](./AI%20Meeting%20Intelligence/AI%20Meeting%20Intelligence.json)
- 📚 **Documentation**: [`ai-meeting-intelligence-workflow-documentation.md`](./AI%20Meeting%20Intelligence/ai-meeting-intelligence-workflow-documentation.md) • [`AI_Meeting_Intelligence_Documentation (1).docx`](./AI%20Meeting%20Intelligence/AI_Meeting_Intelligence_Documentation%20%281%29.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![AI Meeting Intelligence Diagram](./AI%20Meeting%20Intelligence/AI%20Meeting%20Intelligence.png)

</details>

---

#### 🔹 AI_Business_Health_Monitor
Monitors core KPI streams (revenue, churn, sales pipeline, support load), calculates week-over-week deltas, and dispatches comprehensive executive health reports.

- ⚡ **Trigger**: `Schedule` | 🧩 **Nodes**: `13` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`, `Telegram`
- 📥 **JSON Workflow**: [AI_Business_Health_Monitor.json](./AI_Business_Health_Monitor/AI_Business_Health_Monitor.json)
- 📚 **Documentation**: [`AI_Business_Health_Monitor_Documentation.docx`](./AI_Business_Health_Monitor/AI_Business_Health_Monitor_Documentation.docx)

---

#### 🔹 Multi-Agent AI Research Assistant
Orchestrates an autonomous multi-agent hierarchy (Planner, Researcher, Synthesis Agent) to conduct multi-step deep research and generate comprehensive structured reports.

- ⚡ **Trigger**: `Webhook` | 🧩 **Nodes**: `13` | 🔗 **Integrations**: `OpenRouter/OpenAI`, `Google Sheets`, `Gmail`
- 📥 **JSON Workflow**: [Multi-Agent AI Research Assistant.json](./Multi-Agent%20AI%20Research%20Assistant/Multi-Agent%20AI%20Research%20Assistant.json)
- 📚 **Documentation**: [`ARCHITECTURE_REFERENCE.md`](./Multi-Agent%20AI%20Research%20Assistant/ARCHITECTURE_REFERENCE.md) • [`QUICK_START_GUIDE.md`](./Multi-Agent%20AI%20Research%20Assistant/QUICK_START_GUIDE.md) • [`README.md`](./Multi-Agent%20AI%20Research%20Assistant/README.md) • [`WORKFLOW_DOCUMENTATION.md`](./Multi-Agent%20AI%20Research%20Assistant/WORKFLOW_DOCUMENTATION.md) • [`Multi-Agent_AI_Research_Assistant_Documentation.docx`](./Multi-Agent%20AI%20Research%20Assistant/Multi-Agent_AI_Research_Assistant_Documentation.docx)

<details>
<summary>📸 <b>Click to View Workflow Screenshot / Topology Diagram</b></summary>

![Multi-Agent AI Research Assistant Diagram](./Multi-Agent%20AI%20Research%20Assistant/Multi-Agent%20AI%20Research%20Assistant.png)

</details>

---

## 📊 Integration Matrix

The table below illustrates which third-party services and models are utilized across each workflow:

| Workflow Name | AI / LLM | Gmail | Google Sheets / Drive | Slack | Telegram | Notion / Airtable | Apify / Scraping |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `AI Churn Prediction & Customer Retention Engine` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `AI Content Repurposing Engine` | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ |
| `AI Contract Review & Legal Risk Flagging` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `AI Email Summarizer & Auto-Responder` | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `AI Feedback Synthesis & Roadmap Prioritiser` | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ |
| `AI Financial Anomaly Detection & Expense Reconciliation` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `AI IT Incident Triage & Auto-Escalation System` | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `AI Inventory Demand Forecasting & Auto-Reorder System` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `AI Lead Qualification System` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `AI LinkedIn Post Generator` | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `AI Market Research & Insight Synthesizer` | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ |
| `AI Meeting Intelligence` | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ |
| `AI Product Review Aggregation & Auto-Response Engine` | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `AI Proposal Generator` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `AI Reels Script Generator` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `AI SOP Generator` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `AI Sales Call Analyzer (Text-based)` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `AI Task Prioritization Engine` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `AI Tax Document Collector & Accountant Briefing Generator` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `AI Vendor Evaluation & RFP Response Scoring Engine` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `AI Webinar & Virtual Event Lifecycle Automation` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `AI Website Copy Auditor & Conversion Advisor` | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ |
| `AI press release and journalist outreach automation` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `AI_Business_Health_Monitor` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `Competitor Monitoring & Insights Bot` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| `Multi-Agent AI Research Assistant` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `Personal Career Intelligence & Skill Gap Agent` | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| `Smart Resume Screener Workflow` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |

## 🚀 How to Import & Set Up Workflows

### Prerequisites
1. **n8n Instance**: An active n8n instance (n8n Cloud or self-hosted v1.0+).
2. **API Keys**: OpenRouter or OpenAI API key for AI agent processing.
3. **Connected Credentials**: Google Workspace (OAuth2 / Service Account), Slack Bot Token, Telegram Bot Token, Airtable/Notion credentials as required by target workflow.

### Import Steps
1. **Choose a Workflow**: Navigate to any workflow folder in this repository.
2. **Download JSON**: Open the corresponding `.json` file and click **Raw** to copy the raw JSON content (or download the file).
3. **Open n8n**: In your n8n dashboard, click **Workflows** -> **Add Workflow**.
4. **Import**: Click the `...` menu in the top right -> select **Import from File** (or **Import from URL**) and paste/select the workflow JSON.
5. **Configure Credentials**: Double click nodes marked with warnings (e.g. `OpenRouter Chat Model`, `Google Sheets`, `Gmail`) and attach your configured credentials.
6. **Activate Workflow**: Toggle the workflow switch from **Inactive** to **Active**.

## 🔑 Required Environment & Credentials

| Service / Provider | Credential Type | Description |
| :--- | :--- | :--- |
| **OpenRouter / OpenAI** | Header Auth / API Key | Provides model access (`openrouter/anthropic/claude-3-5-sonnet`, `gpt-4o-mini`, etc.) for LLM Agent nodes. |
| **Google Workspace** | OAuth2 / Service Account | Access for Google Sheets logging, Google Drive file extraction, and Google Docs generation. |
| **Gmail** | OAuth2 | Sending and receiving automated emails, processing resume attachments, and PR outreach. |
| **Slack** | Bot User OAuth Token | Pushing real-time notifications to team channels (e.g., `#incidents`, `#leads`, `#alerts`). |
| **Telegram** | Bot Token | Instant alerts and execution summaries sent to Telegram chats/groups. |
| **Apify** | API Token | Web scraping engine for career intelligence and competitor tracking. |

## 📁 Repository Structure

```text
n8n-Workflows/
├── README.md                                             # Main Repository Documentation
├── AI Churn Prediction & Customer Retention Engine/
│   ├── AI Churn Prediction & Customer Retention Engine.json
│   ├── AI Churn Prediction & Customer Retention Engine.png (or .webp)
│   └── workflow-documentation.md / .docx
├── AI Content Repurposing Engine/
│   ├── AI Content Repurposing Engine.json
│   ├── AI Content Repurposing Engine.png (or .webp)
│   └── workflow-documentation.md / .docx
├── AI Contract Review & Legal Risk Flagging/
│   ├── AI Contract Review & Legal Risk Flagging.json
│   ├── AI Contract Review & Legal Risk Flagging.png (or .webp)
│   └── workflow-documentation.md / .docx
├── AI Email Summarizer & Auto-Responder/
│   ├── AI Email Summarizer & Auto-Responder.json
│   ├── AI Email Summarizer & Auto-Responder.png (or .webp)
│   └── workflow-documentation.md / .docx
├── AI Feedback Synthesis & Roadmap Prioritiser/
│   ├── AI Feedback Synthesis & Roadmap Prioritiser.json
│   ├── AI Feedback Synthesis & Roadmap Prioritiser.png (or .webp)
│   └── workflow-documentation.md / .docx
├── AI Financial Anomaly Detection & Expense Reconciliation/
│   ├── AI Financial Anomaly Detection & Expense Reconciliation.json
│   ├── AI Financial Anomaly Detection & Expense Reconciliation.png (or .webp)
│   └── workflow-documentation.md / .docx
├── ... (22 additional workflow directories)
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/AmazingWorkflow`).
3. Commit your changes (`git commit -m 'Add new AI Lead Enrichment Workflow'`).
4. Push to the branch (`git push origin feature/AmazingWorkflow`).
5. Open a Pull Request.

---
<p align="center">Made with ❤️ for the n8n & AI Automation Community.</p>