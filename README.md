# 🛡️ Insurance Claim Processing System

A web-based system that digitises the whole insurance claim journey — **claim registration → document upload → officer verification → survey → approval/rejection → settlement payment → status tracking** — replacing slow, paper-based branch processing.

Built following the five software-engineering phases: **Communication → Planning → Modeling → Construction → Testing & Deployment**.

---

## 📌 Table of Contents
1. [Problem Statement](#-problem-statement)
2. [Features](#-features)
3. [Stakeholders & Roles](#-stakeholders--roles)
4. [System Workflow](#-system-workflow)
5. [Claim Status Life Cycle](#-claim-status-life-cycle)
6. [Settlement Calculation](#-settlement-calculation)
7. [Tech Stack](#-tech-stack)
8. [Project Structure](#-project-structure)
9. [Database Design](#-database-design)
10. [Getting Started](#-getting-started)
11. [API Reference](#-api-reference)
12. [Testing](#-testing)
13. [Diagrams](#-diagrams)
14. [Project Plan & Risks](#-project-plan--risks)
15. [Deployment Checklist](#-deployment-checklist)
16. [Scope & Future Work](#-scope--future-work)

> 📄 Key source code is collected in [SOURCE_CODE_SNIPPETS.md](SOURCE_CODE_SNIPPETS.md).

---

## ❗ Problem Statement
In the traditional process, policyholders submit paper claim forms at a branch, and officers verify policy, documents and loss manually before several approvals. This causes:

- Delay in claim registration and settlement
- Lost or misplaced documents
- Manual errors in coverage checks and settlement calculation
- Difficulty detecting duplicate or fraudulent claims
- No status visibility for policyholders
- Hard-to-generate claim reports

## ✨ Features
- 🔐 **Secure login** with JWT and **role-based access control** (5 roles)
- 📝 **Claim registration** against an active policy, with auto-generated claim number
- 📎 **Document upload** (bills, reports, photographs)
- 🔎 **Policy & coverage verification** (status and loss date within cover period)
- 🧑‍🔧 **Surveyor assignment** and survey reports with assessed loss
- ✅ **Approval / rejection** with reason, and **appeal** of rejected claims
- 💰 **Automatic settlement calculation** and payment recording
- 🕵️ **Duplicate-claim detection**
- 📜 **Audit trail** — every status change stored with user and time
- 📊 Claim tracking and reports

## 👥 Stakeholders & Roles
| Role | What they can do |
|------|------------------|
| **Policyholder** | Login, register claim, upload documents, track status, appeal rejected claim |
| **Claims Officer** | Verify coverage & documents, request more documents, assign surveyor, approve/reject |
| **Surveyor** | View assigned inspections, record loss details, submit survey report |
| **Finance Officer** | Calculate settlement, process payout, generate receipt |
| **Administrator** | Manage users, claim rules & limits, monitor claims, generate reports |

## 🔄 System Workflow
```
Policyholder Login
      ↓
Register Claim  →  Policy & Coverage Verification
      ↓
Upload Documents  →  Document Verification (Claims Officer)
      ↓
Surveyor Inspection (if required)
      ↓
Claim Review  →  Approved / Rejected (appeal possible)
      ↓
Settlement Calculation  →  Payment
      ↓
Notification to Policyholder  →  Claim Closed & Records Stored
```

## 🚦 Claim Status Life Cycle
| Status | Meaning |
|--------|---------|
| `Registered` | Claim submitted and claim number generated |
| `Under Review` | Documents being verified by the claims officer |
| `Survey Pending` | Surveyor assigned to assess the loss |
| `Approved` | Claim accepted and settlement amount decided |
| `Rejected` | Claim declined with a reason; appeal is possible |
| `Settled` | Payment completed and claim closed |

Allowed transitions are enforced in code:
`Registered → Under Review → (Survey Pending ⇄ Under Review) → Approved / Rejected → Settled`, and `Rejected → Under Review` on appeal.

## 💰 Settlement Calculation
```
Settlement Amount = Minimum(Approved Loss, Sum Insured) − Deductible
```
**Example (Motor Insurance):**

| Claim Amount | Approved Loss | Sum Insured | Deductible | Settlement |
|--------------|---------------|-------------|------------|------------|
| ₹80,000 | ₹80,000 | ₹5,00,000 | ₹5,000 | **₹75,000** |

## 🧰 Tech Stack
| Component | Technology |
|-----------|------------|
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Backend | Python (Flask) |
| Database | MySQL (SQLite used for tests) |
| File Storage | Local folder / cloud storage for claim documents |
| Authentication | JWT + Role-Based Access Control |
| Testing | Pytest (API), Postman, Selenium (UI) |
| Version Control | Git / GitHub |
| Deployment | Cloud server (HTTPS) |

## 📁 Project Structure
```
insurance-claim-processing-system/
├── icps/
│   ├── __init__.py        # Flask app factory
│   ├── models.py          # SQLAlchemy models
│   ├── auth.py            # JWT login + role_required decorator
│   ├── claims.py          # Claim endpoints + status workflow
│   └── settlement.py      # Settlement calculation
├── tests/
│   └── test_icps.py       # Automated tests (maps to TC01–TC12)
├── img/                   # UML / ER diagrams
├── schema.sql             # MySQL schema
├── run.py                 # App entry point
├── requirements.txt
├── SOURCE_CODE_SNIPPETS.md
└── README.md
```

## 🗄️ Database Design
Main tables: `POLICYHOLDER`, `POLICY`, `CLAIM`, `CLAIM_DOCUMENT`, `CLAIMS_OFFICER`, `SURVEYOR`, `SURVEY_REPORT`, `PAYMENT`.
Supporting tables added for implementation: `APP_USER` (login + role) and `CLAIM_STATUS_LOG` (audit trail).

| Table | Key attributes |
|-------|----------------|
| POLICYHOLDER | Holder_ID, Name, Phone, Email, Address |
| POLICY | Policy_ID, Holder_ID, Policy_Type, Sum_Insured, Start_Date, End_Date, Status |
| CLAIM | Claim_ID, Policy_ID, Officer_ID, Claim_Date, Loss_Date, Claim_Amount, Description, Claim_Status |
| CLAIM_DOCUMENT | Document_ID, Claim_ID, Doc_Type, File_Path, Upload_Date |
| CLAIMS_OFFICER | Officer_ID, Name, Department, Approval_Limit |
| SURVEYOR | Surveyor_ID, Name, License_No, Phone |
| SURVEY_REPORT | Report_ID, Claim_ID, Surveyor_ID, Survey_Date, Assessed_Loss, Remarks |
| PAYMENT | Payment_ID, Claim_ID, Amount, Pay_Date, Mode, Payment_Status |

> `Deductible` is stored on `POLICY` so the settlement formula can be computed automatically. Full DDL is in [`schema.sql`](schema.sql); see the ER diagram below.

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- MySQL 8 (optional for local trials — see below)

### Installation
```bash
git clone https://github.com/<your-username>/insurance-claim-processing-system.git
cd insurance-claim-processing-system

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Configure the database
```bash
mysql -u root -p -e "CREATE DATABASE icps;"
mysql -u root -p icps < schema.sql
```
Then edit `SQLALCHEMY_DATABASE_URI` and `SECRET_KEY` in `icps/__init__.py` (or pass them to `create_app({...})`).

> Quick local try-out without MySQL: `create_app({"SQLALCHEMY_DATABASE_URI": "sqlite:///icps.db"})`.

### Run
```bash
python run.py
# API available at http://127.0.0.1:5000
```

## 🔌 API Reference
All endpoints except register/login need `Authorization: Bearer <token>`.

| Method | Endpoint | Role | Purpose |
|--------|----------|------|---------|
| POST | `/api/auth/register` | public | Create a user |
| POST | `/api/auth/login` | public | Get a JWT |
| POST | `/api/claims` | policyholder | Register a claim |
| POST | `/api/claims/<id>/documents` | policyholder | Upload a document |
| POST | `/api/claims/<id>/review` | officer | `start`, `survey`, `approve`, `reject` |
| POST | `/api/claims/<id>/survey-report` | surveyor | Submit survey report |
| POST | `/api/claims/<id>/appeal` | policyholder | Appeal a rejected claim |
| POST | `/api/claims/<id>/settle` | finance | Calculate & record payment |
| GET | `/api/claims/<id>` | any logged-in | Track status + history |

**Example – register a claim**
```bash
curl -X POST http://127.0.0.1:5000/api/claims \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"policy_id": 1, "loss_date": "2026-11-28", "claim_amount": 80000, "description": "Car accident"}'
```

## 🧪 Testing
```bash
pytest -v
```
The automated tests cover the sample cases from the project document:

| ID | Test case | Expected result |
|----|-----------|-----------------|
| TC01 | Valid username/password | Login successful |
| TC02 | Invalid password | Error message |
| TC03 | Register claim for active policy | Claim number generated |
| TC04 | Register claim for expired policy | Claim rejected with message |
| TC05 | Upload claim documents | Documents saved and listed |
| TC06 | Submit claim with missing documents | Request for additional documents |
| TC07 | Assign surveyor | Survey task created |
| TC08 | Approve claim | Status changes to Approved |
| TC09 | Calculate settlement | Correct amount calculated |
| TC10 | Process payment | Payment recorded; claim Settled |
| TC11 | Policyholder tracks claim | Correct status displayed |
| TC12 | Unauthorized user accesses page | Access denied |

Pytest covers TC01–TC05 and TC07–TC12. TC06 (request additional documents) is a UI/notification flow that is not yet implemented in the API.

## 📐 Diagrams

**Use Case Diagram** — five actors and their functions
![Use Case Diagram](img/usecase.png)

**Sequence Diagram** — message flow from submission to settlement
![Sequence Diagram](img/sequence.png)

**Activity Diagram** — flow from submission to settlement or rejection
![Activity Diagram](img/activity.png)

**ER Diagram** — entities, attributes and relationships
![ER Diagram](img/er.png)

**Class Diagram** — classes, attributes, operations and relationships
![Class Diagram](img/classd.png)

## 📅 Project Plan & Risks

| Activity | Duration |
|----------|----------|
| Communication & Requirements | 1 week |
| Planning | 1 week |
| Modeling & Design | 1 week |
| Construction | 3 weeks |
| Testing | 1 week |
| Deployment | 1 week |
| **Total** | **8 weeks** |

| Risk | Impact | Mitigation |
|------|--------|------------|
| Data loss | High | Regular database and document backup |
| Unauthorized access | High | Authentication and role-based access |
| Fraudulent claims | High | Duplicate checks and officer verification |
| Incorrect settlement amount | High | Validation rules and tested calculation |
| Delay in claim processing | Medium | Status tracking and automatic reminders |
| Server failure | High | Backup server / cloud deployment |
| Requirement changes | Medium | Flexible system design |

## 🚢 Deployment Checklist
1. Complete development and system testing
2. Create the production database and configure the web/application server
3. Upload the application and connect it to the database
4. Configure document storage, authentication and the administrator account
5. Add policies, claims officers, surveyors and finance officers
6. Enable HTTPS and access controls
7. Perform final acceptance testing and train staff
8. Launch, monitor performance, and schedule regular database backups

## 🎯 Scope & Future Work
**Included:** policy lookup, claim registration, document upload/verification, surveyor assignment, approval/rejection, settlement & payment, notifications, reports, authentication.

**Not in the initial version (future):** policy issuance & renewal, AI-based fraud detection, mobile app, hospital/garage integration.

**Non-functional goals:** security, availability, scalability, performance, reliability, usability, auditability, privacy.

## 🤝 Contributing
Fork the repo, create a feature branch, commit your changes and open a pull request.

## 📄 License
Released under the MIT License (add a `LICENSE` file before publishing).
