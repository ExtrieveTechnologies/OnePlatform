<p align="center">
  <a href="https://www.extrieve.com/"><img src="images/extrieve-logo.svg" alt="Extrieve" width="280"></a>
</p>

<h1 align="center">Extrieve OnePlatform Documentation</h1>

<p align="center">
  <b>Build case and document workflows into your own apps.</b>
</p>

<p align="center">
  <img alt=".NET SDK: available" src="https://img.shields.io/badge/.NET%20SDK-available-21B5D8?style=flat-square&logo=dotnet&logoColor=white">
  <img alt="Android SDK: available" src="https://img.shields.io/badge/Android%20SDK-available-7DC96B?style=flat-square&logo=android&logoColor=white">
  <img alt="Java SDK: coming soon" src="https://img.shields.io/badge/Java%20SDK-coming%20soon-lightgrey?style=flat-square">
  <img alt="iOS SDK: coming soon" src="https://img.shields.io/badge/iOS%20SDK-coming%20soon-lightgrey?style=flat-square&logo=apple&logoColor=white">
</p>

<p align="center">
  <a href="https://www.extrieve.com/">Product page</a> ·
  <a href="https://docs.extrieve.in/">Documentation</a> ·
  <a href="https://github.com/orgs/ExtrieveTechnologies/discussions/categories/technical-support">Discussions</a> ·
  <a href="https://www.extrieve.com/contact/">Contact</a>
</p>

---

**Extrieve OnePlatform** runs case and document workflows: loan applications, account openings, KYC
checks and any other work that moves from a maker to a checker to an approver with its documents.
An administrator designs the forms, document types, dropdown lists and workflow once, in the
**Admin Module**. Your apps then use an **Extrieve OnePlatform SDK** to sign users in, create cases with
their documents, work the stage queues, and approve, send back or route each case.

These pages show you how, for the SDKs available today: **.NET** and **Android**. The SDKs for
**Java** and **iOS** are coming soon.

---

## Start here

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#E3F5FA", "primaryBorderColor": "#21B5D8", "primaryTextColor": "#12343B", "secondaryColor": "#EEF8EA", "secondaryBorderColor": "#7DC96B", "secondaryTextColor": "#12343B", "tertiaryColor": "#F4FAF2", "tertiaryBorderColor": "#7DC96B", "tertiaryTextColor": "#12343B", "lineColor": "#1A8291", "textColor": "#1A8291", "edgeLabelBackground": "#FFFFFF", "clusterBkg": "#F4FAF2", "clusterBorder": "#7DC96B", "titleColor": "#12343B", "noteBkgColor": "#EEF8EA", "noteBorderColor": "#7DC96B", "noteTextColor": "#12343B", "actorBkg": "#FFFFFF", "actorBorder": "#21B5D8", "actorTextColor": "#1A8291", "actorLineColor": "#1A8291", "signalColor": "#1A8291", "signalTextColor": "#1A8291"}}}%%
flowchart LR
    P["<b>1. Before you start</b><br/>concepts, access,<br/>environment"] --> S["<b>2. Set up the SDK</b><br/>install, configure,<br/>sign in"]
    S --> C["<b>3. Create cases</b>"]
    S --> R["<b>4. Read work lists</b>"]
    R --> M["<b>5. Move cases on</b>"]
