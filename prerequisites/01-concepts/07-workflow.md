<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Workflow: Stages, Queues and Agents

How a case moves from step to step, who sees it at each step, and what the actions do.

[Back to the concepts](README.md)

---

## Stages

A **workflow** is the path a case follows. Each step is a **stage**: *Maker*, *Checker*,
*Approver*, *Rework*. A case waits at exactly one stage at a time, until someone at that stage
works on it and chooses an action.

The workflow belongs to the [work-item type](02-categories.md), so every category of that type
follows it. Here is an example:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
stateDiagram-v2
    direction LR
    state "Senior Approval" as SA

    [*] --> Maker : case created
    Maker --> Checker : Submit
    Maker --> SA : Submit, when Loan Amount > 500000
    Checker --> Approver : Approve
    Checker --> Rework : Reject
    Rework --> Checker : Resubmit
    Approver --> [*] : Sanction
    SA --> [*] : Sanction
```

- The **entry stage** is where a new case starts. Here it is *Maker*, but it can have any name,
  for example *Data Entry*. The SDK finds it for you: pass `""` as the stage when creating.
- A stage that **sends a case back** (here *Rework*) is a stage like any other: the case waits
  there for a maker to correct it.

---

## Actions decide where a case goes

Each stage has its own **actions**, set up in the Admin Module. Choosing one sends the case on, and the
action says where. In the SDK an action is an `AgentAction`, from
`GetStageActionsBlocking(categoryId, stage)`:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    subgraph CHK["Stage: Checker"]
        direction TB
        B1["<b>Approve</b><br/>Outcome: Success<br/>IsForward: true<br/>QueueFilter: Approver"]
        B2["<b>Reject</b><br/>Outcome: Failure<br/>IsForward: false<br/>QueueFilter: Rework"]
    end
    B1 --> AP["Approver"]
    B2 --> RW["Rework"]
```

| Property | Example | Means |
|---|---|---|
| `Label` | `"Approve"` | The action's text. |
| `Outcome` | `"Success"` | The result it records: *Success* moves the case on, *Failure* sends it back. Others exist, such as *Hold*. |
| `IsForward` | `true` | Whether it moves the case on (true) or sends it back (false). |
| `QueueFilter` | `"Approver"` | The stage it sends the case to. |

Show every action, in the order given. The list is never empty: a stage with no actions
set up gets *Approve* and *Reject* (or a single *Submit*) from the workflow's default routes.

### Conditional routes

A forward action can have **conditional routes**: "if Loan Amount is over 500000, the case may go
to Senior Approval instead". When the values match a rule, the user gets a choice of stage.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    V["Values entered<br/>Loan Amount = 750000"] --> R{"GetMakerRoutesBlocking"}
    R -->|"Default"| D["Checker"]
    R -->|"Conditional:<br/>LoanAmount > 500000"| C["Senior Approval"]
    D --> U["User chooses"]
    C --> U
```

With no match, there is no choice and the case takes the default route.

---

## Queues

Each stage keeps its waiting cases in a **queue** on the server. You never pick a queue yourself:
each stage you list comes with its own id and its queue's id (`WorkStage.StageId` and
`WorkStage.QueueTypeId`), and the list calls take those two.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    ST["WorkStage<br/>Name: Checker<br/>StageId: 2<br/>QueueTypeId: 6"] -->|"GetStageItems"| Q[("Checker queue")]
    Q --> W1["WorkItem REC-2026-0041"]
    Q --> W2["WorkItem REC-2026-0042"]
    Q --> W3["WorkItem REC-2026-0045"]
```

---

## Agents: who works where

A user signs in once, and works as one **agent** at a time. In the SDK an agent is a
`UserAgent`, with an id (`Id`, for example `12`) and an **agent name** (`Name`, for example
*DocumentChecker*). An agent owns some stages and their queues. A user can hold several agents
and switch between them.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    U(("a.sample"))
    U --> R1["Agent: DocumentMaker"]
    U --> R2["Agent: DocumentChecker<br/><i>working agent</i>"]
    R1 --> S1["Maker"]
    R1 --> S2["Rework"]
    R1 --> S4["Hold"]
    R2 --> S3["Checker"]
```

| You want | Call |
|---|---|
| The agents the user holds | `GetUserAgentsBlocking()`. `IsActive` marks the working agent. |
| To work as another agent | `SelectAgent(agent.Id, ...)`. Stage lists and case picks then follow that agent. |
| The stages of the working agent | `GetWorkStagesDetailed(...)` |
| The cases at one stage | `GetStageItems(stage.QueueTypeId, stage.StageId, ...)` |
| The cases waiting for this user, at any stage | `GetMyBucketItems(...)`: the user's **My Bucket**. |

Creating a case switches the session to the maker agent by itself.

---

## Working on a case: the lock

Two people must not change the same case at the same time. So a user **picks** a case first,
which locks it to them, and every pick ends one of three ways:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
stateDiagram-v2
    direction LR
    state "Waiting at a stage" as W
    state "Locked to one user" as L
    state "Waiting at the next stage" as Next

    [*] --> W
    W --> L : OpenForUpdate (pick)
    L --> W : ReleaseCase, unchanged
    L --> W : SaveDraft, changes kept, same stage
    L --> Next : SubmitRework, an action chosen
    Next --> [*]
```

A user can hold **one** locked case at a time. Picking a second fails with `WORK_ITEM_LOCKED`
until the first is sent on, saved or released.

---

## Routing is the server's job

Your app never works out the next stage itself. It sends the action chosen (and the conditional
route chosen, if any), and the SDK resolves the move from the workflow, checks it, and files the
case at the right stage. `GetStageMapBlocking` shows the whole routing table if you want to draw
the workflow, but you do not need it to move a case.

---

## Next

[Cases](08-cases.md): what a case holds, from creation to the last stage.

In code: [How to read the cases in a queue or stage](../../how-to/04-read-cases.md) and
[How to pick a case and move it on](../../how-to/05-process-a-case.md).

[Back to the concepts](README.md)

---

<sub>Document version 1.0.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
