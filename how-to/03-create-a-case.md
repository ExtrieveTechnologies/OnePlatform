<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Create a New Case

Load a category's form, fill it in from your own screen, check it, and submit it as a new case.

[Back to the how-to guides](README.md)

A **case** is one piece of work, such as a loan application. It holds the values typed into a
form and the documents attached to it. Creating a case files it at the first stage of its
workflow (the *entry stage*). From there it moves on, for example to a checker.

**Before you start**

- Know what a [category](../prerequisites/01-concepts/02-categories.md), a
  [schema](../prerequisites/01-concepts/03-schema.md), a [field](../prerequisites/01-concepts/04-fields.md)
  and a [master](../prerequisites/01-concepts/05-masters.md) are, and how
  [documents and checklists](../prerequisites/01-concepts/06-documents-and-checklists.md) work.
- Have a signed-in `client`, as in [How to sign in](02-sign-in-and-sessions.md).
- Every call on this page is **blocking**: run it off the UI thread, inside a `try` / `catch`.
  See [How calls work](README.md#how-calls-work).
- Names read differently in each language (`Fields` in C#, `getFields()` on Android). See
  [Naming across the SDKs](../prerequisites/04-naming-across-sdks.md).

Prefer not to build the form yourself? On Android, the SDK's own screens do all of this
in one call: see [How to use the built-in screens](09-use-the-built-in-screens.md).

---

## Where the form comes from

You do not design the form in your app. An administrator sets it up in the **Admin Module**, once per
category: the fields and their rules, the dropdown lists, the document types, the checklists,
and the actions. The SDK reads all of it from the server, so a change there needs no new release
of your app.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    A["1. Pick a category"] --> B["2. Load its form"]
    B --> C["3. Fill in the case"]
    C --> D{"4. Validate"}
    D -->|"errors"| C
    D -->|"none"| E["5. Choose a route,<br/>if there is a choice"]
    E --> F["6. Submit"]
    F --> G["CaseResult<br/>REC-2026-0042"]
```

The example values below (*Retail Loans*, *Branch A*, *PAN Card*) are made up. Yours come from
your server. The comment at the end of a line shows what it prints.

### Platform support at a glance

| Step | .NET | Android |
|---|---|---|
| List categories, load the form | Yes | Yes |
| Staged schema for the entry stage | Yes | Yes |
| Validate before sending | Yes | Yes |
| Choose a conditional route | Yes | Yes |
| Submit | `SubmitMakerCaseBlocking` | `submitMakerCaseBlocking` |

---

## Step 1. List the categories

A **category** is a kind of case, such as *Retail Loans*. The list holds only the categories the
signed-in user may create. Each one carries two ids, and a new case needs both: the category id
picks the form, the work-item type id picks the workflow.

Group a long list by **process group**, and put the categories with no group under "Other".

#### .NET (C#)

```csharp
IReadOnlyList<CategoryRef> categories = client.GetCategoriesBlocking();

foreach (var group in categories.GroupBy(c => string.IsNullOrEmpty(c.ProcessGroup) ? "Other" : c.ProcessGroup))
{
    Console.WriteLine(group.Key);                                           // Retail
    foreach (CategoryRef c in group)
    {
        Console.WriteLine($"  {c.Name} (id {c.Id}, type {c.WorkItemTypeId})");   //   Retail Loans (id 122, type 14)
    }
}

CategoryRef category = categories.First(c => c.Name == "Retail Loans");   // the one the user picked
```

#### Android

The Android examples log with `Log.d(TAG, ...)`, where `TAG = "PowerFlowDemo"`.

```java
List<CategoryRef> categories = client.getCategoriesBlocking();

for (CategoryRef c : categories) {
    String group = c.getProcessGroup().isEmpty() ? "Other" : c.getProcessGroup();
    Log.d(TAG, group + " › " + c.getName() + " (id " + c.getId()
            + ", type " + c.getWorkItemTypeId() + ")");                     // Retail › Retail Loans (id 122, type 14)
}

CategoryRef category = categories.get(0);   // the one the user picked: Retail Loans
```

---

## Step 2. Load the form for the entry stage

The category's form is a `FormSchema`. Load the **staged schema** for the entry stage: pass `""`
as the stage, and the SDK applies the rules of the category's first stage, whatever it is called.
Hidden parts are left out, and `IsMandatory` and `IsReadOnly` say what that stage requires and
locks. This is the one to draw.

The plain schema (`GetSchemaBlocking`) gives each field's own settings, with no stage rules.

#### .NET (C#)

```csharp
FormSchema schema = client.GetStagedSchemaBlocking(category.Id, "");

Console.WriteLine($"Stage: {schema.Stage}");                               // Stage: Maker
Console.WriteLine($"Fields: {schema.Fields.Count}");                       // Fields: 3
Console.WriteLine($"Document types: {schema.ResolvedDocTypes.Count}");     // Document types: 2
Console.WriteLine($"Checklists: {schema.Checklists.Count}");               // Checklists: 1
```

#### Android

```java
FormSchema schema = client.getStagedSchemaBlocking(category.getId(), "");

Log.d(TAG, "Stage: " + schema.getStage());                                // Stage: Maker
Log.d(TAG, "Fields: " + schema.getFields().size());                       // Fields: 3
Log.d(TAG, "Document types: " + schema.getResolvedDocTypes().size());     // Document types: 2
Log.d(TAG, "Checklists: " + schema.getChecklists().size());               // Checklists: 1
```

---

## Step 3. Draw the form from the schema

Your screen holds no layout of its own. Draw one input per field, in the order the schema gives,
then one slot per document type, then one tick box per checklist question.

| Read | Draw |
|---|---|
| `Fields` | One input per field. `Name` is the key, `DisplayLabel` the caption, `Type` picks the control, `IsMandatory` gets a star, `IsReadOnly` is disabled. |
| A field whose `Kind` is `MASTER` | A dropdown filled from the master named in `MasterListName`. |
| `ResolvedDocTypes` | One slot per document type, grouped by `Group`. `IsMandatory` gets a star. Each type may have its own `Fields`. |
| `Checklists` | One tick box per `Label`. |

The data types and their controls are in [Fields](../prerequisites/01-concepts/04-fields.md#the-eleven-data-types).

#### .NET (C#)

```csharp
foreach (FieldDescriptor field in schema.Fields)
{
    Console.WriteLine($"{field.DisplayLabel} [{field.Name}] {field.Type}, required: {field.IsMandatory}");
    // Customer Name [CustomerName] TEXT, required: True

    if (field.Kind == DescriptorKind.MASTER)
    {
        IReadOnlyList<MasterEntry> choices = client.GetMasterValuesBlocking(field.MasterListName);
        Console.WriteLine($"  {choices.Count} choices from {field.MasterListName}");   //   3 choices from Branches
    }
}

foreach (DocType docType in schema.ResolvedDocTypes)
{
    Console.WriteLine($"{docType.Group} › {docType.Name}, required: {docType.IsMandatory}");   // KYC › PAN Card, required: True
}

foreach (ChecklistItem item in schema.Checklists)
{
    Console.WriteLine($"[ ] {item.Label}");                              // [ ] Original documents verified
}
```

#### Android

The getters are spelt the Java way (`getName()`, `isMandatory()`):

```java
for (FieldDescriptor field : schema.getFields()) {
    Log.d(TAG, field.getDisplayLabel() + " [" + field.getName() + "] " + field.getType()
            + ", required: " + field.isMandatory());                     // Customer Name [CustomerName] TEXT, required: true

    if (field.getKind() == DescriptorKind.MASTER) {
        List<MasterEntry> choices = client.getMasterValuesBlocking(field.getMasterListName());
        Log.d(TAG, "  " + choices.size() + " choices from " + field.getMasterListName());   //   3 choices from Branches
    }
}

for (DocType docType : schema.getResolvedDocTypes()) {
    Log.d(TAG, docType.getGroup() + " › " + docType.getName()
            + ", required: " + docType.isMandatory());                   // KYC › PAN Card, required: true
}

for (ChecklistItem item : schema.getChecklists()) {
    Log.d(TAG, "[ ] " + item.getLabel());                                // [ ] Original documents verified
}
```

---

## Step 4. Fill in the case

A case is built on one `CaseInput` builder. Each call returns the same builder, so you can chain
the calls, or make them one at a time as the user fills the form. **Nothing is sent to the server
in this step.**

### 4a. Start the case

Give it the schema from step 2 and both ids from step 1.

#### .NET (C#)

```csharp
CaseInput.Builder builder = CaseInput.NewBuilder()
    .Schema(schema)                               // required
    .CategoryId(category.Id)                      // 122: picks the form
    .WorkItemTypeId(category.WorkItemTypeId);     // 14: picks the workflow
```

#### Android

```java
CaseInput.Builder builder = CaseInput.builder()
        .schema(schema)
        .categoryId(category.getId())                    // 122
        .workItemTypeId(category.getWorkItemTypeId());   // 14
```

### 4b. Add the field values

Key every value by the field's **`Name`** from the schema. Never by its label, and never by a
number. **Every value is text**, numbers too:

| Field type | How to send it |
|---|---|
| `TEXT`, `NUMBER`, `AMOUNT`, ... | The text: `"A. Sample"`, `"250000"`. |
| `DATE`, `TIME`, `DATETIME` | In the field's own format (`dd/mm/yyyy` and `HH:MM` when none is set). `InputFormats` writes it for you. |
| `BOOLEAN` | The label the form shows: `"YES"` or `"NO"`. |
| A multi-value field (`IsMultiValue`) | A list of texts. |

#### .NET (C#)

```csharp
builder.FieldValue("CustomerName", "A. Sample");
builder.FieldValue("LoanAmount", "250000");

// A date, in the field's own format.
FieldDescriptor dob = schema.Fields.First(f => f.Name == "DateOfBirth");
builder.FieldValue(dob.Name, InputFormats.FormatDate(InputFormats.DateFormatOf(dob), 1990, 8, 15));   // "15/08/1990"

builder.FieldValue("ExistingCustomer", "YES");                     // a Boolean field
builder.FieldValue("Languages", new[] { "English", "Hindi" });     // a multi-value field
```

#### Android

```java
builder.fieldValue("CustomerName", "A. Sample");
builder.fieldValue("LoanAmount", "250000");

// A date, in the field's own format.
FieldDescriptor dob = schema.getField("DateOfBirth");
builder.fieldValue(dob.getName(),
        InputFormats.formatDate(InputFormats.dateFormatOf(dob), 1990, 8, 15));   // "15/08/1990"

builder.fieldValue("ExistingCustomer", "YES");                         // a Boolean field
builder.fieldValue("Languages", Arrays.asList("English", "Hindi"));    // a multi-value field
```

### 4c. Fill a group or a table

A field whose `Children` is not empty is a **group** (one section) or, when `IsTabular` is true, a
**table** (rows). Send its rows by the group's `Name`, each row keyed by its child fields' names.
Here *CoApplicants* is a table with the columns *ApplicantName* and *Relation*.

#### .NET (C#)

```csharp
builder.RepeatingGroup("CoApplicants", new[]
{
    new Dictionary<string, object?> { ["ApplicantName"] = "B. Sample", ["Relation"] = "Spouse" },
}, true);   // true: a table; false: a group
```

#### Android

```java
Map<String, Object> row = new LinkedHashMap<>();
row.put("ApplicantName", "B. Sample");
row.put("Relation", "Spouse");

builder.repeatingGroup("CoApplicants", Collections.singletonList(row), true);   // true: a table; false: a group
```

### 4d. Set a dropdown

A dropdown field takes the `MasterEntry` the user picked, wrapped in a `MasterFieldValue`. That
way the case records **which** entry was picked (its id and its list), not only its text.

`MasterFieldValue` takes four values, in this order: the text shown, the entry's id, the master
list's name, and the entry's name.

#### .NET (C#)

```csharp
FieldDescriptor branchField = schema.Fields.First(f => f.Name == "Branch");
MasterEntry picked = client.GetMasterValuesBlocking(branchField.MasterListName)
    .First(e => e.Name == "Branch A");                       // Id "101"

builder.FieldValue(branchField.Name,
    new MasterFieldValue(picked.Name, picked.Id, branchField.MasterListName, picked.Name));
```

#### Android

```java
FieldDescriptor branchField = schema.getField("Branch");
MasterEntry picked = client.getMasterValuesBlocking(branchField.getMasterListName()).get(0);   // Branch A, id "101"

builder.fieldValue(branchField.getName(), new MasterFieldValue(
        picked.getName(), picked.getId(), branchField.getMasterListName(), picked.getName()));
```

### 4e. Tick the checklists

Answer a question by its label or its id. `true` ticks it. A question the stage requires must be
ticked before the case can be sent.

#### .NET (C#)

```csharp
builder.Checklist("Original documents verified", true);
```

#### Android

```java
builder.checklist("Original documents verified", true);
```

### 4f. Attach the documents

A document has two parts:

- the **file**, a `CaseFile`: the document type's name, the file name with its extension, and
  where the bytes come from. The file is streamed while the case is sent, not loaded whole into
  memory;
- the **document**, a `CaseDocumentInput`: the document type it is filed as (`Group`, `Name`,
  `RecordId`, from the schema), its files, and its own field values, if the type has any.

Each platform has its own file source:

| Platform | File source |
|---|---|
| .NET | `PathFileSource(path)`: a file on disk. |
| Android | `UriFileSource(context, uri)`: the `content://` `Uri` a file picker or the camera gave you. No storage permission is needed. |

For a small file already in memory, `CaseFile.FromBytes(docName, fileName, bytes)` works on every
platform (`fromBytes` on Android).

#### .NET (C#)

```csharp
DocType pan = schema.ResolvedDocTypes.First(d => d.Name == "PAN Card");

CaseFile file = CaseFile.FromFileSource(pan.Name, "pan.pdf", new PathFileSource(@"C:\scans\pan.pdf"));

builder.Document(CaseDocumentInput.NewBuilder()
    .Group(pan.Group)                          // KYC
    .Name(pan.Name)                            // PAN Card
    .RecordId(pan.RecordId)                    // 12
    .File(file)                                // call again to add more files
    .FieldValue("PanNumber", "ABCDE1234F")     // the document's own field
    .Build());
```

#### Android

```java
DocType pan = schema.getResolvedDocTypes().get(0);   // PAN Card

// panUri: the Uri your file picker or scanner returned. context: your Activity.
CaseFile file = CaseFile.fromFileSource(pan.getName(), "pan.pdf", new UriFileSource(context, panUri));

builder.document(CaseDocumentInput.builder()
        .group(pan.getGroup())                     // KYC
        .name(pan.getName())                       // PAN Card
        .recordId(pan.getRecordId())               // 12
        .file(file)
        .fieldValue("PanNumber", "ABCDE1234F")     // the document's own field
        .build());
```

### 4g. Build the case

Keep the builder: step 6 may need it again.

#### .NET (C#)

```csharp
CaseInput input = builder.Build();   // throws ArgumentException when there is no schema
```

#### Android

```java
CaseInput input = builder.build();   // throws IllegalArgumentException when there is no schema
```

---

## Step 5. Check it before sending

`ValidateMakerCaseBlocking` checks the case against every rule of the form and lists **all** the
problems at once, in the order of the form, so the user can fix them in one go. It sends nothing
to the server. An empty list means the case is ready.

Each `FieldError` says what is wrong (`Code`, `Message`) and where: `Field`, or `Checklist` when
`IsChecklistMissing`, or `Document` when `IsDocumentMissing`. `Detail` is the message without the
field's name, for showing under a field that already has its label.

Do not write your own checks for lengths, patterns or ranges: they would drift from the server's.

#### .NET (C#)

```csharp
IReadOnlyList<FieldError> errors = client.ValidateMakerCaseBlocking(input);

foreach (FieldError error in errors)
{
    string where = error.IsChecklistMissing ? error.Checklist
                 : error.IsDocumentMissing ? error.Document
                 : error.Field;
    Console.WriteLine($"{error.Code} at {where}: {error.Message}");   // REQUIRED at CustomerName: CustomerName is required
}
```

#### Android

```java
List<FieldError> errors = client.validateMakerCaseBlocking(input);

for (FieldError error : errors) {
    String where = error.isChecklistMissing() ? error.getChecklist()
                 : error.isDocumentMissing() ? error.getDocument()
                 : error.getField();
    Log.d(TAG, error.getCode() + " at " + where + ": " + error.getMessage());   // REQUIRED at CustomerName: CustomerName is required
}
```

---

## Step 6. Choose the next stage, if there is a choice

Most cases have one route. Some workflows offer another when the values match a rule, for
example "Loan Amount over 500000 may go to Senior Approval". `GetMakerRoutesBlocking` returns a
`MakerRoutes`: the `Default` route, and the `Conditional` ones whose rules match. When
`HasChoice()` is true, ask the user, with the default first, then build the case again with the
stage they chose. Skip this step and the case takes the default route.

The routing itself is the server's job. Your app only passes the user's choice. See
[Workflow](../prerequisites/01-concepts/07-workflow.md#conditional-routes).

#### .NET (C#)

```csharp
MakerRoutes routes = client.GetMakerRoutesBlocking(input);
Console.WriteLine($"Default: {routes.Default.NextStage}");            // Default: Checker

if (routes.HasChoice())
{
    foreach (RouteOption other in routes.Conditional)
    {
        Console.WriteLine($"Or: {other.NextStage} ({other.Conditions})");   // Or: Senior Approval (LoanAmount > 500000)
    }
    RouteOption chosen = routes.Conditional[0];                       // the user's choice
    input = builder.Route(chosen.NextStage).Build();
}
```

#### Android

```java
MakerRoutes routes = client.getMakerRoutesBlocking(input);
Log.d(TAG, "Default: " + routes.getDefault().getNextStage());               // Default: Checker

if (routes.hasChoice()) {
    for (RouteOption other : routes.getConditional()) {
        Log.d(TAG, "Or: " + other.getNextStage() + " (" + other.getConditions() + ")");   // Or: Senior Approval (LoanAmount > 500000)
    }
    RouteOption chosen = routes.getConditional().get(0);                    // the user's choice
    input = builder.route(chosen.getNextStage()).build();
}
```

---

## Step 7. Submit

One call uploads the documents, applies the entry stage's rules, creates the case and sends it to
its next stage. It returns a `CaseResult`:

| Property | Example | Means |
|---|---|---|
| `CaseId` | `"REC-2026-0042"` | The case id. Show it to the user. Always set. |
| `WorkId` | `9001` | The server's own number. |
| `QueueName` | `"Loan Processing"` | The queue the case was filed in. |
| `Status` | `"SUCCESS"` | The outcome. |

Submitting also switches the session to the maker agent if another agent was selected.

**If the server's answer cannot be read**, the case may still have been created. On .NET (from SDK
27.0.0) the call throws `PARSE_ERROR` instead of returning a result. On Android the result comes back with
`WorkId` `0` and an empty `Status`. Either way, look for the case by its case id before you send it again,
or it may be filed twice.

#### .NET (C#)

```csharp
CaseResult result = client.SubmitMakerCaseBlocking(input);
Console.WriteLine($"Created case {result.CaseId} in {result.QueueName}");   // Created case REC-2026-0042 in Loan Processing
```

#### Android

```java
CaseResult result = client.submitMakerCaseBlocking(input);
Log.d(TAG, "Created case " + result.getCaseId()
        + " in " + result.getQueueName());                     // Created case REC-2026-0042 in Loan Processing
```

---

## Putting it together

All the steps in one background task, with the default route. `panPath` (.NET) or `panUri`
(Android) is the file the user chose.

#### .NET (C#)

```csharp
async Task<string> CreateCaseAsync(IPowerFlowClient client, string panPath)
{
    try
    {
        return await Task.Run(() =>
        {
            CategoryRef category = client.GetCategoriesBlocking().First(c => c.Name == "Retail Loans");
            FormSchema schema = client.GetStagedSchemaBlocking(category.Id, "");
            DocType pan = schema.ResolvedDocTypes.First(d => d.Name == "PAN Card");
            MasterEntry branch = client.GetMasterValuesBlocking("Branches")[0];

            CaseInput input = CaseInput.NewBuilder()
                .Schema(schema)
                .CategoryId(category.Id)
                .WorkItemTypeId(category.WorkItemTypeId)
                .FieldValue("CustomerName", "A. Sample")
                .FieldValue("LoanAmount", "250000")
                .FieldValue("Branch", new MasterFieldValue(branch.Name, branch.Id, "Branches", branch.Name))
                .Checklist("Original documents verified", true)
                .Document(CaseDocumentInput.NewBuilder()
                    .Group(pan.Group).Name(pan.Name).RecordId(pan.RecordId)
                    .File(CaseFile.FromFileSource(pan.Name, "pan.pdf", new PathFileSource(panPath)))
                    .FieldValue("PanNumber", "ABCDE1234F")
                    .Build())
                .Build();

            IReadOnlyList<FieldError> errors = client.ValidateMakerCaseBlocking(input);
            if (errors.Count > 0)
            {
                return "Please fix: " + errors[0].Message;
            }

            return "Created case " + client.SubmitMakerCaseBlocking(input).CaseId;   // Created case REC-2026-0042
        });
    }
    catch (PowerFlowException e)
    {
        return $"Failed: {e.Code}: {e.Message}";
    }
}
```

#### Android

```java
// Run on a background executor; post the result back to the main thread with runOnUiThread.
String createCase(PowerFlowClient client, Context context, Uri panUri) {
    try {
        CategoryRef category = client.getCategoriesBlocking().get(0);           // Retail Loans
        FormSchema schema = client.getStagedSchemaBlocking(category.getId(), "");
        DocType pan = schema.getResolvedDocTypes().get(0);                       // PAN Card
        MasterEntry branch = client.getMasterValuesBlocking("Branches").get(0);

        CaseInput input = CaseInput.builder()
                .schema(schema)
                .categoryId(category.getId())
                .workItemTypeId(category.getWorkItemTypeId())
                .fieldValue("CustomerName", "A. Sample")
                .fieldValue("LoanAmount", "250000")
                .fieldValue("Branch", new MasterFieldValue(
                        branch.getName(), branch.getId(), "Branches", branch.getName()))
                .checklist("Original documents verified", true)
                .document(CaseDocumentInput.builder()
                        .group(pan.getGroup()).name(pan.getName()).recordId(pan.getRecordId())
                        .file(CaseFile.fromFileSource(pan.getName(), "pan.pdf",
                                new UriFileSource(context, panUri)))
                        .fieldValue("PanNumber", "ABCDE1234F")
                        .build())
                .build();

        List<FieldError> errors = client.validateMakerCaseBlocking(input);
        if (!errors.isEmpty()) {
            return "Please fix: " + errors.get(0).getMessage();
        }

        return "Created case " + client.submitMakerCaseBlocking(input).getCaseId();   // Created case REC-2026-0042
    } catch (PowerFlowException e) {
        return "Failed: " + e.getCode() + ": " + e.getMessage();
    }
}
```

---

## When a submit fails

| Code | Meaning | What to do |
|---|---|---|
| `VALIDATION_FAILED` | The case broke a rule. Nothing was sent. | Run step 5 and show the errors. |
| `CONFIGURATION_CHANGED` | An administrator changed the form or its routing while the user was filling it in. Nothing was written. | Load the schema again (step 2), keep what the user typed, show the new form and let them submit again. |
| `SERVER_ERROR` | The server refused the case. | Show the message: it carries the server's reason. |
| `TRANSPORT_ERROR` | No answer from the server. | Do not resend blindly. See below. |
| `SESSION_EXPIRED`, `NOT_LOGGED_IN` | The session has ended. | Sign in again. |

**Never resend a submit automatically.** The SDK does not retry, and a submit that timed out may
still have created the case on the server. Check first, for example in the user's My Bucket,
before submitting again.

#### .NET (C#)

```csharp
try
{
    CaseResult result = client.SubmitMakerCaseBlocking(input);
}
catch (PowerFlowException e) when (e.Code == ErrorCode.CONFIGURATION_CHANGED)
{
    schema = client.GetStagedSchemaBlocking(category.Id, "");   // the new form
    // Rebuild the CaseInput from what the user typed, show the form, and let them submit again.
}
```

#### Android

```java
try {
    CaseResult result = client.submitMakerCaseBlocking(input);
} catch (PowerFlowException e) {
    if (e.getCode() == ErrorCode.CONFIGURATION_CHANGED) {
        schema = client.getStagedSchemaBlocking(category.getId(), "");   // the new form
        // Rebuild the CaseInput from what the user typed, show the form, and let them submit again.
    } else {
        Log.w(TAG, e.getCode() + ": " + e.getMessage());
    }
}
```

---

## Next

- [How to read the cases in a queue or stage](04-read-cases.md): find the case you just created.
- [How to pick a case and move it to the next stage](05-process-a-case.md): what the checker does next.
- [How to read masters](06-read-masters.md): dropdowns, linked lists and standard remarks.
- [Cases](../prerequisites/01-concepts/08-cases.md): what a case holds, and its life.

[Back to the how-to guides](README.md)

---

<sub>Document version 1.2.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
