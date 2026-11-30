<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Documents and Checklists

The files a case carries, how they are classified, and the yes/no questions a form asks.

[Back to the concepts](README.md)

---

## Document groups and document types

Every file attached to a case is filed as a **document type**, for example *PAN Card*. Document
types sit in **document groups**, for example *KYC*. The administrator sets up the groups and types
once, and each category says which of them its cases carry, and which are required.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart TD
    subgraph CLS["Document classification (shared)"]
        direction TB
        G1["Group: KYC"]
        G2["Group: Income"]
        G3["Group: Property"]
        T1["PAN Card"]
        T2["Aadhaar"]
        T3["Salary Slip"]
        T4["Bank Statement"]
        T5["Sale Deed"]
        G1 --> T1
        G1 --> T2
        G2 --> T3
        G2 --> T4
        G3 --> T5
    end

    subgraph RL["Category: Retail Loans"]
        direction TB
        D1["PAN Card · required"]
        D2["Salary Slip · optional"]
    end

    T1 -. "used by" .-> D1
    T3 -. "used by" .-> D2
```

So *Retail Loans* uses two of the five types, and only one of them is required.

---

## What the SDK gives you

`schema.ResolvedDocTypes` lists the document types of the category, each as a `DocType`:

| Property | Example | Means |
|---|---|---|
| `Group` | `"KYC"` | The group, for grouping the slots on screen. |
| `Name` | `"PAN Card"` | The type's name. |
| `RecordId` | `12` | The type's id. A document is filed by it. |
| `IsMandatory` | `true` | A case cannot be sent on without one. |
| `IsReadOnly` | `false` | On a staged schema: the stage shows the type but forbids attaching. |
| `Fields` | `PanNumber` | The type's own fields, if it has any. |
| `ClassificationType` | `"Confidential"` | The access class every document of this type is filed with. |

Draw one **slot** per document type, grouped by `Group`. The user attaches one or more files to a
slot.

---

## A document has fields of its own

A document type can carry fields, for example the number printed on a PAN card. They are
`FieldDescriptor`s like the form's, with the same kinds, types and rules. Their values belong to
the document, not to the case.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    subgraph CASE["Case"]
        direction TB
        CF["Case fields<br/>Customer Name: A. Sample<br/>Loan Amount: 250000"]
        subgraph DOC["Document: KYC › PAN Card"]
            direction TB
            FILE["File: pan.pdf"]
            DF["Its fields<br/>PAN Number: ABCDE1234F"]
        end
    end
```

In code, a document is a `CaseDocumentInput`: the type it is filed as (`Group`, `Name`,
`RecordId`), its files (`CaseFile`), and its own field values.

---

## How a stage changes the documents

Stage rules apply to document types and whole groups as they do to fields
([The schema](03-schema.md#one-form-different-rules-at-each-stage)):

| Stage rule | On the staged schema |
|---|---|
| The type or its group is MANDATORY | `IsMandatory` is true. For a group, `schema.MandatoryDocumentGroups` names it. |
| READONLY | `IsReadOnly` is true: list it, do not let the user attach. |
| HIDDEN | The type is not in `ResolvedDocTypes`. |

A checker can also ask for a document to be scanned again. The case then carries a **rescan**
remark on that document, and the maker must attach it again before sending the case on.

---

## Checklists

A **checklist** is a yes/no question the user must answer by ticking, for example "Original
documents verified". It is not a field: it has no type and holds only ticked or not.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    CL["ChecklistItem<br/>Id: DOCS_OK<br/>Label: Original documents verified<br/>IsMandatory: true"]
    CL --> UI["☐ Original documents verified *"]
    UI -->|"user ticks"| B[".Checklist('DOCS_OK', true)"]
```

| Property | Means |
|---|---|
| `Id` | The question's id. |
| `Label` | The question to show. |
| `IsMandatory` | The stage requires it ticked. |
| `IsReadOnly` | The stage shows it, but it cannot be changed. |

You can answer a question by its `Id` or its `Label`. Stage rules hide, lock and require
checklists as they do fields.

---

## Next

[Workflow: stages, queues and agents](07-workflow.md): where a case goes after it is created.

In code: [How to create a new case](../../how-to/03-create-a-case.md).

[Back to the concepts](README.md)

---

<sub>Document version 1.0.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
