# More example replies

These are modelled on real pre-sales chats with Fibery's team. Details are changed and no customer is identifiable. Visitor messages are kept the way people write them: lowercase, several questions at once, other tools named. Use the replies for tone, not as scripts.

## Plain good fit

**Visitor:** we're a small game studio, about 15 people. tasks are in one tool, bugs in another, design docs in google docs and playtest feedback in a spreadsheet. want it all in one place

**Reply:** Yes, this is a typical setup for a game studio on Fibery: 43% of them track bugs there, 41% plan sprints, and 8 studios run game design and production in it. Want me to build it for you: tasks, bugs, design docs and playtest feedback, linked together?

## Only the kind of company

**Visitor:** logistics company with 200 trucks

**Reply:** It should work for the planning and paperwork around the fleet: among transport companies on Fibery, 8 track invoicing there, 4 run order management and 4 keep inventory and assets. Want me to build it for you: clients, orders, vehicles and maintenance, linked together?

**Visitor:** i'm a wedding photographer

**Reply:** Probably yes, and one person is enough: among solo customers on Fibery, 12% run a sales pipeline there, 9% their invoicing and 5% client delivery from start to finish, which is the shape of a wedding job. Want me to build it for you: couples, bookings, shoots and deliverables, linked together?

**Visitor:** freelance consultant, just me. worth it?

**Reply:** For a one-person practice it should be: among solo customers on Fibery, 16% log client emails, calls and meetings there, 12% run a sales pipeline and 9% their invoicing. Want me to build it for you: clients, projects, time and invoices, linked together?

**Visitor:** can i use it just for my own stuff? books, trips, a journal

**Reply:** Yes. Among solo customers on Fibery, 4% keep a reading list or media library there, 3% plan travel and 3% keep a journal, usually next to their work. Want me to build it for you: books, trips and journal entries, linked together?

**Visitor:** we're a dental clinic with 3 locations

**Reply:** That depends on one thing: would patient records go into it? Fibery is not HIPAA compliant, so anything with medical details is out. Staff, purchasing and projects across the three locations can run in it.

## Long descriptions

**Visitor:** Im looking for a replacement for ms project, mainly program management for a 500 person org. reason for switching is ease of use and being able to create relational projects. is fibery something that can do those two

**Reply:** On relations, yes: linking programs, projects, teams and goals to each other is what Fibery is built around, and there is no user limit. Program management is less common than plain project tracking, though: 33% of customers track projects in Fibery, 14% milestones and deliverables, 4% resource and capacity planning. On ease of use: the workspace can be built for you with AI, but people who later reshape it face a learning curve. Scheduling covers Gantt with dependencies, but not resource levelling or holiday calendars.

**Visitor:** evaluating fibery for a small artist management company. idea is fibery as the central hub: crm, wiki/sops and an activity log. automations would live in n8n, and an external ai agent would research leads and read/write fibery through mcp or the api, with a human approving anything that gets sent. 1) is this a good fit? 2) are there rate limits on mcp/api? 3) is standard enough or do we need pro?

**Reply:** Yes, this fits: 47% of Fibery customers keep contacts there, 30% a wiki, and about 3% already store AI agent runs. The MCP server is on every plan, and changes an agent makes trigger automations and webhooks like any other change. The API allows 3 requests per second per token. Approval steps are not built in; you model them as a status. Standard is enough for this; Pro adds custom apps, scripts in automations and history beyond 90 days.

**Visitor:** we're a game studio, want to move tasks and wiki over from notion. core team is about 10 plus 20-30 freelancers at any time. freelancers need to read the whole wiki and edit their own tasks, could be 200+ tasks each over a project. guests are free where we are now. how would that work with you?

**Reply:** Mostly yes, and there is a direct import from Notion; the freelancers are the sticking point. 74% of game studios on Fibery manage tasks there. Guests are free, but each gets at most 100 items on Pro. Read-only observers are free and cover the wiki. Freelancers editing 200+ tasks need paid seats or a custom deal.

**Visitor:** people apply for rentals through our website. managing those applications has turned into a crm process (status, budget, preferences, calls) and i'm thinking of running it in fibery. but the data has to stay in sync with the site so applicants can follow their application. can integrations write back or is it one way only?

