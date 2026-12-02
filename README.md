# HR Lifecycle Module

> README rewritten 2 Dec 2026 to match the code on `main` (last commit `5442dc6`,
> 2 Sep 2026). The previous README was last edited 15 Jun 2026 and described the
> module as Supabase-"planned", with several shipped features still listed as
> "Not Included in V1".

## Overview

React 19 + Vite + Supabase application that manages the intern HR lifecycle,
from public probation submission through HR probation review, offer approval
and MID generation, offer letter, active intern status, and signed-offer
submission and verification — plus leave, performance, pods, exit, and
certificate / LOR.

The backend is live Supabase, not planned: `src/services/supabaseClient.js`
creates the client from `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY`. The
schema lives in `supabase/migrations` (136 migration files) plus
`supabase/schema.sql`, and there are 8 Edge Functions in `supabase/functions`.

## What is shipped

Verified against `src/App.jsx` (30 routes) and the `src/pages` tree (28 page
components). All of the following exist as pages/routes, not plans:

- **Auth** — HR login, forgot / reset / set password; protected HR, candidate,
  lead-review, performance and pod-management routes.
- **Probation** — public candidate probation form, probation review (approve /
  reject / extend), reconsideration through a new attempt, HR review queue.
- **Offers & MID** — offer approval, MID generation, offer-letter tracking,
  active interns, signed-offer upload and verification.
- **Leave** — leave dashboard and leave application (balances and requests
  secured — migrations `20260824` / `20260825`).
- **Performance** — performance dashboard, daily performance marking, HR
  review, lead reviews (pod- and tech-lead-scoped).
- **Pods** — pod management and membership.
- **Exit** — exit evaluation, exit analytics, exit feedback, clearance and
  documents.
- **Certificate & LOR** — certificate / LOR module (access-gated), issued
  documents, certificate verification identity.
- **Candidate portal** — candidate portal, candidate exit form.
- **Internship extension** — extension requests and approval.
- **Activity log** — timeline of important actions and status changes.

## Core workflow

Candidate Probation Form
↓ Candidate Record Created
↓ Probation Attempt Created
↓ Probation Started
↓ HR Review
↓ Probation Passed / Rejected / Extended
↓ Offer Letter Approved
↓ MID Generation
↓ Offer Letter PDF Generation
↓ Offer Email Sent
↓ Active Intern Created
↓ Signed Offer Submitted
↓ HR Verification / Rejection

## Tech stack

- React 19.2, React DOM 19.2, `react-router-dom` 7, `@supabase/supabase-js` 2,
  `lucide-react`
- Vite 8, ESLint 10, JavaScript (no TypeScript)
- Scripts: `npm run dev`, `npm run build`, `npm run lint`, `npm run preview`
- No test suite and no CI workflow in this repo (checked 2 Dec 2026).

## Folder structure

```text
hr-lifecycle-hosted/
├── docs/                  # workflow, status, table, automation, integration docs
├── public/
├── src/
│   ├── assets/
│   ├── components/        # reusable UI + route guards (ProtectedRoute, ...)
│   ├── constants/         # exit form options, role options
│   ├── context/           # auth context
│   ├── data/              # empty — contains only .gitkeep (see Data section)
│   ├── pages/             # 28 page components
│   ├── services/          # 36 service modules incl. supabaseClient.js
│   ├── utils/             # MID generation, status rules, date/validation helpers
│   ├── App.jsx            # 30 routes
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── supabase/
│   ├── config.toml        # project_id "hr-lifecycle-module-v1" (local config)
│   ├── functions/         # 8 Edge Functions
│   ├── migrations/        # 136 migration files
│   └── schema.sql
├── .env.example
├── package.json
├── vercel.json            # SPA rewrite only (see Deployment)
└── README.md
```

## Pages and routes

