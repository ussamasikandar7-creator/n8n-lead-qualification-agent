# AI Lead Qualification Agent (n8n + Vapi)

A lead submits a form. An AI voice agent calls them, qualifies them against six criteria, and logs structured results to Google Sheets.

## Flow

```
Form → phone normalisation → validity check
  ├── invalid → log to rejects sheet
  └── valid   → Vapi outbound call → poll until call ends
                 ├── voicemail → log + flag for callback
                 └── answered  → extract structured outputs → log to Sheets
```

## Extracted fields

The agent pulls six qualification signals out of the conversation:

- **motivation** — why they're solving this now
- **urgency** — implementation timeline
- **budget** — spend range
- **service interest** — what they actually want
- **past experience** — have they done this before
- **paid intent** — willing to pay for scoping

## Stack

n8n · Vapi (GPT-4.1) · Google Sheets · Twilio

## Setup

1. Import `workflow.json` into n8n
2. Create a Vapi assistant using `vapi/assistant-prompt.md`
3. Create the six structured outputs listed in `vapi/structured-outputs.md`
4. Connect Google Sheets credentials and set your Sheet ID
5. Add a Vapi bearer-auth credential to both HTTP request nodes

## Notes

Outbound calling requires a Twilio number with international geo-permissions enabled. Vapi's free numbers are US-domestic only and will reject international calls with `Free Vapi numbers do not support international calls`.

Phone normalisation handles UK (`07…`, `+44…`) and US (`+1…`, 10-digit) formats, converting to E.164 before the call is placed.
