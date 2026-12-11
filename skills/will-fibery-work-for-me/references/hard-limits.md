# Fibery hard limits

Checked 12 November 2026 against fibery.com and the Fibery user guide; guest access and the client portal on 10 December 2026; records per database on 11 December 2026. Re-check quarterly; owner: TBD.

How to read the "Effect" column: **Blocker** means the answer is "not a fit" when the visitor requires this. **Caveat** means say it plainly and let the visitor decide. **Info** is a fact to answer with, not a limit.

## Deployment and access

| Topic | Fact | Effect | Source |
|---|---|---|---|
| Offline work | No offline mode. Fibery needs an internet connection. | Blocker | Michael, 12 Nov 2026; listed as an open request on [customer feedback](https://fibery.com/customer-feedback) |
| On-premise / self-hosted | Not offered. Cloud only. | Blocker | [Fibery 101](https://fibery.com/101-questions-about-fibery), "Self-hosting" |
| Open source | Fibery is not open source. (Open-source projects get Fibery free; that is a discount, not source access.) | Blocker | Michael, 12 Nov 2026; [pricing](https://fibery.com/pricing) |
| Blocked regions | Workspaces cannot be accessed from Russia, Belarus, Cuba, Iran, North Korea, Crimea, Sudan and Syria (since 9 Sep 2024). Public spaces and forms still open. | Blocker | [Security](https://fibery.com/security) |
| Hosting | Amazon Web Services. | Info | [Security](https://fibery.com/security) |
| Data location | EU by default. Enterprise plan can choose EU, US, UK or APAC. | Blocker if a non-EU region is required below Enterprise | [Pricing](https://fibery.com/pricing); [Fibery 101](https://fibery.com/101-questions-about-fibery) |
| Latency | Servers are in the EU; in some countries the app can feel slow because of latency. | Caveat | [Troubleshooting](https://the.fibery.io/@public/User_Guide/Guide/Troubleshooting-149) |
| Desktop | Apps for macOS and Windows. Linux works in the browser. | Info | [Download](https://fibery.com/download) |
| Mobile | Native iOS and Android apps exist, for viewing updates, adding notes and keeping work moving. Building and configuring (views, fields, deep editing) is desktop and web first. | Caveat for mobile-first or field teams | [Download](https://fibery.com/download); [CRM: what you get and what you don't](https://the.fibery.io/@public/User_Guide/Guide/What-if-you-manage-CRM-in-Fibery:-what-you-get-and-what-you-don't-524) |
| Interface language | English only. Names of spaces, databases, fields and views can be in any language. The guide suggests a browser translation extension for the rest. | Blocker if a fully translated interface is required | [Localization](https://the.fibery.io/@public/User_Guide/Guide/Localization--151) |

## Compliance and security

| Topic | Fact | Effect | Source |
|---|---|---|---|
| HIPAA | Not HIPAA compliant. Not a good choice for data with medical details. | Blocker | [CRM: what you get and what you don't](https://the.fibery.io/@public/User_Guide/Guide/What-if-you-manage-CRM-in-Fibery:-what-you-get-and-what-you-don't-524) |
| SOC 2 | SOC 2 Type II report by an independent auditor. Copy on request: new@fibery.io. | Info | [Security](https://fibery.com/security) |
| GDPR | Committed to GDPR compliance; Data Processing Agreement and EU model clauses. | Info | [Security](https://fibery.com/security); [GDPR in Fibery](https://the.fibery.io/@public/User_Guide/Guide/GDPR-in-Fibery-65) |
| Deletion | A deleted record stays in the audit log until the whole workspace is deleted. | Caveat for strict erasure rules | [Activity & Trash FAQ](https://the.fibery.io/@public/User_Guide/Guide/Activity-&-Trash-FAQ-535) |
| Encryption | TLS in transit, encrypted at rest. | Info | [Security](https://fibery.com/security) |
| Two-factor login | Not native. Workaround: allow only Google, Microsoft or SAML login and enforce it there. | Caveat | [Authentication methods](https://the.fibery.io/@public/User_Guide/Guide/Authentication-methods-48) |
| SAML SSO, SCIM | Enterprise plan only. | Caveat (Enterprise needs 25+ paid seats) | [Pricing](https://fibery.com/pricing); [Security](https://fibery.com/security) |
| IP allowlist | Available. Plan is unclear: Fibery 101 says Enterprise, the CRM guide says Pro and up. | Info; do not state the plan | [Workspace settings](https://the.fibery.io/@public/User_Guide/Guide/Workspace-settings-62) |
| AI data | Fibery AI runs on Anthropic, OpenAI and Google models; transcription on Deepgram. Customer data is not used for training. Bringing your own AI provider is not supported. | Blocker if own AI provider is required | [Pricing](https://fibery.com/pricing) FAQ |
| Switching AI off | An admin can turn Fibery AI off for the whole workspace (Settings → AI). | Info: a "no AI" policy is not a blocker | [Fibery AI Agent FAQ](https://the.fibery.io/@public/User_Guide/Guide/Fibery-AI-Agent-FAQ-506); Michael, 12 Nov 2026 |
| ISO 27001 | Not held. | Blocker when required | Michael, 12 Nov 2026 |
| Other certificates | FedRAMP, PCI for Fibery itself: not mentioned anywhere on the site. Treat as not held. | Blocker when required | Not found (unverified) |

## Scale

| Topic | Fact | Effect | Source |
|---|---|---|---|
| Records per database | One database holds up to 1 million entities. | Blocker above 1 million records per database | Michael, 11 Dec 2026. The user guide page [Databases](https://the.fibery.io/@public/User_Guide/Guide/Databases-7) still says 300,000; the newer figure stands. |
| Fields per database | Many fields (around 100) make a database slow. Changing a formula on a large database triggers a long recalculation. | Caveat | [Databases](https://the.fibery.io/@public/User_Guide/Guide/Databases-7) |
| Databases per workspace | 1,000, counting deleted ones, on every plan. | Caveat | [Spaces](https://the.fibery.io/@public/User_Guide/Guide/Spaces-18) |
| Team size | No limit on the number of users; some customers run several thousand users in one workspace. Free plan: up to 10 users. Enterprise plan: at least 25 paid seats. | Info | Michael, 12 Nov 2026; [Pricing](https://fibery.com/pricing) |
| API rate limits | 3 requests per second per token and 7 requests per second for the whole workspace; above that the API answers 429 "Too Many Requests". Each user can hold 3 API tokens. Fibery says these limits may change. | Caveat for heavy API use | [API authentication](https://developers.fibery.com/guides/getting-started/authentication) |

## Things Fibery is not

Do not present workarounds for these as a fit.

| Need | Fact | Source |
|---|---|---|
| Public help desk or service desk | Not offered: nobody can register on their own and file tickets. Clients you invite can file and follow requests as guests (see "Client portal" below). Fibery can also track tickets internally and sync conversations from Intercom, Zendesk or email. | Michael, 12 Nov and 10 Dec 2026 |
| Community forum | Not offered. Discourse topics can be synced in. | Michael, 12 Nov 2026 |
| Team chat | Not offered. Slack messages can be synced in. | Michael, 12 Nov 2026 |
| E-signature | Not offered. | Michael, 12 Nov 2026 |
| Own web address or white-labelling | Not offered. The workspace cannot run on the customer's own web address or be rebranded as their product; only the logo and company name can be changed. | User guide, via the customer-requests data, 12 Nov 2026 |
| Portal under your own brand or web address, or with self-registration | Not offered. A portal for clients you invite is possible; see "Client portal" below. | Michael, 10 Dec 2026; [User roles](https://the.fibery.io/@public/User_Guide/Guide/User-Roles-494) |
| Live database behind a website or app | Not what Fibery is designed for: it manages processes and is not built to serve site traffic. A site can write to Fibery through the API. | Michael, pre-sales chat, 2026 |

## Client portal

Possible since 10 December 2026 for clients you invite. It suits service companies (agencies, consultancies, software and IT services) and similar cases: partners, suppliers, freelancers. The verdict is "fits with caveats"; the caveats are the plan, the limit per guest and the "Not possible" row.

| Topic | Fact | Source |
|---|---|---|
| How it works | You share a top-level record (a client, a project) with the client's people by email. They become guests, log in, and see that record and what is linked under it. | [Share Entity](https://the.fibery.io/@public/User_Guide/Guide/Share-Entity-233); [User roles](https://the.fibery.io/@public/User_Guide/Guide/User-Roles-494) |
| Creating records | Guests can create linked records under what is shared with them (a request, ticket or task in their project), and edit and comment, when the share uses extended Editor or Owner access or a custom access template with the create capability. Live since 10 December 2026. | [Extended Editor and Owner can create linked entities](https://the.fibery.io/@public/User_Guide/Guide/Extended-Editor-and-Owner-can-create-linked-entities-(December-2026)-573); [User roles](https://the.fibery.io/@public/User_Guide/Guide/User-Roles-494); Michael, 10 Dec 2026 |
| Plan | Extended access and custom access templates for guests need Pro or Enterprise. | [Share Entity](https://the.fibery.io/@public/User_Guide/Guide/Share-Entity-233); [Custom access templates](https://the.fibery.io/@public/User_Guide/Guide/Custom-Access-Templates-for-Sharing-Entities-240) |
| Cost | Guests are free, in any number, on paid plans. Free plan: up to 10 guests. | [User roles](https://the.fibery.io/@public/User_Guide/Guide/User-Roles-494); [Pricing](https://fibery.com/pricing) |
| Limit per guest | A guest can have access to at most 10 records on Free, 25 on Standard, 100 on Pro, 250 on Enterprise. The guide does not say whether records a guest creates count towards it; do not state either way. | [Pricing](https://fibery.com/pricing) |
| What guests work in | Fibery's standard interface: the records shared with them, under "Shared with Me". They cannot be given whole spaces or databases. The guide does not say whether guests can open custom apps, so do not promise a portal built as a custom app. | [User roles](https://the.fibery.io/@public/User_Guide/Guide/User-Roles-494) |
| Not possible | Registering on their own; an anonymous public portal that people work in (public links are read-only, though a public form can collect submissions); your own brand or web address. | [User roles](https://the.fibery.io/@public/User_Guide/Guide/User-Roles-494); rows above |
| Read-only alternative | Observers are free, can read whole spaces (for example a dedicated portal space with dashboards) and comment, but cannot edit. | [Permissions: use cases](https://the.fibery.io/@public/User_Guide/Guide/Permissions:-some-use-cases-and-examples-430) |

## Smaller gaps worth admitting

- Integrations sync one way, into Fibery. The only true two-way sync is Jira. See `integrations.md`.
- The only ready-made calendar sync is Google Calendar.
- A template can be installed into other workspaces, but later changes to it cannot be pushed out to them. Each workspace is separate and has its own subscription.
- Approval steps are not built in; they are modelled as a status that a person changes.
- Fibery AI works on demand and as a step inside automations. It is not a set of autonomous agents running in the background. Outside agents connect through the MCP server.
- No built-in recurring tasks or follow-up reminders; both are built with automation rules.
- No built-in timer for time tracking; hours are logged in a field, a timer is built with buttons or a custom app.
- People outside the workspace cannot comment on a publicly shared document.
- Live chat support follows European business hours.
- Fibery has a learning curve for people who change the workspace. The first version does not have to be built by hand: Fibery AI builds it from a description in a couple of minutes ([Fibery 101](https://fibery.com/101-questions-about-fibery)).

The four gaps above about calendars, templates, approvals and AI come from answers the Fibery team gave in pre-sales chats in 2026.

## Not published, so say "I don't know"

Uptime SLA, backup retention, penetration tests, right-to-left interface support.
