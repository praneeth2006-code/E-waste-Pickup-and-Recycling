# Experiment 2 — Work Breakdown Structure and Estimation

**Project:** E-Waste Pickup and Recycling  
**Student:** P. Praneeth

## 1. Aim
Decompose the project into process-based, product-based, geographic-based and role-based WBS views; prepare a WBS dictionary; estimate effort using Basic COCOMO; estimate work-package durations using three-point PERT; and prepare a dependency network and Gantt schedule.

## 2. Tools used
MS Word, draw.io, LibreOffice Calc/MS Excel and ProjectLibre.

## 3. Brief theory
A WBS divides the complete project scope into manageable work packages and follows the 100% rule. Each package has an output, owner and acceptance condition. Basic COCOMO estimates software effort, duration and average staffing from KLOC. PERT uses optimistic (O), most likely (M) and pessimistic (P) durations:

- Expected duration: Te = (O + 4M + P) / 6
- Standard deviation: σ = (P − O) / 6

## 4. Project scope and work packages

| WBS ID | Work package |
|---|---|
| 1.1 | Scope and backlog |
| 1.2 | UI prototype |
| 1.3 | Registration |
| 1.4 | Login and access |
| 2.1 | Device listing |
| 2.2 | Pickup request |
| 2.3 | Collector dashboard |
| 2.4 | Pickup scheduling |
| 3.1 | Route planning |
| 3.2 | Recycler intake |
| 3.3 | Credit points |
| 3.4 | Payment gateway |
| 4.1 | Integration tests |
| 4.2 | Fixes and release |

## 5. Four WBS views

### 5.1 Product-based
- Project and access: 1.1, 1.2, 1.3, 1.4
- Pickup management: 2.1, 2.2, 2.3, 2.4
- Recycling and rewards: 3.1, 3.2, 3.3, 3.4
- Release: 4.1, 4.2

### 5.2 Process-based
- Plan and design: 1.1, 1.2
- Build features: 1.3, 1.4, 2.1, 2.2, 2.3, 2.4
- Integrate services: 3.1, 3.2, 3.3, 3.4
- Verify and deploy: 4.1, 4.2

### 5.3 Geographic-based
For this academic exercise, two assumed locations are used:
- Vellore / application work: 1.1, 1.2, 1.3, 1.4, 2.1, 2.2, 2.3
- Chennai / operations and release: 2.4, 3.1, 3.2, 3.3, 3.4, 4.1, 4.2

These are assumed locations for the WBS exercise, not actual project offices.

### 5.4 Role-based
- Analyst and designer: 1.1, 1.2
- Interface developer: 1.3, 2.1, 2.3
- Backend developer: 1.4, 2.2, 2.4, 3.1, 3.2, 3.3, 3.4
- Tester and release lead: 4.1, 4.2

P. Praneeth performs all roles as the individual developer. All four views contain the same 14 work packages.

## 6. WBS dictionary

| ID | Description / deliverable | Owner | Acceptance criterion |
|---|---|---|---|
| 1.1 | Define scope and prioritized backlog / approved scope and backlog | P. Praneeth | Core features and exclusions listed and prioritized |
| 1.2 | Prepare screens and user flow / UI wireframes | P. Praneeth | Citizen, collector and recycler flows represented |
| 1.3 | Implement citizen registration / registration form and profile | P. Praneeth | Valid details create an account |
| 1.4 | Implement login, logout and role access / authentication module | P. Praneeth | Users access only permitted functions |
| 2.1 | List e-waste details and categories / device listing module | P. Praneeth | Device can be entered with category and details |
| 2.2 | Submit doorstep pickup request / request and confirmation | P. Praneeth | Valid request is saved and visible to collector |
| 2.3 | Show assigned requests / collector dashboard | P. Praneeth | Collector sees request details and status |
| 2.4 | Schedule accepted pickups / pickup schedule module | P. Praneeth | Request receives a collection date/slot |
| 3.1 | Plan pickup routes / route planning output | P. Praneeth | Route generated from sample pickup locations |
| 3.2 | Record recycler receipt / recycler intake record | P. Praneeth | Received items and intake details recorded |
| 3.3 | Award recycling credit points / credit ledger | P. Praneeth | Points updated by defined recycling rule |
| 3.4 | Connect payment gateway / payment integration | P. Praneeth | Test transaction records success or failure |
| 4.1 | Test integrated application / test cases and results | P. Praneeth | Core flows pass or defects are documented |
| 4.2 | Fix release-blocking defects / fixed build and release package | P. Praneeth | Critical defects closed and final build runnable |

