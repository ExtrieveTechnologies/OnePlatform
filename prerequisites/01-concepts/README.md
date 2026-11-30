<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Extrieve OnePlatform Concepts

The ideas behind every Extrieve OnePlatform SDK, in pictures: categories, forms, fields, masters,
documents, stages, agents and cases. Read these before the [how-to guides](../../how-to/README.md).

[Back to Before you start](../README.md)

The SDK does not decide what a form looks like or where a case goes next. An administrator sets
that up in the **Admin Module** of Extrieve OnePlatform, and the SDK reads it from the server.
To build screens on the SDK, you need to know what the administrator can set up and how it reaches
your code. That is what these pages explain.

They apply to every SDK: .NET and Android today, and Java and iOS when they arrive. Names are written the .NET way. To read
them in your language, see [Naming across the SDKs](../04-naming-across-sdks.md).

---

## The whole picture on one page

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    subgraph ADMIN["Administrator, in the Admin Module"]
        direction TB
        A1["Categories and their forms"]
        A2["Workflow: stages, actions, routes"]
        A3["Masters: dropdown lists, remarks"]
        A4["Users and their agents"]
    end

    SRV[("Extrieve OnePlatform server")]

    subgraph APP["Your app"]
        direction TB
        SDK["Extrieve OnePlatform SDK"]
        UI["Your screens"]
    end

    ADMIN -- "publishes" --> SRV
    SRV -- "configuration and cases" --> SDK
    SDK -- "FormSchema, MasterEntry, WorkItem ..." --> UI
    UI -- "values, files, the action chosen" --> SDK
    SDK -- "new and updated cases" --> SRV
```

Your app never stores a form layout of its own. It asks the SDK for the form and draws what comes
back, so a change in the Admin Module needs no new release of your app.

---

## Read in this order

| # | Page | What you will learn |
|---|---|---|
| 1 | [The big picture](01-big-picture.md) | How the concepts fit together, and which of them you read and which you write. |
| 2 | [Work-item types and categories](02-categories.md) | What a "kind of case" is, and how the new-case list is built. |
| 3 | [The schema](03-schema.md) | The form of a category: what it holds, and how each stage changes it. |
| 4 | [Fields](04-fields.md) | Names and labels, the four kinds, the eleven data types, rules, groups and tables. |
| 5 | [Masters](05-masters.md) | The lists behind dropdowns, linked lists, extra columns, standard remarks. |
| 6 | [Documents and checklists](06-documents-and-checklists.md) | Document groups and types, their own fields, and the yes/no questions. |
| 7 | [Workflow: stages, queues and agents](07-workflow.md) | How a case moves, who sees it, and what the actions do. |
| 8 | [Cases](08-cases.md) | What a case holds, and its life from creation to the last stage. |
| | [Glossary](09-glossary.md) | Every term in one table. |

Each page ends with what to read next.

---

## Concepts at a glance

| Concept | In one line | Set up in | SDK type | SDK call |
|---|---|---|---|---|
| **Work-item type** | The family a case belongs to. Owns the workflow. | Admin Module | `WorkItemTypeRef` | `GetWorkItemTypes` |
| **Category** | The kind of case a user creates, e.g. *Retail Loans*. Owns the form. | Admin Module | `CategoryRef` | `GetCategoriesBlocking` |
| **Schema** | The category's form: fields, document types, checklists, stage rules. | Admin Module | `FormSchema` | `GetSchemaBlocking`, `GetStagedSchemaBlocking` |
| **Field** | One input on the form. | Admin Module | `FieldDescriptor` | `schema.Fields` |
| **Master** | A list of choices kept on the server. | Admin Module | `MasterEntry` | `GetMasterValuesBlocking` |
| **Document type** | A kind of file the case carries, e.g. *PAN Card*, in a group, e.g. *KYC*. | Admin Module | `DocType` | `schema.ResolvedDocTypes` |
| **Checklist** | A yes/no question on the form. | Admin Module | `ChecklistItem` | `schema.Checklists` |
| **Stage** | A step of the workflow, e.g. *Maker*, *Checker*. | Admin Module | `WorkStage`, `StageRule` | `GetWorkStagesDetailed` |
| **Action** | What a user can do with a case at a stage, e.g. *Approve*. Says where the case goes. | Admin Module | `AgentAction` | `GetStageActionsBlocking` |
| **Queue** | Where the cases at a stage wait on the server. | Admin Module | `QueueRef` | `GetQueues` |
| **Agent** | What a user works as, e.g. *DocumentChecker*. Owns stages. | Admin Module | `UserAgent` | `GetUserAgentsBlocking`, `SelectAgent` |
| **Case** | One piece of work: its values, documents and history. | **Your app** | `CaseInput`, `WorkItem`, `CaseData` | `SubmitMakerCaseBlocking`, `OpenForUpdate` |

Everything above the last row is **configuration**: your app reads it and cannot change it. Only
cases are created and changed by your app.

---

## About the diagrams

The diagrams are written in Mermaid, which most Git web views draw inline. To see them in VS Code,
use a Markdown preview with Mermaid support. The two pictures in `images/` are plain SVG.

The example values (*Retail Loans*, *PAN Card*, *Branch A* and so on) are made up, and match the
ones in the how-to guides. Yours come from your server.

[Back to Before you start](../README.md)

---

<sub>Document version 1.0.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
