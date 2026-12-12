# Lead Recovery Automation — Voice Callback, Qualification & Booking

## Problem
Service businesses miss inbound leads when nobody calls back fast. Leads from web forms sit unanswered, qualification is manual, and booked appointments get no confirmation, reminder, or no-show follow-up.

## Solution
An n8n workflow that calls each new lead back with a voice agent (60-second trigger target), qualifies the call with AI, books qualified leads into a calendar, and runs confirmation, reminder, and no-show follow-up — with a human in the loop for anything unsure. Nothing unsure is ever auto-booked.

## Tools
n8n, Retell AI (swappable for Vapi.ai), Google Gemini, Cal.com, HubSpot, Gmail, Google Sheets, webhooks.

## How it works
Webhook lead intake (Meta/Google lead forms) → normalize lead → trigger voice call via Retell and answer the webhook immediately → wait, then fetch the call outcome and transcript → Gemini qualifies the lead in one AI call (category + 0–100 score) → qualified (score ≥ 70) leads get the first free Cal.com slot in the next 7 days booked automatically → confirmation email, HubSpot contact upsert, and Sheets logging → 24-hour reminder → no-show check with reschedule follow-up and staff alert. Unqualified or failed bookings go to a human review queue in Google Sheets.

The voice agent script discloses it is an AI assistant at the start of every call (EU AI Act, Article 50) and never invents prices, times, or promises.

## Setup
Import `workflow.json` into n8n and replace every `PASTE_YOUR_...` placeholder: Retell API key + agent ID + outbound phone number, Cal.com API key + event type ID, Google Sheet ID (tabs: Review Queue, Appointments, Outcomes), staff email, and company name. Connect Gmail, HubSpot, Google Sheets, and Gemini credentials inside n8n — this file contains zero credentials. Replace the pinned sample lead's phone with your own number before the first test run, then point your lead form at the webhook.

## Test status
Built and validated (37 nodes, JSON parses, connections checked) — but **not live-tested**: no live call has been made from this workflow, and there is no proven Dutch voice demo. A Dutch version would need a Dutch voice (e.g. ElevenLabs via Retell/Vapi) built and tested as a first step; the Gemini qualifier can already read Dutch transcripts. No client results claimed.

## Contact
Faizan Ahsan — Full Stack Developer, AI Automation and Web Developer
- Portfolio: https://faizanahsan.is-a.dev/
- LinkedIn: https://www.linkedin.com/in/faizan-ahsan-461680359/
- Email: ahsanfaizan170@gmail.com
