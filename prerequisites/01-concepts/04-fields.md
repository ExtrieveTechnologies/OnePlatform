<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Fields

What one field of a form says about itself: its name and label, where its definition comes
from, its data type, its rules, and whether it repeats.

[Back to the concepts](README.md)

Each field of a schema is a `FieldDescriptor`, in `schema.Fields`.

---

## Name, label and order

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    F["FieldDescriptor"]
    F --> N["<b>Name</b><br/>CustomerName<br/><i>the key: send values by it</i>"]
    F --> L["<b>DisplayLabel</b><br/>Customer Name<br/><i>what the user reads</i>"]
    F --> S["<b>SequenceNumber</b><br/>1<br/><i>position on the form</i>"]
```

- **`Name`** is the field's key. Every value you send is keyed by it:
  `.FieldValue("CustomerName", "A. Sample")`. Never key a value by the label.
- **`DisplayLabel`** is the caption to show. It is the configured label, or the name when the
  label is blank.
- **The order** is already applied: `schema.Fields` comes sorted. Draw the fields in the order you
  get them.

---

## The four kinds: where a field's definition comes from

Every field has a `Kind` (`DescriptorKind`). It says where the field's definition lives and, for
a dropdown, where its choices come from.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart TD
    Q{"Where is the field<br/>defined?"}
    Q -->|"on this category only"| INLINE["<b>INLINE</b><br/>A field set up on the category itself.<br/>e.g. Loan Amount"]
    Q -->|"in a shared definition,<br/>reused by many categories"| TD["<b>TYPEDESCRIPTOR</b><br/>e.g. PAN Number, with its pattern,<br/>defined once and reused"]
    Q -->|"it is a pick from a master"| M{"Does the pick show<br/>extra columns?"}
    M -->|"no"| MASTER["<b>MASTER</b><br/>A dropdown.<br/>e.g. Loan Type from 'Loan Types'"]
    M -->|"yes"| MA["<b>MASTERADDITIONAL</b><br/>A dropdown that also shows<br/>the entry's columns, read-only.<br/>e.g. Branch, with IFSC and City"]
```

| Kind | How to draw it | Extra properties |
|---|---|---|
| `INLINE` | An input for its `Type`. | |
| `TYPEDESCRIPTOR` | An input for its `Type`. | `DescriptorName`: the shared definition it uses. Where the category sets a rule too, the category's wins. |
| `MASTER` | A dropdown. | `MasterListName`: the master to read the choices from. |
| `MASTERADDITIONAL` | A dropdown, with the extra columns under it. | `MasterListName`, and `AdditionalColumns`: the columns to show. |

A field of any kind may also have fixed choices in `Options` (set up on the field itself, not in a
master). When `Options` is not empty, draw a dropdown of those choices.

Masters have their own page: [Masters](05-masters.md).

---

## The eleven data types

`Type` (`FieldType`) says what kind of value the field holds. Use it to pick the input control.

| `FieldType` | Holds | Suggested control | Example value sent |
|---|---|---|---|
| `TEXT` | One line of text | Text box | `"A. Sample"` |
| `MULTILINE` | Several lines of text | Multi-line text box | `"Line one\nLine two"` |
| `NUMBER` | A whole number | Numeric box | `"36"` |
| `DECIMAL` | A number with decimals | Numeric box | `"9.25"` |
| `AMOUNT` | A money amount | Numeric box, formatted | `"250000"` |
| `DATE` | A date | Date picker | `"15/08/2026"` |
| `TIME` | A time of day | Time picker | `"14:30"` |
| `DATETIME` | A date and a time | Date and time picker | `"15/08/2026,14:30"` |
| `BOOLEAN` | Yes or no | Tick box, or Yes/No choice | `"YES"` |
| `EMAIL` | An e-mail address | Text box | `"a.sample@example.com"` |
| `HYPERLINK` | A web address | Text box | `"https://example.com"` |

`UNKNOWN` means the server sent a type this SDK does not know. Treat it as `TEXT`.

**Every value is sent as text.** Numbers too. **Dates and times** are written in the format the
administrator set on the field (`Rules.InputFormat`), `dd/mm/yyyy` and `HH:MM` when none is set.
The SDK's `InputFormats` helper writes and reads them for you, so you never build the text
yourself. A value in another shape is refused with `DATE_FORMAT`. A **Boolean** is sent as the
label the form shows: `YES` or `NO`, or the field's own pair in `Rules.UiText` (for example `TRUE`
and `FALSE`).

---

## Rules

`Rules` (`FieldRules`) holds the checks and hints set on the field. Every rule is optional: empty
or missing means "no such rule".

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    R(("FieldRules"))
    R --> C["<b>Checks</b><br/>MinLen, MaxLen<br/>Patterns<br/>Min, Max, Ranges<br/>DigitsAfterDecimal<br/>MultipleOf<br/>MinCount, MaxCount"]
    R --> D["<b>Drawing</b><br/>Placeholder<br/>Help<br/>MaxLines<br/>DefaultValue<br/>Prompt"]
    R --> T["<b>Dates and times</b><br/>InputFormat<br/>DateType<br/>RelativeRange"]
    R --> O["<b>Own setting</b><br/>Required"]
```

**The rules are information, not something you check yourself.** The SDK checks every value
against them: `ValidateMakerCaseBlocking` lists each broken rule as a `FieldError`, and the submit
refuses a case that breaks one. Read the rules to shape an input (limit its length, show a hint),
but do not write your own checks: they would drift from the server's.

---

## Required, mandatory, read-only

Three flags look alike. Use them like this:

| Flag | Means | Use it to |
|---|---|---|
| `IsMandatory` | The current stage requires a value. The submit is refused without one. | Mark the field with a red star. |
| `IsReadOnly` | The current stage locks the field. | Draw it disabled. |
| `IsRequired` | The field's own setting, before any stage rule. | Optionally, mark it with a grey star where it is not mandatory. |

`IsMandatory` and `IsReadOnly` depend on the stage: read them from the
[staged schema](03-schema.md#the-plain-schema-and-the-staged-schema).

---

## Fields that repeat

Some fields hold more than one value. There are three shapes:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    subgraph MV["Multi-value field"]
        direction TB
        mv1["Phone Numbers"]
        mv2["98200 00001"]
        mv3["98200 00002"]
        mv1 --- mv2 --- mv3
    end
    subgraph GR["Group"]
        direction TB
        g0["Address"]
        g1["Street"]
        g2["City"]
        g3["PIN"]
        g0 --- g1
        g0 --- g2
        g0 --- g3
    end
    subgraph TB["Table"]
        direction TB
        t0["Co-applicants"]
        t1["row 1: Name | PAN | Relation"]
        t2["row 2: Name | PAN | Relation"]
        t0 --- t1
        t0 --- t2
    end
```

| Shape | How to tell | Its values |
|---|---|---|
| **Multi-value field** | `IsMultiValue` is true. | A list of values, sent as a list. `Rules.MinCount` and `Rules.MaxCount` say how many. |
| **Group** | `Children` is not empty, `IsTabular` is false. | A section of fields, each with its own `FieldDescriptor` in `Children`. |
| **Table** | `Children` is not empty, `IsTabular` is true. | Rows; the columns are the `Children`. |

`IsRepeating` is true for all three.

---

## Next

[Masters](05-masters.md): the lists behind the dropdowns.

[Back to the concepts](README.md)

---

<sub>Document version 1.0.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
