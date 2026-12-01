# Jira Board Discovery: a Claude skill

> Stop guessing between Scrum and Kanban. Let Claude interview the manager and design the Jira setup that fits how the team **actually** works.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Claude Skill](https://img.shields.io/badge/Claude-Skill-d97757)
![Jira](https://img.shields.io/badge/Jira-Software%20%7C%20JSM%20%7C%20Work%20Mgmt-0052CC)

Most Jira setups go wrong in one of two ways:
- someone picks a default template, and the team bends its process to fit it
- workflows grow into 15 statuses nobody understands

**Jira Board Discovery** is an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that has Claude run a short consulting interview with a manager. It then produces a clear, shareable Jira setup recommendation.

## What it does

1. **Interviews the manager in short rounds** (2–4 multiple-choice questions each). It skips anything that earlier answers already settle.
2. **Covers what actually decides the setup:**
   - team shape
   - planned vs reactive work
   - cadence
   - the real path an item takes
   - where work gets stuck
   - hierarchy
   - reporting needs
   - Jira plan and admin model
3. **Plays back its understanding** before recommending, so the manager can correct it.
4. **Recommends a complete setup:**
   - **Product:** Jira Software, Jira Service Management or Work Management
   - **Project type:** team-managed or company-managed
   - **Board:** Scrum, Kanban or Scrumban
   - **Workflow:** statuses, transitions and a Mermaid diagram
   - **Board configuration:** columns, swimlanes, WIP limits and quick filters
   - **Work items:** issue types and hierarchy
   - **Fields, automation rules and reports**
   - **Alternatives considered and a rollout plan**

It uses opinionated design rules. For example, a status marks a place where work waits or changes hands, and a board should have 4–7 columns. It also ships a library of [workflow patterns](skills/jira-board-discovery/references/workflow-patterns.md).

👉 See a full [example session](examples/example-session.md).

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add ilyaszhunussov/jira-board-discovery
/plugin install jira-board-discovery@jira-board-discovery
```

### Claude Code (manual)

```bash
git clone https://github.com/ilyaszhunussov/jira-board-discovery.git
cp -r jira-board-discovery/skills/jira-board-discovery ~/.claude/skills/
```

### Claude.ai / Claude desktop app

1. Download this repo as a ZIP, or zip the `skills/jira-board-discovery` folder.
2. Upload it under **Settings → Capabilities → Skills**. Skills must be enabled for your plan.

### Claude API / Agent SDK

Upload the `skills/jira-board-discovery` folder as a custom skill. See the [Agent Skills docs](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview).

## Use it

Just ask:

- *"Help me figure out which Jira board my team should use."*
- *"We're moving from Trello to Jira. What workflow should we set up?"*
- *"Our Jira board is a mess. Help me restructure it."*

If you have an Atlassian / Jira connector enabled, the skill offers to read your existing project instead of asking about it.

## Repository structure

```
.claude-plugin/
  plugin.json             # Claude Code plugin manifest
  marketplace.json        # lets people add this repo as a marketplace
skills/jira-board-discovery/
  SKILL.md                # the interview, decision guide and output format
  references/
    workflow-patterns.md  # 7 ready-made workflow shapes
examples/
  example-session.md      # a full interview and recommendation
```

## Contributing

Issues and PRs are welcome, especially:
- new workflow patterns, such as hardware, marketing or legal teams
- better questions, from real interviews that went sideways
- translations of the question bank

## License

[MIT](LICENSE) © IlyasQ1
