<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Set Up the SDK

Add the Extrieve OnePlatform SDK to your project, describe the server it talks to, and create a client.

[Back to the how-to guides](README.md)

**Before you start**

- [What you need before you start](../prerequisites/README.md)
- [Accounts and access](../prerequisites/02-access-and-accounts.md): the server URL, the tenant name, a user login, and access to the Extrieve packages.
- [Environment](../prerequisites/03-environment.md): the operating systems, runtimes and tools each SDK supports.
- [Naming across the SDKs](../prerequisites/04-naming-across-sdks.md): how one call is spelt in C# and on Android.

Two SDKs are available today: the **Extrieve OnePlatform SDK for .NET** and the **Extrieve OnePlatform SDK for Android**. The SDKs for **Java** and **iOS** are coming soon. Their packages and types carry the name **PowerFlow**, the workflow engine of Extrieve OnePlatform.

This guide ends with a client created and ready to sign in. Signing in is the
[next guide](02-sign-in-and-sessions.md).

---

## 1. Check what you need

Every platform needs the same three things from Extrieve or your administrator:

| Item         | Example                            | Used for                               |
| ------------ | ---------------------------------- | -------------------------------------- |
| Server URL   | `https://host/powerflow`         | Where the SDK connects.                |
| Tenant name  | `YOUR_TENANT`                    | Which tenant of the server to work in. |
| A user login | `YOUR_LOGIN` / `YOUR_PASSWORD` | Signing in.                            |

Then each platform has its own package and its own requirements:

| Platform | Package                                                                      | Runs on                                                             | Needs on the machine                                                                           |
| -------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| .NET     | NuGet package `Extrieve.PowerFlow.Sdk`                                     | .NET 8 or later, **64-bit** process, Windows x64 or Linux x64 | Windows: the Microsoft Visual C++ 2015-2022 Redistributable (x64). Linux: glibc 2.38 or later. |
| Android  | Maven package `com.extrieve.powerflow:PowerFlowSDK`, or the standalone AAR | Android 5.0 (API 21) or later, ARM devices and ARM emulator images  | Internet access.                                                                               |

ARM64 is not supported on Windows or Linux, and macOS cannot run the .NET SDK.

## 2. Add the SDK to your project

#### .NET (C#)

The SDK is on the Extrieve NuGet feed, not on nuget.org. Put a `nuget.config` next to your solution
(`.sln`), so every developer and build server finds the feed:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="Extrieve" value="https://expack.extrieve.in/nuget/index.json" />
  </packageSources>
  <!-- Extrieve packages come only from the Extrieve feed; everything else from nuget.org. -->
  <packageSourceMapping>
    <packageSource key="Extrieve">
      <package pattern="Extrieve.*" />
    </packageSource>
    <packageSource key="nuget.org">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
</configuration>
```

Then reference the package, and make the project 64-bit:

```xml
<PropertyGroup>
  <TargetFramework>net8.0-windows</TargetFramework>   <!-- or net8.0 for a console app, web app or service -->
  <PlatformTarget>x64</PlatformTarget>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="Extrieve.PowerFlow.Sdk" Version="27.0.0" />
</ItemGroup>
<!-- 27.0.0, or the latest version on the Extrieve feed -->
```

Or from the command line:

```bash
dotnet nuget add source https://expack.extrieve.in/nuget/index.json --name Extrieve
dotnet add package Extrieve.PowerFlow.Sdk --version 27.0.0
```

That one package brings in everything, including the native engine for Windows x64 and Linux x64, which is
copied into your build output. Do not also add `Extrieve.sdk.PowerFlowCore`: the SDK already carries it.

A 32-bit process cannot load the engine. If you keep AnyCPU, turn "Prefer 32-bit" off.

#### Android

The SDK is on the public Extrieve Maven repository. Add it to the repositories in `settings.gradle`:

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://expack.extrieve.in/maven/' }   // the SDK and QuickCapture
    }
}
```

Then add the package to your app module, in `app/build.gradle`. That one line brings the libraries the SDK
uses with it:

```groovy
dependencies {
    implementation 'com.extrieve.powerflow:PowerFlowSDK:27.0.0'
}
```

