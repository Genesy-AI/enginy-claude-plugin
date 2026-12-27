# Enginy for Claude

Find companies showing buying signals, check who to contact and preview the first email each person would receive. Enginy brings 35 sales skills into Claude, from prospect research to campaign reporting.

## Connect and use

1. Search the Claude Directory for **Enginy**, open **Connector & skills** and choose **Add**.
2. Under **Connectors**, connect Enginy and sign in with your Enginy account. If Claude shows **Set up in Organization settings**, ask your Claude administrator to enable the connector. Your Enginy workspace must also have MCP access enabled.
3. Ask Claude to confirm the active workspace and your permissions before making changes.

## Try a campaign preview

> Find SaaS companies in Spain hiring sales reps. Show five sample accounts, explain why each matches and estimate the credits for importing 50 contacts. Stop before importing or spending credits.

> Using the sample, draft a three-email sequence for sales directors. Show how the first email reads with and without a hiring signal. Include an unsubscribe option. Keep everything in chat.

> Which of my active campaigns received the most replies last month? Show reply counts and rates side by side, flag small samples and suggest one change to test.

## Business contact data, legal basis and removal

AI Finder searches Enginy's contact and company databases, StoreLeads, TheirStack, Google Maps, connected CRMs and, in some workspaces, Crunchbase. The sources available depend on the workspace. Names, work emails and phone numbers can come from customer imports (CSV or CRM) and enrichment providers such as Apollo, Cognism, Lusha, Prospeo and ZoomInfo, depending on workspace settings.

