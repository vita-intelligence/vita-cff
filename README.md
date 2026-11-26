# Vita CFF — Deprecated (PSP-integrated branch)

> **This repository is not the production version.**
>
> The code here is significantly ahead of what currently runs on Azure and is tightly coupled
> to the **PSP** (Vita's internal production platform) integration and several other systems
> that are no longer being developed. Deploying this branch to production would break the live app.
>
> **The version that runs in production is [`vita-intelligence/vita-cff-actual`](https://github.com/vita-intelligence/vita-cff-actual).**
> All deployment instructions and handover notes live there.

## What this branch contains

This codebase was the active development branch up until the PSP integration work began. It includes:

- Full PSP sync (routing, stages, BOM push, finished-product lifecycle)
- MRPEasy integration (purchase terms, vendor approval, PO history)
- Extended proposal pipeline (rejection categories, retry coordination, trial-batch pipeline)
- Deeper formulation builder features (live cost table, PSP-driven capsule sizing, SPOU derivation)

None of these integrations exist in the infrastructure that remains after this handover. This
repository is kept for reference only — do not deploy it.
