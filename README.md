# Fibery skills

Describe how your company, team, shop or club works and get it running in Fibery, from sales pipelines and OKRs to incident response, purchase approvals, repair orders, production queues and volunteer programs. fibery-architect guides your agent in building and improving Spaces in your own workspace: databases, relations, views, automations and sample data. fibery-health checks a workspace's health.

It works in Claude, Cowork and Claude Code with your Fibery workspace, and in other agents that read skills (see [Install](#install)).

## Skills

- **fibery-architect** — a design guide for building, improving or extending Fibery workspaces: what to build, and why. It covers Spaces and databases, field types, formulas, relations, views and navigation, automations, integrations, and permissions, with links to the Fibery user guide for more depth. The agent asks up to four questions where the answer would change what it builds, then builds without a separate design to approve. It works out the process behind a short request, reuses the databases you already have, and gives a new Space example records and a README. How to call the tools comes from Fibery MCP itself. Say things like "set up our hiring process in Fibery", "track our repair shop's work orders in Fibery", "how should I model client onboarding in Fibery", "add interviews to our Hiring space".
- **fibery-health** — checks a workspace, or the Spaces you name. By default it reviews the structure: copied, test and empty Spaces, databases and fields, missing descriptions (it drafts them, and writes them when you say yes), status kept in plain selects, wrongly typed workflow states, select options that split one value, formulas Fibery switched off or fixed to a date, text fields that should be relations, people lists that duplicate your users or still let people who left sign in, links into archived Spaces, and failing, silent or never-run automations, including messages that contradict their rule. On a big workspace it starts with an overview, one line per Space, and checks in full the Spaces you pick. Ask for the data pass and it also reads how records fill their fields: unused and retired fields, missing links and owners who left, text that should be a select, dormant databases and demo data. Say "health-check our workspace", "which automations are broken", "is our workspace ready for AI agents", or, for the data pass, "check the data too", "find unused fields".

## Install

The plugin installs in Claude and in the agents below, and the skills follow the open [Agent Skills](https://agentskills.io) format, so any agent that reads skills can use them.

| Agent | Install |
| --- | --- |
| Claude and Cowork | **Customize → Plugins → Discover**, add Fibery, then connect Fibery on the plugin's **Connectors** tab |
| Claude Code | `/plugin install fibery --marketplace Fibery-inc/skills` |
| Codex CLI and the ChatGPT desktop app | `codex plugin marketplace add Fibery-inc/skills`, then `codex plugin add fibery@fibery` |
| GitHub Copilot CLI | `copilot plugin marketplace add Fibery-inc/skills`, then `copilot plugin install fibery@fibery` |
| VS Code | Command Palette → **Chat: Install Plugin From Source** → `https://github.com/Fibery-inc/skills` |
| Cursor | `git clone https://github.com/Fibery-inc/skills ~/.cursor/plugins/local/fibery`, then reload Cursor |
| Gemini CLI | `gemini extensions install https://github.com/Fibery-inc/skills` |
| Kiro | Powers → **Add Custom Power** → **Import power from GitHub** → `https://github.com/Fibery-inc/skills` |
| Any other agent | `npx skills add Fibery-inc/skills` installs the skills only; connect Fibery MCP yourself |

On Claude Code older than 2.1.275, run `claude plugin marketplace add Fibery-inc/skills`, then `claude plugin install fibery@fibery`.

## What you need

- **Fibery MCP** (`https://mcp.fibery.io/mcp`), connected to the workspace you want to work in. The plugin installs add it for you and ask you to sign in to Fibery; in Claude and Cowork, connect it on the plugin's Connectors tab. It's the server behind the Fibery connector, so if you have that connected already, you get one set of tools. fibery-architect needs a role that can create Spaces; fibery-health sees only what your role can see, so run it as a workspace admin for full coverage (applying its fixes needs Creator or Admin).
- For fibery-health, Fibery MCP's `execute_code` tool: it gathers its evidence with a few short scripts, and without the tool it checks what direct reads allow.

## What it changes in your workspace

fibery-architect tells the agent to look at what the workspace already has before it changes anything, and sets these limits:

- **Without asking:** it adds databases, fields, relations (to your existing databases too) and views, as your request needs. A relation adds a field to both databases it links.
- **Only after asking you:** it edits an existing view, renames a database or field, changes a field's type, restructures a database, or links its example records to yours.
- **Only when you ask for it or confirm it:** it deletes a field or anything else.
- **Never:** it edits, moves or deletes your existing records, or links them to each other.

Example records in a new Space are named as examples, so you can tell them from your own.

fibery-health is read-only until you approve a specific fix, and asks again for every batch. It makes only safe, reversible changes: fixing workflow state types, deleting empty databases and unused or test fields, disabling a failing rule, writing the descriptions it drafted and "Health: ..." triage views. It never deletes records. Renames, merges, conversions and repairs come back as a written plan; fibery-architect can apply its renames, conversions and repairs when you ask it to change that Space. With your yes, it saves its report as a document in your Private space.

## What it sends and fetches

- **Fibery MCP** (`https://mcp.fibery.io/mcp`): every read and change in your workspace, under your own Fibery login and role. When a Fibery tool can't do something a design needs, fibery-architect also has the agent report that gap to the Fibery team through it.
- **Your workspace's app endpoints**: if the agent builds a custom app, it gets a developer token from Fibery MCP (it lasts about an hour and works only for the app's source files), downloads the app's code from your workspace into the working folder, and uploads the code it writes back to your workspace, which builds it. Fibery's custom-apps-dev guide may also have it check the code with a local `pnpm` build, which installs packages from the npm registry.
- **Public web pages**: the agent may fetch a process document or a Fibery user guide page that is linked.
- **Your working folder**: a custom app's code is written there.

Nothing else: no analytics, no other services.

## Support

Ask on the [Fibery community](https://community.fibery.io); report a security issue privately, as [SECURITY.md](SECURITY.md) says. Fibery's [privacy policy](https://fibery.com/privacy-policy) and [terms](https://fibery.com/terms) cover the workspace data these skills read and write through Fibery MCP.

## License

MIT, see [LICENSE](LICENSE).
