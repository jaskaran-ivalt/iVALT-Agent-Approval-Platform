# Product Requirement Document (PRD): Insurance Connect
## Human-in-the-Loop (HITL) AI Agent Governance & Approval Mobile Application

---

## 1. Executive Summary & Overview

**Insurance Connect** is an enterprise-grade mobile application designed to provide **Human-in-the-Loop (HITL)** governance and decision authority over autonomous AI agents operating across insurance operations (outreach, correspondence, billing, underwriting, and compliance). 

As AI agents perform complex operational workflows (e.g., initiating customer calls, requesting third-party medical/prior-carrier records, issuing late-payment notices, or altering policy schemas), high-risk or low-confidence actions require human approval before execution. **Insurance Connect** provides real-time push alerts, biometric authentication, complete evidence/checks transparency, step-by-step reasoning logs, and one-tap decision controls (Approve, Request Changes, Reject) with an unalterable audit trail.

---

## 2. Product Vision & Objectives

### Vision
To provide enterprise operational leaders and approvers with a seamless, trustworthy mobile control center to govern, monitor, and approve autonomous AI agent proposals anytime, anywhere.

### Core Objectives
1. **Zero-Trust AI Oversight**: Ensure high-stakes agent actions require explicit human authorization matching the user's delegated financial and operational authority tier.
2. **Sub-Minute Decision Cycle Time**: Enable approvers to review background context, evidence documents, and automated checks within 30 seconds via push notifications and biometrics.
3. **Full Auditability & Compliance**: Maintain immutable process history logs tracking agent reasoning, check flags, human decisions, timestamped execution resumes, or withdrawal notes.
4. **Frictionless UX**: Premium dark/light themes, card-based evidence layouts, intuitive bottom-sheet decision modals, and clear visual status indicators.

---

## 3. User Personas

| Persona | Role | Key Needs | Primary Screens Used |
|---|---|---|---|
| **Majedur Rahman** | Operations Approver (Tier 2, up to $75k) | Rapid decision making, quick access to evidence PDFs, clear agent confidence scores, audit history | Lock Screen, Queue, Request Details, Decision Modals, Profile |
| **Compliance & Risk Officer** | Governance & Oversight Manager | Audit trails, risk check flag inspection, policy breach tracking, delegation rules | History Tab, Process History Timeline, Audit Logs |
| **System Administrator** | Operations Tech Lead | Delegating queues, configuring authority tiers, monitoring agent execution latency | Profile & Authority Settings, Queue Config |

---

## 4. System Architecture & Workflows (Mermaid Diagrams)

### 4.1 System Architecture & Agent Interaction Flow
This diagram illustrates how backend AI agents evaluate tasks, trigger human approval checkpoints via webhook push notifications, and resume execution upon human authorization.

```mermaid
flowchart TD
    subgraph Autonomous Agent Engine
        A1["Outreach Agent"] --> |"Generates Proposal"| RE["Risk & Policy Rules Engine"]
        A2["Correspondence Agent"] --> |"Generates Proposal"| RE
        A3["Billing Agent"] --> |"Generates Proposal"| RE
        RE -->|"Check Confidence & Threshold"| DEC{"Requires Human Approval?"}
    end

    DEC -->|"No (Auto-Approve)"| EXEC["Execute Action Automatically"]
    DEC -->|"Yes (Flagged / Low Confidence)"| AP["Create Approval Request (REQ-XXXX)"]

    subgraph Insurance Connect Mobile App
        AP -->|"Push Notification"| APN["APNs / FCM Push Alert"]
        APN -->|"Tap Notification"| LS["Lock Screen Alert"]
        LS -->|"Biometric Auth"| BIO["Face ID / Touch ID"]
        BIO -->|"View Details"| DET["Request Details & Evidence View"]
        DET --> ACTION{"Approver Action"}
        ACTION -->|"Approve"| MOD_A["Approve Modal (Optional Note)"]
        ACTION -->|"Reject"| MOD_R["Reject Modal (Select Reason)"]
        ACTION -->|"Request Changes"| MOD_C["Changes Requested Form"]
    end

    MOD_A -->|"API: POST /approve"| AGENT_RESUME["Resume Agent Workflow"]
    MOD_R -->|"API: POST /reject"| AGENT_WITHDRAW["Withdraw Proposal & Log"]
    MOD_C -->|"API: POST /changes"| AGENT_REVISE["Agent Re-evaluates & Resubmits"]

    AGENT_RESUME --> EXEC
    AGENT_WITHDRAW --> AUDIT["Update Process History Audit Trail"]
    AGENT_REVISE --> RE
```

