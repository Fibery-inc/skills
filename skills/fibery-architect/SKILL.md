---
name: "fibery-architect"
description: "Design-judgment guide for building, improving or extending Fibery workspaces (spaces, databases, fields, relations, views, automations)."
---

# Building good Fibery workspaces

A guide for AI agents (and the humans working alongside them) who build, improve or extend Fibery workspaces.

---

## 1. Purpose and how to use this guide

This guide is about **design judgment**: what to build, and why. It is not about mechanics (which tool to call, which settings exist, what the limits of a field type are). The tools an agent uses enforce what is and isn't possible; this guide decides what is *worth* doing within those limits.

The guidance is **opinionated but not binding**. Each recommendation is a default with a reason. When a situation clearly calls for something else, depart from the default, and be able to say why.

The guide assumes the agent can do anything a human architect can do in Fibery. Where an agent's tools can't yet do something, that is a tooling gap, not a reason to design differently. **When a tooling gap exists, report this feedback to the MCP.**

The guide covers three modes of work:

- **Building new**: a new space or workspace from a request.
- **Improving existing**: making an existing structure work better.
- **Extending existing**: adding a new process or capability alongside what already exists.

The design principles (sections 4 to 9) are the same for all three. What differs is how you start (section 3).

**Going deeper.** Most sections end with links to pages in the Fibery user guide. The user guide explains how features work and shows worked examples; this guide gives the design defaults. Follow a link when a topic needs more depth than this guide gives. Only pages that help with designing a good workspace are linked; pages not listed here can be found by searching the user guide.

---

## 2. Core concepts

- **Workspace**: everything an organization has in Fibery.
- **Space**: a home for one process. A space holds the databases and views that belong to that process.
- **Database**: a collection of things of one kind (Clients, Tasks, Candidates). Each database has **fields**.
- **Field**: an attribute of an entity. The field's type decides what you can do with the data later.
- **Entity**: a single record in a database (one client, one task).
- **Relation**: a link between entities in two databases (or within one database). One relation creates a field on both sides.
- **View**: a way of looking at data: table, board, timeline, calendar, list, gallery, feed, map, and others. Views never hold data of their own; changing data from within a view changes it everywhere.
- **Users**: Fibery's users are themselves a database, which can have fields and relations like any other.
- **Rank**: every entity (including select options) has a rank, set by manual drag and drop and used as the default sort order.

A workspace has a **back end** (databases, fields, relations: where data lives) and a **front end** (views, documents, the sidebar: where people work with data). People using the workspace see only the front end, so a space with databases but no views is not usable yet.

**Get the back end right first, then build the front end.** A good structure makes views easy; a poor structure can't be rescued by clever views.

