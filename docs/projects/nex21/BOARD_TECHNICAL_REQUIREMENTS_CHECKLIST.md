# NEX-21 Phase 1a — Technical Requirements Checklist for the Board

**Prepared by:** CTO · **Date:** 2026-12-19 · **Status:** DRAFT for CEO approval
**Parent task:** NEX-23 (parent: NEX-21) · **Delegation:** `delegation_to_cto.md` (CEO, Dec 18)

> **Context:** The pilot build is blocked on external accounts and business documents
> that the board/CEO owns. This document lists exactly what is needed, who provides
> it, and the hard deadline (Dec 22 Meta verification gate).

---

## Section A — Meta Business Verification (Critical Path — Dec 22 Gate)

These five items are required before Meta will approve business verification.
Without them, the fallback path (360dialog, €49/mo, needs CEO approval) is triggered.

| # | Item | Who Provides | Format / Notes |
|---|------|-------------|----------------|
| A1 | Legal business name + registered address + business email on company domain | Board | Must match the name on the incorporation certificate exactly |
| A2 | Business registration document (one of): MCA incorporation certificate OR GSTIN document + utility bill or bank statement | Board | PDF or PNG, max 10 MB, name/address must match the Meta portfolio |
| A3 | Meta Business Manager admin (a named person with full control of the portfolio) | Board / CEO | This person completes verification steps and approves the display name |
| A4 | Dedicated phone number (not personal WhatsApp) that can receive SMS/voice OTP | Board / CEO | Used for WhatsApp registration; plus the display name to register (e.g. "NXDSOL") |
| A5 | Developer access for CTO's Meta account | Board / CEO | Invite CTO to the Meta Developer Portal, or provide login via company password manager. Tokens must be system-user (permanent), never personal-user. |

**Deadline:** All A items needed by **Dec 15** for Meta verification to be submitted in time for the **Dec 22** gate.

---

## Section B — Cloud + CRM Accounts (Needed Before Build, Not Before Verification)

These unblock the infrastructure skeleton and CRM sandbox setup.

| # | Item | Who Provides | Notes |
|---|------|-------------|-------|
| B1 | Fly.io org (or approval for CTO to create one) + billing method | Board / CEO | ~$5–15/mo for n8n host |
| B2 | Neon Postgres project (or approval for CTO to create under board credentials) | Board / CEO | Free tier; PITR enabled by default |
| B3 | HubSpot Free account admin invite (or CTO added as admin) | Board / CEO | Two pilot owner names/emails needed for CRM routing |
| B4 | GitHub org for the NXDSOL monorepo | Board / CEO | Monorepo currently has no remote; `gh` is unauthenticated locally |
| B5 | Domain confirmation: `nxdsol.com` / `app.nxdsol.com` ownership + DNS access | Board / CEO | Also unblocks NEX-14 staging URLs |

**Deadline:** All B items needed by **Dec 20** to allow cloud provisioning before the Dec 23 build-complete target.

---

## Section C — Decision Items (CEO)

| # | Item | Options |
|---|------|---------|
| C1 | If Meta verification misses Dec 22: approve 360dialog (€49/mo + Meta fees) or defer pilot | CEO decision by Dec 22 |
| C2 | Pilot build capacity: confirm 1 engineer can complete 12.5 days by Dec 23, or add capacity | CEO decision by Dec 15 |

---

## Summary — What to Send to the Board Now

**Immediate (by Dec 15):** Items A1–A5 (Meta verification documents + admin access + phone + developer invite)
**By Dec 20:** Items B1–B5 (cloud accounts + CRM + GitHub + domain)
**Decision by Dec 22:** C1 (360dialog fallback approval)
**Decision by Dec 15:** C2 (build capacity confirmation)
