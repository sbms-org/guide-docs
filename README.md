# ServiceBook Help Center

End-user documentation for the ServiceBook Management System (SBMS): a verified
local-services marketplace. Built with [Mintlify](https://mintlify.com).

## What is covered

| Section | Audience | Pages |
|---|---|---|
| Home | Everyone | Welcome, quick start |
| Client Guide | Clients | Account, discovery, booking, bookings, check-in, reviews/issues/safety, account settings |
| Provider Guide | Providers | Joining, dashboard, profile, services, bookings, check-in, work posts, settings |
| Help & Support | Everyone | FAQ, contact |
| አማርኛ | Amharic readers | Mirrored home, client, provider and help pages |

## Product facts reflected here

- Four roles: `client`, `provider`, `support_agent`, `administrator`.
- Clients request bookings, then check in and out with provider-generated codes.
- Providers publish services with `fixed`, `hourly`, `per_item` or `quote` pricing.
- Work posts backed by a completed booking require recorded client consent.
- Safety: SOS inside an active booking shares location with the safety team.
- **No in-app payments.** Client and provider settle directly. Invoicing,
  receipts, platform fees, commissions and payouts are out of scope.
- No Supabase. The app talks to the SBMS API only.

## Structure

```
guide-docs/
├── index.mdx                  # Welcome
├── quickstart.mdx             # Create an account, book, check in
├── client/                    # Client handbook
├── provider/                  # Provider handbook
├── help/                      # FAQ and contact
├── am/                        # Amharic mirror
├── docs.json                  # Mintlify navigation
└── images/, logo/             # Brand assets
```

## Run locally

```bash
npm i -g mint
mint dev
```

Preview at `http://localhost:3000`. Validate links before publishing:

```bash
mint broken-links
```

## Writing rules

- Describe what the current app does, not a roadmap.
- Never promise payments, refunds or delivery — they are out of scope.
- Use **client** and **provider**, not customer/seller/pharmacy.
- Keep English and Amharic pages in sync when behaviour changes.
- Do not hardcode real phone numbers, emails or credentials; support contact is
  handled inside the app.

## License

Proprietary — ServiceBook, Alyah Software © 2026