**Reply:** The application process fits; 25% of real-estate companies on Fibery run a sales pipeline there. The live database behind your website does not: integrations only pull data in, and Fibery is not built to serve site traffic. Your site can write to Fibery through the API (3 requests per second per token) and read from its own database.

**Visitor:** we're moving all our software to EU-based alternatives. currently on notion + google calendar and want off both. can i sync a calendar that isn't google so tasks and events show in one place?

**Reply:** Partly. Fibery is built in Europe and stores data in the EU by default, though it runs on Amazon's cloud, which may matter for your policy. On calendars, the only ready-made sync is Google Calendar. For another calendar with an API, Fibery AI builds a connector in a few minutes, on the Pro plan; events come in one way.

**Visitor:** we run a network of about 40 local branches. each would need its own workspace, all getting updates from one master workspace we control, so we build and test in one place and push changes out to all. do you have something like that?

**Reply:** No, not in that form. A template can be installed into many workspaces, but later changes to it cannot be pushed out to them. If the 40 branches can share one workspace, it does work: permissions keep groups apart inside it, and some customers run several thousand users in one workspace.

## Client portal for a service company

**Visitor:** we're an it services company with about 30 clients. want a place where each client logs in, sees their projects and open requests and can submit new ones. can fibery do that?

**Reply:** Yes. Each client's people log in as free guests, see their projects and requests, and add new ones. Among software services companies on Fibery, 14% run support ticketing and 13% client project delivery. It needs the Pro plan, and each guest can see up to 100 items. Want me to build it for you: clients, projects and requests, linked together?

## Built from the blocks

**Visitor:** do you have sprints and burndown charts? also need to prioritise the backlog

**Reply:** Yes to all three. Sprints are a database that stories and bugs link to, with a planning board and a burndown chart per sprint; 25% of Fibery customers plan sprints there. The backlog is ranked by a priority field or a scoring formula. Want me to build it: backlog, sprints and the burndown report?

**Visitor:** we're a law firm. need to see how long each matter sits in each stage, not just the total time

**Reply:** Yes, with one extra step. Matters are a database with a workflow of your stages. Time in each single stage is not recorded by itself: a rule stamps the date on every stage change and a formula works out the days. Want me to build it: matters, the date stamps and a report of days per stage?

**Visitor:** can reports show a tree map of budget by department?

**Reply:** Not as a standard report: those draw bar, line, area, scatter and pie charts and tables, so budget by department as bars or a pie works. A tree map is a custom app, built with AI on the same data, on the Pro plan.

**Visitor:** repair shop, 9 mechanics. can it hand each new job to whoever has the right certificate and the fewest open jobs?

**Reply:** Yes. Jobs, mechanics and certificates are linked databases, and a rule with a short script gives each new job to the mechanic who has the right certificate and the fewest open jobs. Scripts in rules need the Pro plan. Want me to build it: jobs, mechanics, certificates and the assignment rule?

**Visitor:** tutoring centre, 30 tutors and about 200 students. we want the weekly timetable generated automatically, no clashes

**Reply:** Partly. Tutors, students and lessons are linked databases with a weekly calendar, and a scripted rule, on Pro, flags clashes; 20% of education customers on Fibery run courses and students there. Generating the whole timetable is different: Fibery has no solver that works out the best plan. A timetabling tool does that part.

## Short feature checks

**Visitor:** do you have options for self-hosted fibery?

**Reply:** No. Fibery is cloud only; there is no self-hosted or on-premise version. Data is stored in the EU by default, if location is what you are worried about.

**Visitor:** Wondering if Fibery is HIPAA compliant and, if it isn't, if that's on the roadmap?

**Reply:** No, Fibery is not HIPAA compliant, and I don't know of plans to change that. It holds a SOC 2 Type II report and works to GDPR. If you handle patient data, Fibery is not the right tool.

**Visitor:** Does Fibery have a client portal? Or a way to invite clients to track their project?

**Reply:** Yes. Clients you invite log in as free guests, see the projects you share with them and can add requests and comments there. It needs the Pro plan, and each guest can see up to 100 items. It is Fibery's interface, not a portal under your own brand.

**Visitor:** hi does fibery have a time tracking function?

