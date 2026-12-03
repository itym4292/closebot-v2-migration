# CloseBot V2: What Changed in the Builder, What It Costs per Month, and Whether to Migrate From Legacy

CloseBot V2 makes the Agent node the unit of everything: each agent carries its own prompt sections, switches on the tools it is allowed to use, and hands leads to another agent through exits. Billing moved to a subscription plus usage, and if you are still on the Legacy (V1) build, the move is one-way. CloseBot's migration documentation states that neither migration path can be undone.

For most agencies the working answer is one agent and three tools: Update Contact, Check Appointment Availability, Book Appointments. Exits only earn their place when a lead must never reach a calendar before something else happens, such as a deposit clearing.

What follows is the part that decides budgets and timelines: where the published plan prices disagree, what usage actually adds up to at 10,000 and 100,000 messages, and the sub-account rule that determines whether your white-label offer survives the upgrade.

> **Quick pick.** Start on Free to test one agent (100 message responses a month included). Move a single business onto Business once you are past that cap. Take Agency only if you resell agents to clients and bill the usage back with markup. One warning before you enter a card: the published entry price is inconsistent between sources, and the table below shows both figures rather than picking one. 👉 [Open a CloseBot account and check the current plan list](https://app.closebot.com/a?fpr=li87)

## CloseBot V2 plans at a glance

CloseBot's help center describes three plan types, Free, Business and Agency, and price trackers checked in November 2026 also list a custom Growth tier. The plan names are stable; the numbers are not. One tracker lists the mid tier as Business at $97/month, another lists it as Core at $64/month, and CloseBot's own help documentation from April 2026 uses the Business label.

| Plan | Core differences | Price as listed | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | 100 message responses a month included, then $0.08 per message; 1 seat; unlimited agents | $0 | Monthly | [ Free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Message ceiling starts at 500/month and you raise it as you need; bulk pricing at higher ceilings; 2x overage rate drawn from your wallet; one listing shows up to 100,000 responses and unlimited seats | $97/mo month-to-month, or $81/mo on annual billing ($970/yr); a second tracker lists $64/mo | Monthly or annual | [ Business plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | White-label client portal, re-billing with your own markup, per-message rate you resell to clients | $397/mo as last stated in May 2026; per-message rate listed as $0.006 or $0.012 depending on source and date | Monthly | [ Agency plan](https://app.closebot.com/a?fpr=li87) |
| **Growth** | HIPAA support, SLAs, quarterly audits, priority uptime and support | Custom | Custom | [ Ask about Growth](https://app.closebot.com/a?fpr=li87) |

Two things to settle before paying. The entry price conflict is real: $64 and $97 are not the same plan at different discounts, and the annual figure ($970) works out to $81/month, which sits between them. Both November 2026 trackers also state a 7-day trial on paid plans, and neither lists a refund window.

## What CloseBot V2 changed in the builder

The old build was a chain of single-purpose nodes. V2 collapses that into agents, and the official mapping is short enough to keep next to you during a rebuild.

| V1 (Legacy) node | What replaces it in V2 |
| --- | --- |
| Objective | The agent's prompt, plus the Update Contact tool |
| Delay | Follow-up sequences, or an exit fired by a tag rule |
| Booking node | Book Appointments and Check Appointment Availability tools on the agent |
| Property node | A tool on the agent, such as Get Property Details |

A working agent in the simple builder is three steps. Write a prompt section: "Find out what they need, then offer times and book one. We need their first name, email and phone before booking." Switch on the three tools. Publish. The agent decides how to ask for the details, so the conversation doesn't read like a form, but the prompt makes those fields a condition of booking and Update Contact writes each answer to the contact record as it arrives.

Prompt sections are titled blocks, not one wall of text. That matters at length: an agent reading labelled sections behaves more predictably than one parsing ten tangled conditions in a paragraph. CloseBot's own example of the failure mode is a real estate prompt where buyer, seller and wholesale routing rules all live in one block, and booking instructions the agent is free to ignore.

Any agent can also call a custom tool or an MCP server, hit an endpoint on your own system, and bring the response back into the conversation.

## Simple builder or advanced builder?

The simple builder wires one source (your GoHighLevel or HubSpot connection) to one agent, and writes the global prompt from that source's fields, so the agent starts with the business context already in place. The advanced builder connects several agents with exits.

The rule for splitting is narrower than most people assume. Use more than one agent when an agent should not have a tool yet, for example booking before qualification is complete, or when different leads need genuinely different conversations. Do not add an agent just to hold more instructions. That is what prompt sections are for.

A gym build shows the line clearly. Weight loss, muscle gain and cardio leads all get handled by one agent with a section per goal and a line saying which calendar each reason books on. Cardio is the exception: a deposit is required first, so those leads are not booked by the main agent at all. When the payment workflow tags the contact as paid, a tag-rule exit fires and hands them to a booking agent that can only see the miscellaneous calendar. One handoff, used where something must never happen early.

## What V2 costs at 10,000, 50,000 and 100,000 messages

Three costs stack on top of the subscription: message responses, knowledge library storage, and your own model tokens. The third one is the one people miss. V2 requires you to use your own API key from a provider such as Anthropic or OpenAI, and CloseBot does not cover those provider costs. Your CloseBot invoice is not your total AI bill.

Message responses are the main recurring line. CloseBot's help documentation from April 2026 puts Agency plans at $0.006 per message; two trackers checked in November 2026 list $0.012. The difference doubles everything:

| Messages per month | At $0.006 | At $0.012 |
| --- | --- | --- |
| 10,000 | $60 | $120 |
| 50,000 | $300 | $600 |
| 100,000 | $600 | $1,200 |

On Business plans the model is different: a ceiling that starts at 500 messages a month, which you raise by paying more, with bulk pricing improving as the ceiling goes up. Inside the ceiling there is no per-message charge. Past it, the overage comes out of your wallet at 2x the rate. Free runs 100 responses included, then $0.08 each.

Knowledge storage is small until it isn't. Every plan includes 1MB, and add-on storage runs $0.10 to $3.00 per MB per month depending on how much you buy, cheaper at volume. Only the extracted text is billed, so video is charged on its transcript. For scale, 1MB of text is roughly 1,000 pages. A 500MB library sits near $50/month at the low end of that band; under the 2025 rate of $0.006/MB per day, which works out to about $0.18/MB per month, the same library ran closer to $90.

👉 [Check the current per-message rate before you set client markups](https://app.closebot.com/a?fpr=li87)

## Migrating from Legacy: two paths, both one-way

CloseBot no longer gives sub-accounts full edit access to AI Agents. The stated intent is that sub-accounts get sold to businesses, not to other agencies. That policy is what forces the migration decision, and there are two routes out of Legacy. Neither can be reversed.

**Route 1: migrate sub-accounts under your own CloseBot Agency account.** Migrate your own account first; sub-account migration is blocked until you do. Then click **Migrate Now** on the user row, review and confirm the implications, and sign in when redirected. Your sources and agents (a persona and job flow pair) are already created and knowledge uploads are attached. The last step is publishing the job flow.

Publishing is the switch. Legacy stops responding and the new account takes over the message traffic. One detail catches people: publishing a job flow attached to one or more sources moves all traffic from every attached source at once. If several agents support the same source, publish them close together so the system keeps running correctly. Duplicate a job flow first if you want to test, and use the testing portal before going live. V2 behaves differently from its Legacy counterpart in places, which CloseBot says outright.

After migration your White Label settings page stays editable. Bots and other settings inside Legacy get disabled.

**Route 2: paste your affiliate link and let sub-accounts migrate themselves.** They buy their own CloseBot account and are attributed to your link. Enabling this starts CloseBot sending them email. You can set it as the default for new sub-accounts in the White Label settings, and support can flip existing sub-accounts in bulk.

There is one more thing to read before publishing: CloseBot maintains a separate help article on GoHighLevel workflows that stop working after V2. If your build leans on GHL workflow logic rather than the agent itself, read that page before you switch traffic, because the fix usually lives in the workflow, not the agent.

## What the sub-account rule means for your offer

If your product is a white-label bot the client logs in and edits, that model does not fit V2 as built. The client either loses edit access, or becomes a CloseBot customer in their own right.

That leaves two commercial shapes. Keep every agent under your Agency account and handle edits yourself, which preserves control and your markup on usage, at the cost of becoming the support desk for every prompt tweak. Or let clients buy their own accounts through your affiliate link, which keeps them self-sufficient and pays you attribution instead of margin.

Neither is wrong. They suit different client bases, and the choice has to be made before you click Migrate Now, because the doc is explicit that it cannot be undone afterwards.

👉 [Set up an Agency account and test a duplicated flow before publishing](https://app.closebot.com/a?fpr=li87)

## Who should not migrate yet

Three situations justify waiting.

Your build depends on GoHighLevel workflows that you have customised heavily. The V2 migration changes which layer owns the logic, and CloseBot has published a dedicated article on GHL workflows breaking. Read it, then decide.

Your clients edit their own agents today. Pick a route from the section above first. Migrating and then discovering the access change is the expensive order.

You have not tested V2 behaviour. Duplicate a job flow, run it in the testing portal, and compare it against what Legacy does with the same leads. Publishing is a traffic switch with no rollback.

## FAQ

**What is the difference between CloseBot V2 and CloseBot Legacy?**
V2 is built around the Agent node with prompt sections, tools and exits. Legacy, originally called CloseBot Classic, used single-purpose nodes: Objective, Delay, booking and property nodes. V2 replaced each of those with an agent prompt, a follow-up sequence or tag-rule exit, and tools respectively.

**Can I keep running V1?**
Legacy keeps handling traffic until you publish the migrated job flow. At that point Legacy stops responding automatically and the new account takes over. Its bots and settings are then disabled, though White Label settings remain editable.

**Will migration interrupt conversations in progress?**
The switch happens on publish, and it applies to every source attached to that job flow at once. Publishing all agents that support a source close together is the way to avoid a gap.

**Can I undo a migration?**
No. CloseBot's documentation marks both migration options as irreversible.

**Do I need my own API key?**
Yes. V2 requires your own key from a provider such as Anthropic or OpenAI, and CloseBot does not cover those token costs. Budget for them separately from your subscription and message charges.

**How much does CloseBot V2 cost per month?**
A subscription plus usage. The subscription figures circulating in November 2026 are $97/month for Business month-to-month or $81/month on annual billing, $397/month for Agency as last stated in May 2026, and $0 for Free with 100 responses. A second tracker lists the mid tier at $64/month, so confirm the current number before you commit.

## Which build fits your case

Lead qualification and booking on one calendar: simple builder, one agent, three tools, no exits. The whole build is a prompt section, a tool switch and a publish.

Different lead types heading to different calendars: still one agent, with a prompt section per path and a line naming the calendar for each. Add an exit only where something must never happen early, like booking before a deposit clears.

Multiple clients under your own brand: Agency account, custom variables filled in by each client in their portal, one agent serving many sub-accounts. Decide first whether clients keep edit access, because that choice sets which migration route you take.

Before you pay, confirm three things on the plans page: the current entry price (the sources disagree between $64 and $97), the per-message rate that applies to your plan ($0.006 or $0.012 changes your markup math), and the fact that migration runs one way only.

👉 [Start with one agent and three tools on CloseBot](https://app.closebot.com/a?fpr=li87)
