# AI-Powered Attendance & Warning System

## Overview
An automated HR system that processes biometric 
attendance data, detects late arrivals, and sends 
AI-personalized warning emails.

## Tools Used
- **n8n** — Workflow automation
- **Google Sheets** — Database storage
- **Google Calendar** — Meeting scheduling
- **Claude AI** — Personalized email generation
- **Gmail** — Warning email delivery
- **Airtable** — Lead management

## How It Works
1. Excel attendance file is uploaded via Webhook
2. System processes punch records per employee
3. Late arrivals (after 11 AM) are flagged
4. Warning emails are sent based on strike count
5. 3rd strike automatically books a 5 PM meeting

## Warning System
| Strike | Action |
|--------|--------|
| 1st | Friendly reminder email |
| 2nd | Firm warning email |
| 3rd | Serious warning + Calendar meeting booked |

## Files
- `workflow.json` — n8n workflow (import directly)
- `documentation.pdf` — Architecture & edge cases
- `airtable_screenshot.png` — Airtable grouped view

## Setup Instructions
1. Import `workflow.json` into n8n
2. Connect your Google account credentials
3. Add your Claude AI API key
4. Send POST request to webhook with Excel file

## Submitted By
Nisha Kumari
nishakumari15may@gmail.com