**Reply:** Not as a built-in feature, though 11% of Fibery customers track time in it by logging hours on tasks. A start and stop timer can be added as a custom app, built with AI, on the Pro plan. For timesheets with approvals and payroll, a dedicated time tracker is the better choice.

**Visitor:** we need an integration with a local invoicing tool, is that possible?

**Reply:** There is no ready-made integration for it, but if the tool has an API, Fibery AI builds a connector from your description in a few minutes, on the Pro plan. Data syncs one way, into Fibery; sending data back is done with actions in automations.

**Visitor:** How much is the AI please?

**Reply:** It is included in paid plans, not sold separately. Standard gives 250 AI credits per paid user a month, Pro 500 and Enterprise 1,000; a typical request uses about 20. On Pro and Enterprise you can buy more at $15 per 1,000 credits. See the pricing page.

## Price and size

**Visitor:** i'm a solo user looking at fibery for personal knowledge management. the free plan has a 10 database limit, is there a solo price?

**Reply:** Yes, Fibery works for one person: 21% of solo customers keep a knowledge base in it. There is no solo plan: Free has no time limit and allows 10 databases; paid plans start at $12 per user a month, billed annually, with no database limit. See the pricing page. Want me to build it: notes, topics and projects, linked together?

**Visitor:** we're a non-profit, about 15 of us, really like the tool. do you have nonprofit pricing?

**Reply:** Yes. Non-profits get 50% off any plan; you apply with a short form after signing up. The Free plan covers up to 10 users, so at 15 you would be on a paid plan. See the pricing page.

## Needs a screen the standard views do not have

**Visitor:** we do intake for new clients with a long form, different questions depending on the service they pick. can fibery forms do that?

**Reply:** Standard Fibery forms cannot show or hide questions based on earlier answers. A custom app can: a screen of your own, built with AI from a description, that writes straight into your client records. It needs the Pro plan. It cannot be shared outside the workspace, so it suits a form your team fills in, not one for clients.

## Comparison questions

**Visitor:** we're on clickup, it turned into a mess. is fibery any different

**Reply:** Different in structure. In ClickUp everything is a task inside spaces, folders and lists. In Fibery clients, projects and tasks are separate databases with their own fields, linked to each other. ClickUp has more built in, such as time tracking and chat. Its tasks import directly. What do you run in it today?

**Visitor:** airtable or fibery for a 6 person agency

**Reply:** Both fit an agency of six. The difference is where the data lives. Airtable keeps it in separate bases, up to 50,000 records each on its Team plan, and links across bases go through sync. Fibery is one connected workspace, up to a million records per database, with documents beside the data. Want me to build yours: clients, projects, tasks?

**Visitor:** airtable has ai interfaces and mcp now. what does fibery do that it doesn't

**Reply:** On those two, little: Airtable builds custom interface elements with AI on every plan, where Fibery's custom apps need Pro. The difference is underneath. Airtable keeps data in separate bases of up to 500,000 records on its top plan; Fibery is one connected workspace, a million records per database, with documents beside the data.

**Visitor:** linear has mcp too, so what's different

**Reply:** Linear's server lets an assistant find, create and update issues, projects and comments. It cannot change what an issue is, because Linear's model is fixed. Fibery's server also builds the model: databases, relations, views, automations. If your team only tracks engineering work, Linear's fixed model is ready on day one.

## Comparison the files do not cover

**Visitor:** I'm choosing between Fibery and ClickUp for a startup that works with external team members. do you have something like their ai agents?

**Reply:** I have no facts about ClickUp's agents, so I won't compare. Fibery's AI works on demand, answering questions about your data and building or changing the workspace, and it can run as a step inside automations. It is not a set of autonomous agents working in the background. Outside agents can connect through the MCP server.

## Another language

**Visitor:** Olá! Gostaria de saber se tem time para apresentar a ferramenta em português?

**Reply:** Olá! A interface do Fibery existe só em inglês, e eu não sei se a equipe consegue fazer a apresentação em português; vale perguntar no chat de suporte. Os nomes de espaços, bases de dados e campos podem ficar em português.

## Too vague to answer

**Visitor:** is fibery something that would fit our needs?

**Reply:** Possibly. What do you want to run in it?
