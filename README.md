# AI Appointment Booking Bot — Gmail + Google Calendar (n8n)

Customers request an appointment by email in plain language ("can I come in tomorrow at 2pm?"). Claude extracts the date, time, and purpose; the workflow checks real Google Calendar availability, books the slot if it's free, and replies in the same email thread with either a confirmation or a polite request for an alternative time.

Built with [n8n](https://n8n.io), Claude (Anthropic), and Google Calendar.

![Workflow canvas](docs/workflow-screenshot.png)

## The problem this solves

Scheduling by email usually takes 3–6 back-and-forth messages: "when are you free?", "does Tuesday work?", "sorry, that's taken." This bot collapses the whole exchange into one round trip — and it never double-books, because it checks the live calendar before confirming.

## How it works

```
Gmail Trigger (label-gated, polls every minute)
        │
        ▼
   AI Agent ──── Anthropic Chat Model (Claude)
        │   └─── Structured Output Parser
        │        { startDateTime, durationMinutes, purpose }
        ▼
Google Calendar · Get availability  →  { available: true / false }
        │
        ▼
   IF available?
     ├─ true ──▶ Create calendar event ──▶ Gmail Reply: confirmation ✅
     └─ false ─▶ Gmail Reply: slot taken, please suggest another time
```

## Design decisions

- **Timezone is handled explicitly, twice.** The AI prompt injects today's date via `$now` and instructs Claude to output ISO 8601 datetimes with the `+07:00` offset (Asia/Bangkok). Relative phrases like "tomorrow" or "next Tuesday" are resolved against the injected date — not the model's guess. This is the single most common failure point in DIY booking bots.
- **Availability is checked before booking, not after.** The Calendar "Get availability" operation returns a clean `{available: boolean}`, which gates the IF branch. The event is only created on the true path, so double-booking is structurally impossible.
- **Replies thread correctly.** Both outcomes use Gmail's *Reply* operation against the original message ID — the customer sees one continuous conversation, not a new email from a robot.
- **Label-gated trigger.** The Gmail Trigger only fires on a specific label, so the bot processes genuine booking requests instead of the whole inbox. Route mail into the label with a Gmail filter (e.g. plus-addressing like `you+booking@gmail.com`).
- **End time is computed, not extracted.** `start + durationMinutes` via Luxon's `DateTime.plus()`, with a 30-minute default when the customer doesn't specify — one less field for the AI to get wrong.

## Setup

**You'll need:** an n8n instance, a Gmail account (OAuth2), a Google Calendar (OAuth2), and an Anthropic API key.

1. Import `gmail-ai-appointment-booking.json` into n8n.
2. Attach your own credentials: Gmail OAuth2, Google Calendar OAuth2, Anthropic.
3. Replace `YOUR_CALENDAR_EMAIL@gmail.com` in both Calendar nodes with your calendar (or re-pick it from the dropdown).
4. Create a Gmail label for booking requests and a filter that applies it, then replace `YOUR_GMAIL_LABEL_ID` in the trigger (or re-pick the label from the dropdown).
5. Check that your Google Calendar's own timezone setting matches the offset in the AI prompt — if you're not in UTC+7, update both.
6. Activate and send a test email: "Hi, can I book a consultation tomorrow at 2pm?"

## Example confirmation reply

> Your appointment is confirmed! 🎉
> 📅 Friday, 3 July 2026 · 🕐 2:00 PM (Bangkok time) · 📋 Consultation
> If you need to reschedule, just reply to this email.

---

*A Telegram version of this bot lives at [telegram-ai-appointment-booking](https://github.com/tazahein/telegram-ai-appointment-booking) — same booking engine, chat interface instead of email. More projects at [github.com/tazahein](https://github.com/tazahein).*
