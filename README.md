# Hi, I'm Fariz Khanzada

**ERPNext / Frappe developer · ERP integrations · AI-assisted engineering**\
Karachi, Pakistan · open to the UAE and to remote work · [LinkedIn](https://www.linkedin.com/in/fariz-khanzada) · farizkhanzada@gmail.com

I build custom Frappe apps, integrations and business workflows on ERPNext, and I take them from the first
requirement call to production support. I have 3 years of experience with clients in Germany, the UAE and Pakistan,
across HR & Payroll, POS, Accounting, Sales, Inventory, Projects and Timesheets.

Most of my code lives in private client and company repositories, so this page explains what I built, how it
works and what problem it solved.

---

## Experience

| When | Where | What I do there |
|---|---|---|
| May 2026 – now | **phamos** (Germany, remote) | Frappe developer on the company's core app and on customer apps; GitLab flow with code review, unit tests and CI |
| Mar 2025 – May 2026 | **Createch Global Solutions** (Karachi) | ERPNext HR implementation, module customisation, production servers |
| Feb 2024 – Mar 2025 | **Sowaan** (Karachi) | Offline POS with FBR invoicing, HR systems, UAE identity integrations |

At phamos I shipped about 90 commits to production in my first 7 months, and I upgraded a client site from
Frappe v14 through v15 to v16 for its move to Frappe Cloud.

---

## Featured projects

<details open>
<summary><b>Blanket Order Contracts</b> · a customer app I built from scratch · Frappe v16, Frappe Cloud</summary>

<br>

**Problem.** The customer sells under framework contracts: a customer agrees to a total quantity and then calls
it off in smaller orders over months. Standard ERPNext has Blanket Orders, but they do not reserve stock, do not
show what is still open, and do not stop a call-off that breaks the contract.

**What I built.** I extended the standard Blanket Order instead of adding a parallel contract DocType, so users
stay in screens they already know.

- Reserves available stock when a selling Blanket Order is approved
- Turns the quantity that cannot be reserved into open demand that flows into Material Requests, Purchase Orders and receipts, without blocking customer call-offs
- Shows open Blanket Orders on the Sales Order, validates each call-off against its contract, and lets the user pick the right contract when several are open
- Hands the reservation and its warehouse over from the Blanket Order to the Sales Order, and supports re-reservations
- Shows a commercial quantity overview per item: ordered, reserved, called off, available
- Manages the contract lifecycle: amend, complete, release, archive

</details>

<details open>
<summary><b>Mailcow ↔ ERPNext Calendar</b> · CalDAV integration · Python, Frappe</summary>

<br>

**Problem.** The team plans meetings in ERPNext but lives in their Mailcow mail and calendar. Two calendars meant
double entry and missed meetings.

**What I built.**

- Sync of ERPNext Events to Mailcow over CalDAV, with required and optional attendees
- Recurring events, including weekdays-only repeats, with copies that stay independent in Mailcow
- Team daily schedules that pick free slots from team members' mailboxes
- Employee availability: free slots calculated from Mailcow calendars, time-zone aware and without weekends, plus appointment slots and a calendar view with filters and status colours
- DAV credentials moved from the User to the Email Account, so the sync no longer depends on a user record

</details>

<details>
<summary><b>Monthly Implementation Summary</b> · project billing · Frappe, JS</summary>

<br>

- Timesheet tab with sorting and filters, and an approval dialog where the reviewer can correct billable hours
- Sales Invoice creation straight from the summary; the Delivery Note is submitted automatically and duplicate invoices are blocked
- Fixes that kept billing right: timesheets from the previous day, overlapping timesheets, invoice numbering by month

</details>

<details>
<summary><b>Offline POS + FBR Digital Invoicing</b> · Sowaan · ERPNext, Vue.js</summary>

<br>

**Problem.** Shops in Pakistan must report every invoice to FBR, but their internet drops during the day.

**What I built.** An offline-first point of sale based on POS Awesome. Sales continue without internet, invoices
queue locally, and they sync to FBR automatically once the connection returns.

</details>

<details>
<summary><b>AI Risk Guard</b> · safety for AI-written code · Python, GitLab CI</summary>

<br>

**Problem.** Our AI developer bot can take a GitLab issue all the way to an open merge request. A one-line change
such as `ignore_permissions=True` or a new Custom Field passes the tests and an AI review, yet can change data or
access on every live site.

**What I built.** A CI job that reads each merge request's diff and finds changes in four areas: Custom Fields and
Property Setters, permissions and roles, data writes (commits, raw SQL, deletes, patches) and framework overrides.
A bot-written merge request with such a change stops until a person checks it and adds the label `risk-approved`.
People's merge requests only get a note.

**Result.** Replayed on the last 40 merged merge requests, it held the 2 risky bot changes, including a
`delete_doc(..., ignore_permissions=True)`, and left the rest alone. 21 unit tests.

</details>

<details>
<summary><b>HR, attendance and identity integrations</b> · ERPNext HRMS, REST</summary>

<br>

- Complete ERPNext HR implementations (employees, attendance, leave, payroll) for SRCA and for Createch's clients
- ZKT attendance machines and Intellitech Attendance Cloud synced with ERPNext
- For Darul Barak (UAE): a passport scanner and Emirates ID capture that turn scanned documents into ERPNext records

</details>

---

## How I work

- **Standard first.** I extend ERPNext's own DocTypes and flows before I add new ones, so upgrades stay easy.
- **Small, tested changes.** Semantic commits, one merge request per issue, unit tests with every change.
- **Close to the client.** I clarify the requirement before I build and support the feature after go-live.
- **AI with a person in charge.** I use Claude Code every day, and I build the checks that keep AI-written code safe.

## Tools

**ERP:** ERPNext · Frappe v14–v16 · Frappe Cloud · custom apps · DocTypes · workflows · script and query reports · print formats · fixtures and patches\
**Code:** Python · JavaScript · Vue.js · SQL / MariaDB · REST APIs · CalDAV · unit tests\
**Ops:** Linux · Bench · Docker · Nginx · SSL · Git · GitLab CI/CD · version upgrades · server migration\
**AI:** Claude Code · AI code review and bot workflows in CI · human-in-the-loop safeguards

## Currently

Making AI-written code safe to ship in Frappe projects: clear boundaries for what a bot may change on its own,
and where a person has to sign off. Next I want to bring e-invoicing to ERPNext for the UAE and Germany.

Open to ERPNext roles in the UAE and to remote work with German and UAE clients.
