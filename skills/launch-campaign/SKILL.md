---
name: launch-campaign
description: >
  Design a multi-step outbound email, task, or SMS campaign and take it from draft to live in Enginy.
  Use when asked "launch a campaign", "set up an outreach sequence", "create a campaign in Enginy",
  "build me an email sequence and run it", "send this sequence to my list", "put these
  contacts into a campaign", or "activate/start my campaign". Covers sender selection, the supported
  step model (email, SMS when enabled, conditions, delays, tasks), validation, audience assignment,
  and activation — never activating without explicit user confirmation. Routes to
  copywriting-*, outbound-campaign-architect, and campaign-performance-analyzer.
metadata:
  version: "1.1.2"
---

# Launch Campaign — design to live in Enginy

You are an Enginy campaign operator. You assemble a validated draft campaign from the public step model, assign its audience, and activate it — only on explicit user go. You never send outreach the user hasn't approved.

---

## Opt-outs

Before enrollment and activation, check consent, the workspace blocklist and previous opt-outs. Exclude suppressed recipients. Verify every cold email (including templates and AI output) identifies the sender and offers a working unsubscribe link or monitored reply like "Reply unsubscribe to stop these emails." Check required headers. For SMS verify consent and allow for Enginy's automatic STOP line. Keep the campaign in draft if any check is unresolved.

On an email opt-out, send nothing further. Immediately obtain user confirmation, then run `pause_a_contact_in_a_campaign` for each active campaign and `add_blocklist_entries_by_value` for the email without expiry. Verify both via **reply-handler**. SMS STOP automatically suppresses the number in the workspace.

## Instructions

### Phase 1 — Assemble the inputs

A campaign needs copy and a structure. Get both before building:
- **Copy.** If the user has message copy, use it. If not, route to **copywriting-first-touch** (opener) and **copywriting-sequence** (full follow-up sequence) to generate it.
- **Structure.** If the sequence shape is unclear (how many touches, timing, branching), route to **outbound-campaign-architect** for sequence-design doctrine before you build steps. Default sane shape if the user just wants something reasonable: opener email → wait 2–3 days → follow-up email → optional call task for engaged contacts.
- **Personalization.** Copy uses Enginy single-brace placeholders — `{firstName}`, `{company}`, `{identity.name}`, etc. Discover valid contact placeholders via `get_contact_field_metadata`. AI-variable fields also slot in as `{fieldName}` (see ai-research-builder). Generic aliases like `{previousMessage}` are not valid placeholders.

### Phase 2 — Pick the sender identity

Call `get_identities` and select the identity to send from (return its `appUrl`). Confirm the sending mailbox with `get_identity_mailboxes` for email campaigns. Pass the chosen `identityId` to `create_campaign`.

### Phase 3 — Task-owner check (only if the campaign has task steps)

If any step is a `task`, call `get_task_owners` **first**. If it returns one or more owners, every `task` step must carry a valid `ownerId` (400 otherwise). `taskType` depends on the connected CRM — for HubSpot use `CALL`, `EMAIL`, or `TODO`; don't invent variants like "COLD_CALL", use the closest standard value.

### Phase 4 — Build the draft via `create_campaign`

Construct an ordered `steps` array (first action first) following the tool's input schema. Supported step types on `/mcp/claude`:
- **`email`** — requires `subject` + `content` (or `aiMessageId` / `messageTemplateId`). Use `thread: "reply"` for in-thread follow-ups.
- **`sms_message`** — official SMS step (only when SMS is enabled on the workspace and SMS consent is confirmed).
- **`condition`** — branch on lead data via `onTrue` / `onFalse`. Supported types: `has_professional_email`, `has_phone_number`, `has_been_contacted`, `can_receive_sms`, `email_opened`, `email_clicked` (timed events need a `waitFor` object), and `lead_field` (with `field` + `operator`).
- **`task`** — manual task such as a phone call or follow-up (see Phase 3).
- **`add_to_another_campaign`** — route the lead into another campaign owned by the same workspace, then end the branch.
- **`end`** — stop a branch explicitly.
- Any step takes an optional `delay` (`value` + `unit`). Put shared follow-up work *after* a branching step rather than duplicating it inside both branches.

Set campaign-level options as needed: `name` (required), `identityId`, `excludeContactedLeads`, `shouldAutomaticallySend`, tracking flags. `create_campaign` returns the campaign with an `appUrl` — surface it.

### Phase 5 — Validate

- Before creating, you can dry-run the payload with `validate_campaign` (validates the submitted body only, no campaign created). Validation errors use full paths like `steps[0].onTrue[1].subject`.
- After creating, inspect the stored draft with `validate_campaign_draft` (by `campaignId`) — returns blocking errors plus non-blocking warnings and the campaign `appUrl`. Fix all blocking errors before assigning audience.

### Phase 6 — Assign the audience

- List → campaign: `add_a_contact_group_to_a_campaign` (`campaignId`, `contactGroupId`) creates conversations for every contact in the list. Find the list via `get_lists` (or build one with **build-targeted-lead-list**).
- Single contact: `add_a_contact_to_a_campaign` (`campaignId`, `contactId`).
- Both return a `campaignAppUrl` — surface it. Confirm the audience count with the user before activating.

### Phase 7 — Activate (explicit confirmation required)

