# Exhibition Meeting Booking System

A complete, production-deployed meeting scheduling system built for a trade exhibition — clients book meetings with company staff, and everything else happens automatically: calendar events, confirmation emails, cancellations, and admin slot management.

**Stack:** n8n (workflow automation) · Google Sheets (data store) · Microsoft Outlook (calendar + email) · Vanilla JS frontend (Vercel)

---

## What it does (the business problem)

During a 5-day exhibition, visitors want to book meetings with specific staff members. Doing this manually means double-bookings, missed emails, and a person managing a spreadsheet all day.

This system automates the entire lifecycle:

| Feature | How |
|---|---|
| 🗓️ Live availability | Real-time free slots per employee, per day, per duration (30/60 min) |
| ✅ Instant booking | Validates → checks conflicts → creates Outlook calendar event → emails both sides |
| ❌ Self-service cancellation | Secure token link in the confirmation email — no human needed |
| 🔒 Admin slot blocking | Organizer can block slots (lunch, breaks) with conflict detection |
| 📧 Notifications | Every action emails the right people automatically |

---

## Architecture

```mermaid
graph TB
    subgraph Frontend["🌐 Frontend (Vercel)"]
        BookingPage["index.html<br/>Client booking page"]
        AdminPage["admin.html<br/>Organizer panel"]
    end

    subgraph n8n["⚙️ n8n — All-in-One Workflow (52 nodes)"]
        W1["Webhook: available-slots"]
        W2["Webhook: book-meeting"]
        W3["Webhook: block-slot"]
        W4["Webhook: cancel"]
    end

    subgraph Services["External services"]
        Sheets[("Google Sheets<br/>bookings · employees · blocked slots")]
        Outlook["Microsoft Outlook<br/>calendar + email"]
    end

    BookingPage --> W1 & W2
    AdminPage --> W1 & W3
    W1 & W2 & W3 & W4 <--> Sheets
    W2 & W4 --> Outlook
```

---

## The booking flow in detail

```mermaid
graph LR
    A["📥 Booking request"] --> B["Validate fields"]
    B -->|invalid| B1["❌ Error response"]
    B -->|valid| C["Read: employee, bookings,<br/>blocked slots (parallel)"]
    C --> D{"Slot still free?"}
    D -->|no| D1["❌ 'Slot taken' response"]
    D -->|yes| E["📅 Create Outlook event"]
    E --> F["Add attendees<br/>(MS Graph API)"]
    F --> G["💾 Save to Google Sheets<br/>+ cancel token"]
    G --> H["✉️ Confirmation to client"]
    H --> I["✉️ Notification to employee"]
    I --> J["✅ Success response"]
```

**Race-condition handling:** availability is re-checked at booking time (not just at page load), so two people can't grab the same slot.

## Self-service cancellation flow

```mermaid
graph LR
    A["📧 Client clicks cancel link<br/>(secure token in email)"] --> B["Confirmation page"]
    B --> C["Validate token"]
    C -->|invalid| C1["❌ Rejected"]
    C -->|valid| D["Find booking"]
    D --> E["Update status in Sheets"]
    E --> F["🗑️ Delete Outlook event"]
    F --> G["✉️ Notify client + employee"]
```

---

## Repository contents

```
├── frontend/
│   ├── index.html          ← client booking page (calendar UI, slot picker)
│   └── admin.html          ← organizer panel (view bookings, block slots)
├── n8n-workflows/
│   ├── 00-all-in-one-COMPLETE.json   ← ⭐ the full system, one import
│   ├── 01-get-available-slots.json   ← individual modules
│   ├── 02-book-meeting.json
│   ├── 03-cancel-booking.json
│   └── 04-organizer-block-slot.json
├── google-sheets-templates/          ← CSV templates for the 3 sheets
└── SETUP-GUIDE.md                    ← step-by-step deployment guide
```

## Try it yourself

1. Import `n8n-workflows/00-all-in-one-COMPLETE.json` into any n8n instance
2. Create a Google Sheet with the 3 tabs from `google-sheets-templates/`
3. Connect Google Sheets + Microsoft Outlook credentials in n8n
4. Replace the placeholders (`YOUR_GOOGLE_SHEET_ID`, `YOUR_ADMIN_KEY`, `YOUR_N8N_INSTANCE`)
5. Activate the workflow — all 5 webhook endpoints go live at once
6. Deploy `frontend/` to any static host (Vercel config included)

## Engineering highlights

- **Single-workflow design** — 4 API endpoints + 5 webhooks in one importable unit, no path conflicts
- **Conflict detection everywhere** — bookings check blocked slots, blocks check existing bookings
- **Token-based cancel links** — no login needed, but not guessable
- **Graceful error responses** — every failure path returns a proper JSON error to the frontend
- **CORS configured** per webhook for cross-origin frontend calls

---

*Built as a real production system for a company exhibition — sanitized for portfolio use (credentials, sheet IDs, and staff details replaced with placeholders).*
