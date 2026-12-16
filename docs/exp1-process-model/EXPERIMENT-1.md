# Experiment 1 — Analysis and Identification of Suitable Process Models

**Project:** E-Waste Pickup and Recycling  
**Student:** P. Praneeth  
**Role:** Individual Project Developer

## 1. Project description
The system simplifies electronic-waste collection and recycling. Citizens register and request doorstep pickup of unwanted devices such as phones, computers and batteries. Collectors manage requests, schedule collections and plan routes. Recyclers receive collected e-waste and manage recycling. Credit points encourage responsible recycling, and a payment gateway supports relevant transactions.

## 2. Project characteristics

| Factor | Rating | Reason |
|---|---:|---|
| Requirement clarity | 3 | Basic requirements are clear; detailed workflows need refinement. |
| Expected requirement change | 4 | Scheduling, routing and credit-point rules may change. |
| Technical risk | 4 | Route optimization and payment integration involve challenges. |
| Need for early delivery | 4 | An early working system helps validate collection. |
| User availability for feedback | 3 | Citizens, collectors and recyclers can provide feedback. |
| Formal documentation/compliance | 2 | Standard academic documentation is sufficient. |

## 3. Models considered
1. Waterfall — sequential requirements, design, implementation, testing and deployment.
2. Incremental — delivers the system in smaller functional increments.
3. Spiral — repeated cycles of planning, risk analysis, engineering and evaluation.
4. Prototyping — creates an initial prototype to clarify requirements and design.
5. Scrum (Agile) — short sprints with regular feedback and working increments.
6. Kanban — continuous workflow managed using a visual board and work-in-progress limits.

## 4. Weighted decision matrix

| Criterion | Weight | Waterfall | Incremental | Spiral | Prototyping | Scrum | Kanban |
|---|---:|---:|---:|---:|---:|---:|---:|
| Changing requirements | 20 | 1 | 4 | 4 | 4 | 5 | 4 |
| Early release | 20 | 1 | 4 | 2 | 3 | 5 | 3 |
| User feedback | 15 | 1 | 3 | 3 | 5 | 5 | 4 |
| Risk control | 20 | 2 | 3 | 5 | 3 | 4 | 3 |
| Student team fit | 10 | 4 | 4 | 2 | 3 | 4 | 4 |
| Documentation | 15 | 5 | 3 | 4 | 2 | 3 | 3 |
| **Weighted score** | **100** | **2.10** | **3.50** | **3.45** | **3.35** | **4.40** | **3.45** |

Weighted score = Σ(Weight × Score) / 100.  
For Scrum: (20×5 + 20×5 + 15×5 + 20×4 + 10×4 + 15×3) / 100 = **4.40/5**.

## 5. Selected model and justification
**Scrum Agile** is selected with the highest score of 4.40/5. It supports changing requirements through the product backlog, early working releases, user feedback, sprint-level risk management and team collaboration.

## 6. Tailoring Scrum
- Sprint length: two weeks.
- Sprint 0: one-week prototyping phase.
- Ceremonies: Sprint Planning, Daily Scrum, Sprint Review and Sprint Retrospective.
- Sprint 1: Citizen registration and login.
- Sprint 2: E-waste listing and pickup requests.
- Sprint 3: Collector dashboard and pickup scheduling.
- Sprint 4: Pickup routing and recycler management.
- Sprint 5: Credit points and payment gateway integration.
- Sprint 6: Testing, integration and final improvements.

**Tools:** Google Docs/MS Word, LibreOffice Calc/MS Excel, draw.io, GitHub and GitHub Projects.

**Expected artefacts:** Product backlog, sprint backlog, working increments, UML diagrams, sprint review reports and testing documentation.

## 7. Risks and mitigation

| Risk | Mitigation |
|---|---|
| Frequent requirement changes | Maintain and prioritize the product backlog. |
| Payment gateway difficulties | Test early in a suitable test environment. |
| Incorrect pickup route planning | Test with sample locations. |
| Poor team communication | Conduct Daily Scrum meetings and update the board. |
| Incomplete documentation | Update documentation after every sprint. |
| Sprint delays | Assign responsibilities and monitor progress. |

## 8. Result
Six process models were evaluated using a weighted decision matrix. Scrum achieved the highest score of **4.40/5** and was selected because it supports changing requirements, early delivery, continuous feedback and effective teamwork.

## AI-use declaration
AI tools were used for limited suggestions, clarification of software engineering concepts and guidance. The project analysis, decisions and final work were reviewed and completed independently by the student.
