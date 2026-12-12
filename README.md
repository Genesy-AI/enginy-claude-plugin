# Enginy for Claude

<img src="./.claude-plugin/icon.png" alt="Enginy logo" width="96" height="96">

Use Enginy's 35 skills to find prospects, enrich business contacts, write outreach, handle replies and review campaign results. You need an Enginy account with MCP enabled by your administrator. Your workspace permissions apply.

## Business contact data, legal basis and removal

AI Finder searches Enginy's contact and company databases, Crunchbase, StoreLeads, TheirStack, Google Maps and connected CRMs. Names, work emails and phone numbers can come from customer imports (CSV or CRM) and enrichment providers such as Apollo, Cognism, Lusha, Prospeo and ZoomInfo, depending on workspace settings.

Under the [Data Processing Agreement](https://www.enginy.ai/dpa), Enginy holds and processes workspace contacts on the customer's documented instructions. The customer is the controller and must establish a lawful basis for holding each contact's data, such as consent or legitimate interests under GDPR Article 6(1)(f) where necessary and justified after balancing the person's rights. Enginy's [Privacy policy](https://enginy.ai/privacy-policy) cites legitimate interest for its own commercial communications. Customers must assess their own outreach separately.

**Listed in Enginy?** Request removal across workspaces at <https://www.enginy.ai/opt-out>. To object or request erasure, email <hello@enginy.ai> with enough information to identify your record. For data held by a specific sender, you can also contact that sender directly.

## Cold outreach and opt-outs

Senders must comply with applicable privacy and anti-spam laws, including CAN-SPAM, GDPR and ePrivacy. Identify the sender, obtain required consent and check suppression lists before sending. Never re-enroll opted-out recipients.

- Every cold email must give recipients a clear way to unsubscribe, such as "Reply unsubscribe to stop these emails." Honor any clear request to stop. An Enginy unsubscribe link, when present, ends that campaign conversation. Verify any required unsubscribe links and headers before launch.
- On an email opt-out, send nothing further. Immediately confirm suppression with the workspace user, pause the contact in each active campaign with `pause_a_contact_in_a_campaign` and permanently block the address with `add_blocklist_entries_by_value`. Check both results. The workspace blocklist prevents future outreach to that address.
- For consented SMS in enabled workspaces, Enginy adds "Reply STOP to opt out" to the first message. A STOP reply automatically suppresses further SMS to that number in the workspace and ends affected conversations.

## Connector scope

The Claude endpoint supports prospecting, enrichment, AI research, CRM sync, email, SMS, call tasks, inbox replies and aggregate analytics. It excludes personal-session social automation and scraping, paired-device messaging and named-employee performance rankings.

## Connect and use

Once Enginy is available in your Claude directory:

1. Add Enginy from **Customize > Plugins**.
2. Open the plugin's **Connectors** tab and connect Enginy with your own account through OAuth.
3. Try an [example request](#example-requests).

The server URL is `https://openapi.enginy.ai/mcp/claude`. The package contains Markdown skills, JSON configuration, and a logo. It has no install scripts, hooks, executables, or embedded credentials.

In Claude Code, a plugin added on claude.ai syncs automatically, and `/plugin directory` lists available plugins. You can also install from a marketplace when using Claude Code:

```text
/plugin install enginy --marketplace Genesy-AI/enginy-claude-plugin
```

## Example requests

- Find Series B SaaS companies hiring SDRs and organize them into a list.
- Enrich my newest contacts with verified business emails and phone numbers.
- Draft a three-email sequence for my target persona and save it as a draft campaign.
- Give me a performance summary of my active campaigns.

## Permissions, actions, and confirmation rules

Depending on your workspace role and granted OAuth scopes, Enginy MCP tools can read, create, update, and delete workspace records (contacts, companies, lists, tags, custom fields, AI variables/messages/snippets/templates, tasks, draft campaigns, saved filters, blocklist entries, and webhooks), start credit-consuming AI Finder imports and enrichment/AI runs, activate or pause campaigns, and send Email or official SMS replies to external recipients.

Skills instruct Claude to confirm with you before consequential actions:

- **Before spending credits:** Importing AI Finder results, enriching/verifying contacts, and running AI variables check `get_credit_pricing` and `get_credit_balance` and ask for your confirmation first.
- **Before external communication or campaign activation:** Sending inbox replies (`send_inbox_message`) and activating/pausing campaigns (`update_campaign_status`) require your explicit approval.
- **Before destructive or suppression changes:** Deleting records or adding entries to the workspace blocklist (`add_blocklist_entries_by_value`) require your explicit confirmation.
- **Routine read and draft organization:** Read calls, AI Finder previews, and drafting text do not send messages or spend credits.

## Data handling and optional services

[Privacy policy](https://enginy.ai/privacy-policy)

Enginy tools can read, create, update, or delete business contact and company data in your workspace. This includes names, business email addresses, phone numbers, company domains, contact and company records, outreach copy, inbox replies, tasks, and campaign activity. Requested changes persist in Enginy. The plugin adds no separate datastore or telemetry service. Enginy retains service data according to its [Privacy policy](https://enginy.ai/privacy-policy) and applicable customer agreements; there is no fixed 30-day retention period.

Only the Enginy connector is bundled. Some skills can optionally use additional services when requested and already connected in your Claude environment:

- HubSpot or Salesforce connectors for deal-stage, forecast, and team-aggregate pipeline analysis (or user-supplied CSV files).
- Claap, Modjo, Gong, Chorus, Fireflies, or another connected call-recording service for requested call-transcript analysis (or user-pasted transcripts).
- Claude's web-search and browsing tools for public company websites, press releases, job boards, public software reviews (such as G2 or Capterra), case studies, and user-supplied URLs. Search queries and requested URLs are sent to the selected web tools and destinations.

These optional services are not installed, authenticated, or granted access by this plugin. They require your own tools and permissions, and their own privacy policies apply. You can supply data directly when an optional connector is unavailable.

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
