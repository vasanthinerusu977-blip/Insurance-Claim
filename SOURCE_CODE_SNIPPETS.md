# Source Code Snippets — Insurance Claim Processing System

Key source code for the project (Flask + SQLAlchemy + MySQL). Every snippet below is the real file from this repository, and the test suite in section 9 passes against it.

| # | Snippet | File |
|---|---------|------|
| 1 | Database schema | `schema.sql` |
| 2 | App factory | `icps/__init__.py` |
| 3 | Models | `icps/models.py` |
| 4 | Authentication & role-based access | `icps/auth.py` |
| 5 | Settlement calculation | `icps/settlement.py` |
| 6 | Claim workflow & endpoints | `icps/claims.py` |
| 7 | Entry point | `run.py` |
| 8 | Dependencies | `requirements.txt` |
| 9 | Automated tests | `tests/test_icps.py` |

---

## 1. Database Schema (MySQL)

Eight core tables from the design plus `claim_status_log` (audit trail) and `app_user` (login and roles).

`schema.sql`

```sql
-- Insurance Claim Processing System : MySQL schema
CREATE TABLE policyholder (
  holder_id INT AUTO_INCREMENT PRIMARY KEY,
  name      VARCHAR(100) NOT NULL,
  phone     VARCHAR(15),
  email     VARCHAR(120) UNIQUE,
  address   VARCHAR(255)
);

CREATE TABLE policy (
  policy_id   INT AUTO_INCREMENT PRIMARY KEY,
  holder_id   INT NOT NULL,
  policy_type VARCHAR(40) NOT NULL,
  sum_insured DECIMAL(12,2) NOT NULL,
  deductible  DECIMAL(12,2) NOT NULL DEFAULT 0,
  start_date  DATE NOT NULL,
  end_date    DATE NOT NULL,
  status      ENUM('Active','Expired','Cancelled') DEFAULT 'Active',
  FOREIGN KEY (holder_id) REFERENCES policyholder(holder_id)
);

CREATE TABLE claims_officer (
  officer_id     INT AUTO_INCREMENT PRIMARY KEY,
  name           VARCHAR(100) NOT NULL,
  department     VARCHAR(60),
  approval_limit DECIMAL(12,2) NOT NULL
);

CREATE TABLE surveyor (
  surveyor_id INT AUTO_INCREMENT PRIMARY KEY,
  name        VARCHAR(100) NOT NULL,
  license_no  VARCHAR(40) UNIQUE NOT NULL,
  phone       VARCHAR(15)
);

CREATE TABLE claim (
  claim_id     INT AUTO_INCREMENT PRIMARY KEY,
  claim_no     VARCHAR(20) UNIQUE NOT NULL,
  policy_id    INT NOT NULL,
  officer_id   INT NULL,
  claim_date   DATE NOT NULL,
  loss_date    DATE NOT NULL,
  claim_amount DECIMAL(12,2) NOT NULL,
  description  TEXT,
  claim_status ENUM('Registered','Under Review','Survey Pending',
                    'Approved','Rejected','Settled') DEFAULT 'Registered',
  reject_reason VARCHAR(255),
  FOREIGN KEY (policy_id)  REFERENCES policy(policy_id),
  FOREIGN KEY (officer_id) REFERENCES claims_officer(officer_id)
);

CREATE TABLE claim_document (
  document_id INT AUTO_INCREMENT PRIMARY KEY,
  claim_id    INT NOT NULL,
  doc_type    VARCHAR(40) NOT NULL,
  file_path   VARCHAR(255) NOT NULL,
  upload_date DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (claim_id) REFERENCES claim(claim_id)
);

CREATE TABLE survey_report (
  report_id     INT AUTO_INCREMENT PRIMARY KEY,
  claim_id      INT NOT NULL,
  surveyor_id   INT NOT NULL,
  survey_date   DATE,
  assessed_loss DECIMAL(12,2),
  remarks       TEXT,
  FOREIGN KEY (claim_id)    REFERENCES claim(claim_id),
  FOREIGN KEY (surveyor_id) REFERENCES surveyor(surveyor_id)
);

CREATE TABLE payment (
  payment_id     INT AUTO_INCREMENT PRIMARY KEY,
  claim_id       INT NOT NULL,
  amount         DECIMAL(12,2) NOT NULL,
  pay_date       DATETIME DEFAULT CURRENT_TIMESTAMP,
  mode           ENUM('NEFT','UPI','Cheque') NOT NULL,
  payment_status ENUM('Pending','Paid','Failed') DEFAULT 'Pending',
  FOREIGN KEY (claim_id) REFERENCES claim(claim_id)
);

-- Auditability: every status change is logged with user and time
CREATE TABLE claim_status_log (
  log_id     INT AUTO_INCREMENT PRIMARY KEY,
  claim_id   INT NOT NULL,
  old_status VARCHAR(20),
  new_status VARCHAR(20) NOT NULL,
  changed_by INT NOT NULL,
  changed_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (claim_id) REFERENCES claim(claim_id)
);

CREATE TABLE app_user (
  user_id       INT AUTO_INCREMENT PRIMARY KEY,
  username      VARCHAR(50) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role          ENUM('policyholder','officer','surveyor','finance','admin') NOT NULL,
  holder_id     INT NULL,
  FOREIGN KEY (holder_id) REFERENCES policyholder(holder_id)
);
```