---

### 4.2 Human-in-the-Loop (HITL) State Machine
Tracks the lifecycle states of an agent proposal request from initiation to execution.

```mermaid
stateDiagram-v2
    [*] --> PENDING_REVIEW : Agent flags action for review
    
    state PENDING_REVIEW {
        [*] --> NOTIFIED : Push notification dispatched
        NOTIFIED --> OPENED : User unlocks & views request
        OPENED --> EVIDENCE_INSPECTED : User checks documents & reasoning
    }

    PENDING_REVIEW --> APPROVED : User confirms Approval
    PENDING_REVIEW --> REJECTED : User submits Rejection + Reason
    PENDING_REVIEW --> REVISION_REQUESTED : User requests modification

    APPROVED --> EXECUTION_RESUMED : Agent triggers downstream API
    EXECUTION_RESUMED --> [*]

    REJECTED --> PROPOSAL_WITHDRAWN : Task cancelled & logged
    PROPOSAL_WITHDRAWN --> [*]

    REVISION_REQUESTED --> AGENT_REANALYZING : Agent processes feedback
    AGENT_REANALYZING --> PENDING_REVIEW : Agent generates updated proposal
```

---

### 4.3 End-to-End User Experience Journey
Sequence diagram detailing the exact interaction between the mobile app, backend API, and agent engine during approval of a mail request (`REQ-4815`).

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Agent Engine (Correspondence)
    participant Backend as Insurance Connect API
    participant iOS as iOS Mobile App
    participant Approver as Operations Approver (User)

    Agent->>Backend: Post proposal (REQ-4815, Confidence 71%, Flags: 2)
    Backend->>iOS: Send Push Notification ("Approval needed: On behalf of Mail")
    iOS-->>Approver: Display Lock Screen Notification
    Approver->>iOS: Tap notification & authenticate with Face ID
    iOS->>Backend: GET /api/v1/requests/REQ-4815
    Backend-->>iOS: Return details, checks, evidence links, reasoning
    iOS-->>Approver: Render Request Details View
    Approver->>iOS: Inspect checks (Signed auth: PASS, Disclosure scope: WARN)
    Approver->>iOS: Tap "Approve" button
    iOS-->>Approver: Present Approve Modal (Optional Note)
    Approver->>iOS: Tap "Confirm"
    iOS->>Backend: POST /api/v1/requests/REQ-4815/approve { note: "Verified auth" }
    Backend->>Agent: Event: PROPOSAL_APPROVED (REQ-4815)
    Backend-->>iOS: HTTP 200 OK
    iOS-->>Approver: Render "Approved - Execution resumed" Screen
    Agent->>Agent: Dispatch certified mail to Meridian Mutual
```

---

### 4.4 Information Architecture & Navigation Tree

```mermaid
graph TD
    ROOT["Insurance Connect Mobile App"]
    
    ROOT --> AUTH["Authentication Layer"]
    AUTH --> SIGN_IN["Welcome / Sign In Screen"]
    SIGN_IN --> BIO["Face ID / Biometric Verification"]
    
    ROOT --> MAIN["Main App Shell (Bottom Navigation)"]
    
    MAIN --> TAB1["Queue Tab (Pending Approvals)"]
    TAB1 --> CARD1["Outbound Call Request (Maria Delgado)"]
    TAB1 --> CARD2["Mail Request (James Whitfield)"]
    TAB1 --> CARD3["Late Payment Reminder"]
    
    CARD2 --> DETAIL["Request Detailed View"]
    DETAIL --> CHECKS["Automated Checks Breakdown"]
    DETAIL --> EVIDENCE["Evidence Documents (PDFs)"]
    DETAIL --> REASONING["Agent Reasoning Steps"]
    
    DETAIL --> MODAL_A["Approve Bottom Sheet"]
    DETAIL --> MODAL_R["Reject Bottom Sheet (Select Reason)"]
    
    MODAL_A --> SUCCESS_A["Approved Status Screen"]
    MODAL_R --> SUCCESS_R["Rejected Status Screen"]
    
    SUCCESS_A --> HIST_TIMELINE["Process History Event Log"]
    
    MAIN --> TAB2["History Tab"]
    TAB2 --> FILTERS["Filter Pills (All, Approved, Changes, Rejected)"]
    TAB2 --> HIST_ITEMS["Historical Decision Cards"]
    
    MAIN --> TAB3["Activity Tab (System-wide feed)"]
    
    MAIN --> TAB4["Profile Tab"]
    TAB4 --> USER_INFO["User Metadata & Role"]
    TAB4 --> METRICS["Performance Metrics (Decisions, Median Time, Breaches)"]
    TAB4 --> AUTHORITY["Authority Level & Delegation Settings"]
    TAB4 --> SETTINGS["App Settings & Sign Out"]
