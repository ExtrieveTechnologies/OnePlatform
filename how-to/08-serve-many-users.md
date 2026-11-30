<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Serve Many Users from One Process

Keep one signed-in session per user when a web application or a service works for many users at once.

[Back to the how-to guides](README.md)

**Before you start**

- [How to sign in, work as an agent, and sign out](02-sign-in-and-sessions.md): what one client is, and why it must be closed.
- [Environment](../prerequisites/03-environment.md): the .NET SDK runs on Windows x64 and Linux x64 servers.
- [Accounts and access](../prerequisites/02-access-and-accounts.md): every user of your service needs their own Extrieve OnePlatform login.

---

## 1. Why one client per user

One client is one session for one user, and the server allows **one session per user**. So a process that
serves many users at once needs one client per user, and must never sign the same user in twice.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    U1["Request from A. Sample"] --> C1["Client for A. Sample"]
    U2["Request from B. Sample"] --> C2["Client for B. Sample"]
    U3["Another request from A. Sample"] --> C1
    C1 --> SRV[("Extrieve OnePlatform server")]
    C2 --> SRV
```

Which platform needs what:

| Platform | Typical host | What to use |
|---|---|---|
| .NET | ASP.NET Core web application, Windows service, worker | `PowerFlowClientPool` ([step 2](#2-net-use-powerflowclientpool)). |
| Android | A phone app | Nothing: one person signs in on the device, so the app keeps one client. See [Sign in](02-sign-in-and-sessions.md). |

## 2. .NET: use PowerFlowClientPool

The pool keeps one signed-in client per user for you:

- The first time a user asks, it signs them in. Later requests with the same tenant name, login id and password
  share that client. Several first requests at once sign in only once.
- A client nobody holds for 30 minutes is signed out.
- A different password never reaches a signed-in client, and never ends its session. While a user is signed in
  through the pool, a request with another password fails with `SESSION_ALREADY_ACTIVE` and nothing is sent to
  the server. After a real password change, the new password works once the old session has ended: signed out
  for idleness, retired with `Invalidate()`, or closed with the pool.
- One user's sign-ins run one at a time, so two first requests with different passwords cannot race.
- The pool keeps no passwords, only a keyed hash.
- Each user gets their own data folder under `DataRoot`, named from a hash of the server, the tenant name and
  the login id, so users, and pools for different servers, never share a session store or cache. The server is
  part of the name from SDK 27.0.0, so each user's folder changes once on that upgrade: their offline copy is
  read again, and a session a crash left in the old folder is not signed out by the SDK (the server's own
  timeout ends it).

The password rule and the one-at-a-time sign-ins apply from SDK 1.5.0. Before 1.5.0, a request with any other
password signed the user's live session out, so use 1.5.0 or later for any service that hosts many users.

### Create the pool once

```csharp
using Extrieve.PowerFlow.Sdk.Core.Data;

// Once, when the app starts.
PowerFlowClientPool pool = PowerFlowClientPool.NewBuilder()
    .ServerBaseUrl("https://host/powerflow")
    .DataRoot(@"D:\AppData\PowerFlowPool")   // each user gets their own folder under it
    .Build();
```

| Builder method | Default | What it sets |
|---|---|---|
| `ServerBaseUrl(url)` | none (**required**) | The server every client signs in to. |
| `DataRoot(folder)` | `%LOCALAPPDATA%\Extrieve\PowerFlowSdk\pool` | Where each user's data folder goes. |
| `IdleTimeout(timeSpan)` | 30 minutes | How long an unheld client stays signed in. `Timeout.InfiniteTimeSpan` turns idle sign-out off. |
| `ConnectTimeoutMs(ms)`, `ReadTimeoutMs(ms)` | SDK defaults | Timeouts for every client. |
| `DebugLogging(enabled)`, `DebugLogBodies(enabled)`, `Logger(logger)` | off, off, none | As on `PowerFlowConfig`, for every client. |
| `ClientFactory(func)` | `PowerFlowSdk.NewClient` | Makes each client, for your own transport. |
| `TimeProvider(time)` | the system clock | The clock idle sign-out reads. |

### Use it per request

Acquire a client as the user who made the request, use it, and dispose what you acquired:

```csharp
using Extrieve.PowerFlow.Sdk.Core.Model;
using Extrieve.PowerFlow.Sdk.Core.Model.Errors;

