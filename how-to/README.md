<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How-To Guides

Short, step-by-step guides for building on Extrieve OnePlatform. Each guide does one job, shows the
code for each available SDK (.NET and Android), and shows what each call returns.

The SDKs for **Java** and **iOS** are coming soon. These guides will cover them when they are
released.

[Back to the documentation home](../README.md)

New to the platform? Start with [Before you start](../prerequisites/README.md). It explains
categories, forms, masters, stages and agents in diagrams, and lists what you need from your
administrator.

---

## Contents

Read them in this order the first time. Each one builds on the one before.

| # | Guide | What you will learn | Platforms |
|---|---|---|---|
| 1 | [How to set up the SDK](01-set-up-the-sdk.md) | Add the SDK to your project, describe the server, and create a client. | All |
| 2 | [How to sign in, work as an agent, and sign out](02-sign-in-and-sessions.md) | Sign in, accept terms, choose the agent to work as, and end the session. | All |
| 3 | [How to create a new case](03-create-a-case.md) | Load a category's form, fill in fields, dropdowns and checklists, attach documents, check the case and submit it. | All |
| 4 | [How to read the cases in a queue or stage](04-read-cases.md) | List an agent's stages, read My Bucket and a stage's cases, page through long lists, read a case and download its files. | All |
| 5 | [How to pick a case and move it to the next stage](05-process-a-case.md) | Lock a case, change it, add remarks and documents, choose one of the stage's actions, save a draft or put it back. On .NET, let a service process a queue's cases without a user. | All |
| 6 | [How to read masters](06-read-masters.md) | Fill dropdowns, linked lists, extra columns and standard remarks. How masters are added or changed. | All |
| 7 | [How to handle errors and diagnose problems](07-handle-errors.md) | Every error code and what to do, start-up failures, debug logging, what to send to support. | All |
| 8 | [How to serve many users from one process](08-serve-many-users.md) | One session per user in a web application or service. | .NET |
| 9 | [How to use the built-in screens](09-use-the-built-in-screens.md) | Launch the ready-made sign-in, home, maker and checker screens, and set up scanning and the AI Maker. | Android |

---

## Two ways to build

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    Q{"Do you want to<br/>draw your own screens?"}
    Q -->|"yes"| H["<b>Headless</b><br/>Your app draws everything.<br/>The SDK reads and sends data.<br/>.NET · Android"]
    Q -->|"no, mobile"| B["<b>Built-in screens</b><br/>One call shows the SDK's own<br/>sign-in, home, forms and lists.<br/>Android"]
```

Guides 1 to 8 are about the headless way. Guide 9 is about the built-in screens. You can mix
them in one mobile app.

---

## How calls work

The SDKs offer two styles of call, and .NET a third. The guides use all of them.

| Style | How you spot it | Where to call it |
|---|---|---|
| **Blocking** | Its name ends in `Blocking`. It waits for the server and returns the answer, or throws. | Off the UI thread. In a console app or a service, anywhere. |
| **Callback** | Its last argument is a callback with two parts: one for the answer, one for the error. It returns at once, and exactly one part runs later. | Anywhere, including the UI thread. |
| **Task** (.NET only) | Its name ends in `Async`. It returns a `Task` you `await`; a failure throws at the `await`. | Anywhere, including the UI thread. |

#### .NET (C#)

A blocking call throws `PowerFlowException`. In a window app, run it with `await Task.Run(...)` so
the window does not freeze:

```csharp
try
{
    IReadOnlyList<CategoryRef> categories = await Task.Run(() => client.GetCategoriesBlocking());
    // After the await you are back on the UI thread: update your controls here.
}
catch (PowerFlowException e)
{
    Console.WriteLine("Error " + e.Code + ": " + e.Message);   // Error TRANSPORT_ERROR: ...
}
```

A callback call takes a `PowerFlowCallback<T>`. In a WinForms or WPF app it answers on the UI
thread when the client was created there; otherwise on a thread-pool thread:

```csharp
client.GetMyBucketCount(null, new PowerFlowCallback<int>(
    count => Console.WriteLine("Waiting for me: " + count),             // Waiting for me: 7
    error => Console.WriteLine("Error " + error.Code + ": " + error.Message)));
