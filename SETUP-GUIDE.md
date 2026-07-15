# Exhibition Meeting Booking System - Setup Guide

## Overview

This system allows clients to book private meetings with your sales team during the Arrow Pipes & Fittings Exhibition 2026 (April 13-17).

### Features
- ✅ Online booking with real-time slot availability
- ✅ 30-minute and 1-hour meeting slots
- ✅ Employee-specific availability (different dates per person)
- ✅ Pre-blocked times for events
- ✅ Email confirmations to clients and employees
- ✅ Outlook calendar integration
- ✅ Cancellation by attendee only
- ✅ Organizer can block open slots

---

## Exhibition Schedule

| Date | Day | Time | Available Staff |
|------|-----|------|-----------------|
| April 13 | Sunday | 10 AM - 6 PM | Alice, Carol, Henry, Frank, Bob, David, Emma, Grace |
| April 14 | Monday | 10 AM - 6 PM | Alice, Carol, Henry, Frank, Bob, David, Emma, Grace |
| April 15 | Tuesday | 10 AM - 6 PM | Alice, Carol, Henry, Frank, Bob, David, Emma, Grace |
| April 16 | Wednesday | 10 AM - 6 PM | Alice, Carol, Henry, Frank, Bob, David, Emma, Grace |
| April 17 | Thursday | 10 AM - 2 PM | Bob, David, Emma, Grace |

### Pre-blocked Events
- **April 15, 3-6 PM**: All 8 staff members unavailable (event)
- **April 14, 4-6 PM**: Alice and Carol busy (event)

---

## Step 1: Create Google Sheets Database

### 1.1 Create a new Google Sheet

Name it: `Exhibition_Meeting_Bookings_2026`

### 1.2 Create Tab 1: `Employees`

| employee_id | name | email | available_dates |
|-------------|------|-------|-----------------|
| EMP001 | Alice | employee3@example.com | 13,14,15,16 |
| EMP002 | Bob | employee7@example.com | 13,14,15,16,17 |
| EMP003 | Carol | employee1@example.com | 13,14,15,16 |
| EMP004 | David | employee8@example.com | 13,14,15,16,17 |
| EMP005 | Emma | employee6@example.com | 13,14,15,16,17 |
| EMP006 | Frank | employee5@example.com | 13,14,15,16 |
| EMP007 | Grace | employee4@example.com | 13,14,15,16,17 |
| EMP008 | Henry | employee2@example.com | 13,14,15,16 |

**Note**: Update email addresses with actual employee emails!

### 1.3 Create Tab 2: `BlockedSlots`

| block_id | employee_id | date | start_time | end_time | reason |
|----------|-------------|------|------------|----------|--------|
| BLK001 | ALL | 15 | 15:00 | 18:00 | Event - All Staff Meeting |
| BLK002 | EMP001 | 14 | 16:00 | 18:00 | Event - Alice Busy |
| BLK003 | EMP003 | 14 | 16:00 | 18:00 | Event - Carol Busy |

**Note**: 
- Use `ALL` for employee_id to block all employees
- Date is just the day number (13, 14, 15, 16, or 17)
- Time format: 24-hour (e.g., 15:00 for 3 PM)

### 1.4 Create Tab 3: `Bookings`

Headers (first row):
```
booking_id | employee_id | employee_name | date | start_time | end_time | duration | client_name | client_email | booked_at | status | cancel_token
```

Leave this sheet empty - it will be populated automatically.

### 1.5 Copy the Google Sheet ID

The Sheet ID is in the URL:
```
https://docs.google.com/spreadsheets/d/SHEET_ID_HERE/edit
```

---

## Step 2: Set Up n8n Credentials

### 2.1 Google Sheets Credential

1. Go to n8n → **Credentials**
2. Click **Add Credential** → **Google Sheets OAuth2**
3. Follow the OAuth setup process
4. Name it: `Google Sheets - Exhibition`

### 2.2 Microsoft Outlook Credential (for Calendar)

1. Go to n8n → **Credentials**
2. Click **Add Credential** → **Microsoft Outlook OAuth2**
3. Follow the OAuth setup process
4. Name it: `Outlook - Exhibition`

### 2.3 SMTP Credential (for Emails)

1. Go to n8n → **Credentials**
2. Click **Add Credential** → **SMTP**
3. Configure with your email server details:
   - Host: (your SMTP host)
   - Port: 587 (or 465 for SSL)
   - User: (your email)
   - Password: (your email password or app password)

---

## Step 3: Import n8n Workflows

### 3.1 Import Workflow 1: Get Available Slots

1. In n8n, go to **Workflows** → **Import from File**
2. Select `01-get-available-slots.json`
3. **Update these values**:
   - All Google Sheets nodes: Replace `YOUR_GOOGLE_SHEET_ID` with your actual Sheet ID
   - All Google Sheets nodes: Select your Google Sheets credential

### 3.2 Import Workflow 2: Book Meeting

1. Import `02-book-meeting.json`
2. **Update these values**:
   - All Google Sheets nodes: Replace `YOUR_GOOGLE_SHEET_ID`
   - All Google Sheets nodes: Select your Google Sheets credential
   - Microsoft Outlook node: Select your Outlook credential
   - Email nodes: Select your SMTP credential
   - Email nodes: Update `fromEmail` to your actual email

