---
name: reply-handler
description: >
  Pull real replies from the Enginy inbox, classify them, tag the thread, draft the right
  response per a relationship-first doctrine, and send it only after explicit confirmation.
  Use when asked "how to reply to this", "they said X what do I say", "handle this objection",
  "got a response from a prospect", "check my inbox", "handle my replies", "interested reply",
  "not interested reply", "next step after reply", "competitor objection", "pricing question",
  or "how do I respond to this email". Always use this skill before writing or
  sending any reply to a prospect in Enginy.
metadata:
  version: "1.1.2"
---

# Reply Handler — Turn replies into relationships

Read the real thread in Enginy. Check for opt-outs before considering a response.

**Non-negotiable rules:**
1. Never draft or send a reply to an opt-out or hard no.
2. **Never be pushy** — no hard sells, no guilt trips, no "but wait..."
3. **Match their energy** — casual reply = casual response; formal = formal; French reply = French response
4. **Empathy before anything** — acknowledge their situation before solving anything
5. **Short** — 3–5 sentences max; one question max
6. **Never auto-send** — a drafted reply is only sent after the user explicitly confirms which option to send

---

## Instructions

### Phase 1 — Pull the real thread

Never ask the user to paste reply text they already have in Enginy. Fetch it:

1. Call `list_inbox_threads` (optionally with `search` for a contact/company name, or `tagId` to
   scope to a tag) to find the thread(s) in question. Note each thread's `contactId`.
2. Call `get_inbox_contact_messages` (by `contactId`) — or `get_conversation_messages` (by
   `conversationId`) if you already have a specific conversation — to pull the full message
   history for that thread.
3. If the user just says "check my inbox" with no specifics, list threads first, surface the
   ones that look like they need a reply, and ask which one(s) to handle (or handle all
   unread/unhandled ones if the user says so explicitly).

### Phase 2 — Classify the reply

Using the pulled message history, identify:

**Category:**
- ✅ **Positive interest** — "Yes, let's chat" / "Sounds interesting"
- 🤔 **Soft interest** — "Maybe later" / "Not right now but curious"
- ❌ **Objection** — specific blocker (price, competitor, timing, not a fit)
- 🚫 **Hard no / opt-out** — "Not interested, remove me"
- ⏰ **Timing issue** — OOO, busy period, revisit in Q2
- 🔀 **Wrong person** — "Not the right contact, try X"
- ❓ **Question** — asking about pricing, features, proof

### Opt-outs take priority

On any clear request to stop, including "unsubscribe" or "remove me", skip the remaining phases. Do not send an exit message, switch channels or queue a follow-up.

- For email, immediately request explicit workspace user confirmation for the contact, campaigns and address unless already given. Once confirmed, run `pause_a_contact_in_a_campaign` for each active campaign and `add_blocklist_entries_by_value` with `items: [{type: "EMAIL", value: address, reason: "NOT_INTERESTED"}]` and no expiry. Never block a domain for one person's request.
- Attempt both actions even if one fails. Report each result, flag missing authorization or incomplete suppression for urgent manual action, and keep the thread visible until resolved.
- Enginy automatically blocks further workspace SMS to numbers that reply STOP. For other SMS opt-outs, halt outreach and obtain confirmation to pause affected sequences. Escalate unresolved number suppression to the workspace admin. Never put a phone number in an email blocklist.
- Return only the suppression status, outstanding actions and thread link. For a hard no without an opt-out, skip drafting and ask whether to pause.

**Also extract for other replies:**
- Tone (formal/casual, warm/cold)
- Urgency (1–5)
- Decision-maker status (buyer / champion / influencer / gatekeeper)
- Hidden meaning: "not right now" → real interest or polite brush-off? "Already using X" → happy or open?

### Phase 3 — Plan the thread tag (confirm before writing)

1. Call `list_inbox_tags` to inspect the existing tag set (read-only).
2. Recommend the matching classification tag (`Positive Interest`, `Soft Interest`, `Objection`,
   `Not Interested`, `Timing`, `Wrong Person`, `Question`) alongside your draft options below, and
   only call `create_inbox_tag` / `attach_inbox_tags_to_a_contact_thread` after the user confirms.

### Phase 4 — Apply the response doctrine and draft

**✅ Positive → Lock the meeting**
Make scheduling frictionless. Suggest 2 specific slots or send calendar link. Optional: tease one piece of value they'll get on the call. Match their casual or formal tone.

**🤔 Soft interest → Value + low-friction next step**
Empathize with their situation → give something useful now (guide, benchmark, resource) → soft ask to reconnect at a specific date. No pressure.

**❌ Objection → Empathize + reframe or gracefully exit**

