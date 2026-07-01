# Meeting Booked Pipeline

Automated meeting notification pipeline built with Zapier. A new Calendly booking triggers a multi-channel notification flow — syncing the lead to HubSpot, sending a confirmation email to the lead, a WhatsApp alert and a summary email to the salesperson.

## How it works

```
Calendly (new booking)
        ↓
HubSpot (create/update contact)
        ↓
Gmail (confirmation email to the lead)
        ↓
Twilio (WhatsApp alert to the salesperson)
        ↓
Gmail (internal email to the salesperson)
```

## Tech stack

- **Zapier** — workflow orchestration
- **Calendly** — meeting booking trigger
- **HubSpot CRM** (free tier) — contact management
- **Gmail** — lead confirmation + internal notification
- **Twilio WhatsApp** — salesperson alert

## Repo structure

```
meeting-booked-pipeline/
├── zapier/
│   └── zap-meeting-booked.json   # Zapier workflow export
└── docs/
    ├── setup.md                  # Full reproduction guide
    └── demo-data.csv             # Sample booking data
```

## How to reproduce

See [docs/setup.md](docs/setup.md) for the full step-by-step guide.
