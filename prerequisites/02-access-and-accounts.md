<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Access and Accounts

What you need from Extrieve and from your platform administrator before your app can connect.

[Back to Before you start](README.md)

---

## What to ask for

| Item                                                 | Example                                                             | Who provides it             | Used for                                                                                                        |
| ---------------------------------------------------- | ------------------------------------------------------------------- | --------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Server URL**                                 | `https://host/powerflow`                                          | Your administrator          | Where the SDK connects.                                                                                         |
| **Tenant name**                                | `YOUR_TENANT`                                                     | Your administrator          | Which tenant of the server to work in. One server can host many tenants.                                        |
| **User logins**                                | a login id and password per user                                    | Your administrator          | Signing in. Each user signs in as themselves.                                                                   |
| **Agents on those logins**                      | *Maker*, *Checker, Reviewer*                                    | Your administrator          | What each user may create and which stages they see.                                                            |
| **The SDK package**                            | the NuGet package or the Android SDK package | Extrieve, with your licence | Building your app.                                                                                              |
| **Package registry access**                    | an access token                                                     | Extrieve, with your licence | Downloading SDK packages that are not on a public feed.                                                         |
| **Capture and AI licences** (mobile, optional) | a QuickCapture licence, a DocumentAI key                            | Extrieve                    | Document scanning, face match and the AI Maker in the [built-in screens](../how-to/09-use-the-built-in-screens.md). |

> Keep every credential out of your source code and your repository. Read the server URL and tenant name from your app's settings. Never store a user's password.

---

## Which package source each platform uses

| Platform          | Package                                                  | Where it comes from                                                                                                                           |
| ----------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **.NET**    | `Extrieve.PowerFlow.Sdk` (NuGet)                       | The Extrieve NuGet feed, `https://expack.extrieve.in/nuget/index.json`                                                                      |
| **Android** | `com.extrieve.powerflow:PowerFlowSDK` (Maven), or the standalone AAR file | The Extrieve Maven repository, `https://expack.extrieve.in/maven/`. It also serves QuickCapture, the document scanner. |

Step-by-step installation is in [How to set up the SDK](../how-to/01-set-up-the-sdk.md).

---

## What your administrator sets up in the Admin Dashboard

Your app reads everything below from the server. If something is missing, the SDK cannot make it up, so agree on it with your administrator first.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    subgraph ADMIN["Administrator, in the Admin Module"]
        direction TB
        A1["Categories and their forms"]
        A2["Workflow: stages, actions, routes"]
        A3["Masters: lists, remarks"]
        A4["Users and their agents"]
    end
    ADMIN -- "publishes" --> SRV[("Extrieve OnePlatform server")]
    SRV -- "read by" --> SDK["The SDK in your app"]
```

| Ask your administrator                                                               | So that                                                                                                 |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Which **categories** your users can create                                     | `GetCategoriesBlocking` returns them. An empty list usually means the user's agents allow no creation. |
| Which **agents** each user holds, and which **stages** each agent works at | Your users see the right work lists.                                                                    |
| The **stage rules** for each field and document type                           | You know what is required, shown, read-only or hidden at each stage.                                    |
| The **Actions** at each stage, and any **conditional routes**            | Your screens show the right actions.                                                                    |
| The **masters** your forms use                                                 | Dropdowns fill. Masters are changed only in the Admin Module, never from your app.                      |

---

## Test safely

- **Use a test tenant with synthetic data.** Creating, saving and sending cases changes real data
  on the server. The SDK cannot delete a case it created.
- **Never use real customer data** (names, account numbers, identity documents) in tests, logs or
  support requests.
- **Use one login per person and device.** The server allows one active session per user. A
  second sign-in elsewhere fails with `SESSION_ALREADY_ACTIVE`.
- **Keep debug logging off outside development.** It logs case data. See
  [How to handle errors](../how-to/07-handle-errors.md).

---

## Next

[Environment](03-environment.md): what your build machine and target machines need.

[Back to Before you start](README.md)

---

<sub>Document version 1.2.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
