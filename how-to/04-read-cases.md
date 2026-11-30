<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Read the Cases in a Queue or Stage

List the cases waiting at a stage or in My Bucket, page through long lists, read what is in a
case, and download its files.

[Back to the how-to guides](README.md)

Once a case is created, it waits at a **stage** of its workflow (for example *Checker*) until
someone works on it. This guide shows how to list those cases and read them.

## Before you start

- Your app has a signed-in `client`, as in [How to sign in and manage the session](02-sign-in-and-sessions.md).
- You know the two kinds of call, blocking and callback: [How calls work](README.md#how-calls-work).
- Concepts used here: [Workflow: stages, queues and agents](../prerequisites/01-concepts/07-workflow.md)
  and [Cases](../prerequisites/01-concepts/08-cases.md). The words are in the
  [glossary](../prerequisites/01-concepts/09-glossary.md).
- Names read differently in each language (`AppData1`, `getAppData1()`, `appData1`):
  [Naming across the SDKs](../prerequisites/04-naming-across-sdks.md).

**Reading never changes anything.** Listing cases, reading a case and downloading its files never
lock a case and never write to the server. They are safe to repeat.

The comment at the end of a line shows what it prints. The values are made up; yours come from
your server.

---

## Step 1. Choose the agent to work as

A user can hold several **agents**, for example *DocumentMaker* (id 11) and
*DocumentChecker* (id 12). The stages in step 2 belong to the agent the user is working as. With no
agent chosen, the user works as the maker.

Skip this step when the user holds only one agent.

#### .NET (C#)

```csharp
// The agents this user holds.
foreach (UserAgent agent in client.GetUserAgentsBlocking())
{
    Console.WriteLine(agent.Id + ": " + agent.Name + ", working as it: " + agent.IsActive);
    // 11: DocumentMaker, working as it: True
    // 12: DocumentChecker, working as it: False
}

// Work as the checker from now on.
SessionInfo now = client.SelectAgentBlocking(12);
Console.WriteLine("Now working as: " + now.ActiveAgentName);   // Now working as: DocumentChecker
```

The callback forms are `GetUserAgents(callback)` and `SelectAgent(id, callback)`.

#### Android

```java
// The agents this user holds.
client.getUserAgents(new PowerFlowCallback<List<UserAgent>>() {
    @Override public void onSuccess(List<UserAgent> agents) {
        for (UserAgent agent : agents) {
            Log.d("App", agent.getId() + ": " + agent.getName() + ", working as it: " + agent.isActive());
            // 11: DocumentMaker, working as it: true
            // 12: DocumentChecker, working as it: false
        }
    }
    @Override public void onError(PowerFlowError error) {
        Log.e("App", error.getCode() + ": " + error.getMessage());
    }
});

// Work as the checker from now on.
client.selectAgent(12, new PowerFlowCallback<SessionInfo>() {
    @Override public void onSuccess(SessionInfo now) {
        Log.d("App", "Now working as: " + now.getActiveAgentName());   // Now working as: DocumentChecker
        // Read the stages again (step 2): they are the checker's now.
    }
    @Override public void onError(PowerFlowError error) {
        Log.e("App", error.getCode() + ": " + error.getMessage());
    }
});
```

Off the main thread, the blocking forms are `getUserAgentsBlocking()` and `selectAgentBlocking(id)`.

---

## Step 2. List the stages

`GetWorkStagesDetailed` returns the stages of the agent the user is working as, each as a
`WorkStage`. Keep them: step 3 needs two ids from each.

| `WorkStage` | Example | Used for |
|---|---|---|
| `Name` | `"Checker"` | What the user reads. Also the stage name in step 6. |
| `StageId` | `6` | Reading the stage's cases. |
| `QueueTypeId` | `2` | Reading the stage's cases. You never pick a queue yourself. |

#### .NET (C#)

The .NET examples in this guide use the SDK's Task forms (the methods ending in `Async`, from SDK
27.0.0), described in [How calls work](README.md#how-calls-work).

```csharp
IReadOnlyList<WorkStage> stages = await client.GetWorkStagesDetailedAsync();
Console.WriteLine("Stages: " + stages.Count);                 // Stages: 1

foreach (WorkStage stage in stages)
{
    Console.WriteLine(stage.Name + ", stage id " + stage.StageId + ", queue id " + stage.QueueTypeId);
    // Checker, stage id 6, queue id 2
}
```

The other forms are `client.GetWorkStagesDetailedBlocking()` and `client.GetWorkStagesDetailed(callback)`.

#### Android

```java
client.getWorkStagesDetailed(new PowerFlowCallback<List<WorkStage>>() {
    @Override public void onSuccess(List<WorkStage> result) {
        stages = result;   // keep them for step 3
        Log.d("App", "Stages: " + stages.size());                  // Stages: 1
        for (WorkStage stage : stages) {
            Log.d("App", stage.getName() + ", stage id " + stage.getStageId()
                    + ", queue id " + stage.getQueueTypeId());     // Checker, stage id 6, queue id 2
        }
    }
    @Override public void onError(PowerFlowError error) {
        Log.e("App", error.getCode() + ": " + error.getMessage());
    }
});
```

---

## Step 3. Read the cases waiting at a stage

`GetStageItems` takes the stage's **queue id** and **stage id** from step 2. It returns every case
waiting there. Each case in the list is a `WorkItem`:

| `WorkItem` | Example | What it gives you |
|---|---|---|
| `AppData1` | `"REC-2026-0042"` | The case id users see and quote. Use it to lock the case later. |
| `Id` | `987654321012` | The server's id for this piece of work. Use it to download a file (step 7) and to put a case back. |
| `CurrentStageName` | `"Checker"` | The stage it waits at. Sometimes empty: then use the name of the `WorkStage` you listed. |
| `AssignedQueueName` | `"Checker"` | The queue it waits in, or empty. |
| `Priority` | `1` | `1` is normal. |
| `UserAssignment` | `""` | The user it is assigned to, or empty. |
| `Data` | | The whole case, as text. Step 6 reads it. |

An empty list is not an error: nothing is waiting at that stage.

#### .NET (C#)

```csharp
WorkStage checker = stages[0];   // the stage the user clicked, from step 2

IReadOnlyList<WorkItem> cases = await client.GetStageItemsAsync(checker.QueueTypeId, checker.StageId);
Console.WriteLine(cases.Count + " cases at " + checker.Name);   // 3 cases at Checker

foreach (WorkItem item in cases)
{
    Console.WriteLine(item.AppData1 + " (work id " + item.Id + ") at " + item.CurrentStageName);
    // REC-2026-0042 (work id 987654321012) at Checker
}
```

The callback form is `client.GetStageItems(checker.QueueTypeId, checker.StageId, callback)`.

#### Android

```java
WorkStage checker = stages.get(0);   // the stage the user tapped, from step 2

client.getStageItems(checker.getQueueTypeId(), checker.getStageId(),
        new PowerFlowCallback<List<WorkItem>>() {
            @Override public void onSuccess(List<WorkItem> result) {
                cases = result;   // keep them for steps 6 and 7
                Log.d("App", cases.size() + " cases at " + checker.getName());     // 3 cases at Checker
                for (WorkItem item : cases) {
                    Log.d("App", item.getAppData1() + " (work id " + item.getId()
                            + ") at " + item.getCurrentStageName());       // REC-2026-0042 (work id 987654321012) at Checker
                }
            }
            @Override public void onError(PowerFlowError error) {
                Log.e("App", error.getCode() + ": " + error.getMessage());
            }
        });
```

---

## Step 4. Read a long list a page at a time

A busy stage can hold hundreds of cases. `GetStageItemsPage` reads them **50 at a time** and gives
back a `WorkItemPage`:

- the first page: `ReadOperation.START` and an empty cursor;
- the next page: `ReadOperation.DOWN` and the `Cursor` of the page before;
- stop when `HasMore` is false.

Use only these two operations. A cursor only works for the list it came from. To refresh the list,
start again with `START`.

For a stage with 120 cases, the examples print three pages: 50, 50, then 20 with no more to read.
In an app, ask for the next page when the user scrolls to the end, not all at once.

#### .NET (C#)

```csharp
WorkItemPage page = await client.GetStageItemsPageAsync(checker.QueueTypeId, checker.StageId,
                                                       ReadOperation.START, "");
Console.WriteLine(page.Items.Count + " cases, more: " + page.HasMore());       // 50 cases, more: True

while (page.HasMore())
{
    page = await client.GetStageItemsPageAsync(checker.QueueTypeId, checker.StageId,
                                               ReadOperation.DOWN, page.Cursor);
    Console.WriteLine(page.Items.Count + " cases, more: " + page.HasMore());   // 50 cases, more: True
}
```

The callback form is `client.GetStageItemsPage(queueTypeId, stageId, operation, cursor, callback)`. Any
other operation is refused: the blocking and Task forms throw `ArgumentException`, and the callback form
reports `INTERNAL`.

#### Android

```java
void readStagePage(final WorkStage stage, int operation, String cursor) {
    client.getStageItemsPage(stage.getQueueTypeId(), stage.getStageId(), operation, cursor,
            new PowerFlowCallback<WorkItemPage>() {
                @Override public void onSuccess(WorkItemPage page) {
                    Log.d("App", page.getItems().size() + " cases, more: " + page.hasMore());   // 50 cases, more: true
                    if (page.hasMore()) {
                        readStagePage(stage, ReadOperation.DOWN, page.getCursor());
                    }
                }
                @Override public void onError(PowerFlowError error) {
                    Log.e("App", error.getCode() + ": " + error.getMessage());
                }
            });
}

readStagePage(stages.get(0), ReadOperation.START, "");
```

---

## Step 5. Read My Bucket

**My Bucket** holds the cases waiting for the signed-in user, at any stage. It needs no stage ids.
Pass a category id (for example `122`, *Retail Loans*) to see only that kind of case, or none for
all of them.

For a long bucket, `GetMyBucketItemsPage(categoryId, operation, cursor, callback)` pages it exactly
as in step 4. It is in every SDK.

#### .NET (C#)

```csharp
int count = await client.GetMyBucketCountAsync(null);       // null: every category
Console.WriteLine("Waiting for me: " + count);                 // Waiting for me: 7

IReadOnlyList<WorkItem> mine = await client.GetMyBucketItemsAsync(null);
foreach (WorkItem item in mine)
{
    Console.WriteLine(item.AppData1 + " at " + item.CurrentStageName);   // REC-2026-0042 at Rework
}
```

The callback forms are `client.GetMyBucketCount(null, callback)` and `client.GetMyBucketItems(null, callback)`.

#### Android

```java
client.getMyBucketCount(null, new PowerFlowCallback<Integer>() {
    @Override public void onSuccess(Integer count) {
        Log.d("App", "Waiting for me: " + count);              // Waiting for me: 7
    }
    @Override public void onError(PowerFlowError error) {
        Log.e("App", error.getCode() + ": " + error.getMessage());
    }
});

client.getMyBucketItems(null, new PowerFlowCallback<List<WorkItem>>() {
    @Override public void onSuccess(List<WorkItem> mine) {
        for (WorkItem item : mine) {
            Log.d("App", item.getAppData1() + " at " + item.getCurrentStageName());   // REC-2026-0042 at Rework
        }
    }
    @Override public void onError(PowerFlowError error) {
        Log.e("App", error.getCode() + ": " + error.getMessage());
    }
});
```

---

## Step 6. Read what is in a case

A `WorkItem` from a list already carries the whole case in its `Data`. Reading it does not lock
the case. There are two ways to read it:

- **`CaseData`**: the case's values by field name. Quick, for a list row or a summary.
- **`CaseView`**: the whole case as the agent may see it at that stage, ready to draw: labels,
  sections, tables, checklists, documents, remarks and history. For a detail screen. What the
  stage hides is already left out.

`ParseCaseData` turns `Data` into a `CaseData`. **Close every `CaseData`** when you are done: it
holds memory inside the SDK until you do. A `CaseView` is a plain copy, so you can keep it after
the `CaseData` is closed.

`View(categoryId, stageName)` builds the view. Pass `0` as the category id to see every field under
its own name, and the name of the stage the case is at. The first time, it may load the category's
form from the server, so build it off the UI thread.

What a `CaseView` holds:

| Part | What it holds |
|---|---|
| `Stage` | The stage the view was built for, e.g. `"Checker"`. |
| `Fields` | One item per field, with its `Label` and `Value`. A section or a table is one item whose type is `SECTION` or `TABLE`: read its `Fields`, or its `Rows`. |
| `Checklists` | Each question's `Label`, and whether it `IsChecked`. |
| `Documents` | Each document's `Name`, `Group`, `FileName`, `FileExtension`, `FileSize` and `Classification`. |
| `Remarks` | The remarks added at each stage, on the case or on a document. |
| `History` | Each move: `FromStage`, `ToStage`, `User`. |

A field the case does not have reads as `""`, not an error.

#### .NET (C#)

`CaseData` is `IDisposable`: a `using` block closes it.

```csharp
WorkItem item = cases[0];   // the case the user clicked, from step 3

// Quick read.
using (CaseData caseData = client.ParseCaseData(item.Data)!)
{
    Console.WriteLine("Category: " + caseData.Kind);                       // Category: Retail Loans
    Console.WriteLine("Customer: " + caseData.GetString("CustomerName"));  // Customer: A. Sample
    Console.WriteLine("Documents: " + caseData.DocCount());                // Documents: 2
}

// The full view, built off the UI thread.
CaseView view = await Task.Run(() =>
{
    using CaseData caseData = client.ParseCaseData(item.Data)!;
    return caseData.View(0, checker.Name);
});

foreach (CaseView.Item field in view.Fields)
{
    Console.WriteLine(field.Label + ": " + field.Value);                   // Customer Name: A. Sample
}
foreach (CaseView.Checklist check in view.Checklists)
{
    Console.WriteLine(check.Label + ": " + (check.IsChecked ? "yes" : "no"));   // Original documents verified: yes
}
foreach (CaseView.Document doc in view.Documents)
{
    Console.WriteLine("Document: " + doc.Name + " (" + doc.FileName + ")");     // Document: PAN Card (pan.pdf)
}
foreach (CaseView.HistoryEntry step in view.History)
{
    Console.WriteLine(step.FromStage + " → " + step.ToStage + " by " + step.User);   // Maker → Checker by maker.user
}
```

#### Android

Close a `CaseData` with `close()`, in a `finally` block. `parseCaseData` returns `null` when the
text is not a case.

```java
WorkItem item = cases.get(0);   // the case the user tapped, from step 3

// Quick read.
CaseData caseData = client.parseCaseData(item.getData());
if (caseData != null) {
    try {
        Log.d("App", "Category: " + caseData.getKind());                     // Category: Retail Loans
        Log.d("App", "Fields: " + caseData.fieldNames());                    // Fields: [CustomerName, LoanAmount, Branch]
        Log.d("App", "Customer: " + caseData.getString("CustomerName"));     // Customer: A. Sample
        Log.d("App", "Documents: " + caseData.docCount());                   // Documents: 2
    } finally {
        caseData.close();
    }
}

// The full view, built on your own background executor.
background.execute(() -> {
    CaseData data = client.parseCaseData(item.getData());
    if (data == null) {
        return;   // not a case
    }
    try {
        view = data.view(0, checker.getName());   // keep it for step 7

        for (CaseView.Item field : view.getFields()) {
            Log.d("App", field.getLabel() + ": " + field.getValue());          // Customer Name: A. Sample
        }
        for (CaseView.Checklist check : view.getChecklists()) {
            Log.d("App", check.getLabel() + ": " + (check.isChecked() ? "yes" : "no"));   // Original documents verified: yes
        }
        for (CaseView.Document doc : view.getDocuments()) {
            Log.d("App", "Document: " + doc.getName() + " (" + doc.getFileName() + ")");  // Document: PAN Card (pan.pdf)
        }
        for (CaseView.HistoryEntry step : view.getHistory()) {
            Log.d("App", step.getFromStage() + " → " + step.getToStage() + " by " + step.getUser());   // Maker → Checker by maker.user
        }
    } catch (PowerFlowException e) {
        Log.e("App", e.getCode() + ": " + e.getMessage());
    } finally {
        data.close();
    }
});
```

Update your screen with the view on the main thread, for example with `runOnUiThread`.

---

## Step 7. Download a document's file

Each document in a case is one attached file. `DownloadWorkItemFileBlocking` fetches it. It takes:

- the case's **`Id`** from the list (step 3), not the `AppData1` the user sees;
- the document's **`FileName`** from step 6, for example `"pan.pdf"`.

It returns the whole file as bytes. It is **blocking**: run it off the UI thread. It does not lock
the case.

#### .NET (C#)

```csharp
CaseView.Document pan = view.Documents[0];   // PAN Card (pan.pdf), from step 6

string saved = await Task.Run(() =>
{
    byte[] bytes = client.DownloadWorkItemFileBlocking(item.Id, pan.FileName);
    // Path.GetFileName keeps only the name, so the file can only land in that folder.
    string target = Path.Combine(@"C:\Downloads", Path.GetFileName(pan.FileName));
    File.WriteAllBytes(target, bytes);
    return target;
});
Console.WriteLine("Saved " + pan.Name + ": " + saved);   // Saved PAN Card: C:\Downloads\pan.pdf
```

#### Android

```java
final CaseView.Document pan = view.getDocuments().get(0);   // PAN Card (pan.pdf), from step 6

background.execute(() -> {   // your own background ExecutorService
    try {
        byte[] bytes = client.downloadWorkItemFileBlocking(item.getId(), pan.getFileName());
        // Keep the file in the app's own storage. getName() keeps only the file name.
        File target = new File(context.getFilesDir(), new File(pan.getFileName()).getName());
        try (FileOutputStream out = new FileOutputStream(target)) {
            out.write(bytes);
        }
        Log.d("App", "Saved " + pan.getName() + ": " + target);    // Saved PAN Card: /data/user/0/…/files/pan.pdf
    } catch (PowerFlowException | IOException e) {
        Log.e("App", "Not saved: " + e.getMessage());
    }
});
```

---

## When a read fails

| Code | Meaning | What to do |
|---|---|---|
| `NOT_LOGGED_IN`, `SESSION_EXPIRED` | The session has ended. | Sign in again. |
| `TRANSPORT_ERROR` | No answer from the server. | Check the network and try again. Reading is safe to repeat. |
| `SERVER_ERROR` | The server refused the request. | Show the error's message: it gives the reason. |
| `SERVER_ERROR` from a download | The case has no file of that name. | Pass the `WorkItem`'s `Id` (not `AppData1`), and a `FileName` from that case. |
| `VALIDATION_FAILED` from `SelectAgent` | The user does not hold that agent. | Offer only the agents from `GetUserAgents`. |
| `INTERNAL` from a paging call (.NET) | An operation other than `START` or `DOWN`. | Page with those two only. |

More codes, and how to handle them: [How to handle errors](07-handle-errors.md).

---

## Next

Reading does not lock a case. To change one or decide on it, lock it first with
`OpenForUpdate`, using the case's `AppData1`:
[How to pick a case and move it to the next stage](05-process-a-case.md).

- [How to create a new case](03-create-a-case.md)
- [How to read masters](06-read-masters.md)

[Back to the how-to guides](README.md)

---

<sub>Document version 1.2.2 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
