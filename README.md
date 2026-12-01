# Jira Board Discovery

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Claude Skill](https://img.shields.io/badge/Claude-Skill-d97757)
![Jira](https://img.shields.io/badge/Jira-Software%20%7C%20JSM%20%7C%20Work%20Mgmt-0052CC)

**A Claude skill that helps you pick the right Jira setup for a team.**

Claude asks the team's manager short questions about how the team works.
Then it writes a recommendation: which board, which statuses, which settings.

---

## In 30 seconds

- **What it does:** interviews a manager, then recommends a Jira setup.
- **Who does what:** you run the chat. The manager answers (or you answer for them).
- **How long it takes:** about 7 short rounds of questions. Book 30 minutes to be safe.
- **What you get:** one document you can share with the team.

👉 **New here? Read the [example session](examples/example-session.md) first.** It takes about 5 minutes.

---

## Contents

1. [What you get at the end](#what-you-get-at-the-end)
2. [Before you start](#before-you-start)
3. [Install it](#install-it) (pick one option)
4. [Use it](#use-it)
5. [If you get stuck](#if-you-get-stuck)
6. [Words you'll see](#words-youll-see)
7. [What's in this repo](#whats-in-this-repo)
8. [Contributing](#contributing)

---

## What you get at the end

A written recommendation with these parts:

| # | Part | What it tells you |
|---|---|---|
| 1 | Your process in brief | What Claude heard, in your words |
| 2 | Setup at a glance | Which Jira product, project type and board, each with a reason |
| 3 | Workflow | The statuses, how work moves between them, and a diagram |
| 4 | Board settings | Columns, swimlanes, WIP limits, filters |
| 5 | Issue types | Which kinds of task to use (Epic, Story, Bug, ...) |
| 6 | Fields and automation | What to fill in, and what Jira should do by itself |
| 7 | Reports | What to track, and where to see it |
| 8 | Alternatives | Other options, and what would change the advice |
| 9 | Rollout plan | A checklist to set it up |
| 10 | Open questions | Anything still unclear |

Unfamiliar word? See [Words you'll see](#words-youll-see).

Want to see one? Open the [example session](examples/example-session.md).

---

## Before you start

Check these three things:

- [ ] **You can use skills in Claude.** Either Claude on the web / desktop app, or Claude Code.
- [ ] **You have about 30 minutes** with the person who knows how the team works (usually the manager).
- [ ] **Optional:** the Atlassian (Jira) connector is turned on in Claude.
  With it, Claude can read your existing Jira project instead of asking about it.
  Not sure if it's on? Skip it. The skill works without it.

### Who does what

| Person | Job |
|---|---|
| **You** | Install the skill. During the session, type in the chat. |
| **The manager** | Answers Claude's questions. You type what they say. |

If the manager is running it alone, they do both jobs.

- [ ] **The day before:** ask the manager to pick one real task from last week. Claude will ask how it went from idea to done.

---

## Install it

**Not sure which option? Use Option A.** You only need one.

### Option A: Claude web or desktop app

**First, make the ZIP file** (about 3 minutes)

1. On this GitHub page, click the green **Code** button.
2. Click **Download ZIP**.
3. Open your Downloads folder and unzip the file:
   - **Mac:** double-click it.
   - **Windows:** right-click it → **Extract All** → **Extract**.
4. Inside, open the `skills` folder. You'll see a folder called `jira-board-discovery`.
5. Zip **just that folder**:
   - **Mac:** right-click it → **Compress "jira-board-discovery"**.
   - **Windows:** right-click it → **Send to** → **Compressed (zipped) folder**.
     (On Windows 11, click **Show more options** first.)
6. Check it: open the new ZIP. You should see the `jira-board-discovery` folder, with `SKILL.md` inside it.

**Then, upload it to Claude** (about 1 minute)

7. In Claude, click **Customize** in the left sidebar.
8. Open the **Skills** tab.
9. Click the **+** button.
10. Click **+ Create skill**.
11. Click **Upload a skill**.
12. Choose the ZIP you made in step 5.

✅ **Done when:** "jira-board-discovery" appears in your skills list and is switched on.

> Menu names can change. If yours look different, see Claude's help page: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
>
> Can't see **Customize** or **Skills**? Skills may not be turned on for your plan or workspace. Ask your admin.

### For developers: Options B, C and D

Skip this part if you used Option A.

#### Option B: Claude Code (plugin)

1. Open Claude Code.
2. Type this and press Enter:
   ```
   /plugin marketplace add ilyaszhunussov/jira-board-discovery
   ```
3. Then type this and press Enter:
   ```
   /plugin install jira-board-discovery@jira-board-discovery
   ```

✅ **Done when:** Claude Code says the plugin is installed.

#### Option C: Claude Code (copy the folder)

You need `git` installed.

1. Open a terminal.
2. Run this to download the repo:
   ```bash
   git clone https://github.com/ilyaszhunussov/jira-board-discovery.git
   ```
3. Run this to copy the skill into Claude Code's skills folder:
   ```bash
   cp -r jira-board-discovery/skills/jira-board-discovery ~/.claude/skills/
   ```

✅ **Done when:** the file `~/.claude/skills/jira-board-discovery/SKILL.md` exists.

#### Option D: Claude API or Agent SDK

1. Upload the `skills/jira-board-discovery` folder as a custom skill.
2. Follow the [Agent Skills docs](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview).

✅ **Done when:** the skill shows up in your list of custom skills.

---

## Use it

Follow these steps in order.

**Step 1. Start a new chat with Claude.**

**Step 2. Type one of these** (or something similar):

- "Help me figure out which Jira board my team should use."
- "We're moving from Trello to Jira. What workflow should we set up?"
- "Our Jira board is a mess. Help me restructure it."

✅ **It's working when** Claude replies with a line like *"Round 1 of ~7: your team and context"*, then a few questions.

If Claude offers to read your Jira project first, say yes. Reading changes nothing.

**Step 3. Answer the questions.**

- Expect about 7 short rounds, with a few questions in each.
- Each round starts with a line that says where you are, like *"Round 3 of ~7"*.
- You can pick an option or type your own answer.

Stuck on a question? See [If you get stuck](#if-you-get-stuck).

**Step 4. Check Claude's summary.**

- Around round 4, Claude repeats back what it heard in 3–5 bullets.
- Read it. Correct anything wrong. This matters: the advice is built on it.
- No summary by round 5? Ask: "Can you summarise what you heard so far?"

✅ **Done when:** you've said "yes, that's right" (or fixed what was wrong).

**Step 5. Get the recommendation.**

- Claude writes the full recommendation (see [What you get](#what-you-get-at-the-end)).
- Share it with the team, or ask Claude to change parts of it.

✅ **Done when:** the recommendation is in the chat. To keep it, ask Claude: "Make this a document I can share."

> **About Jira changes:** the skill tells Claude to ask you before it creates anything in Jira.
> Most Jira connectors can create tasks, but not projects, boards or workflows.
> For those, it gives you click-by-click steps to do yourself.

---

## If you get stuck

| Problem | What to do |
|---|---|
| You don't know an answer | Say "I don't know" or "not sure". Claude will move on or list it as an open question. |
| An answer is "it depends" | Describe one real task from last week. Claude can work from that. |
| Too many questions | Say "please recommend now". Claude will stop and list what's still open. |
| Claude got something wrong | Tell it, in plain words: "No, QA happens before review." |
| You lost track of where you are | Ask "which round are we in, and what's left?" |
| A word is unclear | Check [Words you'll see](#words-youll-see), or ask Claude to explain it. |

---

## Words you'll see

| Word | Meaning |
|---|---|
| **Board** | The screen in Jira that shows tasks as cards in columns. |
| **Status** | Where a task is right now, like "In Progress" or "Done". |
| **Workflow** | The list of statuses, and which moves between them are allowed. |
| **Scrum** | Working in fixed time boxes called sprints (often 2 weeks). |
| **Kanban** | No sprints. Work flows through the board continuously. |
| **Scrumban** | A mix: a Kanban board, plus regular planning meetings. |
| **WIP limit** | "Work in progress" limit: the most cards allowed in one column at once. |
| **Swimlane** | A horizontal row on the board, for example one per person. |
| **Team-managed** | A simple Jira project the team sets up itself. |
| **Company-managed** | A Jira project with shared settings, run by a Jira admin. |
| **Connector** | A link that lets Claude read (and sometimes edit) another app, like Jira. |
| **Epic, Story, Bug** | Kinds of task. Epic = a big piece of work. Story = a feature. Bug = something broken. |
| **Jira Service Management** | The Jira product for help desks and customer requests. |
| **Business project** | A simpler Jira project for non-software teams. |
| **Flag** | A marker on a card that says "this is blocked or urgent". |
| **PR (pull request)** | A request to merge code changes, so others can review them first. |
| **QA** | Quality assurance: testing work before it goes live. |
| **Staging** | A test copy of the app, used before the real one. |
| **Retro** | A regular team meeting about what went well and what to change. |
| **Cycle time** | How long a task takes from start to finish. |
| **Cumulative flow diagram** | A chart that shows how many tasks sit in each column over time. |
| **Control chart** | A chart that shows the cycle time of each finished task. |
| **Backlog** | The list of tasks not started yet. |
| **Refine** | Talk a task through until it's clear enough to start. |
| **T-shirt sizes** | Rough estimates: S, M, L, XL. |
| **Expedite** | Urgent work that skips the queue. |
| **Velocity** | How much work a team finishes per sprint. |
| **Deploy** | Put new code live, so users get it. |

---

## What's in this repo

```
.claude-plugin/
  plugin.json             # tells Claude Code what this plugin is
  marketplace.json        # lets people install it with /plugin
skills/jira-board-discovery/
  SKILL.md                # the instructions Claude follows
  references/
    workflow-patterns.md  # 7 ready-made workflow shapes
examples/
  example-session.md      # a full example, start to finish
```

The skill follows a few guidelines. Two examples:

- A status only exists where work **waits** or **changes hands**.
- A board should usually have **4–7 columns**.

See all 7 ready-made shapes in [workflow-patterns.md](skills/jira-board-discovery/references/workflow-patterns.md).

---

## Contributing

Issues and pull requests are welcome. Most useful:

- New workflow patterns (for example hardware, marketing, or legal teams)
- Better questions, from real interviews that went wrong
- Translations of the questions

## License

[MIT](LICENSE) © IlyasQ1