Under the [Data Processing Agreement](https://www.enginy.ai/dpa), Enginy holds and processes workspace contacts on the customer's documented instructions. The customer is the controller and must establish a lawful basis for holding each contact's data, such as consent or legitimate interests under GDPR Article 6(1)(f) where necessary and justified after balancing the person's rights. Enginy's [Privacy policy](https://enginy.ai/privacy-policy) cites legitimate interest for its own commercial communications. Customers must assess their own outreach separately.

**Listed in Enginy?** Use the [Enginy opt-out form](https://www.enginy.ai/opt-out) to request removal of your data across workspaces. Enter your email address so Enginy can identify your record. For data held by a specific sender, you can also contact that sender directly.

## Cold outreach and opt-outs

Senders must comply with applicable privacy and anti-spam laws, including CAN-SPAM, GDPR and ePrivacy. Identify the sender, obtain required consent and check suppression lists before sending. Never re-enroll opted-out recipients.

- Every cold email must give recipients a clear way to unsubscribe, such as "Reply unsubscribe to stop these emails." Honor any clear request to stop. An Enginy unsubscribe link, when present, ends that campaign conversation. Verify any required unsubscribe links and headers before launch.
- Open and click tracking requires that recipients received a privacy notice about it and gave any required consent. Enginy does not send that notice. Claude asks you to confirm both before tracked outreach and before reporting on one person's recorded activity.
- On an email opt-out, send nothing further. Immediately confirm suppression with the workspace user, pause the contact in each active campaign with `pause_contact_in_campaign` and permanently block the address with `add_blocklist_entries`. Check both results. The workspace blocklist prevents future outreach to that address.
- For consented SMS in enabled workspaces, Enginy adds "Reply STOP to opt out" to the first message of a conversation. SMS to Australian numbers carries the sending company's name and the STOP line every time. SMS can cost credits per segment. Before an SMS campaign launches for the first time, Claude shows you the full consent statement and records your agreement to it. A STOP reply automatically suppresses further SMS to that number in the workspace and ends affected conversations.

## Connector scope

The Claude endpoint supports prospecting, enrichment, AI research, CRM sync, email, SMS, call tasks, inbox replies and drafts, and aggregate analytics. Where the workspace has them, it also supports meetings, notes, CRM deals and running workflows you have published. It excludes personal-session social automation and scraping, paired-device messaging and named-employee performance rankings.

## Permissions, actions, and confirmation rules

Depending on your workspace role, enabled features, granted OAuth scopes and the sending permission of this connection, Enginy MCP tools can read, create, update, and delete workspace records (contacts, companies, lists, tags, custom fields, AI variables/messages/snippets/templates, tasks, draft campaigns, saved filters, blocklist entries, and webhooks), start credit-consuming AI Finder imports and enrichment/AI runs, activate or pause campaigns, add contacts to running campaigns, and send Email or official SMS replies to external recipients. Where enabled, they can also start a new email conversation with one contact, book meetings, save notes, log a call made outside Enginy, create or update deals, and publish and run workflows.

Some of these reach other people or systems. A booked meeting can email its guests. Notes, calls, meetings, tasks and deals can sync to your connected CRM. Moving a deal to another stage can start a workflow that contacts people. A workflow run can contact people, write to connected systems and spend credits. Webhooks send workspace data to the address you choose.

Skills instruct Claude to confirm with you before consequential actions:

- **Before spending credits:** Importing AI Finder results, enriching/verifying contacts, and running AI variables or workflows check `get_credit_pricing` and `get_credit_balance` and ask for your confirmation first.
- **Before external communication or campaign changes:** Sending an email or SMS (`send_inbox_message`), activating or pausing campaigns (`update_campaign_status`), adding or restarting contacts in a campaign that can send, booking meetings (`book_meeting`), publishing or running a workflow and creating a webhook require your explicit approval. For a new email to one contact, Claude first shows you the email exactly as it would be sent.
- **Before automatic AI replies:** They send without anyone reviewing them, so they stay off unless you ask for them and confirm separately.
- **Before destructive or suppression changes:** Deleting records or adding entries to the workspace blocklist (`add_blocklist_entries`) require your explicit confirmation.
- **Routine read and draft organization:** Read calls, AI Finder previews, and drafting text do not send messages or spend credits.

## Data handling and optional services

[Privacy policy](https://enginy.ai/privacy-policy)

Enginy tools can read, create, update, or delete business contact and company data in your workspace. This includes names, business email addresses, phone numbers, company domains, contact and company records, outreach copy, inbox replies, tasks, and campaign activity. Requested changes persist in Enginy. The plugin adds no separate datastore or telemetry service. Enginy retains service data according to its [Privacy policy](https://enginy.ai/privacy-policy) and applicable customer agreements; there is no fixed 30-day retention period.

Only the Enginy connector is bundled. Some skills can optionally use additional services when requested and already connected in your Claude environment:

- HubSpot or Salesforce connectors for deal-stage, forecast, and team-aggregate pipeline analysis (or user-supplied CSV files).
- Claap, Modjo, Gong, Chorus, Fireflies, or another connected call-recording service for requested call-transcript analysis (or user-pasted transcripts).
- Claude's web-search and browsing tools for public company websites, press releases, job boards, public software reviews (such as G2 or Capterra), case studies, and user-supplied pages. Search queries and requested page addresses are sent to the selected web tools and destinations.

These optional services require separate connections and permissions. Their own privacy policies apply. You can supply data directly when an optional connector is unavailable.

Some analysis skills can optionally produce a client-rendered interactive dashboard when requested and supported by your Claude client. Structured Markdown reports are the default.

Enginy is a business service and is not intended for users under 18. See [Terms of service](https://enginy.ai/terms-of-service), [MCP documentation](https://docs.enginy.ai/mcp/overview), and [Support](https://enginy.ai/contact).

## Troubleshooting

If tools are missing, connect Enginy from the plugin's Connectors tab and verify your workspace permissions. Your administrator can check MCP access using the [connection documentation](https://docs.enginy.ai/mcp/overview). Reconnect if OAuth expires, or run `mcp_whoami` to verify the active session.

If an action is unavailable, report the tool name and error to [Enginy support](https://enginy.ai/contact) without sharing credentials. Skills that depend on optional CRM or call-recording integrations will ask for the missing data or connection.

## Skills

**Strategy & targeting**
| Skill | What it does |
| --- | --- |
| `icp-definer` | Define, score, and live-validate narrow ICPs in AI Finder |
| `persona-definer` | Pick which buyer roles to target at ICP accounts |
| `offer-definer` | Extract value props into tiered, persona-mapped offers |
| `pain-identifier` | Evidence-based pain points for a target company |
| `competitor-finder` | Competitive map, battlecard, and displacement targeting |
| `market-research-edp` | Research a SaaS market for Existential Data Points |
| `deep-company-analyser` | Customer-voice intelligence: why customers really buy |
| `gtm-action-thinker` | Pressure-test a GTM idea and name the execution path |
| `quarterly-outbound-review` | Account-level outbound review plus a 90-day plan |

**List building & enrichment**
| Skill | What it does |
| --- | --- |
| `list-builder` | Choose the targeting approach before building a list |
| `build-targeted-lead-list` | Execute list building end-to-end in AI Finder |
| `signal-prospector` | Find companies showing hiring, funding, or tech signals |
| `trigger-finder` | Choose which buying triggers to activate and how |
| `niche-data-finder` | Find complementary B2B data sources for a vertical |
| `enrich-and-score-lead` | Enrich contacts with verified email/phone and score ICP fit |
| `pre-call-research-brief` | Prep brief on a contact and company before a sales call |

**Copywriting**
| Skill | What it does |
| --- | --- |
| `copywriting-first-touch` | One high-converting cold email opener |
| `copywriting-follow-up` | Follow-up bump emails with a fresh angle |
| `copywriting-sequence` | Full 3-email sequence calibrated to seniority |
| `copywriting-analyzer` | Audit, score, and rewrite existing outreach copy |
| `cta-designer` | Value-based CTAs instead of generic meeting asks |
| `campaign-angle-finder` | 3 differentiated outreach angles for a persona |
| `voice-profile` | Capture your writing voice so every skill writes in it |
| `cold-call-script` | 6-part cold call script from a target description |

**Campaigns & execution**
| Skill | What it does |
| --- | --- |
| `outbound-campaign-architect` | Design email and call-task sequence structure and cadence |
| `launch-campaign` | Take an email/task/SMS campaign from draft to live in Enginy |
| `ai-research-builder` | Per-contact and per-company AI research fields |
| `ai-snippet-builder` | Reusable AI-generated copy fragments |
| `ai-message-builder` | Personalized Email AI messages generated per contact |
| `reply-handler` | Classify, draft, confirm, tag, and answer inbox replies |
| `meeting-follow-up` | Post-call recap email with verified next steps |

**Analytics & health**
| Skill | What it does |
| --- | --- |
| `campaign-performance-analyzer` | Diagnose live campaign performance vs benchmarks |
| `deliverability-health-check` | Mailbox and domain sending health audit |
| `pipeline-analysis` | Team-aggregate pipeline value, stage conversion, forecast, and velocity |
| `persona-insights-analysis` | Persona intelligence from sales call transcripts |

## License

The plugin is proprietary (`UNLICENSED`); no open-source license is granted. Use of Enginy is subject to its [Terms of service](https://enginy.ai/terms-of-service).
