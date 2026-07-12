# TransitOps — Team Build Plan (Odoo Hackathon 2026, 8 hours, 4 members)

## 0. Setup (everyone does this first, 10 min)

1. One person creates the GitHub repo: `transitops`, push the base files (`package.json`, `prisma/schema.prisma`, this plan).
2. Everyone else: `git clone`, then `npm install`.
3. Everyone runs `npx prisma generate` once so the Prisma Client types exist locally.
4. **Nobody edits `prisma/schema.prisma` alone.** If your module needs a field the schema doesn't have, post in the team chat first — one person updates it, everyone re-pulls and re-runs `npx prisma generate`.

## 1. Role split (mapped to the actual spec sections)

| Person | Module | Spec sections | Why this grouping |
|---|---|---|---|
| **P1 — Lead/Integrator** | Auth, RBAC, Dashboard, KPIs, project scaffold, deploy, GitHub integration | 3.1, 3.2 | Everyone else depends on auth + layout existing first — this person builds fastest/simplest parts but owns integration |
| **P2 — Assets** | Vehicle Registry, Driver Management | 3.3, 3.4 | Pure CRUD, no cross-module dependency, can start immediately |
| **P3 — Operations (hardest)** | Trip Management + all dispatch business rules | 3.5, section 4 rules | Most complex logic — needs P2's vehicle/driver status fields, so start schema-first with mock data |
| **P4 — Finance/Reporting** | Maintenance, Fuel & Expense, Reports & Analytics, CSV export | 3.6, 3.7, 3.8 | Depends on trip/vehicle data existing, but can build UI + calculations against seed data in parallel |

## 2. Git workflow (avoid conflicts, 4 people, 8 hours)

