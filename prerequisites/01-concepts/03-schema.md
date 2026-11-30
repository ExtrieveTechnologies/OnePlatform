<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# The Schema

The form of a category: what it holds, how your screen is drawn from it, and how each stage of
the workflow changes it.

[Back to the concepts](README.md)

---

## What a schema is

A **schema** is the description of one category's form. It says which fields the form has and
in what order, which documents a case must carry, which yes/no questions it asks, and what each
stage of the workflow requires, shows, locks or hides.

In the SDK a schema is a `FormSchema`. You get it with the category's id:
`GetSchemaBlocking(category.Id)`.

Your app draws its form from the schema. It holds no layout of its own.

---

## From schema to screen

Each part of the form on the left comes from the part of the schema on the right:

![A form for Retail Loans, with each part labelled with the schema part it comes from](images/form-anatomy.svg)

---

## What is inside

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
classDiagram
    direction LR
    class FormSchema {
        +CategoryName string
        +WorkItemTypeName string
        +Version int
        +Stage string
        +RenderMode RenderMode
        +Fields List~FieldDescriptor~
        +ResolvedDocTypes List~DocType~
        +Checklists List~ChecklistItem~
        +Stages List~StageRule~
        +MandatoryDocumentGroups List~string~
        +GetField(key) FieldDescriptor
    }
    class FieldDescriptor {
        +Name string
        +DisplayLabel string
        +Kind DescriptorKind
        +Type FieldType
        +IsMandatory bool
        +IsReadOnly bool
        +Rules FieldRules
        +Children List~FieldDescriptor~
    }
    class DocType {
        +RecordId int
        +Group string
        +Name string
        +IsMandatory bool
        +IsReadOnly bool
        +Fields List~FieldDescriptor~
    }
    class ChecklistItem {
        +Id string
        +Label string
        +IsMandatory bool
        +IsReadOnly bool
    }
    class StageRule {
        +Stage string
        +Buttons List~AgentAction~
    }
    FormSchema "1" *-- "many" FieldDescriptor : Fields
    FormSchema "1" *-- "many" DocType : ResolvedDocTypes
    FormSchema "1" *-- "many" ChecklistItem : Checklists
    FormSchema "1" *-- "many" StageRule : Stages
    DocType "1" *-- "many" FieldDescriptor : Fields
    FieldDescriptor "1" *-- "many" FieldDescriptor : Children
```

| Part | What it holds | Read more |
|---|---|---|
| `Fields` | The inputs, already sorted in the order to show them. A group or table holds its own fields in `Children`. | [Fields](04-fields.md) |
| `ResolvedDocTypes` | The document types a case of this category can carry, each in a group, each with its own fields. | [Documents and checklists](06-documents-and-checklists.md) |
| `Checklists` | The yes/no questions. | [Documents and checklists](06-documents-and-checklists.md#checklists) |
| `Stages` | The workflow's stages as this category sees them, with their actions. | [Workflow](07-workflow.md) |
| `CategoryName`, `WorkItemTypeName` | The names to put in the title. | [Categories](02-categories.md) |
| `Version` | Which version of the form this is. Every change the administrator publishes makes a new one. | [below](#when-the-administrator-changes-the-form) |
| `Stage` | On a staged schema, the stage whose rules were applied. | [below](#one-form-different-rules-at-each-stage) |
| `RenderMode` | `CASE` (one case at a time, a form) or `TRACKER` (a grid of cases). Most categories are `CASE`. | |

`DocTypes` also exists, but it is only the list of names the category declares. Draw document
slots from `ResolvedDocTypes`, which holds the full types.

---

## One form, different rules at each stage

The same form is used at every stage, but each stage has its own rules for each field, document
type and checklist. An administrator sets one of four rules:

| Rule | The user | The SDK says |
|---|---|---|
| **MANDATORY** | Must fill it in. | `IsMandatory` is true |
| **SHOW** | May fill it in. | `IsMandatory` is false |
| **READONLY** | Sees it, cannot change it. | `IsReadOnly` is true |
| **HIDDEN** | Does not see it. | It is not in the schema at all. |

For example, a maker types the customer's name, a checker confirms the amount and writes notes,
and an approver adds sanction remarks:

![One form at the Maker, Checker and Approver stages, showing which fields each stage requires, shows, locks or hides](images/stage-rules.svg)

### The plain schema and the staged schema

There are two ways to read a category's form:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    CFG["The category's form<br/>as configured"]
    CFG -->|"GetSchemaBlocking(id)"| PLAIN["<b>Plain schema</b><br/>every field<br/>each field's own 'required'<br/>no stage rules"]
    CFG -->|"GetStagedSchemaBlocking(id, stage)"| STAGED["<b>Staged schema</b><br/>hidden parts left out<br/>IsMandatory, IsReadOnly<br/>as that stage says"]
    STAGED --> USE["Draw this one"]
```

**Draw a form from the staged schema.** Pass the stage the case is at, for example `"Checker"`.
For a new case pass `""`: that means the category's first stage (the *entry stage*), whatever it
is called. `schema.Stage` then says which stage it was.

On a staged schema, the stage has the last word on what is required. A field whose own setting is
"required" but which the stage marks SHOW is **not** mandatory there. `IsRequired` still tells you
the field's own setting, if you want to mark it differently (the built-in screens show a grey
star).

A rule on a group reaches every field inside it: a READONLY group locks all of its fields.

---

## What the schema does not cover

The Extrieve OnePlatform web client can also run **conditions** (show this field when that one has a
value) and **scripts** written by the administrator. The SDKs do not run them. Only the stage
rules shape the form your app gets. If your forms rely on conditions or scripts, ask your
administrator to express the rule as a stage rule, or apply it in your own screen.

---

## When the administrator changes the form

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
sequenceDiagram
    participant App as Your app
    participant SDK
    participant SRV as Server
    actor Admin as Administrator

    App->>SDK: GetStagedSchemaBlocking(122, "")
    SDK->>SRV: read the form
    SRV-->>SDK: version 3
    Note over App: The user fills in the form.
    Admin->>SRV: adds a field: version 4
    App->>SDK: SubmitMakerCaseBlocking(input)
    SDK-->>App: CONFIGURATION_CHANGED<br/>nothing was written
    App->>SDK: GetStagedSchemaBlocking(122, "")
    SDK-->>App: version 4
    Note over App: Keep what the user typed,<br/>show the new form, submit again.
```

The SDK keeps the configuration it has read until the next sign-in. To pick up a change during a
session, call `RefreshConfigurationBlocking()`.

---

## Next

[Fields](04-fields.md): what one field of the schema says about itself.

[Back to the concepts](README.md)

---

<sub>Document version 1.0.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
