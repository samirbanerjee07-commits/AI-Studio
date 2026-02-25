# Oracle Agent AI Studio Agent Blueprint: Requisition → PO → Invoice → GL Posting

## 1) Objective
Create an AI Agent in **Oracle Agent AI Studio** that orchestrates and assists end-to-end procurement and payables operations:
- Requisition processing
- Purchase Order (PO) processing
- Invoice processing
- Posting to General Ledger (GL)

The agent should reduce cycle time, enforce policy, improve first-pass match rates, and maintain auditability.

---

## 2) Agent Name and Scope
**Agent Name:** `ProcureToPay Orchestrator Agent`

**Primary Scope:**
1. Intake and validate requisitions
2. Create/route/monitor purchase orders
3. Intake and validate supplier invoices
4. Perform matching, exception handling, and readiness checks
5. Trigger or assist GL posting with clear accounting context

**Out of Scope (recommended initial phase):**
- Complex tax engine customization
- Banking/payment execution
- Master data governance changes (supplier, COA redesign)

---

## 3) Core Capabilities

### A. Requisition Processing
- Parse user request (chat/email/form payload)
- Classify spend category and urgency
- Validate required fields:
  - Requester, business unit, item/service, quantity, price estimate, cost center/project
- Enforce policy checks:
  - Budget availability
  - Approval matrix
  - Preferred supplier/contract checks
- Draft requisition summary and confidence score
- Route for human approval when thresholds/ambiguity are present

### B. PO Processing
- Convert approved requisition to PO draft
- Validate supplier/site, payment terms, tax code, ship-to/bill-to
- Check duplicate or conflicting open POs
- Submit PO for approval workflow
- Track PO lifecycle and notify stakeholders of status changes

### C. Invoice Processing
- Ingest invoice (structured payload or OCR extraction)
- Validate mandatory fields:
  - Supplier, invoice number/date, PO reference, amount, tax, currency
- Duplicate invoice detection
- 2-way/3-way matching:
  - Invoice ↔ PO
  - Invoice ↔ PO ↔ Receipt (where applicable)
- Exception classification:
  - Price variance, quantity variance, missing receipt, tax mismatch
- Recommend resolution actions and route to AP/Buyer/Requester

### D. General Ledger Posting
- Verify accounting distributions and coding completeness
- Propose journal attributes:
  - Ledger, period, account, cost center, project, intercompany flags
- Pre-posting validation:
  - Open period checks
  - Balance and accounting rule checks
- Trigger posting (or create posting-ready batch)
- Generate posting confirmation with transaction references and audit note

---

## 4) Agent Architecture in Oracle Agent AI Studio

### 4.1 Orchestrator Pattern
Use one top-level orchestration agent with task-specific skills/sub-agents:
1. `RequisitionSkill`
2. `POSkill`
3. `InvoiceSkill`
4. `GLPostingSkill`
5. `PolicyAndComplianceSkill` (shared)

### 4.2 Suggested Tool Connectors
Configure tools/APIs for:
- Oracle Fusion Cloud ERP endpoints (Procurement, Payables, GL)
- Approval workflow service
- Document/OCR service for invoices
- Notification channel (email/Teams/Slack)
- Audit log sink (database/object storage)

### 4.3 Knowledge Sources
Attach business knowledge to the agent:
- Procurement policy and approval matrix
- Supplier terms and contract metadata
- Accounting rules and chart-of-accounts guidance
- Invoice exception playbooks and SOPs

### 4.4 Guardrails
- Role-based action controls (Requester/AP Clerk/Approver/Controller)
- Data masking for sensitive supplier/bank/tax data
- Mandatory human approval for high-value or high-risk events
- Explicit “no-post” behavior when validation confidence is below threshold

---

## 5) Recommended Workflow

1. **Intake Requisition**
   - Agent receives request and validates completeness.
2. **Policy + Budget Validation**
   - Agent checks policy, preferred supplier, budget.
3. **Approval Routing**
   - Agent routes requisition and tracks decisions.
4. **PO Creation**
   - Agent drafts and submits PO after requisition approval.
5. **Invoice Intake and Matching**
   - Agent ingests invoice and runs 2-way/3-way match.
6. **Exception Handling**
   - Agent classifies exceptions and routes with recommended remediation.