### 3.3 Import Workflow 3: Cancel Booking

1. Import `03-cancel-booking.json`
2. **Update these values**:
   - All Google Sheets nodes: Replace `YOUR_GOOGLE_SHEET_ID`
   - All Google Sheets nodes: Select your Google Sheets credential
   - Email nodes: Select your SMTP credential
   - Update the booking page URL in the cancel response HTML

### 3.4 Import Workflow 4: Organizer Block Slot

1. Import `04-organizer-block-slot.json`
2. **Update these values**:
   - All Google Sheets nodes: Replace `YOUR_GOOGLE_SHEET_ID`
   - All Google Sheets nodes: Select your Google Sheets credential
   - **IMPORTANT**: Change the admin key in the code node! (default: `YOUR_ADMIN_KEY`)

---

## Step 4: Activate Workflows

1. Open each workflow
2. Click the **toggle** in the top-right to activate
3. Note the webhook URLs that appear

Your webhook URLs will look like:
```
https://your-n8n-instance.com/webhook/exhibition/available-slots
https://your-n8n-instance.com/webhook/exhibition/book-meeting
https://your-n8n-instance.com/webhook/exhibition/cancel
https://your-n8n-instance.com/webhook/exhibition/block-slot
```

---

## Step 5: Set Up Frontend

### 5.1 Update the Booking Page

1. Open `frontend/booking-page.html`
2. Find this line near the top of the `<script>` section:
   ```javascript
   const API_BASE_URL = 'YOUR_N8N_WEBHOOK_BASE_URL';
   ```
3. Replace with your n8n webhook base URL:
   ```javascript
   const API_BASE_URL = 'https://your-n8n-instance.com/webhook';
   ```

### 5.2 Host the Booking Page

Options:
- **Simple**: Upload to your web server
- **GitHub Pages**: Free hosting
- **Netlify/Vercel**: Free hosting with custom domain
- **Your company website**: Add as a new page

---

## Step 6: Test the System

### 6.1 Test Get Available Slots

```bash
curl "https://your-n8n-instance.com/webhook/exhibition/available-slots"
```

Should return JSON with available slots.

### 6.2 Test Booking

```bash
curl -X POST "https://your-n8n-instance.com/webhook/exhibition/book-meeting" \
  -H "Content-Type: application/json" \
  -d '{
    "employee_id": "EMP001",
    "date": "2026-04-13",
    "start_time": "10:00",
    "duration": 30,
    "client_name": "Test Client",
    "client_email": "test@example.com"
  }'
```

### 6.3 Test Block Slot (Admin)

```bash
curl -X POST "https://your-n8n-instance.com/webhook/exhibition/block-slot" \
  -H "Content-Type: application/json" \
  -d '{
    "admin_key": "YOUR_ADMIN_KEY",
    "employee_id": "EMP001",
    "date": "13",
    "start_time": "14:00",
    "end_time": "15:00",
    "reason": "Internal Meeting"
  }'
```

---

## API Reference

### GET /exhibition/available-slots

Query parameters (all optional):
- `date`: Filter by date (e.g., `2026-04-13`)
- `employee_id`: Filter by employee (e.g., `EMP001`)
- `duration`: Filter by duration (`30` or `60`)

### POST /exhibition/book-meeting

Body:
```json
{
  "employee_id": "EMP001",
  "date": "2026-04-13",
  "start_time": "10:00",
  "duration": 30,
  "client_name": "John Doe",
  "client_email": "john@example.com"
}
```

### GET /exhibition/cancel?token=CANCEL_TOKEN

Cancels a booking using the token sent in the confirmation email.

### POST /exhibition/block-slot

Body:
```json
{
  "admin_key": "YOUR_ADMIN_KEY",
  "employee_id": "EMP001",
  "date": "13",
  "start_time": "14:00",
  "end_time": "15:00",
  "reason": "Meeting blocked"
}
```

---

## Troubleshooting

### Slots not showing
1. Check if Google Sheets has data
2. Verify Google Sheets credential is connected
3. Check workflow execution logs

### Emails not sending
1. Verify SMTP credentials
2. Check spam folder
3. Review n8n execution logs for errors

### Calendar events not created
1. Verify Outlook credential is connected
2. Check if employee email is correct
3. Review workflow execution logs

---

## Maintenance

### Adding more blocked times
Add rows to the `BlockedSlots` sheet with:
- `block_id`: Unique ID (e.g., BLK004)
- `employee_id`: Employee ID or `ALL`
- `date`: Day number (13-17)
- `start_time`: Start time in 24h format
- `end_time`: End time in 24h format
- `reason`: Description

### Viewing all bookings
Open Google Sheets → `Bookings` tab

### Cancelling a booking manually
1. Find the booking in the `Bookings` tab
2. Change `status` to `cancelled`

---

## Support

For issues with:
- **n8n workflows**: Check n8n documentation
- **Google Sheets**: Ensure correct permissions
- **Email sending**: Verify SMTP settings
- **Outlook calendar**: Check Microsoft OAuth setup
