# PraxxisAI OS (Demo-Safe)

A governed, multi-agent OS focused on one business outcome: generate and recover revenue while clinicians see patients.

## Quickstart
```bash
npm i
npm run dev
```

Open http://localhost:3000

### Configure
Copy `.env.example` to `.env.local` and set connector secrets when moving to production. Default `PRAXXIS_MODE=demo` keeps all operations synthetic with **no PHI/PCI**.

## What’s Included
- Dashboard with live KPIs & ROI estimator
- Modules view describing Money Agents
- HITL Approvals queue
- Export KPIs (CSV) for QBRs
- Demo actions simulating key flows

## Guardrails & Governance
- Consent gates, quiet hours, PCI isolation
- Immutable audit log hooks (add your provider)
- Least-PHI analytics (no raw PHI in vectors)
- BAAs with vendors (bring your own)

## Production Notes
Wire actual connectors in `/app/api/*` routes, enforce BAAs, and store audit logs/consent evidence in your data layer (e.g., Postgres + S3 + KMS).

## License
Proprietary (© 2025 PraxxisAI)
