# Example session

This page shows one full run of the skill, start to finish.
Answers are shortened to keep it quick to read.

**Read time:** about 5 minutes.
New words (PR, QA, retro, cycle time...)? Check the [glossary](../README.md#words-youll-see).

---

## Contents

1. [The situation](#the-situation)
2. [Part 1: The interview](#part-1-the-interview) (rounds 1–7)
3. [Part 2: The recommendation](#part-2-the-recommendation)
4. [What to notice](#what-to-notice)

---

## The situation

- **Who:** an engineering manager
- **Team:** 6 developers, 1 QA (tester), 1 designer
- **Product:** a B2B web app
- **Goal:** move the team from Trello to Jira

The manager starts the chat like this:

> **Manager:** We're moving our team into Jira. Which board and workflow should we use?

---

## Part 1: The interview

Claude asks questions in rounds. Each round has 2–4 questions.

### Round 1 of ~7: The team

| Claude asks | Manager answers |
|---|---|
| What does the team do? | Software development (a B2B web app) |
| How big is the team? | 4–9 people (6 devs, 1 QA, 1 designer) |
| One team or several? | One team |
| Where are you starting from? | Moving over from Trello |

### Round 2 of ~7: The kind of work

| Claude asks | Manager answers |
|---|---|
| Planned work or surprise work? | About 60% planned features, 40% bugs and urgent customer issues |
| Where does work come from? | The product manager, plus customer bugs passed on by support |
| Do outside people submit requests? | No. Support uses its own tool. |
| Any response-time promises? | Critical bugs must be picked up the same day |

### Round 3 of ~7: Rhythm and planning

| Claude asks | Manager answers |
|---|---|
| Do you use sprints? | We tried 2-week sprints, but urgent issues kept breaking them |
| Which meetings happen? | Weekly planning, and a retro (what went well, what to change) every two weeks |
| Do you estimate? | T-shirt sizes (S, M, L), loosely |
| How do you release? | Whenever something is ready, several times a week |

### Round 4 of ~7: How work moves

Here Claude asks one open question instead of a list:

> **Claude:** Walk me through a recent feature, from idea to done.

The manager's answer, split into steps:

1. The product manager writes the task.
2. The team refines it on Tuesdays.
3. A developer picks it up and opens a PR (pull request).
4. Another developer reviews the PR.
5. QA tests it on staging (a test copy of the app).
6. It gets deployed.

Two problems the manager mentions:

- Tasks often **wait 2–3 days for QA**.
- If QA fails, the task **goes back to the developer**.

### The check-in: "Did I get this right?"

Before going further, Claude repeats back what it heard:

> **Claude:** Here's what I heard. Did I get this right?
> - Planned work, plus a steady 40% of urgent work, so strict sprints break.
> - Real steps: refine → in progress → code review → QA on staging → deploy.
> - The biggest wait is for QA. Failed QA goes back to the developer.
> - Critical bugs must jump the queue the same day.
> - You deploy often, so there's no need to bundle work into releases.
>
> **Manager:** Yes, exactly.

### Rounds 5–7, in short

| Round | Topic | Manager's answer |
|---|---|---|
| 5 | Types of work | Epics, with Stories and Bugs under them. No sub-tasks. |
| 6 | What to track | The QA queue, and how long tasks take (cycle time) |
| 7 | Setup limits | Jira Standard plan. The team runs Jira itself. Code is on GitHub. |

---

## Part 2: The recommendation

This is a shortened version. A real one has more sections (see the [README](../README.md#what-you-get-at-the-end)).

**Don't memorise this part.** Just notice the shape: setup, workflow, board, automation, reports, alternatives, rollout.
New words? Check the [glossary](../README.md#words-youll-see).

### 1. Setup at a glance

| Decision | Choice | Why |
|---|---|---|
| Product | Jira (software project) | Software work, linked to GitHub |
| Project type | Team-managed | One team that runs Jira itself, on the Standard plan |
| Board | **Scrumban**: a Kanban board, plus weekly planning | Sprints broke because of urgent work. Weekly planning already happens. |

### 2. The workflow

How to read the diagram below:

- Each box is a **status**. Arrows show the allowed moves.
- Two arrows go **backwards**: review asks for changes, or QA fails.
- **Ready for QA** is there on purpose. It shows the team's biggest wait on the board.

In plain words: Backlog → Ready → In Progress → In Review → Ready for QA → In QA → Done.

```mermaid
stateDiagram-v2
    [*] --> Backlog
    Backlog --> Ready: refined
    Ready --> InProgress: picked up
    InProgress --> InReview: PR opened
    InReview --> InProgress: changes requested
    InReview --> ReadyForQA: PR approved
    ReadyForQA --> InQA: QA starts testing
    InQA --> InProgress: failed
    InQA --> Done: passed and deployed
    Done --> [*]
```

### 3. Board settings

| Setting | Value |
|---|---|
| Columns | Ready → In Progress → In Review → Ready for QA → In QA → Done |
| WIP limits | In Progress: 6. Ready for QA: 4. |
| Rule for the WIP limit | When Ready for QA is full, developers help test instead of starting new work. |
| Urgent bugs | Set Priority to **Highest** and add the **flag**, so they stand out on the board. |
| Filters | The board's built-in filters: Type (Bug / Story) and Assignee (just me) |

### 4. Automation (4 rules)

| When this happens | Jira does this |
|---|---|
| A PR is opened | Move the task to **In Review** |
| A PR is approved | Move the task to **Ready for QA** |
| A Highest-priority bug is created | Send a message to the team channel |
| A task sits in Ready for QA for more than 2 days | Flag it |

### 5. Reports to watch

- **Control chart:** shows cycle time, meaning how long a task takes from start to finish.
- **Cumulative flow diagram:** shows if the QA queue is growing.

### 6. Alternatives

- **Scrum** would work if urgent work dropped below about 15% of all work.
- **Company-managed** is only worth it if a second team joins.

### 7. Rollout plan

- [ ] Export the Trello board as a CSV file (a simple spreadsheet) and import it into Jira.
- [ ] Match each Trello list to a Jira status.
- [ ] Run the new setup for 3 weeks.
- [ ] At the retro, review the WIP limits and the QA wait time.

---

## What to notice

Three habits of the skill you can see in this example:

1. **It skips what's already settled.** Sprints didn't work for this team, so Claude doesn't need to ask how long they are.
2. **It checks before it advises.** The "Did I get this right?" step comes before any recommendation.
3. **The big decisions have reasons.** Each one in "Setup at a glance" points back to something the manager said.