If Extrieve gave you the standalone AAR file instead, copy it into `app/libs/` and list the libraries it uses
yourself. A file dependency brings none of them:

```groovy
dependencies {
    implementation files('libs/powerflow-sdk-27.0.0-standalone.aar')

    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    implementation 'androidx.appcompat:appcompat:1.7.1'
    implementation 'com.google.android.material:material:1.12.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.2.1'
    implementation 'androidx.activity:activity:1.9.3'
    implementation 'androidx.viewpager2:viewpager2:1.1.0'
    implementation 'androidx.drawerlayout:drawerlayout:1.2.0'
    implementation 'androidx.dynamicanimation:dynamicanimation:1.0.0'
    implementation 'androidx.exifinterface:exifinterface:1.3.7'
    implementation 'androidx.security:security-crypto:1.1.0-alpha06'
    implementation 'com.extrieve.quickcapture:QCv4_PLUS:4.3.1'   // document scanning
}
```

The SDK already contains the platform's native engine. Do **not** add `com.extrieve:powerflowcore` or
`org.json:json` as well.

In the same file, set the Android options. The SDK needs `minSdk 21` or later and Java 8 bytecode, and its
document scanner runs on ARM only:

```groovy
android {
    defaultConfig {
        minSdk 21
        // Needed when minSdk is below 24: the SDK's screens load vector images through AndroidX.
        vectorDrawables.useSupportLibrary = true
        ndk { abiFilters 'arm64-v8a', 'armeabi-v7a' }   // the scanner is ARM-only
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}
```

The library's manifest already declares what it needs (`INTERNET`, `ACCESS_NETWORK_STATE`, `CAMERA` for scanning)
and its screens. They merge into your app's manifest; you add nothing. It also carries its own R8 rules, so a
release build keeps the SDK's public API.

## 3. Describe the connection

Every client starts from a `PowerFlowConfig`. Two settings matter: the **server URL** and the **tenant name**.
Read both from your app's settings rather than writing them into the code. The other settings have defaults that suit almost every app.

Both SDKs call the tenant setting `TenantName` / `tenantName`. Apps written for an earlier version may call
`DbName` / `dbName`, which sets the same value.

#### .NET (C#)

```csharp
using Extrieve.PowerFlow.Sdk.Core;

PowerFlowConfig config = PowerFlowConfig.NewBuilder()
    .ServerBaseUrl("https://host/powerflow")   // required
    .TenantName("YOUR_TENANT")                 // the tenant name
    .Build();                                  // throws ArgumentException when the URL is missing
```

| Setting                                           | Required      | Default                                  | Meaning                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------------------------------- | ------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ServerBaseUrl(string)`                         | **Yes** | none                                     | The server's base URL. `Build()` throws `ArgumentException` when it is missing.                                                                                                                                                                                                                                                                                              |
| `TenantName(string)`                            | **Yes** | `""`                                   | The tenant name. The server needs it, but `Build()` does not check it. Apps written for 1.1 may call `DbName(...)`, which sets the same value.                                                                                                                                                                                                                               |
| `ConnectTimeoutMs(int)`, `ReadTimeoutMs(int)` | No            | `30000`                                | Network timeouts, in milliseconds.                                                                                                                                                                                                                                                                                                                                               |
| `DataDirectory(string)`                         | No            | `%LOCALAPPDATA%\Extrieve\PowerFlowSdk\<key>`, one folder per server and tenant (from SDK 27.0.0; `<key>` is `PowerFlowConfig.ServerKey(server, tenant)`) | The saved session (encrypted for the Windows user) and the offline copy of forms and masters. **One server and tenant per folder:** a folder is marked for the first server and tenant that keep a session there, and a client for another runs there without a saved session. **One process per folder:** a client whose folder another process is using also runs without a saved session. Without a saved session, a crash leaves the session open until the server times it out. If you set the folder, give each server and tenant, each app, and each instance that runs at the same time its own. |
| `Logger(IPowerFlowLogger)`                      | No            | `System.Diagnostics.Trace`             | Your own logger for the SDK's diagnostics. `PowerFlowLoggers.None` discards them.                                                                                                                                                                                                                                                                                              |
| `DebugLogging(bool)`                            | No            | `false`                                | Logs every request and response (tag `PowerFlowHttp`) without their bodies. Credentials are hidden. Development only.                                                                                                                                                                                                                                                          |
| `DebugLogBodies(bool)`                          | No            | `false`                                | With `DebugLogging` on, also logs the bodies. They carry case data: test tenants only. See [Turn on debug logging](07-handle-errors.md#4-turn-on-debug-logging-in-development-only).                                                                                                                                                                                            |
| `AgentId(int)`, `AgentName(string)`           | No            | `2`, `"WavesWeb"`                    | The login agent the session opens as. Leave these: the work agent is chosen after sign-in.                                                                                                                                                                                                                                                                                       |

#### Android

```java
import com.extrieve.powerflow.sdk.core.PowerFlowConfig;