- Branch naming: `feature/auth-dashboard`, `feature/assets`, `feature/trips`, `feature/finance-reports`.
- **Never push directly to `main`.** Always PR into `main`.
- Commit small, commit often — every 30–45 min, not one giant commit at hour 7.
- Commit message format: `[module] short description` e.g. `[trips] add dispatch validation for cargo weight`.
- P1 (lead) merges PRs in this order to minimize conflicts: **P2 first → P3 → P4** (since P3 and P4 read P2's data).
- Merge conflicts almost always happen in `schema.prisma` or shared `lib/` files — resolve those live on a call, don't do it silently.
- Do a **team sync every 2 hours** (15 min): pull latest `main`, resolve breakage immediately, don't let it pile up.
- Last hour (hour 7–8) is integration + demo rehearsal only — no new features after hour 6.5.

## 3. Timeline (8 hours)

| Time | P1 | P2 | P3 | P4 |
|---|---|---|---|---|
| 0:00–1:00 | Scaffold repo, Next.js+Prisma+Tailwind, push base | Vehicle CRUD API + form | Trip schema/API skeleton + mock data | Maintenance CRUD skeleton |
| 1:00–2:30 | Auth (login/JWT/RBAC middleware) | Driver CRUD API + form | Dispatch validation logic (rules from section 4) | Fuel & Expense logging forms |
| 2:30–4:00 | Dashboard shell + KPI queries | Vehicle/Driver list pages w/ status badges, filters | Trip creation + dispatch/complete/cancel flows | Cost aggregation (fuel+maintenance per vehicle) |
| 4:00–5:30 | Wire dashboard KPIs to real data | Polish: search/sort/filters | Trip lifecycle UI + status transitions end-to-end | Reports page: fuel efficiency, utilization, ROI formula |
| 5:30–6:30 | RBAC route guards on all pages | Bug fixes, edge cases (expired license, retired vehicle) | Bug fixes: overlapping assignment, capacity check | CSV export |
| 6:30–7:30 | **Integration**: merge all branches, fix breakage | Support integration | Support integration | Support integration |
| 7:30–8:00 | Demo rehearsal (use the spec's Step 1–9 example live) | | | |

## 4. The 4 standalone prompts

Each teammate can paste **only their own section below** into their own Antigravity/Claude chat. Each prompt is self-contained: it explains the problem, their exact scope, the shared schema, and their Git steps.

---

### 🟦 PROMPT FOR P1 — Auth, RBAC, Dashboard & Integration Lead

```
I'm building "TransitOps", a fleet/transport operations platform, for the Odoo Hackathon 2026 (8-hour build). I'm one of 4 teammates. My job is Auth, RBAC, Dashboard, and I'm also the integration lead who merges everyone's branches.

CONTEXT: TransitOps digitizes vehicle, driver, dispatch, maintenance, and expense
management for a logistics company that currently uses spreadsheets. Roles: Fleet
Manager, Driver, Safety Officer, Financial Analyst.

TECH STACK (already decided, don't change): Next.js 14 App Router + TypeScript,
Prisma ORM with SQLite, Tailwind CSS. Shared prisma/schema.prisma already exists
with models: User (role enum: FLEET_MANAGER, DRIVER, SAFETY_OFFICER,
FINANCIAL_ANALYST), Vehicle, Driver, Trip, MaintenanceLog, FuelLog, Expense.

MY SCOPE:
1. Auth: email+password login, JWT stored in an httpOnly cookie, bcrypt for
   password hashing. Build /api/auth/login, /api/auth/logout, /api/auth/me.
2. RBAC middleware: protect all API routes and pages so only authenticated
   users get in; some actions restricted by role (e.g. only Fleet Manager can
   create/retire vehicles, only Safety Officer edits driver safety score —
   use judgment, spec doesn't over-specify this, keep it simple).
3. Dashboard page showing KPIs: Active Vehicles, Available Vehicles, Vehicles
   in Maintenance, Active Trips, Pending Trips, Drivers On Duty, Fleet
   Utilization % (= vehicles on trip / total non-retired vehicles). Add
   filters by vehicle type, status, and region.
4. Base app shell: shared nav/layout, login-gated routing, seed script with
   demo users (one per role) so the team can log in immediately.
5. Deploy-readiness: make sure `npm run build` works cleanly.

DELIVERABLE: working auth flow + dashboard page + shared layout + seed data,
committed in small increments.

GIT WORKFLOW: branch `feature/auth-dashboard`. Commit every 30-45 min with
messages like "[auth] add login route". Push regularly. I am also the one
merging teammates' PRs into main in this order: assets branch, then trips
branch, then finance-reports branch — I'll resolve any schema/lib conflicts
live with whoever's affected.

Help me build this step by step, starting with the seed script and auth routes.
```

---

### 🟩 PROMPT FOR P2 — Vehicle Registry & Driver Management

```
I'm building the Vehicle Registry and Driver Management module of "TransitOps",
a fleet/transport ops platform, for Odoo Hackathon 2026 (8-hour build, team of 4).

CONTEXT: Logistics company replacing spreadsheets with a real system. My module
is the "master data" others depend on — vehicles and drivers must exist with
correct statuses before trips can be created.

TECH STACK: Next.js 14 App Router + TypeScript, Prisma + SQLite, Tailwind CSS.
Shared schema (don't modify without asking the team) already has:
- Vehicle: regNumber (unique), name, type, maxLoadCapacity, odometer,
  acquisitionCost, status (AVAILABLE | ON_TRIP | IN_SHOP | RETIRED), region
- Driver: name, licenseNumber (unique), licenseCategory, licenseExpiry,
  contactNumber, safetyScore, status (AVAILABLE | ON_TRIP | OFF_DUTY | SUSPENDED)

MY SCOPE:
1. Vehicle Registry: CRUD API (/api/vehicles) + UI page — list, add, edit vehicle.
   Enforce regNumber uniqueness (reject duplicates with a clear error).
   Status badges (color-coded) for Available/On Trip/In Shop/Retired.
2. Driver Management: CRUD API (/api/drivers) + UI page — list, add, edit driver.
   Enforce licenseNumber uniqueness. Show license expiry clearly, and visually
   flag drivers whose license has already expired (red badge) even before
   trip logic blocks them.
3. Add search, filter (by status/type/region for vehicles), and sort to both
   list pages.
4. Retired or In Shop vehicles, and Suspended/expired-license drivers, must be
   visually distinguishable — the Trip module (built by a teammate) will
   later query your data to exclude these from dispatch, so keep status
   values exactly as the enum names.

IMPORTANT BUSINESS RULES I OWN:
- Vehicle regNumber must be unique — reject at API level, not just UI.
- Driver licenseNumber must be unique.
- Don't allow deleting a vehicle/driver that has trip history — offer
  "Retire" / "Suspend" instead of hard delete.

DELIVERABLE: working CRUD pages for vehicles and drivers with validation,
status badges, search/filter/sort.

GIT WORKFLOW: branch `feature/assets`. Commit every 30-45 min, message format
"[assets] add vehicle uniqueness check". Push regularly so the lead (P1) can
merge me first (trips module depends on my data existing).

Help me build this step by step, starting with the Vehicle API and list page.
```

---

### 🟧 PROMPT FOR P3 — Trip Management & Dispatch Rules (hardest module)

```
I'm building the Trip Management module of "TransitOps", a fleet/transport ops
platform, for Odoo Hackathon 2026 (8-hour build, team of 4). This is the core
business-logic module — it's the part judges will test hardest.

CONTEXT: Fleet Manager/Driver users create trips by assigning a vehicle and
driver to a route. The system must enforce real dispatch rules so an
overloaded or unlicensed/suspended combination is physically impossible.

TECH STACK: Next.js 14 App Router + TypeScript, Prisma + SQLite, Tailwind CSS.
Shared schema (don't modify without asking the team) has:
- Trip: source, destination, vehicleId, driverId, cargoWeight, plannedDistance,
  actualDistance, fuelConsumed, status (DRAFT | DISPATCHED | COMPLETED | CANCELLED)
- Vehicle.status: AVAILABLE | ON_TRIP | IN_SHOP | RETIRED
- Driver.status: AVAILABLE | ON_TRIP | OFF_DUTY | SUSPENDED

NOTE: another teammate owns Vehicle/Driver CRUD — while waiting for their
branch, build against seed data / mock vehicles+drivers so you're not blocked.

MY SCOPE — trip lifecycle: Draft → Dispatched → Completed → Cancelled.

MANDATORY BUSINESS RULES (this is the exact grading criteria, implement all):
1. Retired or In Shop vehicles must NEVER appear in the dispatch selection dropdown.
2. Drivers with expired licenses or Suspended status cannot be assigned to trips.
3. A driver or vehicle already marked On Trip cannot be assigned to another trip.
4. Cargo Weight must not exceed the vehicle's maximum load capacity — reject
   with a clear error if it does.
5. Dispatching a trip automatically changes both vehicle and driver status to On Trip.
6. Completing a trip automatically changes both back to Available, and updates
   vehicle odometer (+= actualDistance) using the odometer/fuel entered at completion.
7. Cancelling a DISPATCHED trip restores vehicle and driver to Available. (Cancelling
   a DRAFT trip just cancels it — nothing to restore since nothing was assigned yet.)

BUILD:
1. Trip creation form: pick source/destination, vehicle (only Available ones),
   driver (only Available, non-expired-license ones), cargo weight, planned distance.
2. API endpoints: create trip (Draft), POST /dispatch, POST /complete (accepts
   actualDistance + fuelConsumed), POST /cancel — each enforcing the rules above
   with transactional updates (trip status + vehicle status + driver status
   change together, or none do).
3. Trip list/detail UI showing current status and available actions per status.
4. Write these validations defensively at the API level, not just disabling
   UI options — a hackathon judge will try to break this via direct API calls.

DELIVERABLE: full trip lifecycle working end-to-end with every rule above
enforced and tested against edge cases (overloaded cargo, suspended driver,
double-booking a vehicle).

GIT WORKFLOW: branch `feature/trips`. Commit every 30-45 min, message format
"[trips] enforce cargo weight validation on dispatch". Push regularly — lead
merges this after the assets branch.

Help me build this step by step, starting with the trip creation API and the
dispatch validation logic.
```

---

### 🟥 PROMPT FOR P4 — Maintenance, Fuel/Expense & Reports

```
I'm building the Maintenance, Fuel & Expense, and Reports module of
"TransitOps", a fleet/transport ops platform, for Odoo Hackathon 2026
(8-hour build, team of 4).

CONTEXT: Fleet Manager logs maintenance and fuel/expenses per vehicle;
Financial Analyst reviews cost and profitability reports.

TECH STACK: Next.js 14 App Router + TypeScript, Prisma + SQLite, Tailwind CSS.
Shared schema (don't modify without asking the team) has:
- MaintenanceLog: vehicleId, description, cost, status (OPEN | CLOSED)
- FuelLog: vehicleId, liters, cost, date
- Expense: vehicleId, type, amount, date
- Vehicle.status: AVAILABLE | ON_TRIP | IN_SHOP | RETIRED
- Vehicle.acquisitionCost, Vehicle.odometer

NOTE: another teammate owns Vehicle/Trip data — build against seed data while
waiting for their branches, then reconnect at integration.

MY SCOPE:

1. MAINTENANCE WORKFLOW:
   - Create maintenance record for a vehicle → this must automatically flip
     that vehicle's status to IN_SHOP (removing it from the trip module's
     dispatch pool — coordinate the exact status-update function/endpoint
     with the trips teammate so you're not duplicating logic).
   - Closing a maintenance record restores vehicle to AVAILABLE, UNLESS the
     vehicle was separately marked RETIRED (don't un-retire it).

2. FUEL & EXPENSE LOGGING:
   - Fuel log form: liters, cost, date, per vehicle.
   - Expense log form: type (toll/misc/etc.), amount, date, per vehicle.
   - Auto-compute total operational cost per vehicle = sum(fuel.cost) +
     sum(maintenance.cost) [+ expenses if you want it included in the total
     shown — be explicit in the UI about what's included].

3. REPORTS & ANALYTICS PAGE:
   - Fuel Efficiency = total distance / total fuel (liters) per vehicle.
   - Fleet Utilization = vehicles on trip / total non-retired vehicles (also
     shown on P1's dashboard — reuse the same calculation, don't diverge).
   - Operational Cost per vehicle (fuel + maintenance).
   - Vehicle ROI = (Revenue − (Maintenance + Fuel)) / Acquisition Cost.
     NOTE: "Revenue" isn't defined elsewhere in the spec — for the demo,
     either (a) add a simple revenue-per-trip field you introduce and clearly
     label as an assumption, or (b) ask the team to confirm where revenue
     comes from before you build this. Don't silently invent a number without
     flagging it in your demo notes.
   - Charts: use Recharts for at least utilization and cost trend.
   - CSV export button for the reports table (PDF export is optional per spec
     — skip unless you have spare time at the end).

DELIVERABLE: maintenance workflow with correct auto status transitions, fuel/
expense logging, and a reports page with the 4 metrics above + CSV export.

GIT WORKFLOW: branch `feature/finance-reports`. Commit every 30-45 min,
message format "[reports] add ROI calculation". Push regularly — lead merges
this last since it reads from both assets and trips data.

Help me build this step by step, starting with the maintenance CRUD + status
auto-update, then the fuel/expense forms, then the reports calculations.
```

---

## 5. Demo script (whole team, last 15 min)

Walk judges through the spec's own example, live, across your merged app:
1. Register vehicle Van-05 (500kg capacity) — P2's module
2. Register driver Alex — P2's module
3. Create trip, 450kg cargo → dispatch succeeds — P3's module
4. Try dispatching with 600kg cargo → show it correctly rejects — P3's module
5. Complete the trip → both vehicle and driver flip back to Available — P3's module
6. Create a maintenance record → vehicle vanishes from the dispatch dropdown live — P4's module
7. Show Reports tab reflecting updated cost/efficiency — P4's module
8. Show Dashboard KPIs updating in real time as all of the above happens — P1's module

That live "reject → succeed → reflect everywhere" sequence is what proves your business logic is real, not cosmetic — judges remember that more than UI polish.
