# AI Sales Intelligence Brief

Built by [Heaq Digital](https://heaqdigital.com), an automation studio for US service businesses. Full write-up: GoHighLevel automation https://heaqdigital.com/gohighlevel-automation

An automation that analyzes booking form data before a sales call starts, scores the lead, flags buying signals and red flags, and generates a concise PDF brief the closer reads before they pick up the phone.

![Sales Brief Architecture](sales_brief_architecture.png)

## The Problem

A prospect books a call and fills out a form. The closer usually walks into that call blind, reading through the raw form answers a minute before dialing, if they read them at all.

There is no scoring, no pattern recognition across leads, and no structured preparation.

Every call starts from zero.

## What This Does

The moment someone books a call, the system pulls their form answers — service needed, project scope, budget, urgency, notes, and contact information — and runs them through an AI agent that acts like an experienced sales analyst reviewing the lead before the call.

The AI produces:

- **Lead score from 0 to 100**, with a breakdown based on buying intent, value potential, urgency, budget signal, scope clarity, and information quality.
- **Opportunity level and recommended service** based on what the prospect actually described needing.
- **Buying signals and red flags** worth paying attention to during the call.
- **Questions for the closer** based on gaps, assumptions, or inconsistencies in the submission.
- **A recommended sales approach** for that specific lead.

All of this gets compiled into a branded PDF, generated automatically, and delivered before the call happens.

## Architecture

```text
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

Someone books a call and fills out the form with their service, project scope, budget, urgency, notes, and contact information.

GoHighLevel fires a webhook the moment the booking is created.

n8n receives the payload and passes the form data to an AI agent with a structured system prompt built specifically for pre-call lead analysis.

The AI returns a structured JSON output containing the lead score, opportunity level, summary, signals, red flags, questions for the closer, recommended sales approach, data quality, and assumptions.

A Code node takes that structured output and builds a clean, branded HTML document.

The HTML is converted into a PDF automatically using PDFShift.

The result is then sent back to GoHighLevel, where the system updates the contact, creates or updates the opportunity, moves it to a **"Ready for Sales Call"** pipeline stage, applies a tag, and sends an internal notification so the closer knows the brief is ready.

By the time the call starts, the closer already has a concise sales brief telling them who the prospect is, how promising the opportunity appears to be, what needs to be verified, and how to approach the conversation.

## Why It Doesn't Generate a Quote

The system intentionally does not generate a customer-facing quote at this stage.

Booking form data can be incomplete or inaccurate, and a request that looks small on paper can turn out to be a much larger opportunity once the actual scope is discussed.

Instead, the AI identifies likely service fit and high-value signals while clearly flagging assumptions and information that need to be verified during the sales call.

A customer-facing proposal or quote can be generated later, once the real scope has been confirmed on the call, not before.

## Generated Sales Brief

The final output is a branded PDF designed to be reviewed by the closer before the sales call.

![Generated Sales Brief](screenshots/06-sales-brief.png)

The brief includes:

- Lead score and opportunity level
- Project and service analysis
- Buying signals
- Red flags
- Questions for the closer
- Recommended sales approach
- Data quality assessment
- AI assumptions that should be verified

## Workflow

### GoHighLevel

The booking form and CRM trigger the process when a new call is booked.

![GoHighLevel Workflow](screenshots/02-ghl-workflow-1.png)

### n8n

n8n orchestrates the entire process from webhook intake through AI analysis, structured output, document generation, PDF creation, and CRM updates.

![n8n Workflow](screenshots/03-n8n-workflow.png)

### AI Sales Analysis

The AI agent evaluates the booking data using a structured sales-analysis prompt.

![AI Agent](screenshots/04-ai-agent.png)

### Structured Output

The AI returns structured data that can be reliably consumed by the rest of the automation.

See the complete example in [`examples/sample-output.json`](examples/sample-output.json).

## GoHighLevel CRM

After the analysis is completed, the lead is updated inside GoHighLevel and prepared for the sales team.

![GoHighLevel Opportunity](screenshots/07-ghl-opportunity.png)

The automation can:

- Update AI-related contact fields
- Create or update the sales opportunity
- Move the opportunity to **Ready for Sales Call**
- Apply a sales brief tag
- Trigger an internal notification

## Example Output

```json
{
  "leadScore": 87,
  "opportunityLevel": "High",
  "recommendedService": "Premium",
  "potentialValue": "$5,000-$10,000",
  "dataQuality": "Medium"
}
```

For the complete structured example, see [`examples/sample-output.json`](examples/sample-output.json).

## Why This Matters

Sales reps can lose valuable time at the beginning of a call simply trying to understand information the prospect has already provided.

This automation closes that gap.

Instead of a rep scrambling to understand the lead while talking to them, they walk into the conversation already knowing:

- How strong the opportunity appears to be
- What service may be the best fit
- What buying signals were identified
- What risks or inconsistencies exist
- What questions should be asked
- What the AI believes should be verified

It also standardizes how leads are evaluated.

Two different reps looking at the same submission might interpret it differently based on gut feeling. The AI applies the same evaluation framework every time, making lead quality easier to track, compare, and improve over time.

## Tech Stack

- **n8n** — workflow orchestration and automation
- **GPT** — AI lead analysis and scoring via n8n's AI Agent node
- **GoHighLevel** — booking form, CRM, pipeline, tags, and webhook triggers
- **HTML & CSS** — branded sales brief generation
- **PDFShift** — HTML-to-PDF conversion
