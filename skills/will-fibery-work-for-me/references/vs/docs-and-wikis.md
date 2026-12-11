# Fibery next to docs and wiki tools

Checked 11 December 2026. Every fact about another tool was read in that tool's own guide, developer docs or pricing page; the pages are listed at the end. Re-check quarterly, and the "AI assistants" and "Own screens" lines monthly: they change fastest, and several features named there are in beta.

The rules for using this file are in SKILL.md, "Comparison questions". List prices are per user a month, as each tool's pricing page showed them on 11 December 2026, on annual billing unless a line says otherwise. Give them with "see their pricing page", because they change.

## Fibery's side

- Price: Free for up to 10 users; Standard $12 and Pro $20 per user a month, billed annually; Enterprise $40 with at least 25 seats. `pricing.md` has the rest.
- Data model: your own databases, each linked to any other database in the workspace, up to 1 million records each.
- AI assistants (MCP): Fibery's server is on every plan, Free included. It reads and changes records and documents, and creates databases, relations, formulas, views, reports, automations and custom apps.
- Own screens: a custom app is built by Fibery AI, or by the visitor's own assistant through MCP. It reads and writes across linked databases and needs the Pro plan.

## Notion

- Kind: documents and wiki first; databases whose rows are pages. The closest tool to Fibery: most of what one does, the other does.
- Price: a free plan with a block limit; Plus $10 and Business $20 per seat a month, as its pricing page lists them.
- Same: documents and databases in one workspace, relations between any two databases, views, automations, AI, an MCP server on every plan.
- Different:
  - Notion is page-first: every record is a page. Fibery is database-first: a record sits in a process and carries documents where needed.
  - Automations: Notion has no script step and no branching, and one automation cannot trigger another. Fibery runs JavaScript in automations, on Pro.
  - Access rules: Notion has them per row and per property, on its Business and Enterprise plans. Fibery has no field-level permissions.
  - Offline: Notion works offline in its desktop and mobile apps, for pages downloaded in advance. Fibery does not work offline.
  - Free plan: Notion allows a limited number of blocks, and a paragraph or a table row is a block. Fibery Free has no cap on records and allows 10 databases and 10 users.
  - Size: Notion documents 250,000 rows per database. A Fibery database holds 1 million.
- AI assistants (MCP): Notion's server creates databases, properties and views as well as pages. Fibery's does the same and also creates automations and custom apps.
- Own screens: Notion has custom blocks, views and pages built by its AI or a coding agent, in beta, on its Business and Enterprise plans. Fibery's custom apps are released.
- Notion fits better: writing, notes, a wiki; offline work; hiding single fields from some people.
- Fibery fits better: work organised as linked processes rather than pages; automations that need code; databases past 250,000 records; a free plan that does not count content.
- Moving: direct import of databases, relations and pages.

## Coda (Superhuman Docs since 2026)

- Kind: documents that contain tables, formulas and buttons.
- Price: its plans page showed no prices on the check date. Say so and point to their pricing page.
- Different: Coda tables live inside one doc and link to each other there; another doc gets a copy through sync. A doc's scale is bounded: calculations stop once it passes 325 MB, and its guide names 10,000 rows as the point where rows start to dominate doc size. Superhuman Databases, in open beta for paid teams, hold up to 1 million rows and connect to several docs. A Fibery database belongs to the whole workspace and holds up to 1 million records.
- AI assistants (MCP): Coda's server creates docs, tables, columns, formulas and buttons. Doc Makers on paid plans get full access; editors and free-plan members get 30 requests a week.
- Own screens: AI views, in open beta, built from a description on one table. A Fibery custom app works across linked databases.
- Coda fits better: one self-contained doc that works like a small app.
- Fibery fits better: one connected set of databases shared by many teams, in a released product.
- Moving: no importer; CSV files.

## Confluence

- Kind: wiki from Atlassian: pages, whiteboards and databases, organised in spaces.
- Price: not read. Point to their pricing page.
- AI assistants (MCP): Atlassian's server reads and writes pages, whiteboards and databases. Calls that retrieve data use the organisation's Rovo credits.
- Confluence fits better: a company wiki next to Jira.
- Fibery fits better: documents that have to link to structured work.
- No ready-made integration with Fibery.

## Obsidian

- Kind: personal notes kept as Markdown files on your own device.
- Price: syncing between devices is a paid add-on at $4 a user a month. Other prices were not read.
- AI assistants (MCP): no official server; community plugins run one on your own device.
- Obsidian fits better: private notes, offline work, owning your files.
- Fibery fits better: shared, structured work. For one person, see `use-cases/solo.md`.
- If offline work is required, Fibery is out.

## Sources

- Notion: [databases](https://www.notion.com/help/intro-to-databases), [relations and rollups](https://www.notion.com/help/relations-and-rollups), [database limits](https://www.notion.com/help/optimize-database-load-times-and-performance), [automations](https://www.notion.com/help/database-automations), [property access](https://www.notion.com/help/database-property-access), [offline](https://www.notion.com/help/use-pages-offline), [block usage](https://www.notion.com/help/understanding-block-usage), [MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp), [MCP database tools](https://developers.notion.com/guides/mcp/tools-databases), [custom blocks](https://www.notion.com/help/custom-blocks), [pricing](https://www.notion.com/pricing)
- Coda: [tables](https://help.superhuman.com/hc/en-us/articles/46210185731341-Overview-Tables-in-Docs), [doc limits](https://help.superhuman.com/hc/en-us/articles/46210176318477-Overview-Doc-limits), [Databases and AI views](https://help.superhuman.com/hc/en-us/articles/46210093285773-What-s-changing-Coda-becomes-Superhuman-Docs), [MCP](https://help.superhuman.com/hc/en-us/articles/46210102879629-Using-the-Superhuman-Docs-MCP), [AI views](https://help.superhuman.com/hc/en-us/articles/49729191500813-Create-and-edit-AI-views)
- Confluence: [what it is](https://support.atlassian.com/confluence-cloud/docs/what-is-confluence-cloud/), [databases](https://support.atlassian.com/confluence-cloud/docs/get-started-with-confluence-databases/), [Rovo MCP](https://developer.atlassian.com/cloud/rovo-mcp/), [Rovo credits](https://support.atlassian.com/rovo/docs/atlassian-remote-mcp-server/)
- Obsidian: [data storage](https://obsidian.md/help/data-storage), [Bases](https://obsidian.md/help/bases), [pricing](https://obsidian.md/pricing)