PowerFlowConfig config = PowerFlowConfig.builder()
        .serverBaseUrl("https://host/powerflow")   // required; a trailing slash is dropped
        .tenantName("YOUR_TENANT")                 // the tenant name
        .build();                                  // throws IllegalArgumentException when the URL is missing
```

| Setting                                 | Required      | Default               | Meaning                                                                                                                                            |
| --------------------------------------- | ------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `serverBaseUrl`                       | **Yes** | none                  | The server's base URL. `build()` throws `IllegalArgumentException` when it is missing.                                                         |
| `tenantName`                          | **Yes** | `""`                | The tenant name. The server needs it, but `build()` does not check it. Apps written for 1.1 may call `dbName(...)`, which sets the same value. |
| `connectTimeoutMs`, `readTimeoutMs` | No            | `30000`             | Network timeouts, in milliseconds.                                                                                                                 |
| `debugLogging`                        | No            | `false`             | Logs every request and response to Logcat (tag `PowerFlowHttp`). Passwords are hidden, case data is not: development only.                       |
| `agentId`, `agentName`              | No            | `2`, `"WavesWeb"` | The login agent the session opens as. Leave these: the work agent is chosen after sign-in.                                                         |

## 4. Create a client

A **client** is one signed-in session for one user. Create one when the user signs in, keep it for the whole
session, and close it when the user signs out. Keep it in your main window or your own session class, not in
a screen that closes.

#### .NET (C#)

```csharp
using Extrieve.PowerFlow.Sdk.Core.Data;

IPowerFlowClient client = PowerFlowSdk.NewClient(config);
```

`NewClient` throws `InvalidOperationException` when the engine cannot load: the process is not 64-bit, or the Visual C++ runtime is missing on Windows. In a WinForms or WPF app, create the client on the UI thread: its callbacks then arrive on the UI thread too.

#### Android

```java
import com.extrieve.powerflow.sdk.core.data.PowerFlowClient;
import com.extrieve.powerflow.sdk.core.data.PowerFlowSdk;

PowerFlowClient client = PowerFlowSdk.newClient(context, config);   // any Context; the application context is kept
```

Keep the client in a `ViewModel` or your own session holder, not in an activity, so it survives the screen
turning.

## 5. If the setup fails

| You see                                                               | Platform      | Check                                                                                                                                |
| --------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `InvalidOperationException` from `NewClient`                      | .NET          | The process is not 64-bit, the Visual C++ runtime is missing, or the engine is not under `runtimes\<rid>\native\` next to the app. |
| `ArgumentException` / `IllegalArgumentException` from `build()` | .NET, Android | The server URL is missing or blank.                                                                                                  |
| `NoClassDefFoundError` or `UnsatisfiedLinkError`                  | Android       | A library from step 2 is missing, or the app runs on an x86 emulator. Use an ARM device or an ARM emulator image.                    |
| A plain `http://` server is blocked                                 | Android       | Android blocks plain HTTP from API 28. Use `https://`, or allow the host in your network security configuration for testing.       |
| Server on your PC, app on an emulator, random failures                | Android       | Use `adb reverse tcp:<port> tcp:<port>` and connect to `http://localhost:<port>`, not `10.0.2.2`.                              |

## Next

- [How to sign in, work as an agent, and sign out](02-sign-in-and-sessions.md)
- [How to serve many users from one process](08-serve-many-users.md) (web applications and services)
- [How to use the built-in screens](09-use-the-built-in-screens.md) (Android)

[Back to the how-to guides](README.md)

---

<sub>Document version 1.3.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
