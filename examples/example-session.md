# Example session

A condensed run of the skill with an engineering manager. Answers are abbreviated.

---

**Manager:** We're moving our team into Jira. Which board and workflow should we use?

**Claude:** *Round 1 of ~7: your team and context.*
1. What does the team do? → **Software development (a B2B web app)**
2. Team size? → **4–9 (6 devs, 1 QA, 1 designer)**
3. One team or several? → **One team**
4. Starting point? → **Migrating from Trello**

**Claude:** *Round 2: the nature of the work.*
1. Planned vs reactive? → **About 60% roadmap features, 40% bugs and customer escalations**
2. Where does work come from? → **Product manager, plus support forwarding customer bugs**
3. Do outside people submit requests? → **No. Support uses its own tool.**
4. SLAs? → **Critical bugs must be picked up the same day**

**Claude:** *Round 3: cadence.*
1. Sprints? → **We tried 2-week sprints, but escalations kept blowing them up**
2. Ceremonies? → **Weekly planning and a retro every two weeks**
3. Estimation? → **T-shirt sizes, loosely**
4. Releases? → **Deploy whenever something is ready, several times a week**

**Claude:** *Round 4: how work flows.* Walk me through a recent feature from idea to done.
→ **The PM writes it up. We refine it on Tuesdays, then someone picks it up and opens a PR. Another dev reviews it, then QA tests on staging, then we deploy. Items often wait 2–3 days for QA, and failed QA goes back to the dev.**

**Claude:** Here's what I heard. Did I get this right?
- A planned roadmap with a steady 40% of urgent, unplanned work, so strict sprints break
- Real steps: refine → in progress → code review → QA on staging → deploy
- The main bottleneck is waiting for QA, and failed QA goes back to dev
- Critical bugs must jump the queue the same day
- Continuous deployment, so there's no release batching

→ **Yes, exactly.**

*(Rounds 5–7 cover hierarchy, reporting and constraints: Epic → Story/Bug, no sub-tasks; the manager wants to see the QA backlog and cycle time; Jira Standard plan; the team administers it themselves; GitHub integration.)*

---

## Recommendation (abridged)

**At a glance**

| Decision | Choice | Why |
|---|---|---|
| Product | Jira Software | Software delivery with GitHub integration |
| Project type | Team-managed | One team, self-administered, Standard plan |
| Board | **Scrumban** (Kanban board + weekly replenishment) | 40% unplanned work broke sprints; you already plan weekly |

**Workflow**

```mermaid
stateDiagram-v2
    [*] --> Backlog
    Backlog --> Ready: refined
    Ready --> InProgress: pulled
    InProgress --> InReview: PR opened
    InReview --> InProgress: changes requested
    InReview --> ReadyForQA: PR approved
    ReadyForQA --> InQA: QA picks up
    InQA --> InProgress: failed
    InQA --> Done: passed and deployed
    Done --> [*]
```

`Ready for QA` exists on purpose: it makes your biggest wait visible.

**Board**
- Columns: Ready | In Progress | In Review | Ready for QA | In QA | Done
- WIP limits: In Progress 6, Ready for QA 4. When QA is full, devs help test instead of starting new work.
- Swimlanes: **Expedite** (Priority = Highest) on top, then everything else
- Quick filters: Bugs, Features, My items

**Automation**
1. PR opened → move to In Review
2. PR approved → move to Ready for QA
3. Highest-priority bug created → notify the team channel
4. Item in Ready for QA longer than 2 days → flag it

**Reports:** control chart (cycle time) and cumulative flow diagram, to watch the QA queue.

**Alternatives considered:** Scrum would work if escalations dropped below about 15% of the work. Company-managed only becomes worth it if a second team joins.

**Rollout:** import from Trello (CSV), map lists to statuses, run for 3 weeks, then review WIP limits and QA wait time in the retro.
