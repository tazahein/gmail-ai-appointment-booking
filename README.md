# gmail-ai-appointment-booking

**Project 7 — Zero to AI Automation Agency Bootcamp (Phase 4: n8n Mastery)**

An AI-powered appointment-booking bot built in n8n Cloud. A customer emails a booking request in plain English; the bot extracts the requested date/time, checks Google Calendar for conflicts, books the slot if it's free, and replies in-thread to confirm — or politely declines if the slot is taken.

This was the first project to introduce **Google Calendar integration** (a new node), Google Calendar OAuth, reading/creating events, and timezone-aware date handling.

---

## What it does

1. A customer emails an appointment request to a gated `+booking` plus-address (e.g. `youraddress+booking@gmail.com`).
2. A Gmail filter labels it **Booking**; the Gmail Trigger only fires on that label (so promos/spam never reach the bot).
3. An **AI Agent** (Claude Sonnet 4.6) reads the email and extracts structured fields: `startDateTime` (ISO 8601 with `+07:00` offset), `durationMinutes`, and `purpose`.
4. A **Google Calendar Availability** check looks at the requested slot.
5. An **IF** node branches on whether the slot is free:
   - **Free** → create the calendar event → reply confirming the booking.
   - **Busy** → reply that the slot is taken and ask for an alternative.

---

## Pipeline

```
Gmail Trigger (label: Booking)
        │
        ▼
   AI Agent (Claude Sonnet 4.6)
   + Structured Output Parser
   → { startDateTime, durationMinutes, purpose }
        │
        ▼
   Google Calendar — Availability
   → { available: true | false }
        │
        ▼
       IF  available is true?
      ╱                      ╲
   TRUE                     FALSE
     │                        │
     ▼                        ▼
 Google Calendar         Gmail Reply
 Create event            "Slot taken,
     │                    suggest another time"
     ▼
 Gmail Reply
 "Booked! 🎉"
```

---

## Key concepts learned

### Google Calendar integration (new this project)
- **Managed OAuth2** on n8n Cloud — one-click "Sign in with Google," no Google Cloud Console project needed. Calendar uses a *separate* credential from Gmail (different scopes).
- **Availability operation** (Resource: Calendar) — Google's FreeBusy check, returns a single clean boolean `{ "available": true | false }`. Simpler than listing events and counting.
- **Create operation** (Resource: Event) — writes the event with Summary (title), Description, Start, End.

### Date & time handling (the hard part)
- **Inject today's date into the AI prompt** with `{{ $now.toFormat('yyyy-MM-dd') }}` — without this the LLM doesn't know the current date and guesses the wrong year for relative phrases like "next Tuesday."
- **AI outputs full ISO 8601 with offset** (e.g. `2026-07-07T14:00:00+07:00`) so Google books at the right Bangkok hour.
- **End time computed in n8n** from start + duration:
  `{{ DateTime.fromISO($('AI Agent').item.json.output.startDateTime).plus({ minutes: $('AI Agent').item.json.output.durationMinutes }).toISO() }}`
- **Timezone pinning** — set the workflow timezone to Asia/Bangkok, and (recommended) explicitly set the Timezone field on the Calendar nodes so the bot is immune to whatever a calendar/computer is set to.

### Structured Output Parser
- "Generate From JSON Example" with `{ "startDateTime": "...", "durationMinutes": 30, "purpose": "..." }`.
- Every field is treated as required; date fields kept as ISO strings.

### Branching with IF
- Condition `{{ $json.available }}`, type **Boolean**, operator **is true**.
- True/false outputs route to create-and-confirm vs decline.

### Label-gating (reused from Project 6)
- `+booking` plus-addressing + a Gmail filter applying a **Booking** label.
- The Gmail Trigger filters on that label, so only real booking emails are processed.

### Threaded replies (reused from Project 6)
- Gmail **Reply** operation with Message ID `{{ $('Gmail Trigger').item.json.id }}` — auto-handles threading so confirmations land in the original email thread.
- The reply **echoes the parsed date/time back** to the customer — a safety net for ambiguous requests like "next Tuesday."

---

## Gotchas hit & solved

| Problem | Cause | Fix |
|---|---|---|
| Event landed at 1:30pm instead of 2:00pm | Google Calendar timezone was set to Yangon (+06:30), not Bangkok (+07:00) | Set calendar timezone to Bangkok; pin Timezone field on Calendar nodes for portability |
| "Model output doesn't fit required format" error | A non-appointment email (promo) reached the AI Agent; no fields to extract | Added the label-gate so only booking emails are processed |
| Fetch Test Event grabbed the wrong email | It always fetches the newest message | Re-send the test email so it's the newest, fetch once |
| "next Tuesday" ambiguous (nearest vs next-week) | Natural-language dates are inherently ambiguous | Echo the booked date back in the reply so the customer can self-correct |

---

## Tech stack
- **n8n Cloud** (ell777.app.n8n.cloud)
- **Claude Sonnet 4.6** (Anthropic Chat Model) for date/purpose extraction
- **Google Calendar** node (Availability + Create) via Managed OAuth2
- **Gmail** Trigger + Reply via OAuth2
- Timezone: **Asia/Bangkok (UTC+7)**

---

## Notes for deployment
- Customers email the `+booking` address (put it on your booking page / contact form).
- Relax the Gmail Trigger **Poll Time** from "Every Minute" (testing) to "Every Hour" or similar for production.
- For a Google Workspace domain, use a real sub-addressed mailbox or a dedicated booking inbox.

---

*Built step-by-step as part of a structured 12-month AI automation apprenticeship. Project 7 of the Phase 4 ten-project checklist.*
