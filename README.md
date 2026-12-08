# Automated Lead Generation System

**Portfolio Project 01 | Workflow Automation with n8n**

## Project Overview

This project demonstrates a lead management and qualification workflow built using n8n.

The system processes business lead information, evaluates prospects using a predefined lead score, stores qualified leads in Google Sheets, and sends notifications through Telegram.

The goal is to demonstrate how automation can reduce repetitive administrative work and organize potential business leads.

## Workflow Features

- Manual workflow execution for testing
- Scheduled workflow execution
- Business lead information processing
- Conditional lead qualification
- Google Sheets integration
- Telegram notification integration

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Sheets | Lead data storage |
| Telegram Bot API | Automated notifications |

## Workflow Process

1. **Trigger:** Starts the workflow manually or through a configured schedule.
2. **Edit Fields:** Prepares the business lead information.
3. **IF Node:** Checks whether the lead score is at least 70.
4. **Qualified Lead:** Sends the lead information to Google Sheets.
5. **Telegram:** Sends a notification about the qualified lead.
6. **Unqualified Lead:** Does not proceed through the qualified-lead notification path.

## Lead Qualification Example

| Business | Lead Score | Result |
|---|---:|---|
| Demo Dental Clinic | 80 | Qualified |
| Sample Business | 60 | Unqualified |

**Qualification rule:** A score of 70 or higher is considered qualified.

## Integrations

**Google Sheets**
- Stores qualified lead records.
- Provides an organized database for tracking.

**Telegram**
- Sends automated notifications.
- Helps the user receive updates about qualified leads.

## Testing Results

| Test | Score | Expected Result | Status |
|---|---:|---|---|
| Qualified lead | 80 | Google Sheets and Telegram | Passed |
| Unqualified lead | 60 | No qualified-lead notification | Passed |

## Skills Demonstrated

- n8n workflow development
- Workflow logic and conditional routing
- Data processing
- Google Sheets integration
- Telegram bot integration
- Workflow testing and troubleshooting

## Project Limitations

This is a portfolio prototype that uses sample business information.

It does not currently perform automatic business discovery, automatic lead scoring, or automatic verification of business contact information.

The lead score is supplied as input to demonstrate conditional qualification.

## Project Status

**Status:** Working Portfolio Prototype

**Project Type:** Learning and Automation Portfolio

**Developer:** John Fritz Corales
