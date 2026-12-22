# The web rewrite: moving off Streamlit

Status: started 2026-12-10, set-up decisions made 2026-12-21. Owner: Mason (treasurer). The work is done by Claude.

## Decision

- **Production today:** aisfmd.streamlit.app (Streamlit, branch `main`, live Supabase). It keeps running and
  keeps getting fixes until the new site has replaced it.
- **Backup:** the old Streamlit app on `sandbox/mvp-rebuild`. It is temporary, and Mason retires it.
- **The new site:** FastAPI + Jinja templates + HTMX, in `web/` in **this repository**. When it matches the
  Streamlit app page for page and Mason has checked it, it becomes production and the Streamlit app is retired.

Why FastAPI + HTMX (the prototypes on `claude/frontend-prototypes` compared it with Next.js + React):

- One language. The 17k lines of `ais_fmd/domain`, the data layer and the 73 test files are Python, and the new
  site calls them directly. A React front end would need a second language, an API layer and a JSON contract
  between them.
- The current pages are "the server draws HTML, a little JavaScript wires it up", which is what HTMX does. The
  planner calendar is the hardest page, and it took about 40 lines of plain JavaScript.
- Fewer moving parts to break while nobody is watching it (no Node build, no bundler, no framework upgrades).
- If one page ever needs heavy client-side state, that page can mount a small React or vanilla-JS island
  without changing the rest.

Why the same repository and not a new one or a fork:

- `ais_fmd/domain` decides where money is booked. It has one copy, it is tested, and both apps use it. A second
  repository would fork it, and every categorization fix would have to be made twice.
- The migrations, `scripts/prod/supabase_push.py`, the rules in `CLAUDE.md` and the CI all apply unchanged.
- At cutover, nothing moves: the Streamlit files are deleted and `web/` is what is deployed.

## What can be reused, measured on `staging` on 2026-12-10

| Package | Python files | Uses Streamlit | In the new site |
|---|---|---|---|
| `ais_fmd/domain` (17.3k lines) | 51 | 0 | Use as is |
| `ais_fmd/config` | 3 | 0 | Use as is |
| `ais_fmd/data` (6.4k lines) | 7 | 2 | Use; replace the `st.cache_*` in `repositories.py` |
| `ais_fmd/settings.py` | | lazy `st.secrets` | Use; read environment variables (it already prefers them) |
| `ais_fmd/auth.py` | | `st.session_state`, `st.login`, `st.user` | Keep the pure half (`_identity_for_google_user`, roles, scope); replace the session and sign-in half |
| `ais_fmd/ui` (5.6k lines) | 18 | 12 | Rewrite as templates. `build_markup`-style pure functions can be lifted. `theme.py` holds the design tokens |
| `ais_fmd/views` (8.8k lines) | 30 | 23 | Rewrite as routes + templates, one page at a time |

## Branches and environments

- `web` is the long-lived branch for the rewrite, cut from `staging`. Work lands on `web` through PRs. Merge
  `staging` into `web` often, so fixes to the domain code reach the new site.
- Prefer adapters in `web/` over edits to `ais_fmd/` (shared code). When a shared change can't be avoided, keep
  it backward-compatible and open it as its own PR into `staging`, because it also changes the live Streamlit
  app. Carry the same commit on `web` so the rewrite isn't blocked, and list it for Mason. `web/` changes never
  affect the Streamlit app.
- The new site uses **FMD Staging** (`fwvrnluxkechvhitsgyu`) until cutover, never live: it reads it from phase 0
  and writes to it from phase 2. The guard in `web/data.py` refuses any other Supabase project. Mason pastes the
  staging key into `web/.env` (and into the host) himself. With no key, the site falls back to sample data.
- **Hosting: Vercel**, the free Hobby plan, in an account Mason creates with the treasury Google account
  (decided 2026-12-21). Branch previews read FMD Staging. The production environment gets no database secrets
  until cutover. Phase 0 confirms on Vercel's site that the current Python limits still fit, and writes
  `web/DEPLOY.md`: the settings and the names of the secrets Mason pastes, never their values.

## How the work is run (decided 2026-12-21)

- Claude keeps going phase after phase without waiting for a review. One PR per phase into `web` (per page for
  the big pages). When CI is green, Claude squash-merges it into `web` itself and starts the next one.
- Claude never merges into `staging` or `main`, and never opens a PR into `main`.
- Mason looks at the running preview whenever he likes. What he asks for goes to the top of the list.
- The parity table below is the running record. Every PR updates it.

## Phases