| Objection | Approach |
|---|---|
| "Already using [competitor]" | "Nice! How's [specific use case] going?" — if hesitant, offer benchmark. If happy, exit with value. |
| "Too expensive" | Don't defend pricing. Ask about constraints. Offer ROI angle or cheaper entry point. Or accept it's not a fit. |
| "Not a priority" | Ask what IS a priority. Offer help with that. Create reason to reconnect later. |
| "Tried this before, didn't work" | Ask what went wrong. Empathize. Share what's changed. No pressure. |
| "Not the right person" | Thank them. Ask who is. Request intro or permission to mention their name. |

**⏰ Timing → Patience + touchpoint**
Acknowledge timing. Provide something useful for when they're back. Set a specific follow-up date ("Cool if I check in early April?").

**🔀 Wrong person → Thank + ask for intro**
Thank them. Ask who the right person is. Request a warm intro or permission to mention their name when reaching out.

**❓ Question → Answer directly + soft next step**
Answer clearly — no hiding, no "let's get on a call" without giving any info. Then offer to go deeper on a quick call.

Produce 2–3 draft options (see Output format below) and **show them to the user. Stop here.**

### Phase 5 — Send only on explicit confirmation

Do not call `send_inbox_message` until the user has explicitly picked an option or approved a
draft (e.g. "send option 2", "yes, send it", "go ahead"). If the instruction is ambiguous, ask
before sending — never guess. When confirmed:

1. Resolve the correct `senderIdentityId` for the thread (via `get_identities` if not already
   known from Phase 1).
2. Call `send_inbox_message` with `contactId`, `senderIdentityId`, `message`, and `type`
   (`EMAIL`, the default when omitted, or `SMS` when SMS is enabled for the workspace and the
   user passes a `requestId`).
3. Apply the confirmed tag with `create_inbox_tag` (if needed) and
   `attach_inbox_tags_to_a_contact_thread`.

### Phase 6 — Housekeeping by classification (only after confirmation)

- **Meeting booked / positive**: `pause_a_contact_in_a_campaign` (a human conversation is now
  live — stop the automated sequence) + `create_task` for the concrete follow-up (e.g. the
  discovery call), with a `dueDate` and `subject` describing it.
- **All other outcomes**: leave the campaign running unless the user says otherwise.
- **Always**: call `mark_inbox_contact_thread_as_read` once you've processed a thread.
- **Dead threads** (resolved hard no, resolved wrong-person handoff): `archive_inbox_contact_thread`.

### Phase 7 — Return the link

Call `build_inbox_link` (scoped to the relevant `leadIds`/`tagIds`) and return it to the user,
along with any `appUrl` fields returned by `create_task` or other write calls, so they can jump
straight to the result in Enginy.

---

## Output format

For replies that need a response, provide the following.

**Analysis**
- Category: [emoji + label]
- Intent: [what they really mean]
- Tone: [casual/formal, warm/cold]
- Urgency: [1–5]
- Decision-maker status: [buyer/champion/influencer/gatekeeper]

**Suggested responses (2–3 options)**
- Option 1: [style label] — [draft]
- Option 2: [style label] — [draft]
- Option 3: Ultra-brief (if applicable) — [draft]

**What NOT to say**
- ❌ [specific thing to avoid for this reply]
- ❌ [another one]

**Next steps**
- Immediate action (which housekeeping calls will run once a draft is confirmed and sent)
- If no response: when and how to follow up

*(Send nothing until the user picks an option.)*

---

## Quality bar

Before suggesting any response:
- Did I leave them with something useful?
- Is this 3–5 sentences or less?
- Does this match their tone and language?
- Zero pushiness, zero guilt?
- One question max?
- Did I pull the actual thread from Enginy instead of asking the user to paste it?

---

## Enginy MCP tools used

- `list_inbox_threads`
- `get_inbox_contact_messages`
- `get_conversation_messages`
- `get_identities`
- `list_inbox_tags`
- `create_inbox_tag`
- `attach_inbox_tags_to_a_contact_thread`
- `send_inbox_message`
- `add_blocklist_entries_by_value`
- `pause_a_contact_in_a_campaign`
- `create_task`
- `mark_inbox_contact_thread_as_read`
- `archive_inbox_contact_thread`
- `build_inbox_link`

---

## Important Notes

- **Voice:** if the user has a voice profile set up (see **voice-profile**), write every draft through it — greeting/sign-off habits, banned phrases, and language rules from the profile override generic defaults.

- **Never auto-send.** `send_inbox_message` only runs after the user explicitly confirms which
  drafted option to send. An ambiguous instruction is a reason to ask, not to guess.
- **Rate limits**: inbox write calls (`send_inbox_message`, `attach_inbox_tags_to_a_contact_thread`,
  `create_inbox_tag`, `add_blocklist_entries_by_value`, `pause_a_contact_in_a_campaign`,
  `create_task`, `mark_inbox_contact_thread_as_read`, `archive_inbox_contact_thread`) are capped
  at 30 requests/minute; reads at 100/minute. Batch carefully across many threads.
