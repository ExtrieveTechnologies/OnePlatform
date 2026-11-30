<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Handle Errors and Diagnose Problems

How a failure reaches your code on each platform, what every error code means and what to do
about it, and how to collect what support needs.

[Back to the how-to guides](README.md)

## Before you start

- Know the two kinds of call, blocking and callback: [How calls work](README.md#how-calls-work).
- Check the machine or device meets the requirements: [Environment](../prerequisites/03-environment.md).
- The terms used here (session, lock, stage, master) are in the [Glossary](../prerequisites/01-concepts/09-glossary.md).
- Names differ a little between languages (`e.Code` in C#, `e.getCode()` on Android). See
  [Naming across the SDKs](../prerequisites/04-naming-across-sdks.md).

---

## 1. Catch errors the way your platform reports them

Every SDK reports a failure with the same two things:

- a **code**, one of the [error codes](#the-error-codes) below, to branch on;
- a **message** in words, to show or log. A refusal from the server ends with the server's own
  reason. A message never holds a password.

How they reach you depends on the kind of call:

| Kind of call | How a failure arrives |
|---|---|
| **Blocking** (name ends in `Blocking`) | It throws a `PowerFlowException`. Its code is a typed `ErrorCode`. |
| **Task** (.NET, name ends in `Async`) | The `await` throws the same `PowerFlowException` the blocking call would. |
| **Callback** (last argument is a callback) | The error handler runs with a `PowerFlowError`. Its code is the code's name as text, for example `"SESSION_EXPIRED"`. |

Exactly one of a callback's two handlers runs: the answer or the error, never both.

#### .NET (C#)

```csharp
using Extrieve.PowerFlow.Sdk.Core.Model.Errors;   // PowerFlowException, ErrorCode

try
{
    CaseResult result = client.SubmitMakerCaseBlocking(input);
}
catch (PowerFlowException e)
{
    Console.WriteLine($"Error {e.Code}: {e.Message}");   // Error CONFIGURATION_CHANGED: ...
    int status = e.Error.HttpStatus;                    // the HTTP status, 0 when there was no answer
}

// A Task call: the same exception, at the await.
try
{
    int count = await client.GetMyBucketCountAsync(null);
}
catch (PowerFlowException e)
{
    Console.WriteLine($"Error {e.Code}: {e.Message}");
}

// A callback call: the error handler gets a PowerFlowError.
client.GetMyBucketCount(null, new PowerFlowCallback<int>(
    count => Console.WriteLine($"Waiting for me: {count}"),
    error => Console.WriteLine($"Error {error.Code}: {error.Message}")));   // error.Code is a string
```

> Catch `Extrieve.PowerFlow.Sdk.Core.Model.Errors.PowerFlowException`. The engine package has a
> type with the same short name, and the SDK never throws that one.

#### Android

A callback call answers on the main thread. A blocking call throws `PowerFlowException`; run it
on a background thread.

```java
import com.extrieve.powerflow.sdk.core.callback.PowerFlowCallback;
import com.extrieve.powerflow.sdk.core.callback.PowerFlowError;
import com.extrieve.powerflow.sdk.core.model.errors.ErrorCode;
import com.extrieve.powerflow.sdk.core.model.errors.PowerFlowException;

client.getMyBucketCount(null, new PowerFlowCallback<Integer>() {
    @Override public void onSuccess(Integer count) {
        countView.setText(count + " waiting");
    }
    @Override public void onError(PowerFlowError error) {
        statusView.setText(error.getCode() + ": " + error.getMessage());   // a string, e.g. "SESSION_EXPIRED"
    }
});

// A blocking call, on a background thread.
try {
    CaseResult result = client.submitMakerCaseBlocking(input);
} catch (PowerFlowException e) {
    Log.w("App", "Error " + e.getCode() + ": " + e.getMessage());   // Error CONFIGURATION_CHANGED: ...
    int status = e.getError().getHttpStatus();                     // the HTTP status, 0 when there was no answer
}
```

---

## 2. Decide what to do from the code

### The error codes

The codes are the same on every platform unless the **Platforms** column says otherwise.

| Code | Meaning | What to do | Platforms |
|---|---|---|---|
| `AUTH_FAILED` | Wrong login id, password or tenant name. | Ask the user again. Check the tenant name in your settings. | All |
| `SESSION_ALREADY_ACTIVE` | This user already has a session open, often one left by a crash or a missed sign-out. In a .NET client pool, also a request with a different password while the user is signed in there. | Sign out there, or wait for it to time out. See [the session guide](02-sign-in-and-sessions.md) and, for the pool, [How to serve many users](08-serve-many-users.md#2-net-use-powerflowclientpool). | All |
| `SESSION_EXPIRED` | The server ended the session. | Sign in again. In a client pool, mark the client invalid first. | All |
| `NOT_LOGGED_IN` | No session yet, or the client was closed. | Sign in, or create a new client. A closed client cannot sign in again. | All |
| `PASSWORD_CHANGE_REQUIRED` | The user must change the password before going on. | Send the user to the Extrieve OnePlatform web application. The built-in mobile screens offer it themselves. | All |
| `TERMS_ACCEPTANCE_REQUIRED` | The user must accept the terms before going on. | Show the terms, then call `AcceptTerms`. | All |
| `LICENSE_LIMIT_EXCEEDED` | Every concurrent session the tenant is licensed for is in use. | End sessions still open (sign out, then close), or ask for more licences. | All |
| `VALIDATION_FAILED` | Something was missing or wrong, and nothing was sent. | Show the message: it names the field or document. | All |
| `CONFIGURATION_CHANGED` | An administrator changed the form or the routing while the user worked. Nothing was written. | Read the form or the actions again, keep what the user typed, and let them submit again. | All |
| `WORK_ITEM_LOCKED` | The case is locked: the user still holds another case, or someone else has this one. | Finish the case you hold (send it on, save it or put it back), or try later. | All |
| `WORK_ITEM_NOT_FOUND` | No case has that id. | Reload the list. The case may have moved on. | All |
| `QUEUE_EMPTY` | No case is waiting. This is not a failure. | Show an empty list. | All |
| `FILE_LOCK_REQUIRED` | A file was asked for without holding the case's lock. | Lock the case first. See [How to pick a case](05-process-a-case.md). | All |
| `SERVER_ERROR` | The server refused the request: for example, no master has that name, someone else has the case open, or an action has no route. | Show the message. It carries the server's reason. | All |
| `TRANSPORT_ERROR` | No answer from the server. | Check the server URL and the network. **Do not resend a write blindly**: see [section 5](#5-never-resend-a-write-automatically). | All |
| `PARSE_ERROR` | The server's answer could not be read. On .NET from SDK 27.0.0, also a create, maker submit, lock, upload or sign-in whose answer held no case, image or session. | After a create, look for the case by its case id before sending it again: it may have been filed. After a lock, try again later: the server may hold the lock until it times out. Otherwise report it, with a debug log (see [section 6](#6-ask-for-help)). | All |
| `UNKNOWN` | Any other failure. | Treat it as a general failure and show the message. | All |
| `INTERNAL` | An unexpected failure inside a callback call, for example a case's data closed too early. A blocking or Task call throws the original exception instead. | Report it. | Callbacks only, as text |

### Errors to plan for in each flow

| You are | Plan for |
|---|---|
| Signing in | `AUTH_FAILED`, `SESSION_ALREADY_ACTIVE`, `PASSWORD_CHANGE_REQUIRED`, `TERMS_ACCEPTANCE_REQUIRED`, `LICENSE_LIMIT_EXCEEDED`, `TRANSPORT_ERROR` |
| Making any call | `SESSION_EXPIRED`, `NOT_LOGGED_IN`, `TRANSPORT_ERROR` |
| Creating a case | `VALIDATION_FAILED`, `CONFIGURATION_CHANGED`, `PARSE_ERROR` (.NET) |
| Working on a case | `WORK_ITEM_LOCKED`, `WORK_ITEM_NOT_FOUND`, `SERVER_ERROR`, `CONFIGURATION_CHANGED` |
| Reading masters | `SERVER_ERROR` for an unknown name. See [How to read masters](06-read-masters.md#when-a-read-fails). |

#### .NET (C#)

```csharp
catch (PowerFlowException e) when (e.Code == ErrorCode.CONFIGURATION_CHANGED)
{
    schema = client.GetSchemaBlocking(category.Id);   // the new form; keep the user's input and let them submit again
}
catch (PowerFlowException e) when (e.Code == ErrorCode.SESSION_EXPIRED || e.Code == ErrorCode.NOT_LOGGED_IN)
{
    ShowSignIn();
}
```

#### Android

In a callback the code is text, so compare it with the code's name:

```java
@Override public void onError(PowerFlowError error) {
    String code = error.getCode();
    if ("SESSION_EXPIRED".equals(code) || "NOT_LOGGED_IN".equals(code)) {
        showSignIn();
    } else {
        showError(error.getMessage());
    }
}
```

From a blocking call, `PowerFlowException.getCode()` is the typed `ErrorCode`:

```java
try {
    CaseResult result = client.submitMakerCaseBlocking(input);
} catch (PowerFlowException e) {
    if (e.getCode() == ErrorCode.CONFIGURATION_CHANGED) {
        schema = client.getSchemaBlocking(category.getId());   // the new form; keep the user's input and let them submit again
    } else if (e.getCode() == ErrorCode.SESSION_EXPIRED || e.getCode() == ErrorCode.NOT_LOGGED_IN) {
        showSignIn();
    }
}
```

---

## 3. Fix failures that happen before the first call

Some problems stop the SDK before it reaches the server. They are not error codes: the platform
throws its own exception, or the build fails.

#### .NET (C#)

| You see | Cause | Fix |
|---|---|---|
| `InvalidOperationException` from `PowerFlowSdk.NewClient` | The engine did not load. The process is 32-bit, or the Microsoft Visual C++ 2015–2022 Redistributable (x64) is missing. | Set `<PlatformTarget>x64</PlatformTarget>` (or turn off "Prefer 32-bit"), and install the redistributable on every Windows machine. |
| The same, on Linux | glibc older than 2.38, or libstdc++ missing. | Use Ubuntu 24.04, Debian 13 or another distribution with glibc 2.38 or later. |
| The same, after an upgrade from SDK 1.2.0 or earlier with loose DLLs | The engine is no longer looked for in the old `Native` folder. | Delete `Native`, and copy the `runtimes` folder next to your executable. |
| `ArgumentException` from `Build()` | The server URL is missing. | Set `ServerBaseUrl`. |
| ARM64 machine | Not supported. | Run on Windows x64 or Linux x64. |

#### Android

| You see | Cause | Fix |
|---|---|---|
| `IllegalArgumentException` from `build()` | The server URL is missing or blank. | Set `serverBaseUrl`. |
| `TRANSPORT_ERROR` against an `http://` server | Android 9 (API 28) and later block plain HTTP unless the app allows it. | Use `https://`, or allow that host in your app's `network_security_config` for testing. |
| `NoClassDefFoundError` or `UnsatisfiedLinkError` | A library the SDK needs is missing from your dependencies, or the app runs on an x86 emulator. | Add every dependency from [How to set up the SDK](01-set-up-the-sdk.md). Use an ARM device or an ARM emulator image. |
| Random failures with a server on your PC and the app on an emulator | The emulator's network cuts answers short. | Run `adb reverse tcp:<port> tcp:<port>` and connect to `http://localhost:<port>`, not `10.0.2.2`. |
| The UI freezes during a call | A blocking call ran on the main thread. | Use the callback form, or move the call to a background thread. |

---

## 4. Turn on debug logging, in development only

Debug logging writes every request and response the SDK exchanges with the server. It is the
fastest way to see why a call fails.

**Keep it off in production.** The requests and answers carry case data, which can include
personal data. Treat a debug log as confidential, and use it only against a test tenant with
made-up data.

#### .NET (C#)

```csharp
PowerFlowConfig config = PowerFlowConfig.NewBuilder()
    .ServerBaseUrl("https://host/powerflow")
    .TenantName("YOUR_TENANT")
    .DebugLogging(true)            // every request and response, tag PowerFlowHttp
    .DebugLogBodies(true)          // optional: the bodies too (case data)
    .Logger(myLogger)              // optional: your own IPowerFlowLogger
    .Build();
```

| Setting | What the log shows |
|---|---|
| `DebugLogging(true)` | Each request's method, URL and headers, the response's status and headers, and the size of each body. No case data. |
| `DebugLogBodies(true)` as well | The request bodies (up to 32 KB) and the first 4 KB of each response. These carry case data. A warning is logged when a client starts with it on. `DebugLogBodies` does nothing without `DebugLogging`. |

Credentials are hidden in both: the `AuthData`, `Authorization` and cookie headers, and the
session key, session id and password fields of a body, are written as `<redacted>`. File
uploads are never logged, only their size. This applies from SDK 1.5.0. Before 1.5.0,
`DebugLogging` also logged the bodies and the session key.

Without `.Logger(...)`, messages go to `System.Diagnostics.Trace`, which shows in the debugger's
Output window. `PowerFlowLoggers.None` discards them.

#### Android

```java
PowerFlowConfig config = PowerFlowConfig.builder()
        .serverBaseUrl("https://host/powerflow")
        .tenantName("YOUR_TENANT")
        .debugLogging(true)        // every request and response, in Logcat
        .build();
```

The messages go to Logcat with the tag `PowerFlowHttp`. Filter on that tag in Android Studio. The
password is hidden. The session key and case data are not.

---

## 5. Never resend a write automatically

The SDKs do not retry, on purpose. When a write ends in `TRANSPORT_ERROR`, a timeout, or (on .NET)
`PARSE_ERROR`, the server may still have received it. Sending it again can create a second case, or
move a case twice.

Writes are the calls that change data on the server: submitting a new case, uploading a document,
saving a draft, and sending a case on.

After a failed write:

1. Do not repeat the call from your code.
2. Reload the list (My Bucket, or the stage's list), or look the case up again.
3. If the change is not there, let the user try again.

A write that the server **refused** (`VALIDATION_FAILED`, `CONFIGURATION_CHANGED`, `SERVER_ERROR`)
wrote nothing, and is safe to send again once the cause is fixed.

A refused write always fails with an error. A write whose answer could not be read is different: on
.NET (from SDK 27.0.0) it fails with `PARSE_ERROR`; on Android a new case comes back with `WorkId` `0`
and an empty `Status`. Treat both like `TRANSPORT_ERROR`: look before you send again.

---

## 6. Ask for help

Before you contact support, collect:

- **The SDK and its version**, as in your project file or package reference.
- **The platform**: operating system and version, and the device or machine type.
- **The error**: its code, its message, and its HTTP status.
- **What the user did**, step by step, and the time it happened.
- **A debug log** ([section 4](#4-turn-on-debug-logging-in-development-only)), taken against a
  **test tenant with made-up data only**.

**Never send** passwords, access tokens or licence keys, real customer data (names, account
numbers, identity numbers, scanned documents), or screenshots that show any of these. If a log
was taken on a live tenant, do not send it: reproduce the problem on a test tenant instead.

| For | Go to |
|---|---|
| Documentation | [docs.extrieve.in](https://docs.extrieve.in/) |
| Technical questions | [GitHub Discussions](https://github.com/orgs/ExtrieveTechnologies/discussions/categories/technical-support) |
| Developer support | [devsupport@extrieve.com](mailto:devsupport@extrieve.com) |

---

## Next

- [How to sign in and manage the session](02-sign-in-and-sessions.md): sign-in failures in detail.
- [How to create a case](03-create-a-case.md): `VALIDATION_FAILED` and `CONFIGURATION_CHANGED` on submit.
- [How to pick a case and move it on](05-process-a-case.md): locks and `WORK_ITEM_LOCKED`.
- [How to serve many users](08-serve-many-users.md): `SESSION_EXPIRED` in a client pool.

[Back to the how-to guides](README.md)

---

<sub>Document version 1.3.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
