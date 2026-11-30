<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Cases

What a case holds, the ids that name it, and its life from creation to the last stage.

[Back to the concepts](README.md)

---

## What a case is

A **case** is one piece of work: one loan application, one account opening. It is the only thing
in Extrieve OnePlatform your app creates and changes. Everything else is
[configuration](01-big-picture.md#configuration-and-cases).

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart TD
    C["<b>Case REC-2026-0042</b><br/>Category: Retail Loans<br/>At stage: Checker"]
    C --> F["<b>Field values</b><br/>Customer Name: A. Sample<br/>Loan Amount: 250000<br/>Branch: Branch A (101)"]
    C --> CK["<b>Checklist answers</b><br/>Original documents verified: yes"]
    C --> D["<b>Documents</b>"]
    D --> D1["KYC › PAN Card<br/>pan.pdf<br/>PAN Number: ABCDE1234F"]
    D --> D2["Income › Salary Slip<br/>slip-june.pdf"]
    C --> RM["<b>Remarks</b><br/>per stage, on the case or on a document"]
    C --> H["<b>History</b><br/>each field's changes:<br/>stage, user, old value, new value"]
```

The case's shape comes from its category's [schema](03-schema.md): the values are keyed by field
`Name`, the documents are filed by document type, and the checklist answers by question.

---

## Its names

A case is known by several ids. Use the right one in the right place:

| Id | Example | Where you see it | Use it for |
|---|---|---|---|
| **Case id** | `"REC-2026-0042"` | `CaseResult.CaseId`, `WorkItem.AppData1` | Showing to the user. Picking the case: `OpenForUpdate(row.AppData1, ...)`. |
| **Work id** | `987654321012` | `CaseResult.WorkId`, `WorkItem.Id` | The server's own number for the case. Downloading its files, releasing a lock: `ReleaseCase(row.Id, ...)`. Set in every `CaseResult` the server confirmed; `0` means its answer could not be read (see [Create a case, step 7](../../how-to/03-create-a-case.md#step-7-submit)). |
| **Category id** | `122` | `CategoryRef.Id` | Its form and its actions. |
| **Work-item type id** | `14` | `CategoryRef.WorkItemTypeId`, `WorkItem.WorkItemType` | Its workflow. |

---

## A case's life

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
sequenceDiagram
    autonumber
    actor Maker
    participant App as Your app
    participant SDK
    participant SRV as Server
    actor Checker

    Maker->>App: New case, Retail Loans
    App->>SDK: GetStagedSchemaBlocking(122, "")
    SDK-->>App: the form for the entry stage
    Maker->>App: fills in, attaches PAN Card
    App->>SDK: ValidateMakerCaseBlocking(input)
    SDK-->>App: no errors
    App->>SDK: SubmitMakerCaseBlocking(input)
    SDK->>SRV: upload files, create the case, route it
    SRV-->>SDK: REC-2026-0042, now at Checker
    Note over SRV: The case waits in the Checker queue.

    Checker->>App: opens the Checker stage
    App->>SDK: GetStageItems(the Checker stage's ids)
    SDK-->>App: [REC-2026-0042, ...]
    Checker->>App: picks REC-2026-0042
    App->>SDK: OpenForUpdate("REC-2026-0042")
    SDK-->>App: locked, with its case data
    App->>SDK: GetStageActionsBlocking(122, "Checker")
    SDK-->>App: [Approve, Reject]
    Checker->>App: Approve, with a remark
    App->>SDK: SubmitRework(locked, caseData, "Approver", true, ...)
    SDK->>SRV: save, route, release the lock
    Note over SRV: The case waits at Approver.
```

### Creating a case

A new case is put together in your app as a `CaseInput` (values, checklist answers, documents),
checked, and submitted. One call uploads the files, applies the entry stage's rules, creates the
case and sends it to its next stage.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    A["CaseInput builder<br/>.Schema(schema)<br/>.CategoryId(122)<br/>.WorkItemTypeId(14)"] --> B[".FieldValue(...)<br/>.Checklist(...)<br/>.Document(...)"]
    B --> C[".Build()"]
    C --> V{"ValidateMakerCaseBlocking"}
    V -->|"errors"| FIX["Show them,<br/>let the user fix"]
    FIX --> B
    V -->|"none"| S["SubmitMakerCaseBlocking"]
    S --> R["CaseResult<br/>CaseId: REC-2026-0042"]
```

### Working on an existing case

An existing case is read as `CaseData`, which holds the case's content and lets you change it
while it is locked. `CaseData.View(categoryId, stage)` gives the whole case as the agent may see
it at that stage, ready to draw: what the stage hides is already left out.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    WI["WorkItem<br/>a row in a list"] -->|"OpenForUpdate"| CD["CaseData<br/>read and change"]
    CD -->|"View(122, 'Checker')"| CV["CaseView<br/>ready to draw"]
    CD -->|"Set(field, value)<br/>AddRecordRemark(...)"| CD
    CD -->|"SubmitRework / SaveDraft"| SRV[("Server")]
```

Close a `CaseData` when you are done with it. It holds the case in memory inside the SDK.

---

## What the server records for you

Your app does not keep an audit trail; the server does. When a case is saved or sent on:

- every field whose value changed gains an entry in its **history**: the stage, the user, the
  value before and after;
- each **remark** is stamped with the user and the time;
- the case's **stage** and **queue** change as the action says.

---

## Next

You have the concepts. Now the code: [the how-to guides](../../how-to/README.md), starting with
[How to set up the SDK](../../how-to/01-set-up-the-sdk.md).

[Back to the concepts](README.md)

---

<sub>Document version 1.0.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
