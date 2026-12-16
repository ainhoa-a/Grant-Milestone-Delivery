# Milestone Delivery :mailbox:

**The delivery is according to the official [milestone delivery guidelines](https://github.com/w3f/Grants-Program/blob/master/docs/Support%20Docs/milestone-deliverables-guidelines.md).**  

* **Application Document:** [MigrationEase.md](https://github.com/w3f/Grants-Program/blob/master/applications/MigrationEase.md)
* **Milestone Number:** 3.4

**Context**

**Maintenance Summary**
We continued operating and maintaining the application throughout the 12-month support period. This is the final maintenance report and covers activities carried out between late September and December 2026.
During this period, we moved the application's hosting to Cloudflare Workers, reduced the size of the landing page, patched vulnerable dependencies and updated the libraries the application relies on.

[v1.12.0](https://github.com/Zondax/polkadot-web-migration/releases/tag/v1.12.0)

**Hosting migration to Cloudflare Workers**
- Adapted the application to run on Cloudflare Workers, with its own build toolchain.
- Added a CI pipeline with automated builds, smoke and end-to-end tests, a protected dev environment and a gated production deploy.
- Tested the new build with a real Ledger device before the switch.
- Switched [polkadot.zondax.ch](https://polkadot.zondax.ch/) to the production Worker on 9 December and removed the old Vercel hosting.

**Performance**
- The landing page now loads 238 KB of compressed JavaScript instead of 940 KB.
- Fixed blockchain (RPC) connections that were left open after fee calculations.
- Fixed the address verification dialog, which did not refresh when icons loaded.

**Security**
- Patched vulnerable dependencies: `pnpm audit` findings went from 28 to 16, and critical and high findings from 13 to 5. The remaining 5 are dev-only or not exploitable in this application.
- Updated the `Content-Security-Policy` for the new hosting.
- Hardened the CI jobs that hold deploy secrets.

**Dependencies**
- Updated libraries to their latest minor and patch versions, including `next` → 16.5.0.
- Held a few back on purpose where newer versions cause regressions or build failures.

**SEO**
- Added [`robots.txt`](https://polkadot.zondax.ch/robots.txt) and [`sitemap.xml`](https://polkadot.zondax.ch/sitemap.xml) so search engines can index the site.

| Number | Deliverable | Link | Notes |
| ------------- | ------------- | ------------- |------------- |
| **0a.** | License | [License file](https://github.com/Zondax/polkadot-web-migration?tab=Apache-2.0-1-ov-file#readme)  |
| **0b.** | Documentation | [Docs](https://docs.zondax.ch/polkadot-migration-app) | 
| **0c.** | Testing and Testing Guide | [e2e tests](https://github.com/Zondax/polkadot-web-migration/tree/main/e2e), [tests](https://github.com/Zondax/polkadot-web-migration/tree/main/state/__tests__), [tests](https://github.com/Zondax/polkadot-web-migration/tree/main/lib/__tests__)|
| **0d.** | Docker | [Docker file](https://github.com/Zondax/polkadot-web-migration/blob/main/dockerfile) |
| 1. |  code| [Application source code](https://github.com/Zondax/polkadot-web-migration)  | [v1.12.0](https://github.com/Zondax/polkadot-web-migration/releases/tag/v1.12.0)
