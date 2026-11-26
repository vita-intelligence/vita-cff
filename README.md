# Vita CFF — Advanced / Future version (do not deploy to production)

> **This is not the production version and must not be deployed to the live environment.**
>
> Deploying this repository will break the production app.
>
> **The version currently running in production is [`vita-intelligence/vita-cff-actual`](https://github.com/vita-intelligence/vita-cff-actual).**
> All deployment instructions and handover notes live there.

---

## What this repository is

This is a more advanced version of Vita CFF, built for a future where the platform is fully
integrated with **PSP** (Vita's internal production platform). It is significantly ahead of
what currently runs on Azure and is tightly coupled to systems that are not yet — or no longer —
in operation:

- **PSP** integration (routing, stages, BOM push, finished-product lifecycle, live cost table)
- **MRPEasy** integration (purchase terms, vendor approval, PO history)
- Extended proposal pipeline (rejection categories, retry coordination, trial-batch pipeline)
- Deeper formulation builder (PSP-driven capsule sizing, SPOU derivation, prior-stage cascade)

None of these integrations are connected to live infrastructure. If this codebase is deployed
to the current Azure environment, the app will fail.

This repository is kept for reference and for future development if the PSP integration is
ever resumed.
