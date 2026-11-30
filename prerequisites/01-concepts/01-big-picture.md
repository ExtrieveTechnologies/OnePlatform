<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# The Big Picture

How the Extrieve OnePlatform concepts fit together, and which of them your app reads and which it
writes.

[Back to the concepts](README.md)

---

## Configuration and cases

Everything in Extrieve OnePlatform is one of two things:

- **Configuration**: the categories, forms, masters, workflow and agents. An administrator sets it
  up in the Admin Module. Your app **reads** it.
- **Cases**: the work itself, for example one loan application. Your app **creates and changes**
  them.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart TB
    subgraph CONFIG["Configuration (read only for your app)"]
        direction LR
        WIT["Work-item type"]
        CAT["Category"]
        SCH["Schema"]
        MAS[("Masters")]
        WF["Workflow"]
        AGT["Agents"]
    end

    subgraph WORK["Cases (your app creates and changes them)"]
        direction LR
        C1["Case REC-2026-0042"]
        C2["Case REC-2026-0043"]
    end

    CONFIG -- "decides the shape and the path of" --> WORK
```

A case is always filled in from a configuration: its category's form says which values and
documents it holds, and its work-item type's workflow says which stages it passes through.

---

## How the concepts connect

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart TD
    WIT["<b>Work-item type</b><br/>Loan Application"]
    CAT["<b>Category</b><br/>Retail Loans"]
    SCH["<b>Schema</b><br/>the form"]
    FLD["<b>Fields</b><br/>Customer Name, Loan Amount, Branch"]
    DOC["<b>Document types</b><br/>KYC › PAN Card, Income › Salary Slip"]
    CHK["<b>Checklists</b><br/>Original documents verified"]
    SR["<b>Stage rules</b><br/>per stage: require, show, lock, hide; actions"]
    MAS[("<b>Masters</b><br/>Branches, Loan Types")]
    WF["<b>Workflow</b><br/>Maker → Checker → Approver"]
    STG["<b>Stages</b>"]
    Q["<b>Queues</b>"]
    AGT["<b>Agents</b><br/>DocumentMaker, DocumentChecker"]
    USR["<b>User</b><br/>a.sample"]
    CASE["<b>Case</b><br/>REC-2026-0042"]

    WIT -->|"has one or more"| CAT
    WIT -->|"owns"| WF
    CAT -->|"has one"| SCH
    SCH --> FLD
    SCH --> DOC
    SCH --> CHK
    SCH --> SR
    FLD -.->|"dropdowns read"| MAS
    DOC -.->|"may have its own"| FLD
    WF --> STG
    STG -->|"keeps its cases in a"| Q
    USR -->|"holds"| AGT
    AGT -->|"works at"| STG
    CASE -->|"is of one"| CAT
    CASE -->|"waits at one"| STG
```

Read it top to bottom:

1. A **work-item type** owns a **workflow**, and has one or more **categories**.
2. Each **category** has one **schema**: the form. The form has fields, document types,
   checklists, and rules for each stage.
3. A dropdown **field** takes its choices from a **master**.
4. The **workflow** is a set of **stages**. Each stage keeps its cases in a **queue**.
5. A **user** holds one or more **agents**, and each agent works at some of the stages.
6. A **case** is of one category, and waits at one stage at a time.

---

## Who does what

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
sequenceDiagram
    autonumber
    actor Admin as Administrator
    participant SD as Admin Module
    participant SRV as Extrieve OnePlatform server
    participant SDK as SDK in your app
    actor User as User of your app

    Admin->>SD: Design the form, the workflow, the masters
    SD->>SRV: Publish
    User->>SDK: Sign in
    SDK->>SRV: Read categories, forms, masters, stages
    SRV-->>SDK: Configuration
    SDK-->>User: Your screens, drawn from it
    User->>SDK: Fill in a case, choose an action
    SDK->>SRV: Create or move the case
    Note over Admin,SRV: Later the administrator adds a field.
    Admin->>SD: Change the form
    SD->>SRV: Publish
    SDK->>SRV: Next sign-in, or RefreshConfigurationBlocking()
    SRV-->>SDK: The new form. No new release of your app.
```

---

## Your app's job

The headless SDK gives you **data, not screens**. (On Android you can also use the
[built-in screens](../../how-to/09-use-the-built-in-screens.md).) For each concept, your app does
this:

| Concept | Your app |
|---|---|
| Categories | Lists them so the user can pick the kind of case. |
| Schema and fields | Draws one input per field, in order, with its label, and marks the required ones. |
| Masters | Fills each dropdown from its master. |
| Document types | Shows one slot per document type, where the user attaches files. |
| Checklists | Shows one tick box per question. |
| Stage actions | Shows every action of the stage, and sends the case with the one the user chose. |
| Stages and agents | Lists the stages of the user's agent, and the cases waiting at each. |
| Cases | Collects the values and files, checks them, and submits. |

The SDK checks the rules for you (required fields, lengths, patterns, documents) and tells you
what to fix. It never shows anything itself.

---

## Next

[Work-item types and categories](02-categories.md): what a "kind of case" is.

[Back to the concepts](README.md)

---

<sub>Document version 1.0.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
