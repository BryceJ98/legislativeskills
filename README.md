# Legislative Skills for AI Agents

A collection of AI agent skills for legislative research and policy analysis. Built for policy professionals, advocates, lobbyists, journalists, and engaged citizens who want AI coding agents to help track legislation, research bills, analyze policy, and monitor Congress and all 50 state legislatures. Works with Claude Code, Cursor, Windsurf, and any agent that supports the [Agent Skills spec](https://agentskills.io).

Built from the [Bill Surfer](https://github.com/BryceJ98/Bill-Surfer) project — a legislative intelligence platform covering Congress.gov and LegiScan's 50-state database.

**Contributions welcome!** Found a way to improve a skill or have a new one to add? [Open a PR](#contributing).

Run into a problem or have a question? [Open an issue](https://github.com/BryceJ98/legislativeskills/issues) — we're happy to help.

## What are Skills?

Skills are markdown files that give AI agents specialized knowledge and workflows for specific tasks. When you add these to your project, your agent can recognize when you're working on a legislative research task and apply the right workflows, output formats, and API patterns.

## How Skills Work Together

Skills cross-reference each other and build around two core data sources: **Congress.gov** (federal bills, nominations, treaties, CRS reports, Congressional Record) and **LegiScan** (50-state bill tracking).

```
                    ┌─────────────────────────────────────────────┐
                    │           Discovery & Search                │
                    │   search-bills  ·  track-topic  ·  compare-states │
                    └────────────────────┬────────────────────────┘
                                         │
    ┌───────────────┬────────────────────┼──────────────┬─────────────────┐
    ▼               ▼                    ▼              ▼                 ▼
┌──────────┐  ┌──────────┐   ┌───────────────────┐  ┌────────┐  ┌────────────┐
│  Bill    │  │ Federal  │   │ Tracking &        │  │ Data   │  │ Strategy   │
│ Analysis │  │ Research │   │ Monitoring        │  │ Export │  │ Analysis   │
├──────────┤  ├──────────┤   ├───────────────────┤  ├────────┤  ├────────────┤
│explain   │  │crs-report│   │docket             │  │export  │  │compare-    │
│read-bill │  │cong-rec  │   │docket-report      │  │-csv    │  │states      │
│generate  │  │my-rep-   │   │monitor-bill       │  │        │  │            │
│-report   │  │votes     │   │check-updates      │  │        │  │            │
│          │  │nominations│  │                   │  │        │  │            │
│          │  │treaties  │   │                   │  │        │  │            │
└──────────┘  └──────────┘   └───────────────────┘  └────────┘  └────────────┘
```

See each skill's **Related Skills** section for the full cross-reference map.

## Available Skills

<!-- SKILLS:START -->
| Skill | Description |
|-------|-------------|
| [search-bills](skills/search-bills/) | Search for legislation by keyword across any U.S. state, all states, or U.S. Congress. Works for both state bills (LegiScan) and federal bills (Congress.gov). |
| [track-topic](skills/track-topic/) | Show all legislation on a policy topic in a state, nationally, or in U.S. Congress — what's moving, what's stalled. Full situational briefing. |
| [explain-bill](skills/explain-bill/) | Plain-English explanation of what a bill does, who it affects, and what changes — written for any citizen, not a lawyer. |
| [read-bill](skills/read-bill/) | Fetch and display the actual statutory text of a bill with section navigation. Works for both state and federal bills. |
| [generate-report](skills/generate-report/) | Generate a formatted PDF policy impact report for any legislative bill with legislative history, economic impact, and policy scorecard. |
| [compare-states](skills/compare-states/) | Side-by-side comparative policy analysis of how multiple states have approached a legislative topic. |
| [crs-report](skills/crs-report/) | Find and summarize nonpartisan Congressional Research Service reports and bill summaries on any policy topic, with optional date range filtering. |
| [congressional-record](skills/congressional-record/) | Search the Congressional Record — floor speeches, debates, and proceedings — by date or keyword topic. |
| [my-rep-votes](skills/my-rep-votes/) | Find out how a specific legislator voted on a bill, with full party breakdown. Works for state legislators and members of Congress. |
| [nominations](skills/nominations/) | Search, track, and summarize presidential nominations pending before the Senate — including historical search across multiple Congresses. |
| [treaties](skills/treaties/) | Search, track, and summarize international treaties before the U.S. Senate — including historical search across multiple Congresses back to 1967. |
| [monitor-bill](skills/monitor-bill/) | Add, remove, or list bills on your GAITS monitor list. Track legislation with stance (watch/support/oppose). |
| [check-updates](skills/check-updates/) | Check for changes on your monitored bills since your last check. Uses LegiScan's change_hash detection. |
| [docket](skills/docket/) | Manage your personal legislative docket with priority, stance, notes, and tags. More powerful than monitor-bill. |
| [docket-report](skills/docket-report/) | Generate a comprehensive executive briefing on all bills in your personal docket. Shows changes, status, and recommended actions. |
| [export-csv](skills/export-csv/) | Export any legislative query result to CSV — nominations, treaties, bills, members, roll calls, CRS reports, docket, and more. Prompts for column selection. |
<!-- SKILLS:END -->

## Installation

### Claude Code (Recommended)

**User-level install** — skills available in every Claude Code session:

```bash
# Mac/Linux
git clone https://github.com/BryceJ98/legislativeskills.git ~/.claude/skills/legislativeskills

# Windows (PowerShell)
git clone https://github.com/BryceJ98/legislativeskills.git "$env:USERPROFILE\.claude\skills\legislativeskills"

# Windows (cmd)
git clone https://github.com/BryceJ98/legislativeskills.git "%USERPROFILE%\.claude\skills\legislativeskills"
```

**Project-scoped install** — skills only available in the current repo (commit to version control so your whole team gets them):

```bash
git clone https://github.com/BryceJ98/legislativeskills.git .claude/skills/legislativeskills
```

Once installed, restart Claude Code and invoke skills directly:

```
/search-bills minimum wage TX
/explain-bill KS SB84
/track-topic healthcare
/nominations federal judge
```

Or just describe what you want in plain English — Claude Code will pick the right skill automatically.

**Keep skills up to date:**

```bash
# Mac/Linux
cd ~/.claude/skills/legislativeskills && git pull

# Windows (PowerShell)
cd "$env:USERPROFILE\.claude\skills\legislativeskills"; git pull
```

---

### Other Agents

#### Option 1: npx (any agent supporting the Agent Skills spec)

```bash
# Install all skills
npx skills add BryceJ98/legislativeskills

# Install specific skills
npx skills add BryceJ98/legislativeskills --skill search-bills track-topic explain-bill

# List available skills
npx skills add BryceJ98/legislativeskills --list
```

#### Option 2: Clone and Copy

```bash
git clone https://github.com/BryceJ98/legislativeskills.git
cp -r legislativeskills/skills/* .agents/skills/
```

#### Option 3: Git Submodule

```bash
git submodule add https://github.com/BryceJ98/legislativeskills.git .agents/legislativeskills
```

Then reference skills from `.agents/legislativeskills/skills/`.

#### Option 4: Fork and Customize

1. Fork this repository
2. Customize skills for your specific jurisdiction or policy area
3. Clone your fork into your projects

## Requirements

These skills work with:
- **LegiScan API key** — required for state bill searches, monitoring, and docket ([get one free](https://legiscan.com/legiscan))
- **Congress.gov API key** — required for federal bills, nominations, treaties, CRS reports ([get one free](https://api.congress.gov/sign-up/))

Set these as environment variables:
```bash
LEGISCAN_API_KEY=your_key_here
CONGRESS_API_KEY=your_key_here
```

## Usage

Once installed, ask your agent to help with legislative research:

```
"Find bills about housing affordability in Texas"
→ Uses search-bills skill

"What's happening with gun control legislation nationally?"
→ Uses track-topic skill

"Explain Kansas SB 84 in plain English"
→ Uses explain-bill skill

"How did my senators vote on HR 1234?"
→ Uses my-rep-votes skill

"What treaties is the Senate considering?"
→ Uses treaties skill

"Export ambassador nominations from the last 5 years to CSV"
→ Uses export-csv skill
```

You can also invoke skills directly:

```
/search-bills minimum wage TX
/explain-bill KS SB84
/track-topic healthcare US,CA,NY
/nominations federal judge 119
/docket-report
```

## Skill Categories

### Discovery & Search
- `search-bills` — Find legislation by keyword, state, or congress number
- `track-topic` — Full policy landscape briefing for any topic
- `compare-states` — Side-by-side state policy comparison

### Bill Analysis
- `explain-bill` — Plain-English bill explanation for any citizen
- `read-bill` — Display full statutory text with navigation
- `generate-report` — PDF policy impact report with scorecard

### Congressional Research
- `crs-report` — Nonpartisan CRS analysis with date filtering
- `congressional-record` — Floor speeches, debates, and proceedings
- `my-rep-votes` — Legislator voting record lookup
- `nominations` — Presidential nomination tracking (100th Congress+)
- `treaties` — Senate treaty tracking (90th Congress+)

### Tracking & Monitoring
- `monitor-bill` — GAITS-based bill monitoring with stance
- `check-updates` — Change detection across monitored bills
- `docket` — Personal bill docket with priority, notes, tags
- `docket-report` — Executive briefing on all docket bills

### Data Export
- `export-csv` — Export any query to CSV with column selection and computed fields

## Data Sources

| Source | Coverage | Skills |
|--------|----------|--------|
| **LegiScan** | All 50 states + DC, 2010+ | search-bills, track-topic, explain-bill, read-bill, monitor-bill, check-updates, docket, docket-report, my-rep-votes (state), export-csv |
| **Congress.gov** | Federal legislation, nominations, treaties, CRS, Congressional Record | search-bills (US), track-topic (US), explain-bill (federal), crs-report, congressional-record, nominations, treaties, my-rep-votes (federal), export-csv |

## Contributing

Found a way to improve a skill? Have a new skill to suggest? PRs and issues welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[MIT](LICENSE) — Use these however you want.
