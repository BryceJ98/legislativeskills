# Contributing

Thanks for your interest in contributing to Legislative Skills! This guide will help you add new skills or improve existing ones.

## Requesting a Skill

Suggest new skills by [opening a skill request](https://github.com/BryceJ98/legislativeskills/issues/new).

Ideas for new skills:
- `committee-tracker` — Track bills through specific committees
- `floor-schedule` — What's coming up on the House/Senate floor
- `budget-analysis` — Fiscal impact and appropriations tracking
- `regulatory-digest` — Federal Register rule tracking
- `state-budget` — State budget and appropriations bills

## Adding a New Skill

### 1. Create the skill directory

```bash
mkdir -p skills/your-skill-name
```

### 2. Create the SKILL.md file

Every skill needs a `SKILL.md` file with YAML frontmatter:

```yaml
---
name: your-skill-name
description: When to use this skill. Include trigger phrases and keywords that help agents identify relevant tasks. Also include usage format.
metadata:
  version: 1.0.0
---

# your-skill-name

Instructions for the agent go here...
```

### 3. Follow the naming conventions

- **Directory name**: lowercase, hyphens only (e.g., `committee-tracker`)
- **Name field**: must match directory name exactly
- **Description**: 1–1024 characters, include trigger phrases and usage

### 4. Structure your skill

```
skills/your-skill-name/
├── SKILL.md           # Required - main instructions
└── references/        # Optional - additional documentation
    └── guide.md
```

### 5. Write effective instructions

- Keep `SKILL.md` under 500 lines
- Move detailed reference material to `references/`
- Include step-by-step instructions
- Add examples of inputs and outputs
- Include a **Related Skills** section at the bottom
- Cover API patterns: LegiScan for state data, Congress.gov for federal

## Improving Existing Skills

1. Read the existing skill thoroughly
2. Test your changes locally with an AI agent
3. Keep changes focused — improve workflow clarity, add examples, fix inaccurate API patterns
4. Update the `version` in metadata if making significant changes

## API Reference

**LegiScan functions** (state bills):
- `search_bills(query, state, year)` — search state bills
- `get_bill(bill_id)` — full bill details
- `get_bill_text_latest(bill_id)` — latest bill text
- `get_bill_detail(bill_id)` — sponsors, history, votes
- `get_roll_call(roll_call_id)` — vote details
- `set_monitor(bill_ids, action, stance)` — monitor list
- `get_monitor_list(record)` — list monitored bills
- `check_monitor_changes()` — change detection
- `docket_add/remove/update/list/report()` — personal docket

**Congress.gov functions** (federal):
- `search_bills(query, congress)` — search federal bills
- `get_bill(congress, bill_type, bill_number)` — bill metadata
- `get_bill_text(congress, bill_type, bill_number)` — bill text
- `get_bill_summaries(congress, bill_type, bill_number)` — CRS summaries
- `search_nominations(congress, query)` — nominations
- `search_treaties(congress)` — treaties
- `search_crs_reports(query, from_date, to_date)` — CRS summaries
- `search_congressional_record(year, month, day)` — CR issues
- `search_members(name, state)` — member lookup

## Submitting Your Contribution

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-skill-name`)
3. Make your changes
4. Test locally with an AI agent
5. Submit a pull request

## Skill Quality Checklist

- [ ] `name` matches directory name exactly
- [ ] `description` clearly explains when to use the skill (include trigger phrases)
- [ ] Instructions are step-by-step and actionable
- [ ] API function names match the actual `legiscan_client.py` or `congress_client.py` implementations
- [ ] Output format section shows exactly what the agent should produce
- [ ] **Related Skills** section at the bottom
- [ ] No hardcoded local file paths
- [ ] No sensitive data or credentials

## Questions?

Open an issue if you have questions or need help with your contribution.
