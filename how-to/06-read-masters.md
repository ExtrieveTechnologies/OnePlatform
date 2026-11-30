<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Read Masters

Read the lists behind your dropdowns, linked lists, the extra columns of a pick and the standard
remarks, and see how a change to a master reaches your app.

[Back to the how-to guides](README.md)

A **master** is a list of choices kept on the Extrieve OnePlatform server: branches, loan types,
states and cities, or the standard remarks a checker can pick. Forms fill their dropdowns from
masters. Your app reads them. It never changes them.

## Before you start

- Know what a master is and how a dropdown field points at one:
  [Masters](../prerequisites/01-concepts/05-masters.md) and [Fields](../prerequisites/01-concepts/04-fields.md).
- Have a signed-in `client`, as in [How to sign in and manage the session](02-sign-in-and-sessions.md).
- Every call on this page is **blocking**. Run it off the UI thread, as shown in
  [How calls work](README.md#how-calls-work).
- Names differ a little between languages (`MasterListName` in C#, `getMasterListName()` on
  Android). See [Naming across the SDKs](../prerequisites/04-naming-across-sdks.md).

The comment at the end of a line shows what it prints. The values are made up. Yours come from
your server.

---

## In short

| You want to | Call | Platforms |
|---|---|---|
| Read a master's entries | `GetMasterValuesBlocking("Branches")` | All |
| Know which master a dropdown uses | the field's `MasterListName` | All |
| Read the extra columns a pick shows (IFSC, city) | `GetMasterAdditionalBlocking(categoryId, fieldName, entryId)` | All |
| Read the standard remarks | `GetRemarksCatalogBlocking("Remarks")` | All |
| Save a picked entry in a case | a `MasterFieldValue` | All |
| See an administrator's change now | `RefreshConfigurationBlocking()` | All |
| **Add or change an entry** | **Not from the app.** An administrator does it in the Admin Module. | See [section 8](#8-adding-or-changing-master-entries) |

---

## 1. Read a master by name

Pass the master's **name**, as the administrator named it in the Admin Module. You get back its
entries, each a `MasterEntry`.

| Part | Example | Means |
|---|---|---|
| Id | `"101"` | The entry's id. Keep it: a case records the pick by this id. |
| Name | `"Branch A"` | The text to show. |
| Value | `"BR-A"` | The entry's code, or `""` when it has none. |
| Parent | `""` | In a linked list (state → city), the id of the parent entry. Otherwise `""`. |

The name is matched ignoring upper and lower case and spaces at either end. A name that matches
no master fails with `SERVER_ERROR`, and the message names it. A master with no entries gives an
empty list.

#### .NET (C#)

```csharp
IReadOnlyList<MasterEntry> branches = client.GetMasterValuesBlocking("Branches");
Console.WriteLine($"Entries: {branches.Count}");     // Entries: 3

foreach (MasterEntry branch in branches)
{
    Console.WriteLine($"{branch.Id} · {branch.Name} · {branch.Value}");   // 101 · Branch A · BR-A
}
```

#### Android

Run the blocking reads on a background thread, never on the main thread.

```java
List<MasterEntry> branches = client.getMasterValuesBlocking("Branches");
Log.d("App", "Entries: " + branches.size());   // Entries: 3

for (MasterEntry branch : branches) {
    Log.d("App", branch.getId() + " · " + branch.getName() + " · " + branch.getValue());   // 101 · Branch A · BR-A
}
```

---

## 2. Fill a dropdown from a field's master

You rarely type a master's name yourself. Each dropdown field on a form names its own master in
`MasterListName`. A field is a dropdown from a master when its kind is `MASTER` or
`MASTERADDITIONAL`.

1. Read the category's form.
2. For each dropdown field, read the master its `MasterListName` names.
3. Show each entry's name, and keep the whole `MasterEntry` the user picks.

#### .NET (C#)

```csharp
CategoryRef category = client.GetCategoriesBlocking()[0];     // Retail Loans
FormSchema schema = client.GetSchemaBlocking(category.Id);

foreach (FieldDescriptor field in schema.Fields)
{
    if (field.Kind == DescriptorKind.MASTER || field.Kind == DescriptorKind.MASTERADDITIONAL)
    {
        IReadOnlyList<MasterEntry> choices = client.GetMasterValuesBlocking(field.MasterListName);
        Console.WriteLine($"{field.DisplayLabel} uses {field.MasterListName}: {choices.Count} choices");
        // Branch uses Branches: 3 choices
    }
}
```

#### Android

```java
CategoryRef category = client.getCategoriesBlocking().get(0);     // Retail Loans
FormSchema schema = client.getSchemaBlocking(category.getId());

for (FieldDescriptor field : schema.getFields()) {
    if (field.getKind() == DescriptorKind.MASTER || field.getKind() == DescriptorKind.MASTERADDITIONAL) {
        List<MasterEntry> choices = client.getMasterValuesBlocking(field.getMasterListName());
        Log.d("App", field.getDisplayLabel() + " uses " + field.getMasterListName()
                + ": " + choices.size() + " choices");             // Branch uses Branches: 3 choices
    }
}
```

---

## 3. Record the pick as a MasterFieldValue

When a field is a dropdown, save the pick as a `MasterFieldValue`, not as plain text. Then the case
records **which** entry was picked, not only what it said. It takes four parts, in this order:

| Part | Pass |
|---|---|
| The value shown | the entry's name |
| The entry's id | the entry's id |
| The master it came from | the field's `MasterListName` |
| The entry's name | the entry's name |

In the snippets, `branchField` is the dropdown field and `picked` is the entry the user chose.
`builder` is the case builder from [How to create a case](03-create-a-case.md).

#### .NET (C#)

```csharp
builder.FieldValue(branchField.Name, new MasterFieldValue(
    picked.Name, picked.Id, branchField.MasterListName, picked.Name));
```

#### Android

```java
builder.fieldValue(branchField.getName(), new MasterFieldValue(
        picked.getName(), picked.getId(), branchField.getMasterListName(), picked.getName()));
```

---

## 4. Read a linked master (parent and child)

Some masters depend on another. The cities to offer depend on the state picked. Each child entry
holds its parent's id in `Parent`.

Read the child master once. Then show only the entries whose parent is the entry the user
picked. When the user picks another state, filter again. No need to read the list again.

#### .NET (C#)

```csharp
MasterEntry state = client.GetMasterValuesBlocking("States")[0];
Console.WriteLine($"State: {state.Name} ({state.Id})");          // State: Maharashtra (21)

IReadOnlyList<MasterEntry> allCities = client.GetMasterValuesBlocking("Cities");
List<MasterEntry> cities = allCities.Where(city => city.Parent == state.Id).ToList();

foreach (MasterEntry city in cities)
{
    Console.WriteLine($"City: {city.Name}");                     // City: Mumbai
}                                                                // City: Pune
```

#### Android

```java
MasterEntry state = client.getMasterValuesBlocking("States").get(0);
Log.d("App", "State: " + state.getName() + " (" + state.getId() + ")");   // State: Maharashtra (21)

List<MasterEntry> cities = new ArrayList<>();
for (MasterEntry city : client.getMasterValuesBlocking("Cities")) {
    if (city.getParent().equals(state.getId())) {
        cities.add(city);                                          // Mumbai, Pune
    }
}
```

---

## 5. Show the extra columns of a pick

Some dropdowns show extra details of the picked entry under them, read-only: a branch's IFSC code
and city, for example. Such a field has the kind `MASTERADDITIONAL`, and its `AdditionalColumns`
names the columns to show, in order.

`GetMasterAdditionalBlocking` gives the values for one pick, as column name → value. It takes the
category id, the field's name and the picked entry's id.

- Show the columns in `AdditionalColumns` order, and look each value up by the column's name.
  Do not rely on the order of the map you get back.
- These values are only for showing. You do not send them. When the case is submitted, the SDK
  reads the same entry and files its columns with the case.

#### .NET (C#)

```csharp
FieldDescriptor branchField = schema.Fields.First(f => f.Kind == DescriptorKind.MASTERADDITIONAL);
MasterEntry picked = client.GetMasterValuesBlocking(branchField.MasterListName)[0];

IReadOnlyDictionary<string, string> details =
    client.GetMasterAdditionalBlocking(category.Id, branchField.Name, picked.Id);

foreach (AdditionalColumn column in branchField.AdditionalColumns)
{
    Console.WriteLine($"{column.Label}: {details.GetValueOrDefault(column.Name, "")}");
}
// IFSC: HDFC0000123
// City: Mumbai
```

#### Android

```java
FieldDescriptor branchField = null;
for (FieldDescriptor field : schema.getFields()) {
    if (field.getKind() == DescriptorKind.MASTERADDITIONAL && branchField == null) {
        branchField = field;
    }
}
MasterEntry picked = client.getMasterValuesBlocking(branchField.getMasterListName()).get(0);

Map<String, String> details = client.getMasterAdditionalBlocking(
        category.getId(), branchField.getName(), picked.getId());

for (AdditionalColumn column : branchField.getAdditionalColumns()) {
    String value = details.containsKey(column.getName()) ? details.get(column.getName()) : "";
    Log.d("App", column.getLabel() + ": " + value);
}
// IFSC: HDFC0000123
// City: Mumbai
```

---

## 6. Read the standard remarks

The remarks a checker can pick from are a master too, normally named `"Remarks"`. The SDK groups
them into a `RemarksCatalog`: first by **level**, then by **category**.

| Level | Used for |
|---|---|
| `"Record Level"` | A remark on the whole case, for example a checker's reason for sending it back. |
| `"Document Level"` | A remark on one document, for example "Illegible, rescan". |

When the catalogue is empty, let the user type a remark instead.

#### .NET (C#)

```csharp
RemarksCatalog remarks = client.GetRemarksCatalogBlocking("Remarks");

foreach (string group in remarks.Categories(RemarksCatalog.LevelRecord))
{
    Console.WriteLine($"Category: {group}");                       // Category: Missing Information

    foreach (string remark in remarks.Remarks(RemarksCatalog.LevelRecord, group))
    {
        Console.WriteLine($"  Remark: {remark}");                  //   Remark: Address proof missing
    }
}
```

`remarks.IsEmpty` is `true` when there are none. Use `RemarksCatalog.LevelDocument` for the
document remarks.

#### Android

```java
RemarksCatalog remarks = client.getRemarksCatalogBlocking("Remarks");

for (String group : remarks.categories(RemarksCatalog.LEVEL_RECORD)) {
    Log.d("App", "Category: " + group);                             // Category: Missing Information

    for (String remark : remarks.remarks(RemarksCatalog.LEVEL_RECORD, group)) {
        Log.d("App", "  Remark: " + remark);                        //   Remark: Address proof missing
    }
}
```

`remarks.isEmpty()` is `true` when there are none. Use `RemarksCatalog.LEVEL_DOCUMENT` for the
document remarks.

---

## 7. Keep masters fresh: the offline copy and refresh

The SDK keeps a copy of each master it has read on the machine or device:

- **After every sign-in**, the first read of each master goes to the server. A new sign-in always
  sees the latest entries.
- **Offline**, the copy on the machine is used. A read with no network and no copy yet fails with
  `TRANSPORT_ERROR`.
- **During a session**, to see a change an administrator has just made, call
  `RefreshConfigurationBlocking()`. The next read of each master, form and category list then
  goes to the server. A form that changed under a user is also caught at submit time: see
  `CONFIGURATION_CHANGED` in [How to handle errors](07-handle-errors.md#the-error-codes).

#### .NET (C#)

The copy is kept under `PowerFlowConfig.DataDirectory`.

```csharp
client.RefreshConfigurationBlocking();
IReadOnlyList<MasterEntry> latest = client.GetMasterValuesBlocking("Branches");   // read from the server
Console.WriteLine($"Entries now: {latest.Count}");                                // Entries now: 4
```

`RefreshConfiguration(callback)` does the same with a callback.

#### Android

The copy is kept on the device, in the app's own storage.

```java
client.refreshConfigurationBlocking();
List<MasterEntry> latest = client.getMasterValuesBlocking("Branches");   // read from the server
Log.d("App", "Entries now: " + latest.size());                           // Entries now: 4
```

`refreshConfiguration(callback)` does the same, with the answer on the main thread.

---

## 8. Adding or changing master entries

**No Extrieve OnePlatform SDK can add, change or delete a master's entries.** Apps can only read
them. Masters are configuration, like the forms and the workflow, and an administrator looks after
them.

To add a branch, rename a loan type or retire a remark:

1. An administrator changes the master in the **Admin Module**.
2. Your app sees the change the next time the user signs in, or straight away after a refresh
   ([section 7](#7-keep-masters-fresh-the-offline-copy-and-refresh)). No new release of your app is
   needed.

If your users should be able to suggest new entries, collect them in your own screen and pass them
to your administrators, who add them in the Admin Module.

---

## When a read fails

| Code | Meaning | What to do |
|---|---|---|
| `SERVER_ERROR` | No master has that name, or the server refused. The message says which. | Check the name against the Admin Module. For remarks, accept typed text instead. |
| `TRANSPORT_ERROR` | No answer from the server, and no copy on the machine yet. | Check the network and try again. |
| `VALIDATION_FAILED` (extra columns only) | The form has no field with that name. | Pass the field's `Name` from the same category's form. |
| `NOT_LOGGED_IN`, `SESSION_EXPIRED` | The session has ended. | Sign in again. |

Every code, and how errors reach your code on each platform: [How to handle errors](07-handle-errors.md).

---

## Next

- [How to create a case](03-create-a-case.md): put the picks into a new case.
- [How to pick a case and move it on](05-process-a-case.md): add a standard remark when sending a case back.
- [How to handle errors and diagnose problems](07-handle-errors.md)

[Back to the how-to guides](README.md)

---

<sub>Document version 1.2.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
