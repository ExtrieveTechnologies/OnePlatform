<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Work-Item Types and Categories

What a "kind of case" is, and how the list a user picks from is built.

[Back to the concepts](README.md)

---

## Two levels

A case has a kind, at two levels:

| Level | What it is | Owns | Example |
|---|---|---|---|
| **Work-item type** | The family of cases. | The **workflow**: the stages and the routes between them. | *Loan Application* |
| **Category** | The kind of case a user picks when creating one. | The **form** (the schema). | *Retail Loans*, *Home Loans* |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart TD
    subgraph W1["Work-item type: Loan Application (id 14)"]
        direction TB
        WF1["Workflow<br/>Maker → Checker → Approver"]
        C1["Category: Retail Loans (id 122)<br/>its own form"]
        C2["Category: Home Loans (id 123)<br/>its own form"]
    end

    subgraph W2["Work-item type: Account Opening (id 15)"]
        direction TB
        WF2["Workflow<br/>Data Entry → Verification"]
        C3["Category: KYC (id 21)<br/>its own form"]
    end

    C1 -. "follows" .-> WF1
    C2 -. "follows" .-> WF1
    C3 -. "follows" .-> WF2
```

So two categories of the same work-item type have different forms, but their cases move through
the same stages.

---

## What the SDK gives you

`GetCategoriesBlocking()` returns the categories the signed-in user can create, as a list of
`CategoryRef`:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
classDiagram
    class CategoryRef {
        +Id int
        +Name string
        +WorkItemTypeId int
        +ProcessGroup string
    }
    class WorkItemTypeRef {
        +Id int
        +Name string
    }
    CategoryRef "many" --> "1" WorkItemTypeRef : WorkItemTypeId
```

| Property | Example | Used for |
|---|---|---|
| `Id` | `122` | Every call about this category's form and actions: `GetSchemaBlocking(122)`. |
| `Name` | `"Retail Loans"` | What the user reads. |
| `WorkItemTypeId` | `14` | The workflow. A new case needs it: `CaseInput` builder `.WorkItemTypeId(14)`. |
| `ProcessGroup` | `"Retail"` | A heading to group the list under. `""` when there is none. |

You always need **both** ids when creating a case: the category id picks the form, the work-item
type id picks the workflow.

---

## Process groups: grouping the new-case list

A long list of categories reads better in groups. The administrator can put each category in a
**process group**. Group the list the same way, and put the categories with no group under
"Other":

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    L["New case"] --> G1["Retail"]
    L --> G2["Corporate"]
    L --> G3["Other"]
    G1 --> R1["Retail Loans"]
    G1 --> R2["Home Loans"]
    G2 --> R3["Working Capital"]
    G3 --> R4["KYC"]
```

---

## Where the user is allowed to create

`GetCategoriesBlocking()` returns the categories the signed-in user **can create**, not every
category on the server. Which ones those are is set up for the user's agents in the Admin Module. See
[Workflow: stages, queues and agents](07-workflow.md#agents-who-works-where).

---

## Next

[The schema](03-schema.md): the form a category carries.

[Back to the concepts](README.md)

---

<sub>Document version 1.0.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
