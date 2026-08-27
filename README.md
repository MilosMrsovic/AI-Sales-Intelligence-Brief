# AI Sales Intelligence Brief

An automation that analyzes booking form data before a sales call starts, scores the lead, flags buying signals and red flags, and generates a PDF brief the closer reads before they pick up the phone.

## The Problem

A prospect books a call and fills out a form. The closer usually walks into that call blind, reading through the raw form answers a minute before dialing, if they read them at all. There is no scoring, no pattern recognition across leads, and no structured prep. Every call starts from zero.

## What This Does

The moment someone books a call, the system pulls their form answers (service needed, project scope, budget, urgency, notes) and runs them through an AI agent that acts like an experienced sales analyst reviewing the lead before the call.

The AI produces:

Lead score from 0 to 100, with a breakdown of how that score was reached across buying intent, value potential, urgency, budget fit, and how clear or vague the submission was.

Opportunity level and recommended service based on what the prospect actually described needing.

Buying signals it picked up on, and red flags worth watching for on the call.

Questions for the closer to ask, based on gaps or inconsistencies in what was submitted.

A recommended sales approach for that specific lead.

All of this gets compiled into a branded PDF, generated automatically, and delivered before the call happens.

## Architecture

```
Booking Form
     ↓
GoHighLevel
     ↓
Webhook
     ↓
n8n
     ↓
AI Sales Analysis
     ↓
Structured JSON
     ↓
HTML Generation
     ↓
PDFShift
     ↓
Sales Brief PDF
     ↓
GoHighLevel
     ↓
Pipeline + Tag + Notification
```

## How It Works

Someone books a call and fills out the form (service, scope, budget, urgency, notes, contact info).

GoHighLevel fires a webhook the moment the booking is created.

n8n receives the payload and passes the form data to an AI agent with a structured system prompt built specifically for pre-call lead analysis.

The AI returns a structured JSON output: lead score, opportunity level, summary, signals, red flags, questions for the closer, and recommended sales approach.

A Code node takes that structured output and builds a clean, branded HTML document.

The HTML gets converted into a PDF automatically.

The result is sent back to GoHighLevel, which updates the contact's custom fields, creates or updates the opportunity, moves it to a "Ready for Sales Call" pipeline stage, tags it, and fires an internal notification so the closer knows a brief is waiting.

By the time the call starts, the closer already has a concise sales brief telling them who this person is, how promising the lead is, and how to approach the conversation.

## Why It Doesn't Generate a Quote

The system intentionally does not generate a customer facing quote at this stage. Booking form data can be incomplete or inaccurate, and a request that looks small on paper can turn out to be a much bigger opportunity once you actually talk to the person. Instead, the AI identifies likely service fit and high value signals while clearly flagging what needs to be verified on the call.

A customer facing proposal or quote can be generated later, once the real scope has been confirmed on the call, not before.

## Example Output

```
Lead Score: 87/100
Opportunity: High
Recommended Service: Premium
Data Quality: Medium

Signals:
- Multiple services requested
- Strong buying intent
- Short timeline

Red Flags:
- Selected service may not match described project scope

Closer Focus:
- Confirm full project scope
- Clarify budget expectations
- Explore additional service needs
```

## Why This Matters

Sales reps lose deals in the first two minutes of a call just by asking questions they should already know the answers to. This closes that gap. Instead of a rep scrambling to understand the lead while talking to them, they walk in already knowing the lead score, the likely fit, and what to focus on.

It also standardizes how leads get evaluated. Two different reps looking at the same submission would score it differently based on gut feeling. The AI applies the same criteria every time, which makes lead quality something you can actually track and compare over time.

## Tech Stack

n8n for the workflow and orchestration

GPT (via n8n's AI Agent node) for the lead analysis and scoring

GoHighLevel for the booking form, CRM, pipeline, and webhook triggers

HTML and CSS for the brief template

PDF generation via PDFShift's HTML to PDF API