- **Blocklist reason**: `add_blocklist_entries_by_value` requires one of `NOT_INTERESTED`,
  `COMPETITOR`, `CUSTOMER`, `NOT_TARGET`, `OTHER`, `CHURN` — this skill always uses
  `NOT_INTERESTED` for opt-outs/hard no's.
- **Pausing needs a target**: `pause_a_contact_in_a_campaign` takes either
  `{campaignId, contactId}` or `{conversationId}`, pulled from data already fetched in Phase 1.
  On 404, verify the target and access before claiming there is nothing to pause.
- **Tags are IDs, not names**: always resolve via `list_inbox_tags` (creating with
  `create_inbox_tag` if missing) before calling `attach_inbox_tags_to_a_contact_thread`.
- **`archive_inbox_contact_thread` is lead-level** — it archives *all* visible threads for that
  contact, not just one channel. Only archive genuinely dead threads.
- **Host requirements**: needs a connected Enginy email (or SMS-enabled) identity and an
  Enginy connection with the `MESSAGING_READ`/`MESSAGING_WRITE`, `BLOCKLIST_WRITE`,
  `CAMPAIGNS_WRITE`, and `TASKS_WRITE` scopes.
- If a tool is rejected for permissions after the user already authorized, it's usually the MCP
  session re-running OAuth instead of reusing its token — run `mcp_whoami` to confirm, see
  https://docs.enginy.ai/mcp/security-troubleshooting.
- Always surface `appUrl`/`build_inbox_link` results back to the user — don't just say "done."

---

## Examples

**Example 1 — Question reply**
User: *"Check my inbox and handle the reply from Sarah at Northwind."*
→ `list_inbox_threads(search: "Sarah Northwind")` → `get_inbox_contact_messages` → classify as
❓ Question (pricing) → `list_inbox_tags` / `create_inbox_tag("Question")` →
`attach_inbox_tags_to_a_contact_thread` → draft 2 options answering pricing directly with a soft
next step → show to user → user picks Option 1 → `send_inbox_message` →
`mark_inbox_contact_thread_as_read` → return `build_inbox_link`.

**Example 2 — Hard no / opt-out**
User: *"They said stop emailing me, handle it."*
→ Verify the address and campaigns, confirm suppression, pause active sequences and blocklist the email. Report results without replying.

**Example 3 — Meeting booked**
User: *"They said yes, let's talk Thursday — reply and set it up."*
→ classify as ✅ Positive → draft response with 2 concrete time slots → user confirms →
`send_inbox_message` → `pause_a_contact_in_a_campaign` (stop the sequence, human conversation is
live) → `create_task` (e.g. `type: "CALL"`, `subject: "Discovery call with Sarah"`,
`dueDate: <Thursday>`) → `attach_inbox_tags_to_a_contact_thread("Positive Interest")` →
`mark_inbox_contact_thread_as_read` → return the task's `appUrl` and `build_inbox_link`.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `send_inbox_message` 404 | `contactId`/`senderIdentityId` mismatch, or no replyable message on that channel | Re-check via `get_inbox_contact_messages`; confirm the identity with `get_identities` |
| `pause_a_contact_in_a_campaign` 404 | Missing or inaccessible target | Verify campaign and contact. Flag any unresolved pause |
| `attach_inbox_tags_to_a_contact_thread` 404 (tags not found) | Tag ID doesn't exist or is wrong | Run `list_inbox_tags` first, `create_inbox_tag` if missing, use the returned numeric ID |
| `add_blocklist_entries_by_value` skips an entry | Check the result | Verify the address is permanently blocked or escalate |
| Tool rejected for permissions after authorizing | MCP session re-ran OAuth instead of reusing the token | Run `mcp_whoami`, then see https://docs.enginy.ai/mcp/security-troubleshooting |
| Draft doesn't match the doctrine above | Classification step was skipped | Re-run Phase 2 classification before drafting |

---

## Writing style

Use straight quotes, sentence case, active verbs and the sender's voice. Vary rhythm. Give specific facts with sources. Qualify only genuine uncertainty. Cut filler, vague claims, forced contrasts, dramatic reveals, trailing commentary, false ranges, canned openings and recaps. Avoid emoji, long dashes, double hyphens, gratuitous bold, forced synonyms and formulaic triples. Check before delivery.

- Banned words: delve, foster, leverage, utilize, facilitate, empower, streamline, robust, seamless, cutting-edge, game changer, groundbreaking, transformative, revolutionize, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, elevate, embark, supercharge, harness, ever-evolving, vibrant, pivotal, testament, showcase, underscore, crucial, landscape (abstract), journey (figurative).

Scan and fix these patterns before delivering.
