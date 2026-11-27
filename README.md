# AI Email Triage & Response Agent

## Overview

The AI Email Triage & Response Agent is an AI-powered email automation workflow built with n8n and Google Gemini.

It analyzes incoming emails, identifies their intent and priority, classifies them into relevant categories, and prepares structured results for review.

The workflow helps reduce manual email management and makes email handling more organized and efficient.

## Key Features

- Automatically processes incoming emails.
- Uses Google Gemini for AI-powered email analysis.
- Classifies emails based on their content and intent.
- Identifies email priority and category.
- Generates structured analysis and response suggestions.
- Stores processed email results in Google Sheets.
- Uses message IDs to help prevent duplicate processing.
- Supports human review before important responses are sent.

## Workflow Architecture

1. Gmail Trigger – Detects incoming emails.
2. Email Processing – Retrieves email information.
3. AI Analysis – Sends email content to Google Gemini.
4. Email Classification – Identifies category, intent, and priority.
5. Response Generation – Prepares a suggested response where applicable.
6. Duplicate Check – Uses message ID to help avoid processing the same email twice.
7. Google Sheets – Stores the structured results for tracking and review.

## Technology Stack

- n8n
- Google Gemini
- Gmail
- Google Sheets
- JSON
- AI Agents
- Workflow Automation

## Screenshots

### Workflow Overview
![Workflow Overview](screenshots/workflow-overview.png)

### Email Classification
![Email Classification](screenshots/email-classification.png)

### Google Sheets Results
![Google Sheets Results](screenshots/google-sheets-results1.png)(screenshots/google-sheets-results2.png)

## Setup Instructions
s
1. Download the `workflow.json` file.
2. Import it into your n8n instance.
3. Configure your own Gmail credentials.
4. Configure your Google Gemini API credentials.
5. Configure your Google Sheets credentials and spreadsheet.
6. Review the workflow settings and test using sample emails.
7. Activate the workflow after successful testing.

Note: Credentials and external service configurations are not included in this repository.

## Human Review & Responsible AI

AI-generated classifications and response suggestions should be reviewed by a human before important actions are taken.

The workflow is designed to assist email management, not replace human judgment.

## Author

**Tahira Yasmin**

BS Computer Science Student | AI Automation Enthusiast

GitHub: https://github.com/TahiraYasmin