## 2. Application Factory

Creates the Flask app, connects the database and registers the auth and claims blueprints.

`icps/__init__.py`

```python
from flask import Flask
from .models import db


def create_app(config=None):
    app = Flask(__name__)
    app.config.update(
        SQLALCHEMY_DATABASE_URI="mysql+pymysql://user:password@localhost/icps",
        SECRET_KEY="change-me-to-a-long-random-secret-key-0123456789",
        UPLOAD_FOLDER="uploads",
    )
    if config:
        app.config.update(config)

    db.init_app(app)

    from .auth import auth_bp
    from .claims import claims_bp
    app.register_blueprint(auth_bp, url_prefix="/api/auth")
    app.register_blueprint(claims_bp, url_prefix="/api/claims")

    with app.app_context():
        db.create_all()
    return app
```

## 3. Models

SQLAlchemy models for each table. `Policy.covers()` is the active-policy and cover-period check used at claim registration.

`icps/models.py`

```python
from datetime import datetime
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()

STATUSES = ["Registered", "Under Review", "Survey Pending",
            "Approved", "Rejected", "Settled"]


class Policyholder(db.Model):
    __tablename__ = "policyholder"
    holder_id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    phone = db.Column(db.String(15))
    email = db.Column(db.String(120), unique=True)
    address = db.Column(db.String(255))


class Policy(db.Model):
    __tablename__ = "policy"
    policy_id = db.Column(db.Integer, primary_key=True)
    holder_id = db.Column(db.ForeignKey("policyholder.holder_id"), nullable=False)
    policy_type = db.Column(db.String(40), nullable=False)
    sum_insured = db.Column(db.Numeric(12, 2), nullable=False)
    deductible = db.Column(db.Numeric(12, 2), nullable=False, default=0)
    start_date = db.Column(db.Date, nullable=False)
    end_date = db.Column(db.Date, nullable=False)
    status = db.Column(db.String(12), default="Active")

    def covers(self, loss_date):
        """Policy must be Active and the loss must fall inside the cover period."""
        return self.status == "Active" and self.start_date <= loss_date <= self.end_date


class ClaimsOfficer(db.Model):
    __tablename__ = "claims_officer"
    officer_id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    department = db.Column(db.String(60))
    approval_limit = db.Column(db.Numeric(12, 2), nullable=False)


class Surveyor(db.Model):
    __tablename__ = "surveyor"
    surveyor_id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    license_no = db.Column(db.String(40), unique=True, nullable=False)
    phone = db.Column(db.String(15))


class Claim(db.Model):
    __tablename__ = "claim"
    claim_id = db.Column(db.Integer, primary_key=True)
    claim_no = db.Column(db.String(20), unique=True, nullable=False)
    policy_id = db.Column(db.ForeignKey("policy.policy_id"), nullable=False)
    officer_id = db.Column(db.ForeignKey("claims_officer.officer_id"))
    claim_date = db.Column(db.Date, nullable=False)
    loss_date = db.Column(db.Date, nullable=False)
    claim_amount = db.Column(db.Numeric(12, 2), nullable=False)
    description = db.Column(db.Text)
    claim_status = db.Column(db.String(20), default="Registered")
    reject_reason = db.Column(db.String(255))
    policy = db.relationship("Policy")


class ClaimDocument(db.Model):
    __tablename__ = "claim_document"
    document_id = db.Column(db.Integer, primary_key=True)
    claim_id = db.Column(db.ForeignKey("claim.claim_id"), nullable=False)
    doc_type = db.Column(db.String(40), nullable=False)
    file_path = db.Column(db.String(255), nullable=False)
    upload_date = db.Column(db.DateTime, default=datetime.utcnow)


class SurveyReport(db.Model):
    __tablename__ = "survey_report"
    report_id = db.Column(db.Integer, primary_key=True)
    claim_id = db.Column(db.ForeignKey("claim.claim_id"), nullable=False)
    surveyor_id = db.Column(db.ForeignKey("surveyor.surveyor_id"), nullable=False)
    survey_date = db.Column(db.Date)
    assessed_loss = db.Column(db.Numeric(12, 2))
    remarks = db.Column(db.Text)


class Payment(db.Model):
    __tablename__ = "payment"
    payment_id = db.Column(db.Integer, primary_key=True)
    claim_id = db.Column(db.ForeignKey("claim.claim_id"), nullable=False)
    amount = db.Column(db.Numeric(12, 2), nullable=False)
    pay_date = db.Column(db.DateTime, default=datetime.utcnow)
    mode = db.Column(db.String(10), nullable=False)
    payment_status = db.Column(db.String(10), default="Pending")


class ClaimStatusLog(db.Model):
    __tablename__ = "claim_status_log"
    log_id = db.Column(db.Integer, primary_key=True)
    claim_id = db.Column(db.ForeignKey("claim.claim_id"), nullable=False)
    old_status = db.Column(db.String(20))
    new_status = db.Column(db.String(20), nullable=False)
    changed_by = db.Column(db.Integer, nullable=False)
    changed_at = db.Column(db.DateTime, default=datetime.utcnow)


class AppUser(db.Model):
    __tablename__ = "app_user"
    user_id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(50), unique=True, nullable=False)
    password_hash = db.Column(db.String(255), nullable=False)
    role = db.Column(db.String(12), nullable=False)
    holder_id = db.Column(db.ForeignKey("policyholder.holder_id"))
```

