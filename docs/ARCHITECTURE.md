# Placement.pk — Job & Internship Portal
## Technical Design Document (RFC) & Database Architecture

| Field | Detail |
|---|---|
| **Task ID** | PK-FS-W1-02 |
| **Author** | _Your Name_ |
| **Reviewers** | Product Manager, Senior Engineer |
| **Status** | Proposed, awaiting review |
| **Version** | 1.0 |
| **Stack** | Laravel · Inertia.js · Vue 3 · MySQL (InnoDB) |

---

## Contents
1. Executive Summary
2. Requirement Analysis and Scope
3. RBAC Permission Matrix
4. Database Design
5. System Architecture
6. Security and Data Integrity
7. Six-Week Implementation Plan
8. Risks and Mitigations
9. Synthetic Dataset Plan
10. Acceptance Criteria and Open Questions

---

## 1. Executive Summary

Placement.pk connects **Candidates** with **Employers** offering jobs and internships, under **Admin** governance. This document fixes the data model, access boundaries and delivery milestones before implementation begins.

**Design goals**
- **Integrity first:** business rules are enforced by the database as well as by application code.
- **Least privilege:** every action is authorised through a Laravel Policy.
- **Auditability:** every application status change is permanently recorded.
- **Predictable performance:** indexes are designed around known queries.

**Out of scope for this release:** payments, live chat, AI matching and native mobile apps.

---

## 2. Requirement Analysis and Scope

**M** = Mandatory (MVP) · **S** = Stretch (only after every M item is complete)

| # | Module | Persona | User story | Priority |
|---|---|---|---|---|
| 1 | Authentication & Roles | All | As a user, I want to register and log in so that I see features for my role. | M |
| | | All | As a user, I want to reset my password so that I can recover my account. | M |
| 2 | Candidate Profile | Candidate | As a candidate, I want to build a profile and upload a CV so that employers can assess me. | M |
| 3 | Company Management | Employer | As an employer, I want to create a company profile so that I can publish opportunities. | M |
| | | Admin | As an admin, I want to verify companies so that candidates are protected from fraud. | M |
| 4 | Opportunity Management | Employer | As an employer, I want to create, publish and close jobs or internships. | M |
| 5 | Skills Taxonomy | Admin | As an admin, I want to manage a skill list so that matching stays consistent. | M |
| | | Candidate | As a candidate, I want to tag my skills so that I can be discovered. | M |
| 6 | Search & Filtering | Candidate | As a candidate, I want to filter opportunities by type, city, skill and keyword. | M |
| 7 | Applications | Candidate | As a candidate, I want to apply once and withdraw if needed. | M |
| 8 | Application Tracking | Employer | As an employer, I want to move applicants through stages with notes. | M |
| | | Candidate | As a candidate, I want to see my status timeline. | M |
| 9 | Notifications | Candidate, Employer | As a user, I want to be notified about relevant application events. | M (in-app), S (email) |
| 10 | Candidate Search | Employer | As a verified employer, I want to search discoverable candidates by skill, city and experience. | S |
| 11 | Admin Moderation | Admin | As an admin, I want to suspend users and remove listings that break policy. | M |
| 12 | Activity Logs & Reporting | Admin | As an admin, I want an audit trail of sensitive actions. | M (logs), S (dashboard) |

---

## 3. RBAC Permission Matrix

Roles are stored in `users.role`. **Own** means the record belongs to the user or the user's company.

| Capability | Candidate | Employer | Admin |
|---|---|---|---|
| Browse published opportunities | ✅ | ✅ | ✅ |
| Edit candidate profile and skills | Own | ❌ | ❌ |
| View a candidate profile | Own | Applicants to own listings ¹ | ✅ |
| Create or edit company | ❌ | Own | Moderate |
| Verify company | ❌ | ❌ | ✅ |
| Create, edit, close opportunity | ❌ | Own (verified to publish) | Moderate |
| Apply to opportunity | ✅ | ❌ | ❌ |
| Withdraw application | Own | ❌ | ❌ |
| View applications | Own | Own listings | ✅ |
| Change application status | ❌ | Own listings | ❌ |
| Manage skills | ❌ | ❌ | ✅ |
| Suspend users | ❌ | ❌ | ✅ |
| View activity logs | ❌ | ❌ | ✅ |

¹ With the stretch Candidate Search module, verified employers may also view profiles marked `is_discoverable`.

Public registration offers only the Candidate and Employer roles. Admin accounts are created by seeder or by an existing admin.

---

## 4. Database Design

