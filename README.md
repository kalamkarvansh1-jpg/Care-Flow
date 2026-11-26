# CareFlow — Clinical Pathway Process Mining & Operational Workflow Analytics

CareFlow is a healthcare workflow analytics prototype for retrospective process discovery, pathway exploration, operational bottleneck analysis, empirical duration analysis, and exploratory what-if simulation. It combines a React/TypeScript frontend with a Python FastAPI backend.

> **Scope and safety:** CareFlow is an administrative workflow analytics prototype. It is not a clinical decision-support system or a certified medical device. It does not diagnose, triage, predict patient risk, recommend treatment, or make claims of clinical efficacy. Simulated improvements are hypothetical operational scenarios, not measured clinical outcomes.

## Main capabilities
- Interactive dashboard for cases, events, activity volumes, pathway variants, and durations.
- Directly-follows graph (DFG) process-flow exploration.
- Process variant and event-log exploration.
- Bottleneck analysis using observed transition durations.
- CSV ingestion with configurable column mapping and validation.
- FastAPI endpoints for health, datasets, cases, conformance, simulation, and reports.
- Deterministic heuristic conformance checks with explicit handling of unconfigured reference models.
- Parametric what-if simulation that preserves the empirical baseline.
- Executive report generation and data export.

## Technology
- Frontend: React 19, TypeScript, Vite, Chart.js, Tailwind CSS.
- Backend: Python 3.12, FastAPI, Pydantic, pytest.
- Deployment configuration: Dockerfiles, Docker Compose, Nginx reverse proxy.

## Run locally

### Frontend
Prerequisites: Node.js 20.19+ or 22.12+, npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (typically http://localhost:5173).

### Backend
Create and activate a Python virtual environment, then install backend dependencies:

```bash
cd backend
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend health endpoint: http://127.0.0.1:8000/api/v1/health

Configuration: use `backend/.env.example` as a reference. Do not commit real credentials or secrets.

## Quality checks
From the repository root:

```bash
npm run build
npm run lint
npx tsc -b
```

Backend tests (from `backend/`, with dependencies installed):

```bash
pytest -q
```

The submitted release-readiness evidence records 114 backend tests, 11 API client tests, 655 frontend QA checks, and 12 live HTTP checks (792 checks across these reported layers). TypeScript, lint, and production build checks were also reported passing. These counts are reproduced from the supplied project audit reports; rerun them in the target environment before a new release.

## Deployment status
Dockerfiles, Nginx configuration, and Compose files are included. The supplied audit records static configuration verification, but Docker Engine/Compose were unavailable on the audit host. Therefore container image builds, container networking, and runtime health checks remain **unverified**. Do not describe the container deployment as tested or production-ready until it has been run on an authorized staging host.

## Data, privacy, and governance
- Demonstration cohorts are procedurally generated synthetic data and must not be described as real patient records or as BPI/academic benchmark data.
- The provenance, license, consent basis, and institutional rights for the canonical source dataset are undocumented in the supplied audit. Keep it restricted; do not publish or externally distribute it until rights and governance are confirmed.
- Do not upload PHI, PII, credentials, or unauthorized records.
- Clinical pathway specifications, operational SLA thresholds, and institutional use require appropriate stakeholder review.
- No clinician sign-off, IRB approval, or regulatory clearance is evidenced in the supplied release documents.

## Release classification
The supplied final audit classifies the software as **PASS WITH LIMITATIONS** for technical implementation, while Docker runtime verification is **BLOCKED** and institutional/data-governance review is **PENDING**. This supports a controlled technical demonstration using synthetic data subject to normal security controls; it does not establish production or clinical deployment approval.

## Key documentation
See `reports/` for architecture, data profiling, process-mining methodology, validation, security, deployment readiness, release blockers, and rollback documentation.