## 4. Authentication & Role-Based Access Control

JWT login plus the `role_required` decorator that blocks users from pages their role does not allow.

`icps/auth.py`

```python
from datetime import datetime, timedelta, timezone
from functools import wraps

import jwt
from flask import Blueprint, current_app, g, jsonify, request
from werkzeug.security import check_password_hash, generate_password_hash

from .models import AppUser, db

auth_bp = Blueprint("auth", __name__)
ROLES = {"policyholder", "officer", "surveyor", "finance", "admin"}


def make_token(user):
    payload = {
        "sub": str(user.user_id),
        "role": user.role,
        "holder_id": user.holder_id,
        "exp": datetime.now(timezone.utc) + timedelta(hours=8),
    }
    return jwt.encode(payload, current_app.config["SECRET_KEY"], algorithm="HS256")


def login_required(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        header = request.headers.get("Authorization", "")
        if not header.startswith("Bearer "):
            return jsonify(error="Missing token"), 401
        try:
            g.user = jwt.decode(header[7:], current_app.config["SECRET_KEY"],
                                algorithms=["HS256"])
        except jwt.PyJWTError:
            return jsonify(error="Invalid or expired token"), 401
        return fn(*args, **kwargs)
    return wrapper


def role_required(*roles):
    """Role-Based Access Control: only the listed roles may call the endpoint."""
    def decorator(fn):
        @wraps(fn)
        @login_required
        def wrapper(*args, **kwargs):
            if g.user["role"] not in roles:
                return jsonify(error="Access denied"), 403
            return fn(*args, **kwargs)
        return wrapper
    return decorator


@auth_bp.post("/register")
def register():
    data = request.get_json()
    if data.get("role") not in ROLES:
        return jsonify(error="Unknown role"), 400
    if AppUser.query.filter_by(username=data["username"]).first():
        return jsonify(error="Username already taken"), 409
    user = AppUser(username=data["username"],
                   password_hash=generate_password_hash(data["password"]),
                   role=data["role"], holder_id=data.get("holder_id"))
    db.session.add(user)
    db.session.commit()
    return jsonify(user_id=user.user_id), 201


@auth_bp.post("/login")
def login():
    data = request.get_json()
    user = AppUser.query.filter_by(username=data.get("username")).first()
    if not user or not check_password_hash(user.password_hash, data.get("password", "")):
        return jsonify(error="Invalid username or password"), 401
    return jsonify(token=make_token(user), role=user.role)
```

