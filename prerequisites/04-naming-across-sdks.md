<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Naming Across the SDKs

The SDKs share one model: the same types, the same calls, the same order of arguments. Only
the spelling follows each language's conventions. This page shows how to read a name from the
concepts in your language.

[Back to Before you start](README.md)

---

## The rule

The [concepts](01-concepts/README.md) write every name the **.NET** way: types and properties in
`PascalCase`, calls ending in `Blocking` where they wait for the answer.

| Kind of name | .NET (C#) | Android |
|---|---|---|
| A type | `FormSchema` | `FormSchema` |
| A client type | `IPowerFlowClient` | `PowerFlowClient` |
| A call | `GetSchemaBlocking(id)` | `getSchemaBlocking(id)` |
| A property | `schema.Fields` | `schema.getFields()` |
| A yes/no property | `field.IsMandatory` | `field.isMandatory()` |
| A builder | `PowerFlowConfig.NewBuilder()` | `PowerFlowConfig.builder()` |
| A builder setting | `.ServerBaseUrl(url)` | `.serverBaseUrl(url)` |
| The tenant setting | `.TenantName(t)` | `.tenantName(t)` |
| An enum value | `DescriptorKind.MASTER` | `DescriptorKind.MASTER` |
| An error | `PowerFlowException`, `e.Code` | `PowerFlowException`, `e.getCode()` |

`TenantName` and `DbName` set the same value. Both SDKs still accept `DbName` / `dbName` as an
older name for it.

The packages and types carry the name **PowerFlow** (`Extrieve.PowerFlow.Sdk`,
`PowerFlowConfig`, `PowerFlowClient`). PowerFlow is the workflow engine of Extrieve OnePlatform.

---

## Examples

The same three lines on each platform: read a category's form, and print its first field.

#### .NET (C#)

```csharp
FormSchema schema = client.GetSchemaBlocking(category.Id);
FieldDescriptor first = schema.Fields[0];
Console.WriteLine(first.DisplayLabel + ", required: " + first.IsMandatory);   // Customer Name, required: True
```

#### Android

```java
// Off the main thread.
FormSchema schema = client.getSchemaBlocking(category.getId());
FieldDescriptor first = schema.getFields().get(0);
Log.d("App", first.getDisplayLabel() + ", required: " + first.isMandatory());   // Customer Name, required: true
```

The Android SDK uses the Java spelling of the same names: `GetSchemaBlocking` reads
`getSchemaBlocking`, and a property `Fields` reads `getFields()`. Where the two SDKs differ, each
how-to guide says so.

---

## Calls that wait and calls that answer later

Every SDK offers the same two styles, and .NET a third. How each one looks in your language is in
[How calls work](../how-to/README.md#how-calls-work).

| Style | How you spot it | .NET | Android |
|---|---|---|---|
| **Blocking** | The name ends in `Blocking`. | Throws `PowerFlowException`. Every operation has one from SDK 27.0.0. | Throws `PowerFlowException` (unchecked). |
| **Callback** | The last argument is a callback. | `PowerFlowCallback<T>` | `PowerFlowCallback<T>` |
| **Task** | The name ends in `Async`. | Returns a `Task` to `await`. Every operation has one from SDK 27.0.0. | None. |

---

## Next

You have the prerequisites. Now the code: [the how-to guides](../how-to/README.md).

The SDKs for Java and iOS are coming soon. They follow the same model, in each language's own
spelling.

[Back to Before you start](README.md)

---

<sub>Document version 1.2.3 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