### 4.1 Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o| candidate_profiles : has
    users ||--o| companies : owns
    companies ||--o{ opportunities : publishes
    opportunities ||--o{ opportunity_skill : requires
    skills ||--o{ opportunity_skill : tagged_in
    candidate_profiles ||--o{ candidate_skill : possesses
    skills ||--o{ candidate_skill : held_by
    opportunities ||--o{ applications : receives
    candidate_profiles ||--o{ applications : submits
    applications ||--o{ application_status_histories : records
    users ||--o{ application_status_histories : changes
    users ||--o{ notifications : receives
    users |o--o{ activity_logs : performs

    users {
        bigint id PK
        string name
        string email UK
        string password
        enum role
        enum status
    }
    candidate_profiles {
        bigint id PK
        bigint user_id FK, UK
        string headline
        string city
        tinyint experience_years
        string resume_path
        boolean is_discoverable
    }
    companies {
        bigint id PK
        bigint owner_id FK, UK
        string name
        string slug UK
        string city
        enum verification_status
    }
    opportunities {
        bigint id PK
        bigint company_id FK
        string title
        string slug UK
        text description
        enum type
        enum work_mode
        string city
        enum status
        date deadline
    }
    skills {
        bigint id PK
        string name UK
        string slug UK
    }
    opportunity_skill {
        bigint opportunity_id PK, FK
        bigint skill_id PK, FK
        boolean is_required
    }
    candidate_skill {
        bigint candidate_id PK, FK
        bigint skill_id PK, FK
        enum proficiency
    }
    applications {
        bigint id PK
        bigint opportunity_id FK
        bigint candidate_id FK
        text cover_letter
        string resume_path
        enum status
        timestamp applied_at
    }
    application_status_histories {
        bigint id PK
        bigint application_id FK
        enum from_status
        enum to_status
        bigint changed_by FK
        text note
        timestamp created_at
    }
    notifications {
        uuid id PK
        string type
        string notifiable_type
        bigint notifiable_id
        json data
        timestamp read_at
    }
    activity_logs {
        bigint id PK
        bigint user_id FK
        string action
        string subject_type
        bigint subject_id
        json properties
        timestamp created_at
    }
```

All main tables carry Laravel timestamps unless noted. `applications.candidate_id` references `candidate_profiles.id`.

### 4.2 Keys, Constraints and Delete Rules

| Table | Constraint | Delete behaviour |
|---|---|---|
| `users` | `UNIQUE(email)` | Deactivated through `status`, not deleted |
| `candidate_profiles` | `UNIQUE(user_id)` | Restrict |
| `companies` | `UNIQUE(owner_id)`, `UNIQUE(slug)` | Restrict |
| `opportunities` | `UNIQUE(slug)`, FK `company_id` | Soft delete |
| `skills` | `UNIQUE(name)`, `UNIQUE(slug)` | Restrict while in use |
| `opportunity_skill` | `PK(opportunity_id, skill_id)` | Cascade from opportunity |
| `candidate_skill` | `PK(candidate_id, skill_id)` | Cascade from profile |
| `applications` | **`UNIQUE(opportunity_id, candidate_id)`** | Restrict, withdrawn through `status` |
| `application_status_histories` | FKs to application and user | Restrict, append-only |
| `activity_logs` | Nullable FK `user_id` | Set null, append-only |

### 4.3 Indexing Strategy

| Index | Query it serves |
|---|---|
| `opportunities (status, type, city, published_at)` | Public listing filtered by type and city, newest first |
| `opportunities (status, published_at)` | Default public listing |
| `opportunities (company_id, status)` | Employer dashboard |
| `opportunities FULLTEXT(title, description)` | Keyword search |
| `opportunity_skill (skill_id, opportunity_id)` | Opportunities by skill |
| `candidate_profiles (is_discoverable, city, experience_years)` | Candidate search |
| `candidate_skill (skill_id, candidate_id)` | Candidates by skill |
| `applications (opportunity_id, status, applied_at)` | Employer applicant pipeline |
| `applications (candidate_id, applied_at)` | "My applications" page |
| `application_status_histories (application_id, created_at)` | Status timeline |
| `notifications (notifiable_type, notifiable_id, read_at)` | Unread notifications |
| `activity_logs (subject_type, subject_id, created_at)` | Audit trail of one record |

Composite indexes follow the **leftmost-prefix rule**. They will be validated with `EXPLAIN` against seeded data.

### 4.4 Normalisation (3NF)

- **1NF:** skills are stored in pivot tables, never as comma-separated text.
- **2NF:** pivot attributes depend on the whole composite key.
- **3NF:** company details live only in `companies`, not repeated in opportunities.

**Deliberate decisions**
- `applications.status` duplicates the latest history entry for fast filtering. Both are written in **one transaction**.
- `applications.resume_path` is a snapshot of the CV submitted at that time.
- `notifications` and `activity_logs` use polymorphic references, so integrity of the subject is handled by the application.

### 4.5 Application Lifecycle

```mermaid
stateDiagram-v2
    [*] --> submitted
    submitted --> under_review
    under_review --> shortlisted
    shortlisted --> interview
    interview --> offered
    offered --> hired
    submitted --> rejected
    under_review --> rejected
    shortlisted --> rejected
    interview --> rejected
    offered --> rejected
    submitted --> withdrawn
    under_review --> withdrawn
    shortlisted --> withdrawn
    interview --> withdrawn
    offered --> withdrawn
```

The first history row has `from_status = NULL`. Invalid transitions are rejected by the service layer.

---

## 5. System Architecture

### 5.1 Request Flow

```mermaid
flowchart TD
    B[Browser with Vue 3 pages] --> W[Inertia web routes]
    X[API clients] --> A[REST API under /api/v1]
    W --> M[Middleware and Form Requests]
    A --> M
    M --> C[Thin Controllers]
    C --> P[Laravel Policies]
    C --> S[Service classes]
    S --> D[(MySQL)]
    S --> Q[Queued Jobs after commit]
    Q --> N[In-app and email notifications]
```

| Layer | Responsibility |
|---|---|
| Vue 3 pages | Presentation and interaction, no business rules |
| Controllers | Receive request, authorise, delegate, respond |
| Form Requests | Input validation |
| Policies | Role and ownership checks |
| Services | Business logic and transactions, e.g. `ApplicationService` |
| Queued Jobs | Email and other slow work |

Web and API controllers share the same services, so rules are written once.

### 5.2 Core API Endpoints

| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/v1/opportunities` | Public |
| GET | `/api/v1/opportunities/{slug}` | Public |
| POST | `/api/v1/opportunities` | Employer |
| POST | `/api/v1/opportunities/{id}/applications` | Candidate |
| GET | `/api/v1/me/applications` | Candidate |
| PATCH | `/api/v1/applications/{id}/status` | Owning employer |
| PATCH | `/api/v1/applications/{id}/withdraw` | Owning candidate |

API authentication uses Laravel Sanctum.

---

## 6. Security and Data Integrity

**Duplicate applications** are blocked at three levels:
1. The UI disables the Apply button after submission.
2. The service checks for an existing application and an open deadline.
3. The composite unique key stops concurrent requests. The resulting exception is returned as a friendly `409 Conflict`.

**Additional controls**
- Passwords are hashed; login and apply routes are rate-limited.
- CVs are stored on a private disk, limited by type and size, and downloaded only after a Policy check.
- Models define explicit `$fillable` fields; `role` and verification fields are never mass-assignable.
- CSRF protection applies to all web forms.

---

## 7. Six-Week Implementation Plan

| Week | Focus | Deliverable | Exit criterion |
|---|---|---|---|
| 1 | Setup and planning | Repository, this RFC, ERD | Design approved |
| 2 | Foundation | Migrations, models, seeders, authentication, roles | `migrate:fresh --seed` succeeds |
| 3 | Core modules | Profiles, companies, skills, opportunities | CRUD protected by Policies |
| 4 | Hiring workflow | Search, applications, status history | Duplicate and permission tests pass |
| 5 | Platform services | Notifications, queues, admin, logs, REST API | End-to-end flow works |
| 6 | Quality and release | Testing, performance, documentation, demo | All Mandatory items complete |

---

## 8. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Scope creep | Missed deadline | Stretch work starts only after all Mandatory items pass |
| Duplicate apply race condition | Corrupt data | Composite unique key plus concurrency-safe error handling |
| Broken access control | Data exposure | Policy on every action, with negative tests |
| Slow search | Poor experience | Planned indexes, pagination, eager loading, `EXPLAIN` |
| Queue failures | Lost notifications | Retries with backoff and failed-job monitoring |
| Schema changes mid-project | Rework | Early review and versioned migrations |

---

## 9. Synthetic Dataset Plan

No real personal data will be used. Laravel factories and seeders will generate:

| Entity | Volume |
|---|---|
| Admins | 2 |
| Employers and companies | 30 |
| Candidates | 500 |
| Skills | 80 |
| Opportunities | 300 |
| Applications | 3,000 |

Emails use the `example.com` domain. Data includes mixed statuses, expired deadlines and unverified companies to exercise edge cases.

---

## 10. Acceptance Criteria and Open Questions

| Criterion | Where addressed |
|---|---|
| Duplicate applications prevented at database level | §4.2, §6 |
| Indexing for candidate search and opportunity filtering | §4.3 |
| Clear RBAC matrix | §3 |

**Open questions for reviewers**
1. Can a company have more than one recruiter? Version 1 assumes one owner per company.
2. May a candidate re-apply after withdrawing? Version 1 does not allow it.
3. Must admin approve each listing, or is company verification sufficient? Version 1 assumes verification is sufficient.