## 7. Estimation

### 7.1 Basic COCOMO — Organic mode
Assumption: estimated size = **1.0 KLOC**.

- Effort E = 2.4 × (KLOC)^1.05 = **2.40 person-months**
- Duration D = 2.5 × E^0.38 ≈ **3.49 months** (the report's result section separately states approximately 3.38 months; verify this discrepancy before submission).
- Average staff = E / D ≈ **0.69 persons** using 3.49 months.
- Illustrative cost = 2.40 × ₹30,000 = **₹72,000**.

The KLOC and monthly rate are planning assumptions, not measured values.

### 7.2 Three-point PERT estimation

| ID | Work package | O | M | P | Te (days) | σ (days) | Scheduled days |
|---|---|---:|---:|---:|---:|---:|---:|
| 1.1 | Scope and backlog | 1 | 2 | 4 | 2.17 | 0.50 | 2 |
| 1.2 | UI prototype | 2 | 3 | 5 | 3.17 | 0.50 | 3 |
| 1.3 | Registration | 4 | 5 | 7 | 5.17 | 0.50 | 5 |
| 1.4 | Login and access | 4 | 5 | 7 | 5.17 | 0.50 | 5 |
| 2.1 | Device listing | 3 | 4 | 6 | 4.17 | 0.50 | 4 |
| 2.2 | Pickup request | 5 | 6 | 8 | 6.17 | 0.50 | 6 |
| 2.3 | Collector dashboard | 3 | 4 | 6 | 4.17 | 0.50 | 4 |
| 2.4 | Pickup scheduling | 5 | 6 | 8 | 6.17 | 0.50 | 6 |
| 3.1 | Route planning | 4 | 5 | 7 | 5.17 | 0.50 | 5 |
| 3.2 | Recycler intake | 4 | 5 | 7 | 5.17 | 0.50 | 5 |
| 3.3 | Credit points | 3 | 4 | 6 | 4.17 | 0.50 | 4 |
| 3.4 | Payment gateway | 5 | 6 | 8 | 6.17 | 0.50 | 6 |
| 4.1 | Integration tests | 5 | 6 | 8 | 6.17 | 0.50 | 6 |
| 4.2 | Fixes and release | 3 | 4 | 6 | 4.17 | 0.50 | 4 |

Total planned sequential work = **65 working days**.

## 8. Dependency network and Gantt schedule
The tasks are planned sequentially, with two work packages in each sprint followed by a zero-duration review milestone:

- Sprint 0: 1.1 (2 days) → 1.2 (3 days) → Review 0
- Sprint 1: 1.3 (5 days) → 1.4 (5 days) → Review 1
- Sprint 2: 2.1 (4 days) → 2.2 (6 days) → Review 2
- Sprint 3: 2.3 (4 days) → 2.4 (6 days) → Review 3
- Sprint 4: 3.1 (5 days) → 3.2 (5 days) → Review 4
- Sprint 5: 3.3 (4 days) → 3.4 (6 days) → Review 5
- Sprint 6: 4.1 (6 days) → 4.2 (4 days) → Review 6

Sprint 0 is a one-week prototype; Sprints 1–6 are two-week development sprints. Total planned work is 65 working days. With one developer and sequential dependencies, the chain is the critical path.

## 9. Procedure followed
1. Reviewed Experiment 1 and its Scrum process.
2. Listed 14 work packages and prepared the product WBS.
3. Reorganized the same packages into process, geographic and role views.
4. Prepared the WBS dictionary.
5. Assumed 1.0 KLOC and applied Basic COCOMO.
6. Estimated optimistic, most likely and pessimistic durations and calculated PERT.
7. Prepared the sequential dependency and sprint schedule.

## 10. Consistency with Experiment 1
Experiment 1 selected Scrum with a one-week Sprint 0 and two-week development sprints. The WBS retains the same features and identifiers: registration/login, device listing/pickup requests, collector dashboard/scheduling, routing/recycler management, credit points/payment integration, and testing/improvements. No additional functional scope is introduced.

## 11. Result
The project was decomposed into four WBS views, and a dictionary was prepared for all 14 packages. Basic COCOMO and three-point PERT estimates were calculated. The dependency plan and Gantt schedule represent 65 working days across Sprint 0 to Sprint 6.

## 12. Repository details
Repository path: `docs/exp2-wbs/`  
Suggested tag: `exp2-final`

## AI-use declaration
AI tools assisted with organizing the report, checking calculations and improving clarity. Project scope and work packages were based on Experiment 1 and the supplied WBS diagrams. Assumptions and estimates should be reviewed by the student.
