# Finance Advisor Signature Generator — Vercel Setup

## Files

- `index.html` — your existing signature generator
- `package.json` — Vercel/Node dependency configuration
- `api/upload-headshot.js` — secure server-side HubSpot upload endpoint

## Vercel Environment Variables

Add these in Vercel Project Settings → Environment Variables:

- `HUBSPOT_PRIVATE_APP_TOKEN` = your HubSpot private app/service token
- `HUBSPOT_FOLDER_ID` = optional HubSpot Files folder ID

Do NOT put the HubSpot token inside `index.html` or commit it to GitHub.

## GitHub structure

finance-advisor-signature-generator/
├── index.html
├── package.json
└── api/
    └── upload-headshot.js

After deployment, the existing generator calls:

POST /api/upload-headshot

The API uploads the selected image to HubSpot and returns the public HubSpot URL to the generator.
