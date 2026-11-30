<a href="https://www.extrieve.com/"><img src="../../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Glossary

Every Extrieve OnePlatform term used in these docs, in one table.

[Back to the concepts](README.md)

---

| Term | Meaning | Read more |
|---|---|---|
| **Action** | What a user can do with a case at a stage, such as *Approve* or *Reject*. Type `AgentAction`. It says where the case goes. | [Workflow](07-workflow.md#actions-decide-where-a-case-goes) |
| **Admin Module** | The platform's administration module, where administrators set up categories, forms, workflows, actions, masters, and the agents each user holds. Changes there need no new release of your app. | [The big picture](01-big-picture.md) |
| **Agent** | What a user works as, for example a maker or a checker. Each agent has an id and an agent name. A user can hold several and works as one at a time. Type `UserAgent`. | [Workflow](07-workflow.md#agents-who-works-where) |
| **Agent name** | The name of an agent as set up in the Admin Module, for example *DocumentMaker* or *DocumentChecker*. `UserAgent.Name`; the agent the session works as is `SessionInfo.ActiveAgentName`. | [Workflow](07-workflow.md#agents-who-works-where) |
| **Blocking call** | An SDK call whose name ends in `Blocking`. It waits for the server and returns the answer, or throws. Never call it on a UI thread. | [How calls work](../../how-to/README.md#how-calls-work) |
| **Built-in screens** | The ready-made sign-in, home, work list, maker and checker screens of the Android SDK. | [Built-in screens](../../how-to/09-use-the-built-in-screens.md) |
| **Callback call** | An SDK call whose last argument is a callback. It returns at once; exactly one of the callback's two parts runs later. | [How calls work](../../how-to/README.md#how-calls-work) |
| **Case** | One piece of work, for example a loan application: its field values, documents, checklist answers, remarks and history. | [Cases](08-cases.md) |
| **Case id** | The id users see and quote, for example `REC-2026-0042`. `WorkItem.AppData1`. | [Cases](08-cases.md#its-names) |
| **Category** | The kind of case a user creates, for example *Retail Loans*. Owns the form. Type `CategoryRef`. | [Categories](02-categories.md) |
| **Checklist** | A yes/no question on the form, answered by ticking. Type `ChecklistItem`. | [Checklists](06-documents-and-checklists.md#checklists) |
| **Client** | The SDK object for one signed-in user's session. Create one per user and keep it for the session. | [Sign in](../../how-to/02-sign-in-and-sessions.md) |
| **Conditional route** | A rule that offers another next stage when the case's values match, for example a large loan going to *Senior Approval*. | [Workflow](07-workflow.md#conditional-routes) |
| **Document group** | A heading for document types, for example *KYC*. | [Documents](06-documents-and-checklists.md) |
| **Document type** | A kind of file a case carries, for example *PAN Card*. Type `DocType`. May have its own fields. | [Documents](06-documents-and-checklists.md) |
| **Entry stage** | The stage a new case starts at. Pass `""` as the stage to mean it. | [Workflow](07-workflow.md#stages) |
| **Field** | One input on the form. Type `FieldDescriptor`. Values are keyed by its `Name`. | [Fields](04-fields.md) |
| **Lock** | While a user works on a case it is locked to them. One lock per user at a time. Ends by sending on, saving a draft, or releasing. | [Workflow](07-workflow.md#working-on-a-case-the-lock) |
| **Master** | A named list of choices kept on the server, for example *Branches*. Fills dropdowns. Type `MasterEntry`. | [Masters](05-masters.md) |
| **My Bucket** | The cases waiting for the signed-in user, at any stage. | [Workflow](07-workflow.md#agents-who-works-where) |
| **PowerFlow** | The workflow engine of Extrieve OnePlatform. The SDK packages and types carry its name. | [Naming](../04-naming-across-sdks.md) |
| **Process group** | A heading the administrator puts categories under, to group the new-case list. | [Categories](02-categories.md#process-groups-grouping-the-new-case-list) |
| **Queue** | Where a stage's waiting cases are kept on the server. | [Workflow](07-workflow.md#queues) |
| **Remark** | A note on a case or on one of its documents, stamped with the user and time. Standard remarks come from a master. | [Masters](05-masters.md#standard-remarks) |
| **Schema** | A category's form: its fields, document types, checklists and stage rules. Type `FormSchema`. | [The schema](03-schema.md) |
| **Stage** | A step of the workflow, for example *Maker*, *Checker*, *Rework*. A case waits at one stage at a time. Type `WorkStage`. | [Workflow](07-workflow.md#stages) |
| **Stage rule** | What a stage does with a field, document type or checklist: MANDATORY, SHOW, READONLY or HIDDEN. | [The schema](03-schema.md#one-form-different-rules-at-each-stage) |
| **Staged schema** | A schema with one stage's rules applied. Draw forms from it. | [The schema](03-schema.md#the-plain-schema-and-the-staged-schema) |
| **Task call** | .NET only: an SDK call whose name ends in `Async`. It returns a `Task` you `await`; a failure throws at the `await`. From SDK 27.0.0. | [How calls work](../../how-to/README.md#how-calls-work) |
| **Tenant** | One organisation's space on a server. You connect with a server URL and a tenant name. | [Access and accounts](../02-access-and-accounts.md) |
| **Work id** | The server's own number for a case. `WorkItem.Id`. | [Cases](08-cases.md#its-names) |
| **Work item** | A case as it appears in a work list. Type `WorkItem`. | [Cases](08-cases.md) |
| **Work-item type** | The family a category belongs to. Owns the workflow. Type `WorkItemTypeRef`. | [Categories](02-categories.md) |
| **Workflow** | The stages a case passes through, and the routes between them. | [Workflow](07-workflow.md) |

[Back to the concepts](README.md)

---

<sub>Document version 1.0.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