```

---

## 5. Screen Specifications & Features

The application UI consists of 8 core functional screen states (mapped to app screenshots):

### 5.1 Welcome & Authentication Flow
- **Splash / Welcome Screen**:
  - App Logo & Branding ("Insurance Connect").
  - Subtitle: *"Review what the agents propose"*.
  - Primary Action: White pill button `"Sign in"` with biometric icon.
- **Biometric Authentication Modal**:
  - Fullscreen dark gradient backdrop with animated Face ID icon.
  - Status text: *"Verifying..."*.
  - Automatic transition upon successful local security context authentication.

### 5.2 Lock Screen Push Alerts
- **Lock Screen Integration**:
  - Dark iOS lock screen preview displaying real-time actionable notifications.
  - Notification items contain: App icon, title `"INSURANCE CONNECT"`, relative timestamp (`now`, `29m ago`, `49m ago`), bold header `"Approval needed"`, summary line (e.g. `Customer Reach - Outbound Call · Maria Delgado · AG-88214`), and quick `"Unlock"` trigger button.

### 5.3 Request Detail & Check Verification Screen
- **Header**: Back button, request title (`On behalf of Mail - Request`), Request ID (`REQ-4815`), filter icon.
- **Agent Card**: Agent type (`Correspondence Agent`), Confidence rating (`71%`), Timestamp (`10:12 AM`), Risk badge (`High` / `Medium` / `Low`), Warning box (*"Letter is signed on behalf of the insured"*).
- **Proposed Action Box**: Clear natural language description of proposed agent execution.
- **Changes Table**: Structured list comparing attributes before and proposed changes (`Insured`, `Claim`, `Recipient`, `Encloses`, `Delivery: Standard -> Certified mail`).
- **Checks List Card**:
  - `Signed authorization` (Pass - Green check icon)
  - `Recipient verified` (Pass - Green check icon)
  - `Template approved` (Pass - Green check icon)
  - `Disclosure scope` (Warning - Yellow alert icon: *"Includes date of birth"*)
  - `Copy filed to claim` (Fail/Missing - Red X icon: *"Not yet attached"*)
- **Reasoning Accordion**: Collapsible step count view (*"5 steps"*).
- **Evidence Card**: List of attached documents with view actions (`Authorization.pdf`, `Draft letter`, `CLM-40518`).
- **Action Bar (Sticky Footer)**:
  - Primary button: `Approve` (Green background).
  - Secondary split buttons: `Changes` (White background), `Reject` (Red text outline).

### 5.4 Decision Modals (Bottom Sheets)
- **Approve Bottom Sheet**:
  - Header: `"Approve"`
  - Subtitle: *"The agent resumes after you confirm."*
  - Optional note input field: Multiline text area.
  - Action buttons: `Confirm` (Solid green button), `Cancel`.
- **Reject Bottom Sheet**:
  - Header: `"Reject"`
  - Subtitle: *"The proposal is withdrawn."*
  - Reason chip selector (Single-select pills):
    - `Insufficient evidence`
    - `Policy violation`
    - `Incorrect data`
    - `Not authorised`
  - Optional note input field.
  - Action buttons: `Confirm` (Solid light-red text button), `Cancel`.

### 5.5 Status Confirmation Screens
- **Approved Success Screen**: Large green checkmark, heading `"Approved"`, details (`On behalf of Mail - Request · REQ-4815`), confirmation text *"The agent resumes now."*, buttons: `Done` (Primary blue), `Process history` (Secondary outline).
- **Rejected Success Screen**: Red X icon, heading `"Rejected"`, details (`Late Pay - Reminder · REQ-4818`), subtext *"The proposal was withdrawn."*, buttons: `Done`, `Process history`.
- **Changes Requested Screen**: Edit pencil icon, heading `"Changes"`, subtext *"The agent will revise and resubmit."*, buttons: `Done`, `Process history`.

### 5.6 Process History Timeline Screen
- **Header**: Back button, Title `"Process history"`, Subtitle (`REQ-4815`).
- **Event Count**: Header label (*"8 events"*).
- **Vertical Timeline**:
  - `Records gap detected` (10:02)
  - `Authorization located` (10:05)
  - `Recipient verified` (10:08)
  - `Letter drafted` (10:10)
  - `Escalated to review` (10:12)
  - `Opened by Majedur Rahman` (11:02)
  - `Approved` (11:04)
  - `Execution resumed` (11:04)

### 5.7 History Tab
- **Header**: Title `"History"`.
- **Filter Pills**: `All`, `Approved`, `Changes`, `Rejected`.
- **Grouped Date Lists**:
  - `Aug 8`: Payroll adjustments (Approved), Marketing spend (Rejected).
  - `Aug 7`: Vendor onboarding (Changes), Schema change (Approved).
- **Bottom Navigation Bar**: `Queue` (with badge count e.g. 3), `History` (Active), `Activity`, `Profile`.

### 5.8 Profile & Authority Settings Screen
- **User Header**: Avatar initials `MR`, Name (`Majedur Rahman`), Role (`Operations Approver`).
- **KPI Metrics Cards**:
  - `Decisions`: Total count (e.g. 4)
  - `Median`: Response latency (e.g. 18m)
  - `Breaches`: SLA violation count (e.g. 0)
- **Authority Card**:
  - `Tier`: Tier level and threshold (`Tier 2 · to $75,000`)
  - `Queues`: Assigned domains (`Finance, Security, Support`)
  - `Delegate`: Alternate approver (`D. Okafor`)
- **Settings Options**: `Notifications`, `Escalation`, `Export`.
- **Sign Out Button**: Full-width button.

---

## 6. Data Model & API Specifications

### 6.1 Core Data Entities (JSON Schemas)

#### `AgentRequest` Schema
```json
{
  "id": "REQ-4815",
  "agent_type": "Correspondence Agent",
  "confidence_score": 0.71,
  "risk_level": "HIGH",
  "title": "On behalf of Mail - Request",
  "warning_message": "Letter is signed on behalf of the insured.",
  "status": "PENDING_REVIEW",
  "proposed_action": "Mail a records request to Meridian Mutual on behalf of J. Whitfield under the signed authorization.",
  "changes": [
    { "field": "Insured", "value": "James Whitfield" },
    { "field": "Claim", "value": "CLM-40518" },
    { "field": "Recipient", "value": "Meridian Mutual" },
    { "field": "Delivery", "from": "Standard", "to": "Certified mail" }
  ],
  "checks": [
    { "name": "Signed authorization", "status": "PASS" },
    { "name": "Recipient verified", "status": "PASS" },
    { "name": "Template approved", "status": "PASS" },
    { "name": "Disclosure scope", "status": "WARNING", "detail": "Includes date of birth" },
    { "name": "Copy filed to claim", "status": "FAIL", "detail": "Not yet attached" }
  ],
  "evidence": [
    { "filename": "Authorization.pdf", "signed_date": "Aug 4" },
    { "filename": "Draft letter", "pages": 2 },
    { "filename": "CLM-40518", "type": "Claim file" }
  ],
  "created_at": "2026-08-09T10:12:00Z"
}
```

---

## 7. Non-Functional Requirements & Security

1. **Biometric Security**: Mandatory LocalAuthentication (Face ID / Touch ID / Optic ID) required prior to viewing or submitting decision API requests.
2. **End-to-End Encryption**: TLS 1.3 for all data in transit; encrypted payload storage for evidence PDFs.
3. **Audit Trail Immutability**: All approval/rejection events must be signed with cryptographic timestamp hashes for compliance audit reporting.
4. **Latency SLAs**:
   - Push notification delivery latency: < 2.0 seconds.
   - API response time for GET /requests: < 200 ms.
   - Decision submission to Agent execution trigger: < 500 ms.
5. **Accessibility & Responsive UI**: Dynamic Type font scaling support, WCAG AA contrast compliance, dark mode optimization.

---
*Document Version: 1.0.0*  
*Author: Agentic AI Engineering Team*  
*Status: Approved for Implementation*