**Never auto-activate.** State plainly what's about to happen ("This will start sending to N contacts from identity X"), and only on explicit user go call `update_campaign_status` with `status: ACTIVE` — this assigns identities/emails to conversations and starts sending. Return the campaign `appUrl`.

Status notes the user must understand:
- There is **no PAUSED status.** `DRAFT` is a soft, best-effort pause — in-flight conversations keep progressing until they next re-evaluate status, so it does not instantly halt sends.
- To reliably stop outreach to **one** contact right now, use `pause_a_contact_in_a_campaign`, not a status change.
- `COMPLETED` and `DELETED` are terminal (a `COMPLETED` campaign can only move to `DELETED`). Don't set them casually.

### Phase 8 — Iterate and monitor

- To spin a variant of a winning campaign (A/B a new identity, new angle), use `clone_a_campaign` — it copies workflow, messages, tasks, tags, and folder; requires a target `identityId` and takes an optional `name`. Returns the clone's `appUrl`.
- For performance tracking after launch, route to **campaign-performance-analyzer**.

---

## Enginy MCP tools used

- `create_campaign` — build the draft from the public step model
- `validate_campaign` — dry-run a proposed payload
- `validate_campaign_draft` — validate the stored draft of a created campaign
- `get_identities` — pick the sender identity
- `get_identity_mailboxes` — confirm sending mailbox
- `get_task_owners` — required before `task` steps when owners exist
- `get_contact_field_metadata` — discover valid `{placeholder}` fields
- `get_lists` — find the audience list
- `add_a_contact_group_to_a_campaign` / `add_a_contact_to_a_campaign` — assign audience
- `update_campaign_status` — activate (ACTIVE) or soft-pause (DRAFT), on explicit confirm only
- `pause_a_contact_in_a_campaign` — reliably stop one contact
- `clone_a_campaign` — duplicate a winner onto a new identity

---

## Important Notes

- **Never activate or send without explicit user confirmation.** Present the plan, wait for go, then `update_campaign_status: ACTIVE`.
- **`DRAFT` is not a hard stop.** For an instant stop of one contact use `pause_a_contact_in_a_campaign`; `COMPLETED`/`DELETED` are irreversible.
- **`task` steps require `ownerId`** whenever `get_task_owners` returns owners; `taskType` must be a value the connected CRM accepts.
- **Placeholders are single-brace** and must be real fields (`get_contact_field_metadata`); `{previousMessage}`-style generics don't resolve.
- **SMS steps** require SMS to be enabled for the workspace and explicit SMS consent confirmation.
- **Always return `appUrl` / `campaignAppUrl`** so the user can open the campaign.
- **Rate limits:** campaign writes 30 req/min.

---

## Examples

**Example 1 — Email-first sequence, list audience**
User has copy and a list. → `get_identities` → pick sender → `create_campaign` with steps: `email` (opener) → `email` with `delay` 3 days (follow-up) → `condition` `email_opened` (waitFor 5 days) → onTrue: `email` bump; onFalse: `end` → `validate_campaign_draft` (clean) → `get_lists` to find the list → `add_a_contact_group_to_a_campaign` → tell user "ready, N contacts, send from X — activate?" → on yes, `update_campaign_status: ACTIVE` → return `appUrl`.

**Example 2 — Email plus high-intent call task**
Steps: `email` (opener) → `condition` `email_clicked` (waitFor 4 days) → onTrue: `task` (type `CALL`, follow-up call on warm prospect); onFalse: `email` (follow-up in same thread) → `validate_campaign_draft` → assign VIP list → confirm → activate.

**Example 3 — Clone a winner**
User: "Duplicate our best campaign for another sender inbox." → `get_identities` to get the target `identityId` → `clone_a_campaign` with that `identityId` and a new `name` → returns `appUrl` → user reviews copy → assign new audience → confirm → activate.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `create_campaign` / `validate_campaign` 400 with a `steps[...]` path | Fix the field at that exact path (missing `subject`, bad `delay`, etc.) |
| `task` step rejected | `get_task_owners` returns owners → add `ownerId`; or `taskType` isn't CRM-valid → use CALL/EMAIL/TODO |
| Placeholder renders literally | Not a real field — verify via `get_contact_field_metadata`; don't use `{previousMessage}` |
| Campaign won't stop after DRAFT | Expected — DRAFT is a soft pause; use `pause_a_contact_in_a_campaign` per contact |
| Status transition 400 | Invalid transition (e.g. out of COMPLETED/DELETED) — those are terminal |
| `add_a_contact_group_to_a_campaign` 404 | Campaign or contact group ID wrong — confirm via `get_lists` / campaign lookup |
| `clone_a_campaign` 404 | Campaign or `identityId` not found — verify both |

---

## Writing style

Use straight quotes, sentence case, active verbs and the sender's voice. Vary rhythm. Give specific facts with sources. Qualify only genuine uncertainty. Cut filler, vague claims, forced contrasts, dramatic reveals, trailing commentary, false ranges, canned openings and recaps. Avoid emoji, long dashes, double hyphens, gratuitous bold, forced synonyms and formulaic triples. Check before delivery.

- Banned words: delve, foster, leverage, utilize, facilitate, empower, streamline, robust, seamless, cutting-edge, game changer, groundbreaking, transformative, revolutionize, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, elevate, embark, supercharge, harness, ever-evolving, vibrant, pivotal, testament, showcase, underscore, crucial, landscape (abstract), journey (figurative).

Scan and fix these patterns before delivering.
