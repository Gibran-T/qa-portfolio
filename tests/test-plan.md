# Master Test Plan — QA Portfolio

## Document Information

| Field | Value |
|---|---|
| Author | Thiago Gibran |
| Version | 2.0 |
| Last Updated | April 2026 |
| Status | Active |

---

## 1. Introduction

This master test plan defines the QA strategy, scope, approach, and execution framework across all projects in this portfolio. It demonstrates professional test planning capability applicable to ERP, WMS, and Healthcare systems.

---

## 2. Test Scope

### In Scope

| Project | Modules | Test Types |
|---|---|---|
| ERP Business Simulator | Procurement, Inventory, Sales, Finance | Functional, API, Regression |
| WMS Workflow Simulator | Receiving, Putaway, Picking, Dispatch | Functional, Boundary, API |
| Healthcare LIMS | Patient Registration, Test Ordering, Results | Functional, Critical Path, API |
| Automation Framework | API endpoints (JSONPlaceholder) | Automated, Regression |

### Out of Scope

- Performance and load testing
- Security penetration testing
- UI/UX visual regression testing

---

## 3. Test Approach

### Risk-Based Prioritization

Testing effort is allocated based on business risk:

| Risk Level | Criteria | Test Priority |
|---|---|---|
| Critical | Patient safety, financial integrity | Immediate — block release |
| High | Core workflow failures, data loss | High priority — resolve before release |
| Medium | Non-critical feature failures | Resolve in next sprint |
| Low | Minor UI issues, cosmetic defects | Resolve when possible |

### Test Types Applied

**Functional Testing** validates that each feature behaves according to documented requirements. Every module in all three projects has a dedicated functional test suite.

**Boundary Value Analysis** targets the edges of valid input ranges — zero quantities, maximum capacities, and negative values — where systems most commonly fail silently.

**Negative Testing** verifies that the system rejects invalid inputs gracefully, with clear error messages and no data corruption.

**API Testing** validates REST endpoints for correct status codes, response schemas, and error handling using both manual Postman collections and automated pytest suites.

**Regression Testing** ensures that new changes do not break previously validated functionality. The regression suite is executed after every significant change.

---

## 4. Entry and Exit Criteria

### Entry Criteria

- Test environment is stable and accessible
- Test data has been prepared and seeded
- Requirements have been reviewed and signed off
- All critical defects from previous cycle are resolved

### Exit Criteria

- All Critical and High severity defects are resolved and verified
- Regression suite passes at 100%
- Test coverage exceeds 90% for core workflows
- Test summary report has been produced

---

## 5. Defect Management

| Severity | Description | Response Time |
|---|---|---|
| Critical | System crash, patient safety risk, data loss | Immediate — same day |
| High | Core workflow broken, incorrect business logic | Within 24 hours |
| Medium | Feature partially broken, workaround exists | Within sprint |
| Low | Minor issue, cosmetic, low business impact | Backlog |

---

## 6. Test Deliverables

- Test Plan (this document)
- Functional Test Cases per module
- API Test Collection (Postman + pytest)
- Bug Reports with reproduction steps
- Regression Suite
- Test Summary Report

---

## 7. April 2026 Updates

- Added master test plan covering all 3 domain projects
- Expanded risk-based prioritization framework
- Added defect severity classification table
- Aligned entry/exit criteria across all projects