0. **Foundation.** `web/` app skeleton, layout and navigation, design tokens from `ais_fmd/ui/theme.py`, a
   request-scoped identity and role gate, Google sign-in plus the shared treasury password (the same two paths
   as `auth.login_gate`), the staging guard, FastAPI test-client tests running in CI, and the Vercel preview.
1. **Read-only pages:** Home, Dues, Transactions (list), My Committee, Reports, Alerts & Data Quality,
   Reconciliation, Audit log, Runbook.
2. **Pages that write:** the Transactions review and confirm flow, Review Queue, Import Statement, Dues checks,
   Roster, Officer Access, Settings, Treasury, My Plan, Planner.
3. **Events hub:** Calendar, Plan (the prototype's planner is the starting point), Charges (the charge map).
4. **Assistant.** The model stays off on staging (`AIS_FMD_LLM_ENABLED=0`); test with a fake.
5. **Parity check:** every row of the parity table, every role, against the Streamlit app on the same data.
6. **A richer semester planner:** a whole-semester view and a week view next to the month, dragging across
   months, and one saved plan per committee that the VP and the treasurer both see and edit.
7. **A fresh visual design:** two or three directions, each shown on the same real pages (Home, Transactions,
   Plan) for Mason to choose from. Nothing is restyled until he picks one.
8. **Cutover** (checklist below).

Built into every page from the start, because they cost nothing extra here:

- **Real tables:** server-side sort and filter, wrapped text, sticky headers, links in cells, totals rows.
- **Phone layouts:** every page usable at 390px wide; wide tables become stacked rows.
- URLs that hold filters, tabs and months. Keyboard access and visible focus.

A page is done when it does everything its Streamlit page does, for every role (Member, Officer/VP, President,
Treasurer), with tests. Mason's look comes when he has time; it doesn't hold up the next page.

## Rules that do not change

Everything in `CLAUDE.md` applies. In particular:

- The new site never writes to live before cutover, and stored categorizations on live
  (`transactions.budget_category`, `purpose`) are never overwritten.
- Backend schema changes go to live only through `scripts/prod/supabase_push.py`, with Mason's yes for that push.
- Never handle the database password or the service keys. Mason pastes secrets into the host himself.
- A VP sees only their own committee. Scope is enforced on the server (`auth` + the backend's
  `allowed_committee_ids`), never by hiding a control.

## Cutover checklist

- [ ] Every page in the parity table below is checked by Mason.
- [ ] The full test suite passes, old and new.
- [ ] A week of the treasurer and two VPs using the new site on FMD Staging.
- [ ] Production secrets on the host, pointing at live. Google OAuth redirect URI for the new domain added to
      the FMD1 project's OAuth client.
- [ ] Switch the link the officers use. Keep aisfmd.streamlit.app running, read-only if possible, for two weeks.
- [ ] Retire the Streamlit apps and delete `app.py`, `ais_fmd/views`, `ais_fmd/ui` and `.streamlit/`.

## Parity table

| Streamlit page (tabs inside it) | Who sees it | New route | Status |
|---|---|---|---|
| Home (`Home.py`; the old `Dashboard.py` merged into it) | Everyone | `/` | |
| Dues (`DuesHub`: `Dues`, `Roster`) | Everyone | `/dues` | |
| Transactions (`TransactionsHub`: `ImportStatement` for the treasurer, `Transactions`, `ReviewQueue` for the treasurer) | Everyone | `/transactions` | |
| Events (`EventsHub`: `Events` = Calendar, `EventPlan` = Plan, `EventCharges` = Charges) | Everyone | `/events` | |
| Planner (`Planner`) | Treasurer | `/planner` | |
| Assistant (`AssistantHub`: `Assistant`, `Runbook` = Help) | Everyone | `/assistant` | |
| My Committee (`Officer`) | Officers | `/committee` | |
| A VP's own navigation (`nav.py`: `MyTransactions`, `MyPlan`) | Officers | `/committee/transactions`, `/committee/plan` | |
| Treasury (`Treasury`) | Treasurer | `/treasury` | |
| Alerts & Data Quality (`AlertsHub`: `DataQuality`, `Reports`), from the profile menu | Everyone | `/alerts` | |
| Reconciliation (`Reconciliation`), from the profile menu | Everyone | `/reconciliation` | |
| Settings (`SettingsHub`: `OfficerAccess`, `AuditLog`), from the profile menu | Treasurer | `/settings` | |
| Reimbursements (`Reimbursements`) | Deferred in the MVP, not in the menu | | |

`app.py` and `ais_fmd/nav.py` decide which pages each role sees. Read them before building navigation.
