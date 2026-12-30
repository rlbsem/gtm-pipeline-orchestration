# GTM Pipeline Orchestration Console Visual Redesign Previews

This directory records presentation-only visual modernization previews for the GTM Experiment & Engagement Governance Desk (`web/index.html`, `web/style.css`).

## Distinction from Historical Acceptance Evidence

- **Immutable historical records:** All prior evidence under `docs/evidence/` and all 52 historical screenshots under `docs/images/` (including `native-ai`, `enterprise`, `salesforce-standard`, `enterprise-usd`, `connected`, and `research`) remain **preserved byte-for-byte**.
- **Presentation previews (this directory):** Captured from the live local FastAPI/uvicorn application against the 120-account Enterprise B2B synthetic USD scenario using real Chromium (`1440x1080`, `390x900`, `320x900`), comparing the published `origin/main` interface (`before-*.png`) directly against the redesigned Experiment & Engagement Governance Desk (`after-*.png`).

## Captured Views

- `before-overview-1440.png` vs `after-overview-1440.png`: Pipeline overview with joined 4-metric bar, Treatment vs Holdout ITT matrix, assurance invariants, and 120-account portfolio ledger.
- `before-research-1440.png` vs `after-research-1440.png`: Account intelligence queue, structured Qwen3 brief, and local seller review controls.
- `after-workbench-1440.png`, `after-commercial-1440.png`, `after-recovery-1440.png`, `after-native-ai-1440.png`, and `after-connected-1440.png`: Account workbench, Enterprise B2B commercial scenario ledger (`USD $3,460,000`), execution & recovery durable action journal, native Salesforce & AI evidence, and connected AI signal -> SDR Task proof.
- `after-mobile-overview-390.png` and `after-mobile-overview-320.png`: Zero-overflow narrow-viewport layouts.

Exact SHA-256 bindings for baseline web files, redesigned web files, and all preview captures are recorded in [provenance.json](provenance.json).