```

A Task call (from SDK 27.0.0) is the third form. Every operation has one: the blocking call's name with
`Async` in place of `Blocking`, taking the same arguments. It runs on the client's own worker thread,
in order with the callback calls, and a failure throws the blocking call's `PowerFlowException` at the
`await`:

```csharp
try
{
    int count = await client.GetMyBucketCountAsync(null);              // null: every category
    Console.WriteLine("Waiting for me: " + count);                     // Waiting for me: 7
}
catch (PowerFlowException e)
{
    Console.WriteLine("Error " + e.Code + ": " + e.Message);
}
```

Every operation also has a blocking form from SDK 27.0.0, for example `GetMyBucketCountBlocking(null)`.
A call cannot be stopped once it is sent; `task.WaitAsync(token)` stops waiting for it.

> **Copied the `PlatformAsync` helper?** Earlier versions of these guides had you copy it into your
> project. Delete it when you move to SDK 27.0.0: the SDK's own `...Async` methods replace it, and two
> of the helper's methods (`OpenForUpdateAsync` and `GetWorkStagesAsync`) clash with them at compile time.
> The SDK's `GetWorkStagesAsync()` returns stage names; the helper's version is now
> `GetWorkStagesDetailedAsync()`. The others take the SDK's arguments: `GetStageItemsAsync(queueTypeId,
> stageId)`, `ReleaseCaseAsync(locked.Id)`, `SubmitReworkAsync(locked, caseData, action.QueueFilter,
> action.IsForward, documents, remark)`, and `null` for the category in `GetMyBucketCountAsync` and
> `GetMyBucketItemsAsync`.

#### Android

A blocking call throws the unchecked `PowerFlowException`. Never call it on the main thread: run
it on your own background executor, and post the result back with `runOnUiThread`:

```java
private final ExecutorService background = Executors.newSingleThreadExecutor();

background.execute(() -> {
    try {
        List<CategoryRef> categories = client.getCategoriesBlocking();
        runOnUiThread(() -> { /* update the screen */ });
    } catch (PowerFlowException e) {
        Log.e(TAG, e.getCode() + ": " + e.getMessage());   // TRANSPORT_ERROR: ...
    }
});
```

A callback call takes a `PowerFlowCallback<T>`, with an `onSuccess` and an `onError` method. Its
network work runs on one background thread, and exactly one of the two methods runs on the
**main thread**, so you can update views directly:

```java
client.getMyBucketCount(null, new PowerFlowCallback<Integer>() {
    @Override public void onSuccess(Integer count) {
        bucketLabel.setText(count + " waiting");                 // 7 waiting
    }
    @Override public void onError(PowerFlowError error) {
        statusLabel.setText(error.getCode() + ": " + error.getMessage());
    }
});
```


---

## What every guide assumes

- **A signed-in client.** The code calls methods on `client`: the client you create in
  [How to set up the SDK](01-set-up-the-sdk.md) and sign in with in
  [How to sign in](02-sign-in-and-sessions.md). Create one per user and keep it for the session.
- **Example output.** The comment at the end of a line shows what it prints. The values are made
  up to show the shape of each answer; yours come from your server.
- **Synthetic data.** Run the examples against a test tenant. Creating and sending cases changes
  data on the server.

---

## More detail

Each SDK also has its own full reference, delivered with the SDK:

| SDK | Reference |
|---|---|
| .NET | The headless-mode reference (every class and method), and IntelliSense from the NuGet package. |
| Android | The headless-mode reference (every class and method) and the UI-mode reference (every built-in screen), delivered with the SDK. |

[Back to the documentation home](../README.md)

---

<sub>Document version 1.2.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