| Route | Page |
|---|---|
| `/login`, `/forgot-password`, `/reset-password`, `/set-password` | HRLogin, ForgotPassword, ResetPassword, SetPassword |
| `/candidate-form` | CandidateProbationForm (public) |
| `/portal`, `/candidate-exit-form` | CandidatePortal, CandidateExitForm |
| `/lead-reviews`, `/lead-reviews/:candidateCycleId` | LeadReviews, LeadReviewDetail |
| `/pod-management` | PodManagement |
| `/performance-dashboard`, `/performance-dashboard/:candidateCycleId/daily` | PerformanceDashboard, DailyPerformanceMarking |
| `/` | HRDashboard |
| `/probation-review` | ProbationReview |
| `/hr-exit-evaluations`, `/hr-exit-evaluation`, `/hr-exit-evaluation/:exitCaseId` | HRExitEvaluation |
| `/exit-analytics` | ExitAnalytics |
| `/offer-approval` | OfferApproval |
| `/active-interns` | ActiveInterns |
| `/signed-offer-upload` | SignedOfferUpload |
| `/signed-offer-verification` | SignedOfferVerification |
| `/activity-log` | ActivityLog |
| `/leave-dashboard`, `/leave-application` | LeaveDashboard, LeaveApplication |
| `/performance/hr-review`, `/performance/hr-review/:candidateCycleId` | HrReviewQueue, HrReviewDetail |
| `/certificate-lor` | CertificateLor |
| `/internship-extension` | InternshipExtension |
| `*` | redirects to `/login` |

## Services

36 service modules in `src/services/`, one per area (for example
`probationReviewService.js`, `offerLetterProcessService.js`,
`leaveDashboardService.js`, `performanceDashboardService.js`,
`podManagementService.js`, `certificateLorService.js`, `exitService.js`,
`candidatePortalService.js`). Pages read Supabase views, tables and secure
RPCs through these services — for example `ProbationReview` reads the
`probation_review_view` through `probationReviewService.js`.

## Data, security and verification

- **The app reads live Supabase.** There is no dummy or mock data in `src/`:
  `src/data/` contains only `.gitkeep`. Verification is done against live
  Supabase, not fixtures.
- `docs/dummy-data-plan.md` is a planning document (test-case tables) only.
  It is not code and nothing in `src/` reads it.
- **Access control** (verified in the migrations named below — this is
  evidence for the tables those migrations name, not a claim that every table
  has RLS; a full per-table RLS audit has not been done):
  - `20260816_create_auth_rls_helpers.sql` — security-definer helpers
    `current_app_user_id()` / `current_user_has_role()`, intended for RLS
    policy expressions.
  - `20260826_secure_core_lifecycle_tables.sql` — enables RLS and creates
    policies on core lifecycle tables; public candidate submission goes
    through one atomic security-definer RPC.
  - `20260820_harden_lifecycle_view_security.sql` — lifecycle views set to
    `security_invoker = true`; anonymous access revoked, authenticated users
    get read-only select.
  - `20260916200500_lock_down_exit_tables.sql` — enables RLS on the 6 exit
    tables and revokes all privileges from public / anon / authenticated
    (access via secure RPCs).
  - Related hardening: `20260821`–`20260826` (offer letters, extensions,
    signed offers, leave), `20260907`–`20260913` (performance / lead-review
    RPCs), `20260916215000` (certificate / LOR restricted to site-connect
    lead).
- Supabase Auth is used for login and password reset (including a
  password-reset request throttle, `20260916230000`).

## Automation

8 Edge Functions in `supabase/functions/`:

- `create-candidate-portal-account`
- `dispatch-exit-document-jobs`
- `manage-pod-membership`
- `mark-candidate-in-probation`
- `process-exit-document`
- `process-offer-letter`
- `request-password-reset`
- `send-welcome-mail`

There is also an `automation_jobs` table (`20260903`) and offer-letter /
exit-document fallback dispatchers (`20260916200800`–`20260916201000`,
`20260916227000`, `20260916228000`).
Where automation is needed is documented in `docs/automation-points.md`.
The end-to-end offer-letter PDF → email flow was not verified end to end in
this pass — see "Not verified" below.

## File storage

- Signed-offer files use Supabase Storage with storage policies
  (`20260829`, `20260830`, `20260916195000`).
- `.env.example` also carries `CERTIFICATE_VERIFICATION_URL_TEMPLATE`,
  pointing at the separate certificate-verification portal — that portal is
  not this app.