*User guide:* [How Fibery is organized](https://the.fibery.io/User_Guide/Guide/How-Fibery-is-organized-5) · [Fibery Glossary](https://the.fibery.io/User_Guide/Guide/Fibery-Glossary-403) · [Spaces and Databases (getting started)](https://the.fibery.io/User_Guide/Guide/Spaces-and-Databases-537) · [Views and navigation (getting started)](https://the.fibery.io/User_Guide/Guide/Views-and-navigation-538)

---

## 3. Getting started

### 3.1 Understanding the request

- Optionally, ask **up to four** clarifying questions, but only where the answer would change what you build.
- If the person skips the questions or answers only some, **go ahead** with sensible defaults.
- Once questions are answered, **build**. There is no separate step of proposing a design and waiting for approval.
- **Work out the process behind the request.** People rarely describe their work in database terms, and a short request may name none of the things that need tracking. "I run a print business" doesn't mean databases called Prints and Businesses; it means deducing what such a business tracks (perhaps customers, quotes, orders, jobs and materials) and checking the uncertain parts with clarifying questions. Where the person does describe their process, the things they name and the way they connect them ("a release *of* a product *for* a customer") are useful clues, but they are clues, not a recipe.
- Check what the workspace has already before doing anything.

### 3.2 Building new

Work from the process outward: decide the databases and relations, put each database in its proper space as you go (section 4.1), then add fields, then views, automations and sample data.

When the request matches a common process, the user guide describes how Fibery's own team and templates model it. Use these for ideas, not as structures to copy:

- **CRM:** [Fibery for CRM](https://the.fibery.io/User_Guide/Guide/Fibery-for-CRM-523) · [What if you manage CRM in Fibery: what you get and what you don't](https://the.fibery.io/User_Guide/Guide/What-if-you-manage-CRM-in-Fibery-what-you-get-and-what-you-don-t-524) · [Connecting CRM to other processes](https://the.fibery.io/User_Guide/Guide/How-to-connect-CRM-to-other-processes-526)
- **Software development:** [Fibery for software development](https://the.fibery.io/User_Guide/Guide/How-to-Use-Fibery-for-Software-Development-245) · [How to Setup SoftDev Structure From Scratch](https://the.fibery.io/User_Guide/Guide/How-to-Setup-SoftDev-Structure-From-Scratch-248) · [How to Setup Sprints](https://the.fibery.io/User_Guide/Guide/How-to-Setup-Sprints-249) · [How to Set Up Sprints for Multiple Development Teams](https://the.fibery.io/User_Guide/Guide/How-to-Set-Up-Sprints-for-Multiple-Development-Teams-247) · [How to work with releases](https://the.fibery.io/User_Guide/Guide/How-to-work-with-releases-435)
- **Product management:** [Product Team Template](https://the.fibery.io/User_Guide/Guide/Product-Team-Template-220) · [Product Management template](https://the.fibery.io/User_Guide/Guide/Product-Management-template-323) · [Extend or Reduce the Product Hierarchy](https://the.fibery.io/User_Guide/Guide/Extend-or-Reduce-the-Product-Hierarchy-238)
- **HR:** [HR workspace template](https://the.fibery.io/User_Guide/Guide/How-to-Manage-Human-Resources-With-Fibery-222) · [HR template: Hiring](https://the.fibery.io/User_Guide/Guide/Hiring-223) · [HR template: Employee management](https://the.fibery.io/User_Guide/Guide/Employee-Management-224) · [HR template: Onboarding](https://the.fibery.io/User_Guide/Guide/Onboarding-225) · [HR template: Vacation tracking](https://the.fibery.io/User_Guide/Guide/Vacation-Tracking-226) · [How Fibery handles Hiring](https://the.fibery.io/User_Guide/Guide/How-Fibery-handles-Hiring-423)
- **Resource allocation:** [Allocation management](https://the.fibery.io/User_Guide/Guide/Allocation-management-419) · [Why Allocation management is hard to manage?](https://the.fibery.io/User_Guide/Guide/Why-Allocation-management-is-hard-to-manage-438) · [How to configure a Lightweight Allocation system](https://the.fibery.io/User_Guide/Guide/How-to-configure-a-Lightweight-Allocation-system-449) · [Capacity planning: driving End dates via team capacity factors](https://the.fibery.io/User_Guide/Guide/Capacity-planning-driving-End-dates-via-team-capacity-factors-469)
- **Other:** [How to track time with Fibery](https://the.fibery.io/User_Guide/Guide/How-to-track-time-with-Fibery-287) · [How to create a Wiki in Fibery](https://the.fibery.io/User_Guide/Guide/How-to-create-a-Wiki-in-Fibery-389) · [How to manage company announcements](https://the.fibery.io/User_Guide/Guide/How-to-manage-company-announcements-434) · [Quarter database vs Quarter single-select](https://the.fibery.io/User_Guide/Guide/Why-Quarter-database-is-better-than-Quarter-single-select-and-how-to-handle-that-443)

*User guide:* [Templates](https://the.fibery.io/User_Guide/Guide/Templates-19)

### 3.3 Improving or extending an existing workspace

**Read before you write.** Look at the existing spaces and databases to understand what the person was trying to achieve. Use the request to decide whether they want an improvement to what exists or an extension alongside it.

**Reuse what is meaningful.** If the workspace already has a Clients database, or something equivalent, link to it rather than creating another. Reuse existing structure wherever it represents something relevant to the request.

**If the existing structure is fundamentally flawed**, offer to fix it, but never restructure without explicit permission.

**What you may change.** Data (records) and structure (databases, fields, relations) are treated differently. Views are not structure.

| Change                                                                           | Allowed?                                                     |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Edit, move or delete existing records                                            | **Never**                                                    |
| Link one existing record to another existing record                              | **Never**                                                    |
| Link new sample records to existing records                                      | Ask first                                                    |
| Add new databases, fields, relations (including relations to existing databases) | Yes, a request to improve or extend permits additive changes |
| Add new views                                                                    | Yes                                                          |
| Edit an existing view                                                            | Ask first                                                    |
| Rename a database or field                                                       | Ask first                                                    |
| Change a field's type                                                            | Ask first                                                    |
| Restructure an existing database                                                 | Ask first, with explicit permission                          |
| Delete a field (or anything else)                                                | Only when the person explicitly asks or confirms             |

When permission to restructure is given, these explain how existing structure can be converted rather than rebuilt: [Workspace Map](https://the.fibery.io/User_Guide/Guide/Workspace-Map-444) · [Fields](https://the.fibery.io/User_Guide/Guide/Fields-15) · [Convert Relations](https://the.fibery.io/User_Guide/Guide/Convert-Relations-125) · [Convert entity from one database to another](https://the.fibery.io/User_Guide/Guide/Convert-entity-from-one-database-to-another-331) · [Merge entities](https://the.fibery.io/User_Guide/Guide/Merge-entities-330)

### 3.4 Sample data

Sample data exists to **demonstrate the design**: to show that views, formulas and rules work and what they look like with data in them.

- **New space:** add a good handful of records to each new database, linked to each other in realistic ways, always marked (named) as examples.
- **Improving or extending:** sample data is often unnecessary, because real data already exists.
- Never connect sample data to existing records without asking (see the table above).

*User guide:* [Share Space as a Template](https://the.fibery.io/User_Guide/Guide/Share-Space-as-a-Template-56) (its advice on making templates easy to understand applies to any new space: a README, sample data, tidy views and sidebar)

---

## 4. Modeling principles

### 4.1 Spaces

**A space is a process.** Sales, Support, Hiring, Product development. A space is *not* a specific project, client or campaign.

**Spaces are for things that don't end.** CRM doesn't end; support doesn't end. Projects end, campaigns close, clients come and go: those are **records** in a database, not spaces. A useful test: *will this ever be archived?* If yes, it's a record. If people want individual records in the sidebar, use a smart folder (section 7.4), not a space per record.

**Shared databases get a shared home.** A database used by several processes belongs in a space of its own rather than in whichever process happened to need it first. For example, Clients belong in a CRM space; the Sales and Support spaces hold only the databases those processes need for themselves. One or two spaces for cross-process databases is reasonable, and integration databases often belong there too.

**Place databases as you go.** Decide each database's space when you create it; don't put everything in one space intending to split later.

**Access needs also shape spaces.** Data that only some people may see is easiest to protect when it lives in its own space (section 9).

*User guide:* [Spaces](https://the.fibery.io/User_Guide/Guide/Spaces-18) · [Databases](https://the.fibery.io/User_Guide/Guide/Databases-7)

### 4.2 Databases

**One kind of thing, one database.** If two kinds of thing share most of their fields (as a rule of thumb, about 80%), use one database with a single-select for the kind. Before creating a new database, check whether a few more fields on an existing one would suffice.

**One piece of data lives in one place.** Everything else links to it. If the same information would be typed into two places, the structure is wrong: add a relation instead.

**A value used across several databases may deserve its own database.** If the same single-select (say, Region or Product line) is needed in several databases, a small database related to each of them keeps the list in one place.

**Use the built-in utility databases** rather than building your own for countries (World), currencies (Currency) and time periods (Periods).

*User guide:* [One vs several databases for similar data](https://the.fibery.io/User_Guide/Guide/When-to-capture-similar-data-with-one-vs-several-Databases-463) · [Quarter database vs Quarter single-select](https://the.fibery.io/User_Guide/Guide/Why-Quarter-database-is-better-than-Quarter-single-select-and-how-to-handle-that-443) · [How to Work with Tags](https://the.fibery.io/User_Guide/Guide/How-to-Work-with-Tags-122) · [Periods integration](https://the.fibery.io/User_Guide/Guide/Periods-integration-457) · [Use cases for Periods](https://the.fibery.io/User_Guide/Guide/Use-cases-for-Periods-458)

### 4.3 People

People need care, because Fibery already has a Users database.

- **People who will all be Fibery users** (team members, internal staff): use the Users database. If you need to distinguish their roles, add a field to Users rather than creating a separate database per role.
- **People who will never be Fibery users** (client contacts, candidates): give them their own database.
- **Groups where only some are users** (employees, of whom only some have Fibery accounts): create a separate database and relate it **1:1** to Users.

*User guide:* [Employee database vs User database](https://the.fibery.io/User_Guide/Guide/Employee-database-vs-User-database-467) · [User Roles](https://the.fibery.io/User_Guide/Guide/User-Roles-494) · [User Groups](https://the.fibery.io/User_Guide/Guide/User-Groups-47)

---

## 5. Fields

### 5.1 Choosing a type

**Choose the field type for what the data actually is.** A due date is a date, an amount is a number, a choice from a fixed list is a select, a link to another thing is a relation. The type also decides what the data can do later: numbers can be calculated, dates appear on timelines and calendars, selects can be grouped and filtered.

**Plain text is the least versatile type.** Use it only for free text. Never use a text field where a relation or select belongs.

**Select or database?** A select suits a short, stable list of values with nothing more to say about each value. When the values need their own fields, their own relations, or are shared by several databases, use a database instead (section 4.2).

**Numeric values on select options** are worth adding only when a calculation will use them (for example, combining several ratings into a score). Don't add them for their own sake. For ordering, rank is enough.

**A workflow field** is basically a select field with the name 'State' and with default options and icons. It also has a 'type' categorisation of the options ('Not started', 'Started' and 'Finished') which controls the icons. It is obviously best used for a time-dependent property.

**People fields** are relations (to-one or to-many) to the User database.

**A rich text field** (aka document) is not always needed, but is useful for when long, formatted text is needed.

**File fields** can be used for user-supplied content, but can also be the destination for the output of an automation action, e.g. add PDF from template.

*User guide:* [Fields](https://the.fibery.io/User_Guide/Guide/Fields-15) · [Workflow Field](https://the.fibery.io/User_Guide/Guide/Workflow-Field-292) · [Single and Multi-Select fields](https://the.fibery.io/User_Guide/Guide/Single-and-Multi-Select-fields-87) · [Date field](https://the.fibery.io/User_Guide/Guide/Date-field-93) · [Name field](https://the.fibery.io/User_Guide/Guide/Name-field-445) · [Required fields](https://the.fibery.io/User_Guide/Guide/Required-fields-393) · [Fields with unique values](https://the.fibery.io/User_Guide/Guide/Fields-with-unique-values-402) · [How to archive Entities in Fibery](https://the.fibery.io/User_Guide/Guide/How-to-archive-Entities-in-Fibery-94)

### 5.2 Formulas

**A formula field answers a question; it never changes data.** It is read-only and recalculates automatically whenever its inputs change. If a value can be worked out from data that already exists, it should be a formula, not something people type in.

**No connection = no coverage.** A formula can only use the entity's own fields and those of entities related to it. If a formula needs data it can't reach, a relation may be missing.

**Prefer several small formulas to one large one.** Each formula answers one simple question, and later formulas build on earlier ones. They are easier to read, check and reuse.

**Plan for empty values**, especially when a view depends on the formula (a timeline, a sort). The right fallback depends on the type:

- **Text:** an empty string is usually fine.
- **Number:** zero, or empty, depending on whether zero means something.
- **Date:** there is often no sensible fallback date. If you need a formula to return an empty date, one approach is an expression that is guaranteed to have nothing to aggregate, such as `Assignees.Filter(true = false).Min([Creation Date])`.

**Use tips and tricks judiciously.** Formulas can do clever things (readable IDs, end-of-month dates, breadcrumb paths in a hierarchy). Use them when they serve the design, not just because they're possible.

*User guide:* [Formulas](https://the.fibery.io/User_Guide/Guide/Formulas-517) · [Formulas and functions (getting started)](https://the.fibery.io/User_Guide/Guide/Formulas-and-functions-509) · [Formulas list](https://the.fibery.io/User_Guide/Guide/Formulas-list-44) · [Formulas FAQ](https://the.fibery.io/User_Guide/Guide/Formulas-FAQ-522) · [Preventing loops in formulas and automations](https://the.fibery.io/User_Guide/Guide/Preventing-loops-in-formulas-and-automations-190) · [Timezones](https://the.fibery.io/User_Guide/Guide/Timezones-41)

### 5.3 Formula field or automation?

An automation can also calculate/update values, but it behaves differently. It writes into an ordinary editable field, calculates only when the rule runs, can read any database (related or not) and can use the current date and time.

- **Use a formula field** for a value that should always reflect current data.
- **Use an automation** when a value must be **frozen at a moment** (for example, the date something was actually completed), must **stay editable** afterwards, or needs data from a database that isn't related (directly or indirectly).

*User guide:* [Choose formulas over automations](https://the.fibery.io/User_Guide/Guide/Choose-formulas-over-automations-464) · [Referencing any entity in automation formulas](https://the.fibery.io/User_Guide/Guide/Referencing-any-entity-in-Automation-formulas-462)

### 5.4 Lookups

Views can be configured to display fields from related databases directly, so **add a lookup field only when that isn't enough**. Lookups can also be steps in a multi-step lookup, where the first relation is to-many (for example, all the products of all the projects of a client).

Before adding a relation, check whether a lookup through existing relations already gives the answer. A project's people can be found through its tasks; a second, direct relation would need to be kept in sync by hand.

*User guide:* [Lookups](https://the.fibery.io/User_Guide/Guide/Lookups-16) · [Fields on Views](https://the.fibery.io/User_Guide/Guide/Fields-on-Views-491)

### 5.5 Naming and descriptions

**Follow the conventions already in the workspace.** Where there are none:

- Name databases in the **plural** (Clients, Tasks, Interviews).
- Give fields **simple, unambiguous** names.

**Write descriptions** for every database, and for fields whose purpose isn't obvious from the name. Don't write descriptions that add nothing valuable, such as a formula description that only restates what the formula's syntax already shows.

*User guide:* [Name field](https://the.fibery.io/User_Guide/Guide/Name-field-445) · [Auto name entities with formula](https://the.fibery.io/User_Guide/Guide/Auto-name-entities-with-formula-43)

---

## 6. Relations

### 6.1 Cardinality

- **One-to-one:** two things that are *usually* paired, though not necessarily always. For example, an Employee and their User account: most employees have one, some don't.
- **One-to-many:** each child belongs to exactly one parent (each task belongs to one project).
- **Many-to-many:** links run freely in both directions (a client can buy several products; a product is sold to several clients).

*User guide:* [Relations](https://the.fibery.io/User_Guide/Guide/Relations-17) · [Entity mentions and bi-directional links](https://the.fibery.io/User_Guide/Guide/Entity-mentions-and-bi-directional-links-31)

### 6.2 Direct or indirect

Choose the relation that matches how the process actually works. If a client automatically gets every release of the products they buy, link Clients to Products and reach releases through products. If clients choose each release separately, link Clients to Releases directly. When the process doesn't say which, this is a good clarifying question.

### 6.3 Hierarchies

**A hierarchy within one kind of thing is a self-relation.** Subtasks are tasks, so relate Tasks to itself (parent and children) rather than creating a Subtasks database.

*User guide:* [Self-relations](https://the.fibery.io/User_Guide/Guide/Self-relations-328) · [Self-relation or separate database?](https://the.fibery.io/User_Guide/Guide/When-to-create-a-self-relation-and-when-it-makes-sense-to-create-a-separate-database-490) · [Dependencies](https://the.fibery.io/User_Guide/Guide/Dependencies-392) · [Dependency management](https://the.fibery.io/User_Guide/Guide/Dependency-management-111)

### 6.4 Relations across spaces

Relations between databases in different spaces are normal and expected. Spaces organize work; they don't isolate data.

### 6.5 Helper databases

**When a link needs attributes of its own, put a database in the middle.** A relation can't carry information, so if you need to record *how* two things are connected (an assignment's role, period or percentage of time; a component's quantity in a product), create a helper database with a many-to-one relation to each side. Each helper entity is one link.

- Generate the helper's name with a formula (for example, person name plus task name), since the entity has no meaning of its own.
- Views on either side can show the helper's fields, so people rarely need to open the helper database directly.

*User guide:* [Auto name entities with formula](https://the.fibery.io/User_Guide/Guide/Auto-name-entities-with-formula-43) · [How to configure a Lightweight Allocation system](https://the.fibery.io/User_Guide/Guide/How-to-configure-a-Lightweight-Allocation-system-449) (the allocation guide is a worked example of a helper database)

### 6.6 Owners, assignees and relation filters

A single owner is a plain relation to one user; several people working on something is a many-to-many relation.

**Relation filters** limit the choices offered when someone fills in a relation field (for example, offering only open projects). They can be used on any relation field. They are a convenience in the interface, **not a restriction**: they don't stop other values being set by other means.

*User guide:* [Relation Filters and Sorts](https://the.fibery.io/User_Guide/Guide/Relation-Filters-and-Sorts-177)

---

## 7. Views and navigation

### 7.1 Structure first

Build views once the structure is right. Views are cheap to add and change; structure is not.

### 7.2 Which views

- **A table for each database** is a sensible baseline: it shows everything that exists and its state.
- **A board only where there is a flow.** Not everything has a state worth moving between columns.
- **Other view types when the data calls for them:** timeline (Gantt) for things with start and end dates, calendar for deadlines and scheduled work, list for a clean reading view, gallery for visual items, feed for reading rich text, map for items with a location.
- **One view can combine databases**, for example a board of features, stories and bugs by state, or a table with tasks nested under their projects.
- **Views can show fields from related databases** directly (see 5.4 Lookups).

*User guide:* [Views](https://the.fibery.io/User_Guide/Guide/Views-8) · [Timeline View](https://the.fibery.io/User_Guide/Guide/Timeline-View-12) · [Gantt View](https://the.fibery.io/User_Guide/Guide/Gantt-View-408) · [Calendar View](https://the.fibery.io/User_Guide/Guide/Calendar-View-13) · [Fields on Views](https://the.fibery.io/User_Guide/Guide/Fields-on-Views-491)

Charts and metrics are built as reports, and where built-in views can't present the data the way people need, a custom app can: [Reports](https://the.fibery.io/User_Guide/Guide/Reports-346) · [Current vs Historical data in Reports](https://the.fibery.io/User_Guide/Guide/Current-vs-Historical-data-in-Reports-168) · [Custom apps vs. Views: which one to use](https://the.fibery.io/User_Guide/Guide/Custom-apps-vs-Views-which-one-to-use-563) · [Custom Apps](https://the.fibery.io/User_Guide/Guide/Custom-Apps-502)

### 7.3 Filters before views

**Create a different view when the content to show is different**, not just because people want different filters. One view with a filter for the current user ("me"), or with pinned filters people can switch themselves, serves many people.

*User guide:* [Filters](https://the.fibery.io/User_Guide/Guide/Filters-141) · [Sorts](https://the.fibery.io/User_Guide/Guide/Sorts-180)

### 7.4 Avoid one view per record

Never create a separate view for each record (one board per project, one per client). Use a **smart folder**, which lists a database's records in the sidebar, with a **mirrored** view that every record shares and that automatically shows only that record's data. Create an individual view only where a record genuinely needs something different.

*User guide:* [Smart Folders](https://the.fibery.io/User_Guide/Guide/Smart-Folders-26) · [Context Views](https://the.fibery.io/User_Guide/Guide/Context-Views-20)

### 7.5 Inside an entity

A relation shown on an entity's page can be a list, table, board or timeline. Choose the shape that suits how people will use it.

*User guide:* [Entity View](https://the.fibery.io/User_Guide/Guide/Entity-View-339) · [Relation Views](https://the.fibery.io/User_Guide/Guide/Relation-Views-309) · [Multiple Entity Views](https://the.fibery.io/User_Guide/Guide/Multiple-Entity-Views-335) (multiple entity views can give each kind of record in a shared database its own layout, which helps when several kinds share one database, section 4.2)

### 7.6 Documents and other front-end pieces

- **Every space gets a short README document**: what the space is for, what's in it, how to use it.
- **Documents tied to status, people or projects belong in a database** as entities, not as loose documents.
- **A dashboard** can serve as a space's home page.
- **A form** collects input from people outside the workspace.

*User guide:* [Documents](https://the.fibery.io/User_Guide/Guide/Documents-85) · [How to create a Wiki in Fibery](https://the.fibery.io/User_Guide/Guide/How-to-create-a-Wiki-in-Fibery-389) · [Dashboard View](https://the.fibery.io/User_Guide/Guide/Dashboard-View-421) · [Forms](https://the.fibery.io/User_Guide/Guide/Forms-134) · [Forms for entities with many fields](https://the.fibery.io/User_Guide/Guide/Add-Entities-with-many-fields-using-Forms-164)

### 7.7 Sidebar

When setting up a new workspace, include an overall readme guide in the top-level (default space) of the sidebar.

*User guide:* [Sidebar](https://the.fibery.io/User_Guide/Guide/Sidebar-21) · [Keeping the sidebar manageable](https://the.fibery.io/User_Guide/Guide/Best-practices-on-keeping-sidebar-manageable-472)

---

## 8. Automations and integrations

### 8.1 Choosing the tool

- **Automation rules** run when data changes or on a schedule. Use them for anything that should happen without anyone deciding.
- **Buttons** run when a person clicks them. Use them for steps that need human judgment or input at the moment of acting.
- **Validation rules** are checked when a change is requested, and block it if a condition isn't met. Use them to make sure required information is present. Keep the message short and clear.

*User guide:* [Automations and rules (getting started)](https://the.fibery.io/User_Guide/Guide/Automations-and-rules-539) · [Automations](https://the.fibery.io/User_Guide/Guide/Automations-27) · [Automation Rules](https://the.fibery.io/User_Guide/Guide/Automation-Rules-51) · [Buttons](https://the.fibery.io/User_Guide/Guide/Buttons-52) · [Validation Rules](https://the.fibery.io/User_Guide/Guide/Validation-Rules-456) · [Validation Rules: use cases](https://the.fibery.io/User_Guide/Guide/Validation-Rules-use-cases-466) · [AI in Automations](https://the.fibery.io/User_Guide/Guide/AI-in-Automations-162)

### 8.2 Writing rules

- **State-dependent rules should usually trigger on creation as well as on update**, because a record can be created already in that state. Filter to the exact value that matters.
- **One trigger, many actions.** Chain actions in one rule rather than creating several rules with the same trigger.
- **Name rules by what they do**, briefly.
- See section 5.3 for calculating values in automations.

*User guide:* [Automation execution logic](https://the.fibery.io/User_Guide/Guide/Automation-execution-logic-332) · [Preventing loops in formulas and automations](https://the.fibery.io/User_Guide/Guide/Preventing-loops-in-formulas-and-automations-190) · [Automations Use Cases and Examples](https://the.fibery.io/User_Guide/Guide/Automations-Use-Cases-and-Examples-55) · [Creating task templates with automations](https://the.fibery.io/User_Guide/Guide/How-to-Create-a-Template-103) · [Ask user for a value in Automation Button](https://the.fibery.io/User_Guide/Guide/Ask-user-for-a-value-in-Automation-Button-345) · [Scripts in Automations](https://the.fibery.io/User_Guide/Guide/Scripts-in-Automations-54)

### 8.3 Integrations and imports

- **Prefer a native connector** when one exists.
- **Sync** when data should keep flowing in. Synced data is read-only, but you can add fields and relations on top of it.
- **Import** when the person is leaving the old tool or bringing in historical data. Imported data is fully editable.
- Integration databases often belong in a shared space (section 4.1).
- Many integrations need the person to authenticate. Until they have, the integration's databases don't exist and can't be linked to. Design for them and say what is waiting on authentication.
- Don't disconnect the synced databases in an integration until the user is ready to migrate away.

*User guide:* [Import and integrations (getting started)](https://the.fibery.io/User_Guide/Guide/Import-and-integrations-541) · [Import and integrations overview](https://the.fibery.io/User_Guide/Guide/Import-and-integrations-overview-182) · [Integrations overview](https://the.fibery.io/User_Guide/Guide/Integrations-overview-501) · [Integration templates](https://the.fibery.io/User_Guide/Guide/Integration-templates-68) · [Import from CSV](https://the.fibery.io/User_Guide/Guide/Import-from-CSV-67) · [Fibery to Fibery sync](https://the.fibery.io/User_Guide/Guide/Fibery-to-Fibery-sync-387) · [AI Connectors: creating custom integrations](https://the.fibery.io/User_Guide/Guide/AI-Connectors-creating-custom-integrations-488) · [Linking entities automatically](https://the.fibery.io/User_Guide/Guide/How-to-link-entities-automatically-between-databases-50) · [Keeping your CRM in another tool - and connecting it to Fibery anyway](https://the.fibery.io/User_Guide/Guide/Keeping-your-CRM-in-another-tool-and-connecting-it-to-Fibery-anyway-525)

---

## 9. Permissions and sharing

- **Views are not privacy.** Hiding a field or leaving data out of a view does not stop people reaching it. To restrict data, restrict access to the data itself.
- **Access can be raised at a lower level but not lowered.** Someone with edit rights on a space can't be limited to read-only on one of its databases. So data with stricter access needs belongs in its own space (section 4.1).
- **Simplest model:** everyone can comment on a space, the people who do its work can edit, and one trusted person is its architect.
- **Share hierarchies from the top.** Share a project with its tasks, not each task separately.
- **Share automatically through people fields**, so that assigning someone gives them access.
- **Use user groups** for teams; an existing Teams database can serve as user groups.
- If **custom access templates** are likely to be very useful, their use can be recommended, but implementation is outside the scope of this. A user can choose to work with the MCP on permissions subsequently.

*User guides*: 

**Overview and roles:** [Sharing and permissions (getting started)](https://the.fibery.io/User_Guide/Guide/Sharing-and-permissions-542) · [Sharing & Permissions](https://the.fibery.io/User_Guide/Guide/Sharing-Permissions-46) · [User Roles](https://the.fibery.io/User_Guide/Guide/User-Roles-494) · [Access to Users](https://the.fibery.io/User_Guide/Guide/Access-to-Users-497)

**Sharing spaces, databases and entities:** [Share Space](https://the.fibery.io/User_Guide/Guide/Share-Space-232) · [Share Database](https://the.fibery.io/User_Guide/Guide/Share-Database-342) · [Share Entity](https://the.fibery.io/User_Guide/Guide/Share-Entity-233) · [Custom Access Templates for Sharing Entities](https://the.fibery.io/User_Guide/Guide/Custom-Access-Templates-for-Sharing-Entities-240)

**Automatic sharing and groups:** [Automatically Share Entities with Assigned People](https://the.fibery.io/User_Guide/Guide/Automatically-Share-Entities-with-Assigned-People-327) · [Automatically Share Entities with Assigned Groups](https://the.fibery.io/User_Guide/Guide/Automatically-Share-Entities-with-Assigned-Groups-395) · [User Groups](https://the.fibery.io/User_Guide/Guide/User-Groups-47)

**Designing a permission model:** [Designing role-based permissions](https://the.fibery.io/User_Guide/Guide/How-to-design-your-Role-based-permissions-basics-455) · [Permissions use cases](https://the.fibery.io/User_Guide/Guide/Permissions-some-use-cases-and-examples-430) · [Sharing data with customers](https://the.fibery.io/User_Guide/Guide/How-to-share-data-with-customers-granular-access-control-407) · [Salaries access](https://the.fibery.io/User_Guide/Guide/Salaries-access-406) · [Collaborating with clients and freelancers](https://the.fibery.io/User_Guide/Guide/Access-management-how-to-collaborate-with-clients-and-freelancers-in-Fibery-360)

**Public sharing:** [Public Sharing](https://the.fibery.io/User_Guide/Guide/Public-Sharing-436)