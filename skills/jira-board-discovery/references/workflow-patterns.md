# Workflow patterns

Starting shapes to adapt. These aren't templates to copy blindly: every status must earn its place (see the design rules in `SKILL.md`).

## 1. Simple flow (small teams, business work)
`To Do → In Progress → Done`

Use for: teams of 1–5, low handoffs, business or content work.
Board: Kanban, no WIP limits at first.

## 2. Software Scrum with review and QA
`Backlog → Selected for Sprint → In Progress → In Review → In QA → Done`

Backward transitions: In Review → In Progress, In QA → In Progress.
Use for: product teams with code review and a dedicated tester.
Board: Scrum, 2-week sprints, story points, swimlanes by epic or assignee.
Automation: move to In Review when a PR opens, to In QA when it merges.

## 3. Kanban for continuous delivery
`Backlog → Ready → In Progress → Review → Deployed`

Use for: teams that deploy continuously and don't plan in sprints.
Board: Kanban with WIP limits on In Progress and Review, plus an expedite swimlane.
Reports: cycle time (control chart), cumulative flow.

## 4. Scrumban for mixed planned and reactive work
`Backlog → Ready → In Progress → Review → Done`, plus an **Expedite** swimlane for urgent incoming work.

Use for: teams that roughly plan every 1–2 weeks while 30–60% of their work is unplanned.
Board: Kanban with a recurring replenishment meeting, WIP limits, and a quick filter for unplanned work (label or issue type).

## 5. Bug triage flow (separate workflow for the Bug type)
`New → Triaged → In Progress → In Review → Verified → Done`

Resolutions: Fixed, Won't Fix, Duplicate, Cannot Reproduce.
Use when bugs need a triage step that features don't.

## 6. Approval flow (stakeholder or client sign-off)
`To Do → In Progress → Awaiting Approval → Approved → Done`

Backward transition: Awaiting Approval → In Progress (changes requested).
Use for: agencies, design teams, and content teams with client review.
Tip: track waiting time in Awaiting Approval separately, since it often hides most of the cycle time.

## 7. Service desk (Jira Service Management)
`Open → Waiting for Support → In Progress → Waiting for Customer → Resolved → Closed`

SLAs: time to first response, time to resolution.
Use for: IT support, internal help desks, and customer-facing requests.

## Example Mermaid diagram

```mermaid
stateDiagram-v2
    [*] --> Backlog
    Backlog --> InProgress: pulled
    InProgress --> InReview: PR opened
    InReview --> InProgress: changes requested
    InReview --> InQA: merged
    InQA --> InProgress: failed
    InQA --> Done: passed
    Done --> [*]
```