## 5. Settlement Calculation

`Settlement = min(Approved Loss, Sum Insured) − Deductible`, never below zero. Uses `Decimal` so money is exact.

`icps/settlement.py`

```python
from decimal import Decimal


def calculate_settlement(approved_loss, sum_insured, deductible):
    """Settlement Amount = min(Approved Loss, Sum Insured) - Deductible.

    Never returns a negative amount.
    """
    approved_loss, sum_insured, deductible = (
        Decimal(str(approved_loss)), Decimal(str(sum_insured)), Decimal(str(deductible)))
    return max(min(approved_loss, sum_insured) - deductible, Decimal("0"))
```

## 6. Claim Workflow & Endpoints

Claim registration with duplicate check, document upload, officer review, survey, appeal, settlement and tracking. `ALLOWED` and `change_status()` enforce the status life cycle and write the audit log.

`icps/claims.py`

```python
import os
import uuid
from datetime import date

from flask import Blueprint, current_app, g, jsonify, request
from werkzeug.utils import secure_filename

from .auth import login_required, role_required
from .models import (Claim, ClaimDocument, ClaimStatusLog, Payment, Policy,
                     Surveyor, SurveyReport, db)
from .settlement import calculate_settlement

claims_bp = Blueprint("claims", __name__)

# Claim status life cycle: Registered -> Under Review -> Survey Pending ->
# Approved / Rejected -> Settled (a Rejected claim can be appealed)
ALLOWED = {
    "Registered":     {"Under Review"},
    "Under Review":   {"Survey Pending", "Approved", "Rejected"},
    "Survey Pending": {"Under Review"},
    "Rejected":       {"Under Review"},      # appeal
    "Approved":       {"Settled"},
    "Settled":        set(),
}


def change_status(claim, new_status):
    """Validate the transition and write an audit-log row (who + when)."""
    if new_status not in ALLOWED[claim.claim_status]:
        raise ValueError(f"Cannot move claim from {claim.claim_status} to {new_status}")
    db.session.add(ClaimStatusLog(claim_id=claim.claim_id, old_status=claim.claim_status,
                                  new_status=new_status, changed_by=int(g.user["sub"])))
    claim.claim_status = new_status


def next_claim_no():
    return f"CLM-{date.today():%Y}-{uuid.uuid4().hex[:6].upper()}"


@claims_bp.post("")
@role_required("policyholder")
def register_claim():
    d = request.get_json()
    policy = db.session.get(Policy, d["policy_id"])
    if not policy or policy.holder_id != g.user["holder_id"]:
        return jsonify(error="Policy not found"), 404
    loss_date = date.fromisoformat(d["loss_date"])
    if not policy.covers(loss_date):                                  # TC04
        return jsonify(error="Policy is not active on the loss date"), 422
    claim = Claim(claim_no=next_claim_no(), policy_id=policy.policy_id,
                  claim_date=date.today(), loss_date=loss_date,
                  claim_amount=d["claim_amount"], description=d.get("description"))
    # Duplicate check: same policy + same loss date + same amount
    dup = Claim.query.filter_by(policy_id=policy.policy_id, loss_date=loss_date,
                                claim_amount=claim.claim_amount).first()
    if dup:
        return jsonify(error="Possible duplicate claim", existing=dup.claim_no), 409
    db.session.add(claim)
    db.session.commit()                                               # TC03
    return jsonify(claim_id=claim.claim_id, claim_no=claim.claim_no,
                   status=claim.claim_status), 201


@claims_bp.post("/<int:claim_id>/documents")
@role_required("policyholder")
def upload_document(claim_id):
    claim = db.get_or_404(Claim, claim_id)
    if claim.policy.holder_id != g.user["holder_id"]:
        return jsonify(error="Access denied"), 403
    f = request.files["file"]
    folder = os.path.join(current_app.config["UPLOAD_FOLDER"], str(claim_id))
    os.makedirs(folder, exist_ok=True)
    path = os.path.join(folder, f"{uuid.uuid4().hex}_{secure_filename(f.filename)}")
    f.save(path)
    doc = ClaimDocument(claim_id=claim_id, doc_type=request.form["doc_type"], file_path=path)
    db.session.add(doc)
    db.session.commit()                                               # TC05
    return jsonify(document_id=doc.document_id), 201


@claims_bp.post("/<int:claim_id>/review")
@role_required("officer")
def review_claim(claim_id):
    """Officer moves a claim into review, then approves / rejects / sends to survey."""
    claim = db.get_or_404(Claim, claim_id)
    action = request.get_json()["action"]
    try:
        if action == "start":
            claim.officer_id = request.get_json().get("officer_id")
            change_status(claim, "Under Review")
        elif action == "survey":
            db.session.add(SurveyReport(claim_id=claim_id,
                                        surveyor_id=request.get_json()["surveyor_id"]))
            change_status(claim, "Survey Pending")                    # TC07
        elif action == "approve":
            change_status(claim, "Approved")                          # TC08
        elif action == "reject":
            claim.reject_reason = request.get_json().get("reason", "Not specified")
            change_status(claim, "Rejected")
        else:
            return jsonify(error="Unknown action"), 400
    except ValueError as e:
        db.session.rollback()
        return jsonify(error=str(e)), 409
    db.session.commit()
    return jsonify(status=claim.claim_status)


@claims_bp.post("/<int:claim_id>/survey-report")
@role_required("surveyor")
def submit_survey(claim_id):
    claim = db.get_or_404(Claim, claim_id)
    d = request.get_json()
    report = SurveyReport.query.filter_by(claim_id=claim_id,
                                          surveyor_id=d["surveyor_id"]).first()
    if not report or claim.claim_status != "Survey Pending":
        return jsonify(error="No pending survey for this claim"), 404
    report.survey_date = date.today()
    report.assessed_loss = d["assessed_loss"]
    report.remarks = d.get("remarks")
    change_status(claim, "Under Review")
    db.session.commit()
    return jsonify(status=claim.claim_status)


@claims_bp.post("/<int:claim_id>/appeal")
@role_required("policyholder")
def appeal(claim_id):
    claim = db.get_or_404(Claim, claim_id)
    if claim.policy.holder_id != g.user["holder_id"]:
        return jsonify(error="Access denied"), 403
    try:
        change_status(claim, "Under Review")
    except ValueError as e:
        return jsonify(error=str(e)), 409
    db.session.commit()
    return jsonify(status=claim.claim_status)


@claims_bp.post("/<int:claim_id>/settle")
@role_required("finance")
def settle(claim_id):
    claim = db.get_or_404(Claim, claim_id)
    if claim.claim_status != "Approved":
        return jsonify(error="Only approved claims can be settled"), 409
    report = (SurveyReport.query.filter_by(claim_id=claim_id)
              .order_by(SurveyReport.report_id.desc()).first())
    approved_loss = (report.assessed_loss if report and report.assessed_loss is not None
                     else claim.claim_amount)
    amount = calculate_settlement(approved_loss, claim.policy.sum_insured,
                                  claim.policy.deductible)           # TC09
    pay = Payment(claim_id=claim_id, amount=amount, mode=request.get_json()["mode"],
                  payment_status="Paid")
    db.session.add(pay)
    change_status(claim, "Settled")                                   # TC10
    db.session.commit()
    return jsonify(payment_id=pay.payment_id, amount=str(amount), status=claim.claim_status)


@claims_bp.get("/<int:claim_id>")
@login_required
def track_claim(claim_id):
    claim = db.get_or_404(Claim, claim_id)
    # Privacy: a policyholder may only see their own claims            # TC12
    if g.user["role"] == "policyholder" and claim.policy.holder_id != g.user["holder_id"]:
        return jsonify(error="Access denied"), 403
    history = ClaimStatusLog.query.filter_by(claim_id=claim_id).order_by(ClaimStatusLog.log_id)
    return jsonify(claim_no=claim.claim_no, status=claim.claim_status,   # TC11
                   claim_amount=str(claim.claim_amount),
                   history=[{"from": h.old_status, "to": h.new_status,
                             "at": h.changed_at.isoformat()} for h in history])
```

