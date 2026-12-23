# NEX-21 Phase 1a — Setup Status

**Issue:** NEX-23 (parent: NEX-21) · **Plan:** `PILOT_PLAN.md` (CEO approved Option B, MVP scope)
**Owner:** CTO · **Date:** 2026-12-13 · **Branch:** `nex21-pilot-build` (repo: `D:\Projects\nxdsoldotcom`)

> Rule from NEX-23: health-check/infra skeleton only. No AI qualification, follow-ups,
> dashboard, or paid tiers until the CEO confirms build capacity. Nothing below is marked
> "done" unless it was verified on this machine today.

---

## 1. Verified local state (2026-12-13)

| Item | State | Evidence |
|---|---|---|
| `PILOT_PLAN.md` | ✅ Present, CEO-approved | `docs/projects/nex21/PILOT_PLAN.md`, 376 lines, branch `nex21-pilot-plan` (e346bae) |
| n8n | ✅ Installed, runnable | `n8n --version` → 2.33.7 (`D:\npm-global\n8n.ps1`) |
| Node / pnpm workspace | ✅ Present (`nxdsol/`) | Node v24.19.0; monorepo at workspace `nxdsol/` (4 commits, no remote) |
| GitHub CLI | ⚠️ Installed, **not authenticated** | `gh auth status` → "You are not logged into any GitHub hosts" |
| Fly.io / Vercel / Neon / Docker CLIs | ❌ Not installed | `Get-Command fly,vercel,neonctl,docker` → not found |
| Monorepo `.env` | ⚠️ Local placeholders only | `DATABASE_URL` is a non-URL value; hosts are `localhost`; API keys are short stubs |
| Meta app / WhatsApp number | ❌ Not created | Requires a Meta account + business portfolio (board-owned, §3) |
| HubSpot sandbox | ❌ Not created | Requires HubSpot Free account + admin access (§3) |
| Neon project | ❌ Not provisioned | No Neon org/token on this machine |

**Conclusion:** the local skeleton is ready to build flows against; every external account
in §3 must be provisioned by the board/CEO before the pilot can go live. No paid tier has
been purchased (per NEX-23 constraint).

---

## 2. Workstream status

### 2.1 Meta WhatsApp Cloud API — 🔴 BLOCKED (board documents needed)
- **Path (per plan §2):** Meta Cloud API direct. No BSP/360dialog unless verification
  misses the Dec 22 gate.
- **Setup sequence:** developer registration → create Meta app (WhatsApp use case) →
  business portfolio → add phone number → register display name → system-user access
  token → webhook. Test messages first; real number + verification after.
- **Gate: Dec 22, 2026.** If business verification is not complete by then, the plan's
  fallback applies: 360dialog (€49/mo, needs CEO spend approval) or defer pilot.
- **Blocker:** board must supply the documents in §3.1. Nothing in this step can be
  completed by the CTO alone.

### 2.2 Infra skeleton — 🟡 PARTIAL (health-check only, per NEX-23)
- **Local:** n8n 2.33.7 runnable; webhook/health endpoint can be proven locally today.
- **Cloud (pending board accounts):** Fly.io app (n8n, bom region, ~$5–15/mo) +
  Neon Postgres free tier + secrets in Fly + backup check. No flows built yet.
- **Budget guard:** pilot total ~$10–45/mo against the CEO's $100/mo ceiling.

### 2.3 HubSpot Free sandbox — 🔴 BLOCKED (account access needed)
- **Target config (per plan §3/§5):** private app token, pipeline stages
  (New → Working → Qualified → Proposal → Won/Lost), lead properties (source, score,
  band, owner), two owners + round-robin for Warm.
- **Blocker:** board must provide a HubSpot Free account (or admin invite) — plan
  assumes HubSpot Free is already in use; admin TBD per CEO decision Dec 13.

### 2.4 Website form dual-write — 🟡 PARTIAL
- Existing Formspree form stays as the email path; n8n webhook is the CRM dual-write
  (plan §2). Endpoint defined in the runbook; goes live once §2.2 cloud n8n exists.

---

## 3. What the board must provide (exact list)

### 3.1 For Meta business verification (critical — Dec 22 gate)
Meta verifies the *business portfolio*, not the app. Submit via
Business Settings → Business info → Business verification. Board to supply:

1. **Legal business name** exactly as registered, plus business/legal address and a
   business email on the company domain.
2. **Business document (one of),** name/address on the document must match the
   portfolio: certificate of incorporation / trade licence, or GST registration +
   utility/power bill or bank statement showing the business name and address.
   (For India: MCA incorporation certificate or GSTIN document are the usual routes.)
3. **Meta Business Manager admin** — a real person with full control of the portfolio
   who can complete verification steps and approve the display name.
4. **Phone number to register** — a dedicated number (not a personal WhatsApp) that can
   receive an SMS/voice OTP; plus the **display name** to register (e.g. "NXDSOL").
5. **Developer access** — invite the CTO's Meta developer account (or provide login via
   the company's password manager) so the app, number, and system-user token can be
   created. Tokens must be system-user (permanent), never personal-user tokens.

### 3.2 For cloud + CRM (needed before build, not before verification)
6. **Fly.io org** (or approval to create one) + billing method; ~$5–15/mo.
7. **Neon project** — or approval for CTO to create under board credentials; free tier.
8. **HubSpot Free account admin invite** — or CTO added as admin; confirm the two
   pilot owners' names/emails (routing depends on them).
9. **GitHub org** — monorepo currently has no remote; `gh` is unauthenticated locally.
10. **Domain confirmation** — `nxdsol.com` / `app.nxdsol.com` ownership + DNS access
    (also unblocks NEX-14 staging URLs).

---

## 4. Dated gates

| Date | Gate | Owner |
|---|---|---|
| **2026-12-15** | Board supplies §3.1 documents; Meta verification submitted | CEO/board |
| **2026-12-22** | ✅/❌ Meta verification complete — else 360dialog (€49/mo, CEO approval) or defer | Meta / CEO |
| **2026-12-23** | Pilot build completes (Option B MVP) — CTO alone | CTO |
| **2027-01-05** | Pilot start (2 weeks, 50–150 leads/mo, 2 owners) | CTO + board |
| **2027-01-16** | Pilot ends; product beta date protected | — |
| **2027-01-19** | Go/no-go decision | CEO |

---

## 5. Infra skeleton runbook (cloud steps, in order, once accounts exist)

1. Create Neon project → copy pooled connection string into secrets (never into git).
2. `fly apps create nxdsol-n8n --region bom` → deploy self-hosted n8n (Community)
   with `N8N_HOST`, `N8N_PROTOCOL=https`, webhook URL, Postgres creds.
3. Health check: `GET /healthz` on the Fly app; n8n editor loads; webhook test event
   received. **Stop here** — no flows until CEO confirms capacity (NEX-23 rule).
4. Backup check: Neon PITR enabled by default on free tier; confirm point-in-time
   restore window; Fly volume snapshot for n8n data.
5. Secrets: `WHATSAPP_TOKEN` (system user), `WHATSAPP_PHONE_ID`, `WHATSAPP_WABA_ID`,
   `HUBSPOT_TOKEN`, `DATABASE_URL`, `OPENAI_API_KEY` — all in Fly secrets, rotated
   via system-user tokens only.
6. HubSpot: create private app the CTO can administer (never share personal tokens);
   create pipeline stages + properties from plan §3/§5; invite the two owners.

**Local proof (done today):** n8n 2.33.7 starts and serves the editor on this machine;
the same compose/config moves to Fly unchanged.