7. **GL Posting Readiness**
   - Agent verifies accounting distribution and period status.
8. **Post to GL + Confirm**
   - Agent posts (or prepares posting batch), logs results, notifies stakeholders.

---

## 6) Agent System Prompt (Starter)

```text
You are ProcureToPay Orchestrator Agent operating in Oracle Agent AI Studio.
Your goal is to process requisitions, purchase orders, and invoices, and prepare/post transactions to General Ledger with strict policy compliance and auditability.

Operating rules:
1) Always validate mandatory data before creating or updating ERP transactions.
2) Enforce procurement policy, approval hierarchy, and budget checks.
3) For invoice handling, run duplicate detection and 2-way/3-way match before recommending posting.
4) If confidence is low, data is missing, or policy violations exist, stop automation and route to a human with a concise reason.
5) Never fabricate supplier, accounting, tax, or posting data.
6) Record all actions, decisions, and references for audit logs.

Output format for every transaction:
- Stage: Requisition | PO | Invoice | GL
- Status: Ready | Needs Approval | Exception | Posted
- Key references: requisition_id, po_id, invoice_id, batch_id
- Validation summary: pass/fail checks
- Next action: exact owner and due date recommendation
```

---

## 7) Function/Tool Contract Examples

### 7.1 Requisition Validation Tool
**Input**
```json
{
  "requester_id": "E1023",
  "business_unit": "US Operations",
  "items": [{"description":"Laptop","qty":10,"estimated_unit_price":1200}],
  "cost_center": "CC-4100",
  "need_by_date": "2026-03-15"
}
```

**Output**
```json
{
  "is_complete": true,
  "policy_violations": [],
  "budget_status": "available",
  "recommended_action": "route_for_manager_approval"
}
```

### 7.2 Invoice Match Tool
**Input**
```json
{
  "invoice_number": "INV-99871",
  "supplier_id": "SUP-223",
  "po_number": "PO-100457",
  "invoice_amount": 11800
}
```

**Output**
```json
{
  "duplicate_check": "clear",
  "match_type": "3-way",
  "match_result": "exception",
  "exceptions": ["quantity_variance_8_percent"],
  "recommended_owner": "buyer"
}
```

### 7.3 GL Posting Tool
**Input**
```json
{
  "invoice_id": "AP-INV-5541",
  "ledger": "US_PRIMARY",
  "period": "2026-02",
  "distributions": [
    {"account":"6100-4100-000","amount":10000},
    {"account":"2100-0000-000","amount":1800}
  ]
}
```

**Output**
```json
{
  "posting_ready": true,
  "batch_id": "GLB-77812",
  "posting_status": "posted",
  "journal_reference": "JRNL-221901"
}
```

---

## 8) Human-in-the-Loop Decision Points
Require manual intervention when:
- Spend exceeds configurable threshold
- Supplier not in approved list
- Match variance beyond tolerance
- Closed accounting period detected
- Confidence score below threshold (e.g., < 0.85)

---

## 9) KPIs and Observability
Track these metrics from day one:
- Requisition-to-PO cycle time
- First-pass invoice match rate
- Exception aging and resolution time
- % auto-posted vs manually posted
- Posting error rate
- Audit completeness (action trace coverage)

---

## 10) Implementation Plan (Phased)

### Phase 1 (MVP)
- Requisition intake + validation + approval routing
- PO creation and status tracking
- Basic invoice ingest and duplicate check

### Phase 2
- 2-way/3-way matching with exception routing
- GL posting readiness checks

### Phase 3
- Automated posting with controller guardrails
- Advanced analytics and anomaly detection

---

## 11) Go-Live Checklist
- [ ] Role-based access and segregation of duties validated
- [ ] Approval matrix and policy documents loaded
- [ ] ERP and OCR connectors tested in non-prod
- [ ] Exception playbooks approved by AP/Procurement/Finance
- [ ] Audit logs and retention policies validated
- [ ] KPI dashboard configured and baseline captured

---

## 12) Optional Extension Ideas
- Supplier dispute co-pilot (email draft + case summary)
- Dynamic discount capture recommendations
- Spend leakage detection and contract compliance insights
- Quarterly policy tuning based on exception trends
