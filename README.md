# iVALT Agent Approval Platform

Proposal and reference documentation for the Agent Approval Platform — a new application and backend layer requested by TechNuff, built on the identity stack iVALT already owns.

![Landing](image-01.png)

## Overview

TechNuff, an existing integration partner, has requested capabilities that go beyond what the current iVALT application was designed to deliver. Their request is not a feature enhancement — it is a different product category: AI agents that autonomously initiate actions (mail requests, outbound calls, financial approvals) must go through a verified human authorization step before proceeding.

## Contents

- `index.html` — full proposal document (executive summary, scenarios, gap analysis, architecture, open items)
- `image-01.png` … `image-15.png` — screen mockup references used in the proposal
- `approval_*.png`, `request_*.png`, `mail_request_*.png`, `lock_screen_notifications_*.png`, `insurance_connect_*.png`, `outbound_call_request_details.png`, `user_profile_screen.png`, `process_history_timeline.png`, `face_id_verification_screen.png`, `changes_requested_screen.png`, `reject_request_modal.png` — design screenshots
- `image_mapping.txt`, `mapping.json` — mockup-to-section mappings
- `PRODUCT_REQUIREMENT_DOCUMENT.md` — product requirements

## Key sections

- **Decision & record** — reference scenarios from TechNuff's mockups
- **Gap analysis** — what the flow they expect requires vs. what exists
- **Recommended approach** — new application and backend layer; why not to extend the current app
- **Technical gaps** — factor-level failure reporting, verification window, batch verification, notification payload limits, degraded mode
- **Open items** — commercial model, exclusivity

## Live proposal

https://i-valt-agent-approval-platform.vercel.app/#s1