using (PooledClient held = pool.AcquireBlocking("YOUR_TENANT", loginId, password))
{
    try
    {
        IReadOnlyList<CategoryRef> categories = held.Client.GetCategoriesBlocking();
        Console.WriteLine(categories.Count + " categories");   // 2 categories
    }
    catch (PowerFlowException e) when (e.Code is ErrorCode.SESSION_EXPIRED or ErrorCode.NOT_LOGGED_IN)
    {
        held.Invalidate();   // the next request signs in again
        throw;
    }
}
```

| Member | What it does |
|---|---|
| `AcquireBlocking(tenantName, loginId, password)` | Returns a `PooledClient`, signing in first if needed. Blocks while signing in. Throws `PowerFlowException` when the sign-in fails (`AUTH_FAILED`, `SESSION_ALREADY_ACTIVE`, ...), when the user is already signed in here with another password (`SESSION_ALREADY_ACTIVE`, refused before anything is sent), or when the pool is disposed (`NOT_LOGGED_IN`), and `ArgumentException` for an empty argument. A failed sign-in is not remembered. |
| `Acquire(tenantName, loginId, password, cb)` | The same, reporting once to `cb`, on the `SynchronizationContext` the pool was built on. Whoever receives the `PooledClient` disposes it. |
| `SignOutIdle()` | Signs out every client unheld for `IdleTimeout`, and returns how many. The pool also does this every minute. |
| `Count` | How many users are signed in or signing in. |
| `Dispose()` | Signs everyone out (waits up to 15 seconds). Later acquires fail with `NOT_LOGGED_IN`. |

A `PooledClient` has `Client` (the `IPowerFlowClient`), `Session` (the `SessionInfo` of the sign-in),
`TenantName`, `LoginId`, `Invalidate()` and `Dispose()`. Hold it for one unit of work, then dispose it. Several
holds on one user's client can exist at once; the client runs their calls in order. A client is never signed
out while someone holds it.

### Example: an ASP.NET Core web application

```csharp
using Extrieve.PowerFlow.Sdk.Core.Data;
using Extrieve.PowerFlow.Sdk.Core.Model;
using Extrieve.PowerFlow.Sdk.Core.Model.Errors;

var builder = WebApplication.CreateBuilder(args);

// One pool for the whole app. The container disposes it when the app stops, which signs everyone out.
builder.Services.AddSingleton(PowerFlowClientPool.NewBuilder()
    .ServerBaseUrl("https://host/powerflow")
    .Build());

var app = builder.Build();

// Returns the caller's categories. Take the credentials from your own sign-in, never from the URL.
app.MapPost("/categories", (SignIn user, PowerFlowClientPool pool) =>
{
    using PooledClient held = pool.AcquireBlocking(user.TenantName, user.LoginId, user.Password);
    try
    {
        IReadOnlyList<CategoryRef> categories = held.Client.GetCategoriesBlocking();
        return Results.Ok(categories.Select(c => c.Name));   // ["Retail Loans", "KYC"]
    }
    catch (PowerFlowException e)
    {
        if (e.Code == ErrorCode.SESSION_EXPIRED || e.Code == ErrorCode.NOT_LOGGED_IN)
        {
            held.Invalidate();   // the next request signs in again
        }
        return Results.Problem(e.Message);
    }
});

app.Run();

record SignIn(string TenantName, string LoginId, string Password);
```

### Rules for pooled clients

- **Do not call `Close`, `Logout` or `Login` on a pooled client.** The pool owns its life. When a call fails with
  `SESSION_EXPIRED` or `NOT_LOGGED_IN`, call `held.Invalidate()` instead.
- **Use one pool per data root.** Two pools, or two processes, on one data root that sign the same user in end
  each other's session.
- **Dispose the pool when the app stops.** That signs every user out and frees their licences.
- **A single-user app needs none of this.** A client from `PowerFlowSdk.NewClient` works as before.

## 3. Android: nothing to do

A phone has one person signed in, so a mobile app keeps a single client for the whole session, as in
[How to sign in, work as an agent, and sign out](02-sign-in-and-sessions.md). The Android SDK has no pool,
and does not need one.

The Extrieve OnePlatform SDK for Java, for back-end services on the JVM, is coming soon.

## Next

- [How to handle errors](07-handle-errors.md)
- [How to read the cases in a queue or stage](04-read-cases.md)

[Back to the how-to guides](README.md)

---

<sub>Document version 1.1.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
