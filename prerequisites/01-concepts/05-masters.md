<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Masters

The lists of choices kept on the server: what they hold, how a dropdown uses one, linked lists,
extra columns, and the standard remarks.

[Back to the concepts](README.md)

---

## What a master is

A **master** is a named list of entries kept on the server: branches, loan types, states, cities.
Dropdown fields take their choices from masters, so when a new branch opens, the administrator
adds it to the master once, and every form that uses it shows it.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    subgraph MASTER["Master: Branches"]
        direction TB
        E1["Id 101 · Branch A · BR-A"]
        E2["Id 102 · Branch B · BR-B"]
        E3["Id 103 · Branch C"]
    end
    F1["Retail Loans form<br/>field: Branch"] -->|"MasterListName = Branches"| MASTER
    F2["Home Loans form<br/>field: Servicing Branch"] -->|"MasterListName = Branches"| MASTER
```

Each entry is a `MasterEntry`:

| Property | Example | Means |
|---|---|---|
| `Id` | `"101"` | The entry's id. A case records the pick by it. |
| `Name` | `"Branch A"` | The text to show. |
| `Value` | `"BR-A"` | A code for the entry, or `""`. |
| `Parent` | `""` | In a linked list, the parent entry's id. |

---

## From a dropdown field to its choices

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
sequenceDiagram
    participant App as Your app
    participant SDK

    App->>SDK: GetStagedSchemaBlocking(122, "")
    SDK-->>App: FormSchema
    Note over App: field "Branch":<br/>Kind = MASTER<br/>MasterListName = "Branches"
    App->>SDK: GetMasterValuesBlocking("Branches")
    SDK-->>App: [Branch A, Branch B, Branch C]
    Note over App: Show the names.<br/>Keep the MasterEntry picked.
    App->>SDK: .FieldValue("Branch",<br/>MasterFieldValue(name, id, list, name))
```

The pick is saved as a `MasterFieldValue`, which holds the entry's id and the master's name as
well as the text. That way the case records **which** entry was picked, not just what it said.

---

## Linked masters: parent and child

Some lists depend on another: the cities to offer depend on the state picked. The child master's
entries carry their parent's id in `Parent`.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    subgraph S["Master: States"]
        direction TB
        S1["Id 21 · Maharashtra"]
        S2["Id 22 · Karnataka"]
    end
    subgraph C["Master: Cities"]
        direction TB
        C1["Mumbai · Parent 21"]
        C2["Pune · Parent 21"]
        C3["Bengaluru · Parent 22"]
        C4["Mysuru · Parent 22"]
    end
    S1 --> C1
    S1 --> C2
    S2 --> C3
    S2 --> C4
```

When the user picks *Maharashtra*, show only the cities whose `Parent` is `"21"`. Read the city
master once and filter it again when the state changes.

---

## Extra columns of a pick

A master entry can have more columns than its name: a branch has an IFSC code and a city. A field
of kind `MASTERADDITIONAL` shows some of those columns, read-only, under the dropdown once the
user picks.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    P["User picks<br/><b>Branch A</b> (Id 101)"] --> CALL["GetMasterAdditionalBlocking(<br/>122, 'Branch', '101')"]
    CALL --> R["IFSC: HDFC0000123<br/>City: Mumbai"]
    R --> SHOW["Show under the dropdown,<br/>in AdditionalColumns order"]
```

You do not send these columns. When the case is submitted, the SDK files them with the case
itself.

---

## Standard remarks

The remarks a checker can choose from ("Address proof missing", "Illegible, rescan") are a master
too, usually named `"Remarks"`. They are grouped twice: by **level**, then by **category**.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    R["RemarksCatalog<br/>GetRemarksCatalogBlocking('Remarks')"]
    R --> L1["Record Level<br/><i>about the whole case</i>"]
    R --> L2["Document Level<br/><i>about one document</i>"]
    L1 --> C1["Missing Information"]
    L1 --> C2["Policy"]
    C1 --> r1["Address proof missing"]
    C1 --> r2["Income proof missing"]
    C2 --> r3["Age outside policy"]
    L2 --> C3["Image Quality"]
    C3 --> r4["Illegible, rescan"]
    C3 --> r5["Page cut off"]
```

---

## Masters are read-only for your app

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    ADM["Administrator"] -->|"adds, renames, retires entries"| SD["Admin Module"]
    SD --> SRV[("Server")]
    SRV -->|"read at sign-in,<br/>or after RefreshConfigurationBlocking()"| SDK["SDK"]
    SDK -->|"GetMasterValuesBlocking"| APP["Your app"]
```

The SDK cannot add, change or remove an entry. It keeps a copy of each master it has read on the
machine, reads it again from the server after each sign-in, and uses the copy when offline.

---

## Next

[Documents and checklists](06-documents-and-checklists.md): the files a case carries, and its yes/no
questions.

In code: [How to read masters](../../how-to/06-read-masters.md).

[Back to the concepts](README.md)

---

<sub>Document version 1.0.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
