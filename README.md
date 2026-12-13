# Corporate Credit Card Usage Optimization

An end-to-end workflow automation project built with **n8n, Google Gemini AI, Google Drive, Google Sheets, and Google Docs** to automate corporate credit card statement processing and generate actionable spending optimization reports.

## Project Overview

Businesses receive corporate credit card statements containing transaction-level information that must be extracted, organized, analysed, and reviewed.

This project automates that process through a three-phase n8n workflow. It extracts statement information, structures individual transactions, stores the data in Google Sheets, and uses AI to generate a management-ready optimization report in Google Docs.

The workflow also implements duplicate prevention using unique statement and transaction identifiers.

## Business Objectives

- Automate corporate credit card statement extraction.
- Reduce manual data entry and repetitive reporting.
- Organize transaction-level spending data.
- Identify spending patterns and optimization opportunities.
- Improve expense visibility and financial control.
- Generate structured reports for management review.
- Prevent duplicate records when the same statement is processed again.

## Workflow Architecture

The solution consists of three interconnected phases:

![Corporate Credit Card Usage Optimization - n8n Workflow Architecture](n8n%20workflow%20export%20and%20architecture.png)

### Phase 1 — Strategic Credit Card Insight Generator

Uses Google Gemini AI to establish the strategic analysis context for corporate credit card usage.

Focus areas include:

- Spending control and cost optimization.
- Employee spending behaviour.
- Travel and accommodation expenses.
- Meals and entertainment.
- Office supplies and recurring purchases.
- Software subscriptions.
- Expense policy compliance and governance.

### Phase 2 — Credit Card Statement Extractor

Processes the credit card statement and extracts structured information.

Key activities:

- Downloads the PDF statement from Google Drive.
- Extracts text from the PDF.
- Uses an AI Agent and Structured Output Parser to identify statement details and individual transactions.
- Stores statement-level information in a Summary sheet.
- Splits individual transactions into separate records.
- Stores transaction-level information in a Transactions sheet.

**Duplicate Prevention and Idempotent Processing**

Unique identifiers are generated to support duplicate prevention:

- `statement_id` identifies a statement using company, masked card number, and statement period.
- `transaction_id` identifies an individual transaction using its statement identifier, date, merchant, and amount.

Google Sheets uses the **Append or Update Row** operation to match existing records rather than repeatedly appending duplicates.

### Phase 3 — Credit Card Optimization Report Generator

Combines strategic insights with extracted statement information to generate a structured report using Google Gemini AI.

The report includes:

- Executive Summary
- Company and Statement Overview
- Financial Summary
- Key Spending Observations
- Transaction Analysis
- Strategic Optimization Recommendations
- Expense Policy Improvements
- Implementation Priorities
- Conclusion

The generated report is created in Google Docs.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini AI | AI-powered analysis and report generation |
| Google Drive | Source PDF statement storage |
| PDF Extraction | Extracting statement text |
| Google Sheets | Structured statement and transaction data storage |
| Google Docs | Automated report generation |
| Structured Output Parser | Enforcing structured AI responses |
| JavaScript | Custom processing and data transformation in n8n |

## Sample Data

The project uses a fictional company and dummy corporate credit card statement data for demonstration purposes.

| Attribute | Sample Value |
|---|---|
| Company | Northstar Office Supplies Pvt. Ltd. |
| Statement Period | November 2026 |
| Cardholder | Aarav Mehta (Sample Employee) |
| Total Purchases | INR 48,760 |
| Number of Transactions | 12 |

No real corporate card or customer financial information is used.

## Validation and Testing

The workflow was executed end-to-end and tested by processing the same statement again.

The duplicate-prevention test confirmed that existing statement and transaction records were updated rather than duplicated.

The workflow also successfully generated and populated a Google Docs optimization report.

## Repository Contents

- `Corporate Credit Card Usage Optimization.json` — exported n8n workflow.
- `n8n workflow export and architecture.png` — workflow architecture screenshot.

## Setup and Usage

1. Import the workflow JSON into your n8n instance.
2. Configure your own Google Gemini credentials.
3. Connect your Google Drive, Google Sheets, and Google Docs accounts.
4. Select your own sample credit card statement PDF.
5. Configure the required spreadsheet and sheet mappings.
6. Select your destination folder for generated Google Docs reports.
7. Execute the workflow and review the generated outputs.

**Important:** The exported workflow is provided as a template. You must configure your own credentials and Google resource references before running it. Never upload API keys, access tokens, or private credentials to a public repository.

## Project Outcome

This project demonstrates how workflow automation and AI can be combined to transform an otherwise manual financial reporting process into a structured, repeatable workflow — from PDF statement extraction to transaction-level data management and management-ready reporting.