## Setup

```bash
npm install
cp .env.example .env   # then fill in real values; never commit .env
npm run dev            # Vite, usually http://localhost:5173/
npm run build
npm run lint
```

Environment variables (see `.env.example`):

```text
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
CERTIFICATE_VERIFICATION_URL_TEMPLATE=https://certificateverificationportaljcf.netlify.app/?id={certificateId}
```

Do not commit real Supabase keys to GitHub. Keep real keys only in local
`.env` (already in `.gitignore`).

## Deployment

No production deployment URL is recorded in this repo. `vercel.json`
contains only an SPA rewrite (all routes → `/index.html`); it names no
project, domain or URL. Do not add a live URL here until one has been
verified to load to the protected login boundary.

## Documentation files

| File | Contents |
|---|---|
| `docs/workflow.md` | Complete lifecycle workflow |
| `docs/status-values.md` | Candidate, probation, offer, intern, signed-offer and activity statuses |
| `docs/table-plan.md` | Planned HR module tables and fields |
| `docs/dummy-data-plan.md` | Test-case tables only (plan, not code — see Data section) |
| `docs/page-data-mapping.md` | Page-to-data mapping |
| `docs/automation-points.md` | Where automation is required in the workflow |
| `docs/integration-notes.md` | Connection to the company-wide Supabase master database |

## Important business rules

- Candidate probation form is public; HR login is required for review and
  approval actions.
- Default probation duration is 7 days.
- Probation can be approved, rejected, or extended.
- Rejected candidates can be reconsidered through a new probation attempt.
- Previous probation attempts should not be overwritten.
- MID is generated only after HR approves the offer process.
- Candidate becomes active after the offer email is sent.
- Signed offer verification does not block active intern status.
- Signed offer status matters later for certificate / LOR eligibility.
- Email or phone mismatch during signed offer submission should show a
  warning, but should not block the active intern flow.
- Activity logs should be created for important workflow actions.

## MID generation rule

Final MID format: `ROLE_CODE / NAME_CODE / SERIAL`

Examples: `AU/AS/001`, `AU/AS/002`, `HR/KA/001`

- `ROLE_CODE` comes from the selected role.
- `NAME_CODE` comes from the candidate name: initials for first + last name,
  first two letters for a single name.
- Serial number increases only for the same `role_code + name_code`
  combination.
- MID should not be generated before HR offer approval.
- MID history should be stored in a separate MID registry table.

## Master database dependency

The module is designed to depend on common / master tables from the
company-wide Supabase database (users / profiles, roles, permissions,
departments, teams, projects, resources / media). The HR module should avoid
creating permanent duplicate versions of master users, roles, departments,
teams, and projects. The schema itself is defined by the migrations in
`supabase/migrations/` — see `supabase/schema.sql` for the consolidated view.

## Candidate source handling

Possible values: `candidate_form` (public probation form), `hr_manual`
(HR created the candidate), `stage0_import` (Assignment / Stage 0 module).
This keeps the module ready for integration with the Assignment module.

## Signed offer handling

Signed offer is a separate process from offer letter generation and active
intern status.

- Signed offer does not block active intern status.
- Candidate can submit a signed offer after the offer email is sent.
- Candidate may submit using a different email or phone; a mismatch creates
  a warning.
- HR can verify or reject a signed offer manually; if rejected, the candidate
  can be asked to resubmit.
- Signed offer status matters later for certificate / LOR eligibility.

## Team

- **Arjun** — HR workflow logic, status values, table and field planning, MID
  logic, automation planning, integration notes, documentation.
- **Ananya** — React + Vite setup, GitHub setup, folder structure, page
  structure, basic frontend screens, Supabase client setup, UI testing
  support.
- Both members review and test the workflow together.

## Not verified in this pass

- End-to-end PDF / email automation (Edge Functions and automation jobs
  exist, but the full offer-letter PDF → email flow was not verified end to
  end).
- Awards — no page or service for awards was found in this pass.
- A full per-table RLS audit (see the Data section for what was verified).
- No test suite or CI exists to run (see Tech stack).
