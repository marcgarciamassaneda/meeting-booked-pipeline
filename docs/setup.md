# Setup Guide

How to reproduce the Meeting Booked Pipeline from scratch.

---

## Prerequisites

- A [Calendly](https://calendly.com) free account
- A [HubSpot](https://hubspot.com) free account
- A [Zapier](https://zapier.com) free account
- A [Twilio](https://twilio.com) account with WhatsApp Sandbox enabled
- A Gmail account

---

## Step 1: Calendly Setup

1. Create a free Calendly account at [calendly.com](https://calendly.com)
2. Create an event type called **15 Minute Call**
3. Go to **Invitee Questions** and add the following questions:

| Question | Type | Required |
|---|---|---|
| Company name | Text | Yes |
| Company size | Dropdown: `1-10`, `11-50`, `51-200`, `200+` | Yes |
| Budget range | Dropdown: `<$1k`, `$1k-5k`, `$5k-20k`, `$20k+` | Yes |

4. Generate a **Personal Access Token** at **Integrations → API & Webhooks → Personal Access Tokens**

---

## Step 2: HubSpot Setup

1. Create a free HubSpot account at [hubspot.com](https://hubspot.com)
2. Create the following custom contact properties at **Settings → Properties → Contact properties**:

| Label | Internal name | Field type |
|---|---|---|
| Company Size | `company_size` | Dropdown |
| Budget Range | `budget_range` | Dropdown |

---

## Step 3: Twilio WhatsApp Sandbox

1. Create a Twilio account at [twilio.com](https://twilio.com)
2. Go to **Messaging → Try it out → Send a WhatsApp message**
3. Follow the instructions to join the sandbox — send a WhatsApp message to the Twilio sandbox number to activate it
4. Note your **Account SID** and **Auth Token** from the Twilio dashboard

---

## Step 4: Zapier Setup

### Create the Zap

1. Go to [zapier.com](https://zapier.com) and click **Create a Zap**
2. Name it `Meeting Booked Pipeline`

### Step 1 — Trigger: Webhooks by Zapier

1. Search for **Webhooks by Zapier** → select **Catch Hook**
2. Copy the webhook URL provided by Zapier

### Register the webhook in Calendly

Run this curl command in your terminal — replace `YOUR_TOKEN` and `YOUR_ORG_URL`:

```bash
curl --request POST \
  --url https://api.calendly.com/webhook_subscriptions \
  --header 'Authorization: Bearer YOUR_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "url": "YOUR_ZAPIER_WEBHOOK_URL",
    "events": ["invitee.created"],
    "organization": "YOUR_ORG_URL",
    "scope": "organization"
  }'
```

To get your organization URL:

```bash
curl --request GET \
  --url https://api.calendly.com/users/me \
  --header 'Authorization: Bearer YOUR_TOKEN'
```

Copy the `current_organization` value from the response.

### Step 2 — Formatter by Zapier

- **Event:** Date / Time → Format
- **Input:** event start time from webhook
- **To Format:** `MMMM D, YYYY [at] h:mm A`
- **To Timezone:** your local timezone

### Step 3 — HubSpot: Create or Update Contact

Map the following fields:

| HubSpot field | Webhook value |
|---|---|
| Email | invitee.email |
| First Name | invitee.name |
| Company Name | questions.company_name |
| Company Size | questions.company_size |
| Budget Range | questions.budget_range |

### Step 4 — Gmail: Confirmation email to the lead

- **To:** invitee.email
- **Subject:** `Your meeting is confirmed`
- **Body:** personalised confirmation with name and formatted date

### Step 5 — Twilio: WhatsApp alert to the salesperson

- **From:** `whatsapp:+14155238886` (Twilio sandbox number)
- **To:** your WhatsApp number in format `whatsapp:+XXXXXXXXXXX`
- **Body:** lead name, company, budget, and meeting date

### Step 6 — Gmail: Internal summary email

- **To:** your email
- **Subject:** `New meeting booked — [invitee name]`
- **Body:** full lead details including company, budget, and message

---

## Step 5: Test

Book a test meeting using the data in `docs/demo-data.csv`. Verify:

- Contact appears in HubSpot with all fields
- Confirmation email arrives to the lead email
- WhatsApp message arrives on your phone
- Internal summary email arrives in your inbox

---

## Notes

> Zapier does not support workflow export. The `zapier/zap-meeting-booked.json` file documents the Zap structure for reference and reproduction purposes.

> Never share your Calendly Personal Access Token or Twilio credentials publicly.
