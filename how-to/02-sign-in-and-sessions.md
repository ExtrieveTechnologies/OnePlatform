<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Sign In, Work as an Agent, and Sign Out

Open a session for a user, choose what the user works as, and end the session cleanly.

[Back to the how-to guides](README.md)

**Before you start**

- A client, created as in [How to set up the SDK](01-set-up-the-sdk.md).
- [Accounts and access](../prerequisites/02-access-and-accounts.md): a user login, with agents set up for it in the Admin Module.
- [Workflow: stages, queues and agents](../prerequisites/01-concepts/07-workflow.md#agents-who-works-where): what an agent is, and why the stages a user sees depend on it.
- [Naming across the SDKs](../prerequisites/04-naming-across-sdks.md): how one call is spelt in each language.

---

## 1. Sign in

Sign in once, right after creating the client. There are two ways to call it:

- **The callback call** returns at once. Later, exactly one of two handlers runs: one with the session, one
  with the error. Call it from anywhere, including the UI thread.
- **The blocking call** waits for the server and returns the session, or throws a `PowerFlowException`. Never
  run it on the UI thread: it would freeze the screen.

Both return a `SessionInfo`. Its display name is the name to show the user.

#### .NET (C#)

The callback call. Create the client on the UI thread, and the handlers run on the UI thread too:

```csharp
using Extrieve.PowerFlow.Sdk.Core.Callback;
using Extrieve.PowerFlow.Sdk.Core.Model;

client.Login("YOUR_LOGIN", "YOUR_PASSWORD", new PowerFlowCallback<SessionInfo>(
    session => Console.WriteLine("Signed in as " + session.DisplayName),   // Signed in as A. Sample
    error => Console.WriteLine("Error " + error.Code + ": " + error.Message)));   // Error AUTH_FAILED: ...
```

The blocking call, off the UI thread:

```csharp
using Extrieve.PowerFlow.Sdk.Core.Model.Errors;

try
{
    SessionInfo session = await Task.Run(() => client.LoginBlocking("YOUR_LOGIN", "YOUR_PASSWORD"));
    Console.WriteLine("Signed in as " + session.DisplayName);   // Signed in as A. Sample
}
catch (PowerFlowException e)
{
    Console.WriteLine("Error " + e.Code + ": " + e.Message);   // Error AUTH_FAILED: ...
}
```

In a console app or a service there is no UI thread to protect: call `LoginBlocking` directly.

#### Android

The callback call. The handlers run on the main thread, so you can update your views inside them:

```java
import com.extrieve.powerflow.sdk.core.callback.PowerFlowCallback;
import com.extrieve.powerflow.sdk.core.callback.PowerFlowError;
import com.extrieve.powerflow.sdk.core.model.SessionInfo;

client.login("YOUR_LOGIN", "YOUR_PASSWORD", new PowerFlowCallback<SessionInfo>() {
    @Override
    public void onSuccess(SessionInfo session) {
        Log.i("App", "Signed in as " + session.getDisplayName());   // Signed in as A. Sample
    }

    @Override
    public void onError(PowerFlowError error) {
        Log.w("App", "Error " + error.getCode() + ": " + error.getMessage());   // Error AUTH_FAILED: ...
    }
});
```

The blocking call, off the main thread (for example on your own background executor, or in a `WorkManager`
job):

```java
import com.extrieve.powerflow.sdk.core.model.errors.PowerFlowException;

try {
    SessionInfo session = client.loginBlocking("YOUR_LOGIN", "YOUR_PASSWORD");
    Log.i("App", "Signed in as " + session.getDisplayName());   // Signed in as A. Sample
} catch (PowerFlowException e) {
    Log.w("App", "Error " + e.getCode() + ": " + e.getMessage());   // Error AUTH_FAILED: ...
}
```

## 2. Accept the terms, when asked

Some servers ask the user to accept terms before working. The SDK normally accepts them as part of the
sign-in, so the session's "must accept terms" flag is `false`. When it is `true`, accept the terms before going
on, or sign out.

#### .NET (C#)

```csharp
if (session.MustAcceptTerms())
{
    client.AcceptTerms(true, null);   // null: no need to wait for the answer
}
```

#### Android

```java
if (session.mustAcceptTerms()) {
    client.acceptTerms(true, callback);   // false declines: follow it with logout
}
```

## 3. If the sign-in fails

The error's code says what went wrong. The codes are the same on every platform.

| Code                              | Means                                        | What to do                                                                        |
| --------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------- |
| `AUTH_FAILED`                   | Wrong login id or password.                  | Ask the user again.                                                               |
| `TRANSPORT_ERROR`               | No answer from the server.                   | Check the server URL, the network, and that the server is up.                     |
| `SESSION_ALREADY_ACTIVE`        | The user is signed in elsewhere.             | Sign out there, or wait for that session to time out.                             |
| `PASSWORD_CHANGE_REQUIRED`      | The password must be changed first.          | The SDK cannot change it. Send the user to the Extrieve OnePlatform web application. |
| `LICENSE_LIMIT_EXCEEDED`        | The server's user licences are all in use.   | Contact your administrator.                                                       |
| Signed in, but no agents or queues | The last step of the sign-in did not finish. | Sign out and sign in again.                                                       |

To see exactly what is sent and received, build the config with debug logging on (see [the setup guide](01-set-up-the-sdk.md#3-describe-the-connection)). Passwords are hidden, case data is not, so keep it off in release builds. All the error codes are in [How to handle errors](07-handle-errors.md).

## 4. Work as an agent

A user can hold several agents, for example *Maker* and *Checker*. The user works as one agent at a time, and the stages and cases they see follow that agent.

- **A maker does not need this step.** Submitting a new case switches to the maker agent by itself.
- **To work a stage's list as a checker or approver,** select that agent first.

Two things are easy to get wrong when you draw your own agent picker:

- **The "active" flag marks the agent selected last.** It does not say whether an agent may be chosen. Show it as
  a checkmark, and never disable the other agents because of it.
- **The maker agent's name is set up per tenant**, for example `"DocumentMaker"`. Ask the SDK for it with the
  "maker agent name" call instead of comparing with a fixed text. `"Maker"` is at most a stage name.

#### .NET (C#)

```csharp
// The agents this user holds.
foreach (UserAgent agent in client.GetUserAgentsBlocking())
{
    Console.WriteLine(agent.Id + ": " + agent.Name + ", active: " + agent.IsActive);
    // 11: DocumentMaker, active: True
    // 12: DocumentChecker, active: False
}

// Work as the checker from now on.
UserAgent checker = client.GetUserAgentsBlocking().First(a => a.Name == "DocumentChecker");
SessionInfo now = client.SelectAgentBlocking(checker.Id);
Console.WriteLine("Now working as: " + now.ActiveAgentName);   // Now working as: DocumentChecker

// The maker agent's name on this tenant.
client.GetMakerAgentName(new PowerFlowCallback<string>(
    name => Console.WriteLine("Maker agent: " + name),   // Maker agent: DocumentMaker
    error => Console.WriteLine(error.Message)));
```

`SelectAgent(agentId, callback)` is the callback form. Selecting an agent the user does not hold fails with
`VALIDATION_FAILED`, and nothing is sent.

#### Android

Off the main thread:

```java
import com.extrieve.powerflow.sdk.core.model.UserAgent;

// The agents this user holds.
for (UserAgent agent : client.getUserAgentsBlocking()) {
    Log.i("App", agent.getId() + ": " + agent.getName() + ", active: " + agent.isActive());
    // 11: DocumentMaker, active: true
    // 12: DocumentChecker, active: false
}

// Work as the checker from now on.
SessionInfo now = client.selectAgentBlocking(12);
Log.i("App", "Now working as: " + now.getActiveAgentName());   // Now working as: DocumentChecker
```

`getUserAgents(callback)` and `selectAgent(agentId, callback)` are the callback forms, with the answer on the main thread. Selecting an agent the user does not hold fails with `VALIDATION_FAILED`.

The maker agent's name on this tenant:

```java
client.getMakerAgentName(new PowerFlowCallback<String>() {
    @Override public void onSuccess(String name) { Log.i("App", "Maker agent: " + name); }   // Maker agent: DocumentMaker
    @Override public void onError(PowerFlowError error) { Log.w("App", error.getMessage()); }
});
```

The SDK's built-in screens include an agent picker. See [Use the built-in screens](09-use-the-built-in-screens.md).

## 5. Sign out

When the user is done, **close** the client. Closing signs out on the server and frees the client. It is safe
to call twice. A closed client cannot sign in again: create a new one for the next sign-in.

Always sign out. The server licenses concurrent sessions, and a session that is never closed holds a licence
until the server times it out.

#### .NET (C#)

```csharp
client.Close();   // signs out and frees the client
```

`IPowerFlowClient` is `IDisposable`, and `Dispose()` does the same, so `using IPowerFlowClient client = ...;`
signs out for you at the end. In a window app, close the client when the user signs out or the main window
closes:

```csharp
protected override void OnFormClosed(FormClosedEventArgs e)
{
    client?.Close();
    base.OnFormClosed(e);
}
```

#### Android

```java
@Override
protected void onDestroy() {
    if (isFinishing()) {
        client.close();   // signs out (waits up to 2 seconds) and frees the client
    }
    super.onDestroy();
}
```

Close it where the session ends: `Activity.onDestroy` when finishing, or `ViewModel.onCleared`. Calls made
after closing fail with `NOT_LOGGED_IN`. To sign out but keep the client, call `client.logout(callback)`.

## 6. After a crash

If your app crashes or is killed while a user is signed in, the server session stays open. The SDK can sign it
out at the next start, but only if it saved the session somewhere safe:

| Platform        | Where the session is saved                               | At the next start                                                          |
| --------------- | -------------------------------------------------------- | -------------------------------------------------------------------------- |
| .NET on Windows | Under `DataDirectory`, encrypted for the Windows user. | Signed out by itself, once per process.                                    |
| .NET on Linux   | Not saved.                                               | Not possible: the session holds its licence until the server times it out. |
| Android         | The Android Keystore.                                    | Signed out by itself, once per process.                                    |

Every platform also has a **reclaim sessions** call that runs the same sweep on demand. It never touches the
session in use, and never fails. On .NET, the sweep at start-up and this call both run only when the client is
the only one using its data folder, in its process and on the machine. Otherwise they do nothing, because the
other sessions saved there may belong to clients still in use. From SDK 27.0.0 each saved session records its
server and tenant, and the sweep signs it out only at that server; it leaves the others alone. A client also
keeps no saved session in a folder another server or tenant used first.

#### .NET (C#)

```csharp
client.ReclaimSessions(null);   // null: fire and forget
// or, from SDK 27.0.0: client.ReclaimSessionsBlocking(); or await client.ReclaimSessionsAsync();
```

#### Android

```java
client.reclaimSessions(null);   // null: fire and forget
```

Call it for extra coverage when the app is swiped away, for example from `Service.onTaskRemoved()`.

## 7. One client per user

- **Create one client per signed-in user**, when they sign in, and keep it for the whole session. Keep it in
  your main window or a session object, not in a screen that closes.
- **The server allows one session per user.** Signing the same user in from a second client fails with
  `SESSION_ALREADY_ACTIVE`, or ends the other session.
- **Give each app, and each instance that runs at the same time, its own data folder** (`DataDirectory` on
  .NET). Only one process at a time keeps sessions in a folder. A client whose folder another process is using
  runs without a saved session, so a crash leaves its session open until the server times it out. Before SDK
  1.5.0, a new client's start-up sweep signed out the sessions another process was still using.
- **Give each server and tenant its own data folder, too.** From SDK 27.0.0 the default folder is already one
  per server and tenant. A folder you set yourself is marked for the first server and tenant that keep a
  session there; a client for another works in it, but without a saved session.
- **Serving many users from one process**, such as a web application or a service? See
  [How to serve many users from one process](08-serve-many-users.md).
- **Keep credentials out of code.** Read the server URL and tenant name from settings. Never store passwords.

## Next

- [How to create a new case](03-create-a-case.md)
- [How to read the cases in a queue or stage](04-read-cases.md)
- [How to serve many users from one process](08-serve-many-users.md)
- [How to handle errors](07-handle-errors.md)

[Back to the how-to guides](README.md)

---

<sub>Document version 1.3.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
