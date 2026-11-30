<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Pick a Case and Move It to the Next Stage

Lock a case, change it if needed, and send it on with one of its stage's actions, save it as a
draft, or put it back.

[Back to the how-to guides](README.md)

A case waits at a stage until someone works on it: a checker approves it, a maker corrects it, an
approver signs it off. This guide shows how to **pick** a case (lock it, so no one else changes it
at the same time), read and change it, and **send it on** to the next stage.

**Before you start**

- [Prerequisites](../prerequisites/README.md): a server URL, a tenant and a user who holds the agent
  that works at the stage, for example *DocumentChecker*.
- [Workflow: stages, queues and agents](../prerequisites/01-concepts/07-workflow.md): actions, routes and
  the lock.
- [Cases](../prerequisites/01-concepts/08-cases.md): the case id and the work id, and what a case holds.
- [Masters](../prerequisites/01-concepts/05-masters.md#standard-remarks): the standard remarks a checker
  picks from.
- [Naming across the SDKs](../prerequisites/04-naming-across-sdks.md): how one name reads in C# and on Android.
- A signed-in `client`, as in [How to sign in](02-sign-in-and-sessions.md), and a case from a list, as
  in [How to read the cases in a queue or stage](04-read-cases.md).

Some calls here answer through a **callback** and some are **blocking** (their names end in
`Blocking`; run them off the UI thread). [How calls work](README.md#how-calls-work) explains both.
The .NET code also uses the SDK's Task forms (the methods ending in `Async`, from SDK 27.0.0), which
you `await`.

The comment at the end of a line shows what it prints. The values are made up; yours come from
your server.

---

## How it works

```text
 work as the agent  →  pick (lock)  →  read and change  →  choose an action  →  send it on (lock released)
 SelectAgent          OpenForUpdate   CaseData            GetStageActions     SubmitRework
```

Three rules hold on every platform:

- **One case at a time.** A user can hold only one locked case. Picking a second fails with
  `WORK_ITEM_LOCKED` until the first is finished.
- **Every lock ends one of three ways:** send it on (`SubmitRework`), save it and keep it at the
  same stage (`SaveDraft`), or put it back unchanged (`ReleaseCase`).
- **The actions come from the server.** An administrator sets up each stage's actions in
  the Admin Module, for example *Approve* and *Reject*. Your app never works out the next stage itself.

---

## Step 1. Work as the right agent

`OpenForUpdate` looks in the queues of the agent the user is working as. To decide as a checker,
work as the checker's agent first. A maker who corrects a case sent back needs nothing here.

#### .NET (C#)

```csharp
UserAgent checker = client.GetUserAgentsBlocking().First(a => a.Name == "DocumentChecker");
SessionInfo now = client.SelectAgentBlocking(checker.Id);
Console.WriteLine("Now working as: " + now.ActiveAgentName);   // Now working as: DocumentChecker
```

#### Android

Blocking: run it on a background thread. `selectAgent(agentId, callback)` is the callback form.

```java
UserAgent checker = null;
for (UserAgent a : client.getUserAgentsBlocking()) {
    if (a.getName().equals("DocumentChecker")) { checker = a; break; }
}
SessionInfo now = client.selectAgentBlocking(checker.getId());
Log.d(TAG, "Now working as: " + now.getActiveAgentName());   // Now working as: DocumentChecker
```

---

## Step 2. Lock the case

`OpenForUpdate` takes the **case id**, which is the list row's `AppData1` (for example
`REC-2026-0042`), and locks the case to this user. It answers with the locked `WorkItem`. Keep the
name of the stage the row came from: the actions in step 4 depend on it.

#### .NET (C#)

```csharp
string stageName = stage.Name;                                  // "Checker"
WorkItem locked = await client.OpenForUpdateAsync(row.AppData1);
Console.WriteLine("Locked case: " + locked.AppData1);           // Locked case: REC-2026-0042
Console.WriteLine("Work id: " + locked.Id);                     // Work id: 987654321012
```

#### Android

```java
String stageName = stage.getName();   // "Checker"

client.openForUpdate(row.getAppData1(), new PowerFlowCallback<WorkItem>() {
    @Override public void onSuccess(WorkItem item) {          // on the main thread
        locked = item;
        Log.d(TAG, "Locked case: " + item.getAppData1());     // Locked case: REC-2026-0042
        Log.d(TAG, "Work id: " + item.getId());               // Work id: 987654321012
    }
    @Override public void onError(PowerFlowError error) {
        Log.e(TAG, error.getCode() + ": " + error.getMessage());
    }
});
```

---

## Step 3. Open what is in the case

The locked `WorkItem` carries the whole case as text in `Data`. Parse it into a `CaseData` you can
read and change. Keep the `CaseData` open until the send in step 6 has answered, then close it.

#### .NET (C#)

```csharp
using CaseData caseData = client.ParseCaseData(locked.Data)!;   // "using" closes it at the end

Console.WriteLine("Category: " + caseData.Kind);                        // Category: Retail Loans
Console.WriteLine("Loan amount: " + caseData.GetString("LoanAmount"));  // Loan amount: 250000
```

#### Android

```java
CaseData caseData = client.parseCaseData(locked.getData());
if (caseData == null) {
    client.releaseCase(locked.getId(), null);   // not a case: put it back
    return;
}

Log.d(TAG, "Category: " + caseData.getKind());                       // Category: Retail Loans
Log.d(TAG, "Loan amount: " + caseData.getString("LoanAmount"));      // Loan amount: 250000
```

---

## Step 4. Get the stage's actions

The actions depend on the case's **category** and **stage**. The category is the one whose name is
the case's kind (`caseData.Kind`). Each action is an `AgentAction`:

| Property        | Example        | Means                                                                            |
| --------------- | -------------- | -------------------------------------------------------------------------------- |
| `Label`       | `"Approve"`  | The action's text.                                                               |
| `Outcome`     | `"Success"`  | The result it records. *Success* moves the case on, *Failure* sends it back. |
| `IsForward`   | `true`       | `true` moves the case forward, `false` sends it back.                        |
| `QueueFilter` | `"Approver"` | The stage the action sends the case to.                                          |

Show every action, in the order given. The list is never empty: a stage with no actions
set up gets *Approve* and *Reject* from the workflow's routing, or a single *Submit*.

**Fix the work-item type.** Routing follows the category's work-item type. When the locked case's
`WorkItemType` differs from the category's `WorkItemTypeId` (here `14`), copy the case with the
category's value before you send it. The examples below do this.

#### .NET (C#)

```csharp
CategoryRef category = client.GetCategoriesBlocking().First(
    c => string.Equals(c.Name, caseData.Kind, StringComparison.OrdinalIgnoreCase));   // Retail Loans, 122

if (category.WorkItemTypeId != locked.WorkItemType)
{
    locked = locked.ToBuilder().WorkItemType(category.WorkItemTypeId).Build();
}

IReadOnlyList<AgentAction> actions = client.GetStageActionsBlocking(category.Id, stageName);

foreach (AgentAction b in actions)
{
    Console.WriteLine(b.Label + " → " + b.QueueFilter + ", forward: " + b.IsForward);
}
// Approve → Approver, forward: True
// Reject → Rework, forward: False
```

#### Android

Blocking: run it on a background thread.

```java
CategoryRef category = null;
for (CategoryRef c : client.getCategoriesBlocking()) {
    if (c.getName().equalsIgnoreCase(caseData.getKind())) { category = c; break; }   // Retail Loans, 122
}

if (category.getWorkItemTypeId() != locked.getWorkItemType()) {
    locked = locked.toBuilder().workItemType(category.getWorkItemTypeId()).build();
}

List<AgentAction> actions = client.getStageActionsBlocking(category.getId(), stageName);

for (AgentAction b : actions) {
    Log.d(TAG, b.getLabel() + " → " + b.getQueueFilter() + ", forward: " + b.isForward());
}
// Approve → Approver, forward: true
// Reject → Rework, forward: false
```

The built-in checker screen draws these actions for you: see
[How to use the built-in screens](09-use-the-built-in-screens.md).

---

## Step 5. Change the case (optional)

**Change a field** with `Set`, by the field's name (not its label). When the case is sent, the
server records the change in the field's history: the old value, the new value, who and when. A
name the case does not have fails with `VALIDATION_FAILED`.

**Add a remark** at the stage from step 2, for example the reason for a change. The SDKs add
**record-level** remarks, about the whole case. Add a remark **once**: if the send fails and you
try again, it is still in the case data.

To offer the standard remarks (*Address proof missing*, *Illegible, rescan*), read the remarks
catalogue with `GetRemarksCatalogBlocking("Remarks")`, as in [How to read masters](06-read-masters.md),
and pass the remark the user picked. Document-level remarks, such as asking for a document to be
scanned again, are not a separate public call in the SDKs; the built-in screens offer them.

**Add or replace a document** with a `ReworkDocInput`, and pass a list of them in step 6:

- `ReworkDocInput.Add(file, docId, docName, group, fields)` attaches a new file as a document type,
  for example *Address Proof* in group *KYC*. `docId` and `fields` may be `null`.
- `ReworkDocInput.Replace(file, docId, instance, docName, group)` replaces the file of a document
  the case already has. Take `docId`, `instance` and the name from the case's document, for example
  `caseData.DocAt(index)`.

The file is read from disk while the case is sent, so it must stay readable until the send answers.

#### .NET (C#)

```csharp
caseData.Set("LoanAmount", "300000");
caseData.AddRecordRemark(stageName, "General", "Amount corrected");
Console.WriteLine("Loan amount now: " + caseData.GetString("LoanAmount"));   // Loan amount now: 300000

var documents = new[] { ReworkDocInput.Add(@"C:\scans\address.pdf", null, "Address Proof", "KYC", null) };
```

#### Android

```java
caseData.set("LoanAmount", "300000");
caseData.addRecordRemark(stageName, "General", "Amount corrected");
Log.d(TAG, "Loan amount now: " + caseData.getString("LoanAmount"));   // Loan amount now: 300000

// fileUri: the file the user picked, for example from the system file picker.
List<ReworkDocInput> documents = Collections.singletonList(
        ReworkDocInput.add(fileUri, null, "Address Proof", "KYC", null));
```

On Android, `ReworkDocInput` (in `com.extrieve.powerflow.sdk.core.data`) takes the file as a `Uri`.

---

## Step 6. Send it to the next stage

`SubmitRework` saves your changes, moves the case to the action's stage, and releases the lock. Pass
the action the user chose:

| Argument        | What to pass                                                                                              |
| --------------- | --------------------------------------------------------------------------------------------------------- |
| the locked case | From step 2, as step 4 may have updated it.                                                               |
| the case data   | From step 3, with your changes.                                                                           |
| target stage    | The action's `QueueFilter`, for example `"Approver"`.                                                 |
| forward         | The action's `IsForward`: `true` to move it on, `false` to send it back.                            |
| documents       | The list from step 5, or `null` for none.                                                               |
| remark          | The reason shown with the decision, or `null`. **Ask the user for one when sending a case back.** |

After a successful send, close the case data and reload the list: the case has left this stage.
Close the case data only after the send has answered, because the send reads it while it works.

#### .NET (C#)

```csharp
AgentAction approve = actions.First(b => b.IsForward);
await client.SubmitReworkAsync(locked, caseData, approve.QueueFilter, approve.IsForward, documents, "Verified");
Console.WriteLine("Sent to " + approve.QueueFilter);   // Sent to Approver

// Or send it back, with the reason the user typed:
AgentAction reject = actions.First(b => !b.IsForward);
await client.SubmitReworkAsync(locked, caseData, reject.QueueFilter, reject.IsForward, null,
                               "Address proof is missing");
```

#### Android

```java
void sendOn(final AgentAction action, String remark) {
    client.submitRework(locked, caseData, action.getQueueFilter(), action.isForward(),
            documents, remark, new PowerFlowCallback<Void>() {
        @Override public void onSuccess(Void ignored) {
            Log.d(TAG, "Sent to " + action.getQueueFilter());   // Sent to Approver
            caseData.close();
            // Reload the list: the case has left this stage.
        }
        @Override public void onError(PowerFlowError error) {
            Log.e(TAG, error.getCode() + ": " + error.getMessage());
            // Keep caseData open: the user can try again.
        }
    });
}

// The user tapped Approve:
sendOn(actions.get(0), "Verified");

// Or the user tapped Reject and typed a reason:
sendOn(actions.get(1), "Address proof is missing");
```

---

## Or: save a draft, or put it back

Not every visit ends in a decision.

**Save the changes and keep the case at the same stage** with `SaveDraft`. Nothing moves. The save
does not end the lock, so put the case back with `ReleaseCase` after it, as below.

**Put the case back unchanged** with `ReleaseCase`, for example when the user closes the screen
without deciding. It takes the case's **work id** (`Id`), not the case id. Your changes in the case
data are dropped.

#### .NET (C#)

```csharp
// Save, with a note for the stage (or leave the note out), and put back.
await client.SaveDraftAsync(locked, caseData, null, "Waiting for the customer");
await client.ReleaseCaseAsync(locked.Id);

// Or put it back unchanged.
await client.ReleaseCaseAsync(locked.Id);
Console.WriteLine("Put back: " + locked.AppData1);   // Put back: REC-2026-0042
```

#### Android

```java
// Save, with a note for the stage, and put back.
client.saveDraft(locked, caseData, null, "Waiting for the customer", new PowerFlowCallback<Void>() {
    @Override public void onSuccess(Void ignored) {
        Log.d(TAG, "Saved, still at " + stageName);   // Saved, still at Checker
        caseData.close();
        client.releaseCase(locked.getId(), null);     // free it for others
    }
    @Override public void onError(PowerFlowError error) {
        Log.e(TAG, error.getCode() + ": " + error.getMessage());
    }
});

// Or put it back unchanged.
client.releaseCase(locked.getId(), new PowerFlowCallback<Void>() {
    @Override public void onSuccess(Void ignored) {
        Log.d(TAG, "Put back: " + locked.getAppData1());   // Put back: REC-2026-0042
        caseData.close();
    }
    @Override public void onError(PowerFlowError error) {
        Log.e(TAG, error.getCode() + ": " + error.getMessage());
    }
});
```

---

## Always end the lock

A lock that is never ended keeps the case away from everyone else, and keeps this user from picking
another case. Wrap the work between the lock and the send so that **any** failure puts the case
back:

```text
lock the case
try
    read, change, choose an action, send it on     → sent = true
finally
    if not sent: put the case back (ReleaseCase)
```

- Put the case back when the user leaves the screen without deciding, too.
- If the send failed with `TRANSPORT_ERROR`, the case may already have moved. Reload the stage's
  list before trying again.
- If your app closes or crashes while signed in, the SDK signs out the session it left behind the
  next time it starts, where the platform keeps a saved session (Windows and Android). Still, put cases back yourself whenever you can.

The complete examples below follow this pattern.

---

## Complete example: a checker approves a case

Work as the checker, take the first case at the checker's first stage, approve it, and put it back
if anything fails.

#### .NET (C#)

Needs SDK 27.0.0 or later, for the Task forms (`...Async`).

```csharp
using Extrieve.PowerFlow.Sdk.Core;
using Extrieve.PowerFlow.Sdk.Core.Casedata;
using Extrieve.PowerFlow.Sdk.Core.Data;
using Extrieve.PowerFlow.Sdk.Core.Model;
using Extrieve.PowerFlow.Sdk.Core.Model.Errors;
using Extrieve.PowerFlow.Sdk.Core.Schema;

PowerFlowConfig config = PowerFlowConfig.NewBuilder()
    .ServerBaseUrl("https://host/powerflow")
    .TenantName("YOUR_TENANT")
    .Build();

using IPowerFlowClient client = PowerFlowSdk.NewClient(config);
client.LoginBlocking("YOUR_LOGIN", "YOUR_PASSWORD");

// 1. Work as the checker.
UserAgent checker = client.GetUserAgentsBlocking().First(a => a.Name == "DocumentChecker");
client.SelectAgentBlocking(checker.Id);

// 2. The first case at the checker's first stage.
WorkStage stage = (await client.GetWorkStagesDetailedAsync())[0];
IReadOnlyList<WorkItem> cases = await client.GetStageItemsAsync(stage.QueueTypeId, stage.StageId);
if (cases.Count == 0)
{
    Console.WriteLine("Nothing is waiting at " + stage.Name);
    return;
}

// 3. Lock it. From here on, every path ends the lock.
WorkItem locked = await client.OpenForUpdateAsync(cases[0].AppData1);
bool sent = false;
try
{
    using CaseData caseData = client.ParseCaseData(locked.Data)!;

    // 4. Its category, the work-item type fix-up, and the stage's forward action.
    CategoryRef category = client.GetCategoriesBlocking().First(c => c.Name == caseData.Kind);
    if (locked.WorkItemType != category.WorkItemTypeId)
    {
        locked = locked.ToBuilder().WorkItemType(category.WorkItemTypeId).Build();
    }
    AgentAction approve = client.GetStageActionsBlocking(category.Id, stage.Name).First(a => a.IsForward);

    // 5. Send it on. This also unlocks it.
    await client.SubmitReworkAsync(locked, caseData, approve.QueueFilter, approve.IsForward, null, "Verified");
    sent = true;
    Console.WriteLine(locked.AppData1 + ": " + approve.Label + " → " + approve.QueueFilter);
}
catch (PowerFlowException e)
{
    Console.WriteLine("Not sent: " + e.Code + ": " + e.Message);
}
finally
{
    if (!sent)
    {
        await client.ReleaseCaseAsync(locked.Id);   // nothing moved: put the case back
    }
}
```

```text
REC-2026-0042: Approve → Approver
```

#### Android

Inside an `Activity` with a signed-in `client`. The callbacks arrive on the main thread; the
blocking calls run on `io`, a single-thread `ExecutorService`.

```java
// Runs on io: work as the checker, then lock the first case at the checker's first stage.
void approveFirst() {
    try {
        for (UserAgent a : client.getUserAgentsBlocking()) {
            if (a.getName().equals("DocumentChecker")) { client.selectAgentBlocking(a.getId()); break; }
        }
    } catch (PowerFlowException e) {
        Log.e(TAG, "No checker agent: " + e.getCode() + ": " + e.getMessage());
        return;
    }

    client.getWorkStagesDetailed(new PowerFlowCallback<List<WorkStage>>() {
        @Override public void onSuccess(List<WorkStage> stages) {
            final WorkStage stage = stages.get(0);
            client.getStageItems(stage.getQueueTypeId(), stage.getStageId(), new PowerFlowCallback<List<WorkItem>>() {
                @Override public void onSuccess(List<WorkItem> cases) {
                    if (cases.isEmpty()) { Log.d(TAG, "Nothing is waiting at " + stage.getName()); return; }
                    client.openForUpdate(cases.get(0).getAppData1(), new PowerFlowCallback<WorkItem>() {
                        @Override public void onSuccess(final WorkItem item) {
                            io.execute(() -> decide(item, stage.getName()));
                        }
                        @Override public void onError(PowerFlowError error) {
                            Log.e(TAG, "Not locked: " + error.getCode() + ": " + error.getMessage());
                        }
                    });
                }
                @Override public void onError(PowerFlowError error) { Log.e(TAG, error.getCode() + ": " + error.getMessage()); }
            });
        }
        @Override public void onError(PowerFlowError error) { Log.e(TAG, error.getCode() + ": " + error.getMessage()); }
    });
}

// Runs on io. Every path ends the lock.
private void decide(final WorkItem item, String stageName) {
    final CaseData caseData = client.parseCaseData(item.getData());
    if (caseData == null) { client.releaseCase(item.getId(), null); return; }
    try {
        CategoryRef category = null;
        for (CategoryRef c : client.getCategoriesBlocking()) {
            if (c.getName().equalsIgnoreCase(caseData.getKind())) { category = c; break; }
        }
        WorkItem routed = (category.getWorkItemTypeId() != item.getWorkItemType())
                ? item.toBuilder().workItemType(category.getWorkItemTypeId()).build()
                : item;

        AgentAction approve = null;
        for (AgentAction a : client.getStageActionsBlocking(category.getId(), stageName)) {
            if (a.isForward()) { approve = a; break; }
        }
        final AgentAction action = approve;

        // Send it on. This also unlocks it.
        client.submitRework(routed, caseData, action.getQueueFilter(), true, null, "Verified",
                new PowerFlowCallback<Void>() {
            @Override public void onSuccess(Void ignored) {
                Log.d(TAG, item.getAppData1() + ": " + action.getLabel() + " → " + action.getQueueFilter());
                caseData.close();
            }
            @Override public void onError(PowerFlowError error) {
                Log.e(TAG, "Not sent: " + error.getCode() + ": " + error.getMessage());
                caseData.close();
                client.releaseCase(item.getId(), null);   // nothing moved: put the case back
            }
        });
    } catch (PowerFlowException e) {
        Log.e(TAG, "Not sent: " + e.getCode() + ": " + e.getMessage());
        caseData.close();
        client.releaseCase(item.getId(), null);
    }
}
```

```text
REC-2026-0042: Approve → Approver
```

---

## .NET: process cases without a user

A service can work a queue on its own, for example to run an automatic check on every case that arrives
at a stage. From SDK 27.0.0, `client.Processor(options)` returns a **case processor**: it takes the next
case from the queue (locked), hands it to your handler, and ends the lock the way the handler says. Then
it takes the next one, and waits when the queue is empty.

```csharp
using Extrieve.PowerFlow.Sdk.Core.Agents;

// A client of its own, signed in as the service's PowerFlow user.
CaseProcessor processor = client.Processor(ProcessorOptions.NewBuilder().QueueId(14).Build());

processor.OnProcess(ctx =>
{
    // ctx.Item is the locked case, ctx.CaseData its data.
    if (string.IsNullOrEmpty(ctx.CaseData.GetString("PAN")))
    {
        ctx.SkipBlocking("no PAN yet");            // put it back unchanged
        return;
    }
    ctx.CaseData.Set("PAN Checked", "Y");
    ctx.CompleteBlocking("Checker");               // save, and send it on by that action's route
});
processor.OnError((item, error) =>
    Console.WriteLine($"Case {item?.Id}: {error.Message}"));   // a handler that threw, or a failed pull

CaseProcessor.ICancellation run = processor.Start();          // works in the background

// When the service stops:
run.Cancel();
await run.Completion;
```

- A handler that returns without deciding puts the case back. One that throws sends it to the failure
  route, and `OnError` hears about it.
- The processor stops by itself when the session ends or no licence is free (`SESSION_EXPIRED`,
  `NOT_LOGGED_IN`, `LICENSE_LIMIT_EXCEEDED`): `run.Completion` then fails with that error. Sign in again
  and start a new one. Other failures are tried again, waiting longer each time.
- **Give the processor its own client.** A user holds one locked case at a time, so while the handler
  has its case, a screen on the same client cannot open another one for update.
- **The handler does not hold up the client.** Other calls on the client go ahead while it works, and
  the handler may use the client itself, with blocking, Task or callback calls.
- `processor.ProcessOneBlocking()` handles one case and returns: `true` if there was one.

---

## When something fails

| Code                                   | Where  | Meaning                                                                                        | What to do                                                                                                               |
| -------------------------------------- | ------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `WORK_ITEM_LOCKED`                   | lock   | The user still holds another case.                                                             | Finish that one first: send it on, save it or put it back.                                                               |
| `SERVER_ERROR`                       | lock   | The server would not lock it, for example someone else has it open.                            | Pick another case, or try later.                                                                                         |
| `PARSE_ERROR`                        | lock   | .NET, from SDK 27.0.0: the server's answer held no case. The case is not open to this agent, or the answer could not be read. | Reload the list and try again later. The server may hold the lock until it times out.                                     |
| `VALIDATION_FAILED`                  | change | The field name is not in the case.                                                             | Use the field's name from the form, not its label.                                                                       |
| `SERVER_ERROR`                       | send   | The server refused, or the action has no route from this stage. Nothing changed.               | Show the message. The case is still locked: try again or put it back.                                                    |
| `CONFIGURATION_CHANGED`              | send   | An administrator changed the stage's actions or routing meanwhile. Nothing changed.            | Get the actions again (step 4) and let the user choose again. Send the same case data, without adding its remarks again. |
| `INTERNAL`                           | send   | Something unexpected inside the SDK, for example the case data was closed before the send ran. A blocking or Task call throws the original exception instead (`InvalidOperationException` in .NET). | Keep the case data open until the send answers.                                                                          |
| `TRANSPORT_ERROR`                    | any    | No answer from the server.                                                                     | Check the network. Before sending again, reload the stage's list to see whether the case already moved.                  |
| `NOT_LOGGED_IN`, `SESSION_EXPIRED` | any    | The session has ended.                                                                         | Sign in again.                                                                                                           |

**Never resend automatically.** The SDK does not retry, and a send that timed out may already have
moved the case. [How to handle errors](07-handle-errors.md) has the full list of codes.

---

## Next

- [How to read the cases in a queue or stage](04-read-cases.md): list the stages and cases to pick from.
- [How to create a new case](03-create-a-case.md): the maker's side.
- [How to read masters](06-read-masters.md): the standard remarks catalogue.
- [How to handle errors](07-handle-errors.md): every error code, and what to do.
- [How to use the built-in screens](09-use-the-built-in-screens.md): the ready-made screens on
  Android.

[Back to the how-to guides](README.md)

---

<sub>Document version 1.2.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
