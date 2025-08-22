
# Nexxpay Transaction Recorder (API starter)

This is a minimal Next.js API backend that writes transactions into a SharePoint Excel workbook via Microsoft Graph.

## Environment

Create `.env.local` with:

```
# Graph auth
GRAPH_TENANT_ID=fcd17255-3f20-4dc4-89e1-8db4e205f0fd
GRAPH_CLIENT_ID=dd611477-51ea-477c-88e0-02b726eda197
GRAPH_CLIENT_SECRET=***ROTATE_AND_PASTE_NEW_SECRET***

# SharePoint Drive + workbook path
GRAPH_DRIVE_ID=b!7hXIqce5kUGnAuLVQSbUGtAaZDnmR8NBhrhRDLlAMJRxnJlLgRQEQYlr3QfiLewz
GRAPH_ITEM_PATH=Nexxpay_SGD/01.Nexxpay_SGD_2025/01-02.Nexxpay_SGD_Transaction/01-02-08.Nexxpay_SGD_Transaction_Aug_2025.xlsx

# Security (simple API keys per role)
ADMIN_KEY=change-me-admin
S1_KEY=change-me-s1
S2_KEY=change-me-s2
S3_KEY=change-me-s3
S4_KEY=change-me-s4

# Config
TIMEZONE=Asia/Singapore
```

> **Important:** Rotate the client secret and never commit it.

## Vercel Cron (SGT midnight)
Add a Cron job to hit `/api/eod/seed-ending` daily at **16:00 UTC** (00:00 SGT).

## API
- `GET /api/banks` → active banks from `BankSetup` table
- `POST /api/transactions` → append a row into `S1..S4` ledger and place the amount under the chosen bank column
- `POST /api/eod/seed-ending` → create daily "Ending Balance" rows (one per bank per sheet)

Use header `x-api-key` with one of the role keys.
