# ServiceBook Help Center

End-user documentation for the ServiceBook Management System (SBMS): a verified
local-services marketplace. Built with [Zensical](https://zensical.com).

## What is covered

| Section | Audience | Pages |
|---|---|---|
| Home | Everyone | Welcome, quick start |
| Client Guide | Clients | Account, discovery, reviews + AI summary, booking, bookings, check-in, messages/support, account settings |
| Provider Guide | Providers | Joining, dashboard, profile, services, bookings, check-in, work posts, messages/support, settings |
| Help & Support | Everyone | FAQ, contact |
| አማርኛ | Amharic readers | Mirrored home, client, provider and help pages |

## Product facts reflected here

- Four roles: `client`, `provider`, `support_agent`, `administrator`.
- Clients request bookings, then check in and out with provider-generated codes.
- Providers publish services with `fixed`, `hourly`, `per_item` or `quote` pricing.
- Provider profiles show every published client review and a cached AI summary
  generated from those reviews (Cloudflare Workers AI).
- Booking chat and support tickets are separate; staff-only notes never appear in
  booking chat.
- Work posts backed by a completed booking require recorded client consent.
- Safety: SOS inside an active booking shares location with the safety team.
- **No in-app payments.** Client and provider settle directly. Invoicing,
  receipts, platform fees, commissions and payouts are out of scope.
- No Supabase. The app talks to the SBMS API only.

## Structure

```
guide-docs/
├── zensical.toml              # Site configuration and navigation
├── docs/
│   ├── index.md               # Welcome
│   ├── quickstart.md          # Create an account, book, check in
│   ├── client/                # Client handbook
│   ├── provider/              # Provider handbook
│   ├── help/                  # FAQ and contact
│   ├── am/                    # Amharic mirror
│   └── images/, logo/         # Brand assets
└── .github/workflows/docs.yml # GitHub Pages deployment
```

## Run locally

```bash
pip install zensical
zensical serve
```

Preview at `http://127.0.0.1:8000`. Build the static site with:

```bash
zensical build
```

GitHub Actions deploys the generated `site/` directory to GitHub Pages when
changes are pushed to `master` or `main`.

## Writing rules

- Describe what the current app does, not a roadmap.
- Never promise payments, refunds or delivery — they are out of scope.
- Use **client** and **provider**, not customer/seller/pharmacy.
- Keep English and Amharic pages in sync when behaviour changes.
- Do not hardcode real phone numbers, emails or credentials; support contact is
  handled inside the app.

## License

Proprietary — ServiceBook, Alyah Software © 2026
