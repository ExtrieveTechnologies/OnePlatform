<a href="https://www.extrieve.com/"></a>

# Before You Start

What you need to know, what you need to have, and what your machine needs, before you write your
first line of code against Extrieve OnePlatform.

[Back to the documentation home](../README.md)

---

## Three kinds of prerequisite

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    K["<b>Knowledge</b><br/>the platform's concepts:<br/>categories, forms, masters,<br/>stages, agents, cases"]
    A["<b>Access</b><br/>a server, a tenant,<br/>user logins with agents,<br/>the SDK package"]
    E["<b>Environment</b><br/>the runtime, OS and tools<br/>your platform's SDK needs"]
    K --> READY(("Ready to<br/>build"))
    A --> READY
    E --> READY
```

| # | Prerequisite                              | Why it matters                                                                                                                                                                            | Read                                              |
| - | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| 1 | **Knowledge of the concepts**       | The SDK does not decide what a form looks like or where a case goes. An administrator sets that up, and your app draws what the SDK reads. Without the concepts, the API looks arbitrary. | [Concepts](01-concepts/README.md)                  |
| 2 | **Access and accounts**             | You need a server to talk to, a tenant, logins that hold the right agents, and access to the SDK package.                                                                                 | [Access and accounts](02-access-and-accounts.md)   |
| 3 | **A supported environment**         | Each SDK runs on specific runtimes and operating systems, and some need a system library installed.                                                                                       | [Environment](03-environment.md)                   |
| 4 | **How names read in your language** | The concepts and guides use one spelling for each name. This page shows how it reads in C# and on Android.                                                                                | [Naming across the SDKs](04-naming-across-sdks.md) |

---

## Knowledge you should already have

These guides cover the SDKs available today, for **.NET** and **Android**. The SDKs for **Java** and **iOS** are coming soon.

These guides assume you can already build and run an app on your platform. They do not teach the
language or the tools.

| Platform          | You should be comfortable with                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **.NET**    | C#, `async` / `await`, NuGet, and the app type you build (console, WinForms, WPF, ASP.NET Core or a Windows service). |
| **Android** | Java, Android Studio and Gradle, Activities and the main thread, runtime permissions.                                     |

You do **not** need to know the platform's network protocol. The SDK handles the transport,
signing, encryption and session handling.

---

## Readiness checklist

Before you start the [how-to guides](../how-to/README.md), make sure that:

- You have read [The big picture](01-concepts/01-big-picture.md) and know the difference between
  **configuration** (read only) and **cases** (your app creates and changes them).
- You know which **category** your app creates, and which **stages** it works at.
- You have the **server URL** and the **tenant name**.
- You have at least one **test login** for each agent your app uses (for example a maker and a
  checker), on a test tenant with synthetic data.
- You can download the **SDK package** for your platform.
- Your build machine and target machines meet the [environment](03-environment.md) requirements.
- The machine running your app can reach the server over the network.

---

## Read in this order

1. [Concepts](01-concepts/README.md), from [The big picture](01-concepts/01-big-picture.md) to
   [Cases](01-concepts/08-cases.md).
2. [Access and accounts](02-access-and-accounts.md).
3. [Environment](03-environment.md).
4. [Naming across the SDKs](04-naming-across-sdks.md).
5. Then the [how-to guides](../how-to/README.md), starting with
   [How to set up the SDK](../how-to/01-set-up-the-sdk.md).

[Back to the documentation home](../README.md)

---

<sub>Document version 1.0.4 · © 1996–2026  All rights reserved. · </sub>
