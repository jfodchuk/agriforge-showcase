# AgriForge

**Modern farm-management for mixed operations — crops, livestock, and maintenance in one place.**

🌐 Live (beta) at **[agriforge.farm](https://agriforge.farm)**

> 📖 **Public showcase.** The product source is private/commercial — this repo describes what
> AgriForge is and how it's built. AgriForge is **in beta**; for early-access inquiries,
> reach out via [@fawdchucker](https://x.com/fawdchucker).

---

## What it is

Most farm software picks a lane — crops *or* herd *or* equipment. Real operations run all three at
once. **AgriForge is a single, multi-tenant SaaS for mixed farms**: track fields and crops, manage
livestock with AI-assisted ID and health, and stay on top of equipment maintenance and on-farm
safety — from a phone in the field or a laptop at the kitchen table.

It's built **multi-tenant from the foundation** (Postgres row-level security), **passwordless** to
log in, and **offline-aware** as a PWA, because connectivity on a farm is never guaranteed.

## The pieces

| Vertical | What it does |
|---|---|
| **🌾 Crops** | Field boundaries (GIS), per-field records, units-of-measure per farm |
| **🐄 Livestock** | Per-species breeds, EID, and photo AI for animal **ID, weight, and health** |
| **🔧 Maintenance** | Equipment & asset tracking, scheduled service, asset categories |
| **🛡️ Protection** | Inventory, SDS (safety data sheet) database, on-farm safety records |

## Livestock photo AI

Snap a photo of an animal; the model returns **breed confidence, a weight estimate, and health
signals** — with the analysis tuned per species. Feedback on weight estimates loops back to improve
the model. Runs on CPU (torch/torchvision) so it deploys anywhere.

```mermaid
flowchart LR
    A[Animal photo] --> B[Species-aware vision model]
    B --> C[Breed confidence]
    B --> D[Weight estimate]
    B --> E[Health signals]
    D -.feedback.-> B
```

## Built with

- **Frontend:** Next.js 15 (PWA) · TypeScript
- **Backend:** Python · FastAPI
- **Data:** PostgreSQL 16 + PostGIS (GIS) + pgvector · multi-tenant via Postgres RLS
- **AI:** torch/torchvision (livestock vision, CPU) · a tiered, cross-provider LLM seam for text intelligence
- **Auth:** passwordless — SMS OTP (Twilio) + email (Resend) + self-hosted JWT
- **Maps:** field boundaries as GeoJSON (Google Maps)
- **Deploy:** DigitalOcean (Droplets + Docker Compose) · Terraform · Managed Postgres · Spaces · Cloudflare Tunnel — staging + production

## Principles

- **One farm, one system** — crops, herd, and equipment shouldn't live in three apps
- **Multi-tenant & private** — row-level isolation from day one, not retrofitted
- **Field-first** — PWA, passwordless, works when the signal doesn't
- **Explainable AI** — weight and health estimates come with confidence, not black boxes