```

| If you are...                                        | Read                                                                                                    |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| New to Extrieve OnePlatform                             | [Before you start](prerequisites/README.md), then [the concepts](prerequisites/01-concepts/README.md)     |
| Ready to write code                                  | [How to set up the SDK](how-to/01-set-up-the-sdk.md), then the [how-to guides](how-to/README.md) in order |
| Building a mobile app and want ready-made screens    | [How to use the built-in screens](how-to/09-use-the-built-in-screens.md)                                 |
| Building a web application or service for many users | [How to serve many users from one process](how-to/08-serve-many-users.md)                                |
| Stuck on an error                                    | [How to handle errors and diagnose problems](how-to/07-handle-errors.md)                                 |

---

## What the platform does

- **Driven by the server.** Forms, dropdown lists, document types, checklists, actions and routing
  are set up once in the Admin Module and read by the SDK. A change there needs no new release of  your app.
- **Create cases.** Fill a case, check every field, document and checklist before sending, offer
  the conditional routes the rules allow, and submit it with its documents.
- **Work the queues.** Read My Bucket and each stage's cases, all at once or a page at a time.
- **Check and approve.** Lock a case, change its fields, add remarks and documents, then send it
  forward, send it back, save it as a draft or put it back unchanged.
- **Read a case fully.** Its fields, sections, tables, checklists, documents, remarks and history,
  as the user's agent may see them at that stage. Download any attached file.
- **Audit trail on the server.** Every change, remark and move is recorded with the user, the
  stage and the time.

---

## The SDKs

| SDK                                         | Status      | Language | Runs on                          | Package                                                              | Built-in screens |
| ------------------------------------------- | ----------- | -------- | -------------------------------- | -------------------------------------------------------------------- | ---------------- |
| **Extrieve OnePlatform SDK for .NET**    | Available   | C#       | Windows x64, Linux x64 (.NET 8+) | NuGet `Extrieve.PowerFlow.Sdk`                                     | No               |
| **Extrieve OnePlatform SDK for Java**    | Coming soon | Java     | Windows x64, Linux x64           |                                                                      |                  |
| **Extrieve OnePlatform SDK for Android** | Available   | Java     | Android 5.0 (API 21)+            | Maven `com.extrieve.powerflow:PowerFlowSDK`, or the standalone AAR | Yes              |
| **Extrieve OnePlatform SDK for iOS**     | Coming soon | Swift    | iPhone and iPad                  |                                                                      |                  |

The SDKs share one model: the same types, the same calls, and the same order of arguments, in
each language's own spelling. The packages and types carry the name **PowerFlow**, the workflow
engine of Extrieve OnePlatform. See [Naming across the SDKs](prerequisites/04-naming-across-sdks.md).

### What each SDK covers

| Capability                                                 | .NET | Android |
| ---------------------------------------------------------- | :--: | :-----: |
| Sign in, terms, sign out, session reclaim                  |  ✓  |   ✓   |
| Switch the agent a user works as                           |  ✓  |   ✓   |
| Categories, forms and masters, with an offline cache       |  ✓  |   ✓   |
| Refresh the configuration during a session                 |  ✓  |   ✓   |
| Staged forms (each stage's rules applied)                  |  ✓  |   ✓   |
| Check a case before submitting                             |  ✓  |   ✓   |
| Conditional routes                                         |  ✓  |   ✓   |
| Create a case with documents                               |  ✓  |   ✓   |
| My Bucket and stage lists, with paging                     |  ✓  |   ✓   |
| Read a whole case (`CaseView`)                           |  ✓  |   ✓   |
| Lock, change, send on, save draft, release                 |  ✓  |   ✓   |
| Process cases from a queue without a user (case processor) |  ✓  |        |
| Many users in one process (client pool)                    |  ✓  |   n/a   |
| Built-in screens, document scanning, AI Maker              |      |   ✓   |

Each how-to guide says exactly where an SDK differs.

---

## What is in these docs

```text
public/
├── README.md                          this page
├── images/                            the Extrieve logo used on every page
├── prerequisites/                     before you start (read the numbered pages in order)
│   ├── README.md                      the three kinds of prerequisite, and a readiness checklist
│   ├── 01-concepts/                   the platform's ideas, in diagrams
│   │   ├── README.md                  the whole picture, and the concepts at a glance
│   │   ├── 01-big-picture.md          configuration and cases, who does what
│   │   ├── 02-categories.md           work-item types and categories
│   │   ├── 03-schema.md               the form, and how each stage changes it
│   │   ├── 04-fields.md               names, kinds, data types, rules, groups and tables
│   │   ├── 05-masters.md              dropdown lists, linked lists, extra columns, remarks
│   │   ├── 06-documents-and-checklists.md
│   │   ├── 07-workflow.md             stages, actions, queues, agents and the lock
│   │   ├── 08-cases.md                what a case holds, and its life
│   │   └── 09-glossary.md             every term in one table
│   ├── 02-access-and-accounts.md      what to ask Extrieve and your administrator for
│   ├── 03-environment.md              runtimes, operating systems and tools, per SDK
│   └── 04-naming-across-sdks.md       how one name reads in C# and on Android
└── how-to/                            step-by-step guides, with code for .NET and Android
    ├── README.md                      the list, and how calls work on each platform
    ├── 01-set-up-the-sdk.md
    ├── 02-sign-in-and-sessions.md
    ├── 03-create-a-case.md
    ├── 04-read-cases.md
    ├── 05-process-a-case.md
    ├── 06-read-masters.md
    ├── 07-handle-errors.md
    ├── 08-serve-many-users.md
    └── 09-use-the-built-in-screens.md
```

---

## Related products

- [QuickCapture](https://github.com/ExtrieveTechnologies/QuickCapture): document scanning and
  imaging SDKs for Android, iOS, React Native, Flutter and Web, to capture the documents a case
  needs.
- [SplicerAI](https://github.com/ExtrieveTechnologies/SplicerAi): KYC and document data
  extraction, classification and Aadhaar masking.

## Support

- **Documentation:** [docs.extrieve.in](https://docs.extrieve.in/)
- **Technical questions:** [GitHub Discussions](https://github.com/orgs/ExtrieveTechnologies/discussions/categories/technical-support)
- **Developer support:** [devsupport@extrieve.com](mailto:devsupport@extrieve.com)
- **Sales and evaluation:** [extrieve.com/contact](https://www.extrieve.com/contact/)

When you write to support, include the SDK and its version, the platform, the error code and
message, and what you did. Never include passwords or real customer data.

---

<p align="center">
  <a href="https://www.extrieve.com/"><img src="images/extrieve-logo.svg" alt="Extrieve" width="120"></a>
</p>

<p align="center">
  <sub>Document version 1.2.4 · © 1996–2026 <a href="https://www.extrieve.com/">Extrieve Technologies Pvt. Ltd.</a> All rights reserved.<br>
  Extrieve and the Extrieve logo are trademarks of Extrieve Technologies Pvt. Ltd.</sub>
</p>