## 7. Entry Point

Starts the development server.

`run.py`

```python
from icps import create_app

app = create_app()

if __name__ == "__main__":
    app.run(debug=True)
```

## 8. Dependencies

Install with `pip install -r requirements.txt`.

`requirements.txt`

```text
Flask>=3.0
Flask-SQLAlchemy>=3.1
PyJWT>=2.8
PyMySQL>=1.1
pytest>=8.0
```

## 9. Automated Tests

Run with `pytest -v`. Covers the full claim life cycle, expired-policy rejection, duplicate detection, invalid status transitions, appeal, and access control.

`tests/test_icps.py`

```python
from datetime import date, timedelta
from decimal import Decimal

import pytest

from icps import create_app
from icps.models import Policy, Policyholder, Surveyor, db
from icps.settlement import calculate_settlement


@pytest.fixture
def client(tmp_path):
    app = create_app({"SQLALCHEMY_DATABASE_URI": "sqlite://", "TESTING": True,
                      "UPLOAD_FOLDER": str(tmp_path)})
    with app.app_context():
        h = Policyholder(name="ABC", email="abc@example.com")
        db.session.add(h)
        db.session.flush()
        db.session.add(Policy(holder_id=h.holder_id, policy_type="Motor",
                              sum_insured=500000, deductible=5000,
                              start_date=date.today() - timedelta(days=100),
                              end_date=date.today() + timedelta(days=200)))
        db.session.add(Policy(holder_id=h.holder_id, policy_type="Motor",
                              sum_insured=500000, deductible=5000, status="Expired",
                              start_date=date.today() - timedelta(days=900),
                              end_date=date.today() - timedelta(days=500)))
        db.session.add(Surveyor(name="S1", license_no="L1"))
        db.session.commit()
    return app.test_client()


def token(client, username, role, holder_id=None):
    client.post("/api/auth/register", json={"username": username, "password": "pw",
                                            "role": role, "holder_id": holder_id})
    return {"Authorization": "Bearer " + client.post(
        "/api/auth/login", json={"username": username, "password": "pw"}).json["token"]}


def test_settlement_sample_from_document():                 # 80,000 loss -> 75,000
    assert calculate_settlement(80000, 500000, 5000) == Decimal("75000")


def test_settlement_capped_by_sum_insured_and_never_negative():
    assert calculate_settlement(900000, 500000, 5000) == Decimal("495000")
    assert calculate_settlement(3000, 500000, 5000) == Decimal("0")


def test_login_valid_and_invalid(client):                   # TC01, TC02
    token(client, "u", "admin")
    assert client.post("/api/auth/login", json={"username": "u", "password": "pw"}).status_code == 200
    assert client.post("/api/auth/login", json={"username": "u", "password": "bad"}).status_code == 401


def test_full_claim_lifecycle(client):                      # TC03, TC05, TC07-TC11
    ph = token(client, "ph", "policyholder", 1)
    off = token(client, "off", "officer")
    sur = token(client, "sur", "surveyor")
    fin = token(client, "fin", "finance")

    r = client.post("/api/claims", headers=ph, json={
        "policy_id": 1, "loss_date": str(date.today() - timedelta(days=5)),
        "claim_amount": 80000, "description": "Accident"})
    assert r.status_code == 201 and r.json["status"] == "Registered"
    cid = r.json["claim_id"]

    up = client.post(f"/api/claims/{cid}/documents", headers=ph, content_type="multipart/form-data",
                     data={"doc_type": "bill", "file": (__import__("io").BytesIO(b"x"), "bill.pdf")})
    assert up.status_code == 201

    assert client.post(f"/api/claims/{cid}/review", headers=off, json={"action": "start"}).json["status"] == "Under Review"
    assert client.post(f"/api/claims/{cid}/review", headers=off, json={"action": "survey", "surveyor_id": 1}).json["status"] == "Survey Pending"
    assert client.post(f"/api/claims/{cid}/survey-report", headers=sur,
                       json={"surveyor_id": 1, "assessed_loss": 80000}).json["status"] == "Under Review"
    assert client.post(f"/api/claims/{cid}/review", headers=off, json={"action": "approve"}).json["status"] == "Approved"

    s = client.post(f"/api/claims/{cid}/settle", headers=fin, json={"mode": "NEFT"})
    assert s.json["amount"] == "75000.00" and s.json["status"] == "Settled"

    t = client.get(f"/api/claims/{cid}", headers=ph).json
    assert t["status"] == "Settled" and len(t["history"]) == 5


def test_expired_policy_rejected(client):                   # TC04
    ph = token(client, "ph", "policyholder", 1)
    r = client.post("/api/claims", headers=ph, json={
        "policy_id": 2, "loss_date": str(date.today() - timedelta(days=5)), "claim_amount": 1000})
    assert r.status_code == 422


def test_duplicate_claim_detected(client):
    ph = token(client, "ph", "policyholder", 1)
    body = {"policy_id": 1, "loss_date": str(date.today() - timedelta(days=5)), "claim_amount": 1000}
    assert client.post("/api/claims", headers=ph, json=body).status_code == 201
    assert client.post("/api/claims", headers=ph, json=body).status_code == 409


def test_invalid_transition_blocked(client):
    ph = token(client, "ph", "policyholder", 1)
    off = token(client, "off", "officer")
    cid = client.post("/api/claims", headers=ph, json={
        "policy_id": 1, "loss_date": str(date.today() - timedelta(days=5)), "claim_amount": 1000}).json["claim_id"]
    assert client.post(f"/api/claims/{cid}/review", headers=off, json={"action": "approve"}).status_code == 409


def test_reject_then_appeal(client):
    ph = token(client, "ph", "policyholder", 1)
    off = token(client, "off", "officer")
    cid = client.post("/api/claims", headers=ph, json={
        "policy_id": 1, "loss_date": str(date.today() - timedelta(days=5)), "claim_amount": 1000}).json["claim_id"]
    client.post(f"/api/claims/{cid}/review", headers=off, json={"action": "start"})
    client.post(f"/api/claims/{cid}/review", headers=off, json={"action": "reject", "reason": "Missing bill"})
    assert client.post(f"/api/claims/{cid}/appeal", headers=ph).json["status"] == "Under Review"


def test_unauthorized_access_denied(client):                # TC12
    ph = token(client, "ph", "policyholder", 1)
    assert client.post("/api/claims/1/settle", headers=ph, json={"mode": "UPI"}).status_code == 403
    assert client.get("/api/claims/1").status_code == 401
```
