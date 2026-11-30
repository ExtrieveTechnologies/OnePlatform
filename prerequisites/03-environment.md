<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# Environment

The runtimes, operating systems, tools and system libraries each SDK needs, on the machine you
build on and on the machines your app runs on.

[Back to Before you start](README.md)

---

## At a glance

| | .NET | Android |
|---|---|---|
| **Language** | C# | Java |
| **Runtime** | .NET 8 or later | Android 5.0 (API 21) or later |
| **Runs on** | Windows x64, Linux x64 | Android phones and tablets |
| **Not supported** | 32-bit processes, ARM64, macOS | |
| **Build tools** | .NET 8 SDK, Visual Studio 2022 or the `dotnet` CLI | Android Studio, JDK 17, Android Gradle Plugin 8 |
| **Package** | NuGet | Maven (`PowerFlowSDK`), or the standalone AAR |
| **Built-in screens** | No | Yes |

---

## .NET

**On every machine that runs your app:**

- **A 64-bit process.** Set `<PlatformTarget>x64</PlatformTarget>`, or keep AnyCPU with
  *Prefer 32-bit* turned off. A 32-bit process cannot load the SDK's engine.
- **Windows x64:** the **Microsoft Visual C++ 2015–2022 Redistributable (x64)**. Without it the
  engine does not load, and creating a client throws `InvalidOperationException`.
- **Linux x64:** glibc 2.38 or later and libstdc++ (GLIBCXX 3.4.29), for example Ubuntu 24.04
  or Debian 13.
- Network access to the server.

**App types:** WinForms, WPF, console apps, ASP.NET Core web applications and Windows services.

On Linux the SDK keeps no saved session on disk: a session lasts only as long as its client.
Everything else works the same.

---

## Android

**To build:**

- Android Studio with **JDK 17** (the bundled JDK is fine).
- Android Gradle Plugin 8.x, `compileSdk 34`.
- AndroidX enabled (`android.useAndroidX=true`).

**Your app:**

- `minSdk 21` or higher, and Java 8 source and target compatibility.
- Network access to the server over `https://`. Android blocks plain `http://` from API 28
  unless your network security configuration allows the host.
- An **ARM** device or ARM emulator image to scan documents. The scanner (QuickCapture) is
  ARM-only, so an app that uses it limits its ABIs to `arm64-v8a` and `armeabi-v7a`.
- No manifest changes: the SDK's screens and its `INTERNET` and `CAMERA` permissions merge in
  from the SDK package.

---

## Coming soon

The Extrieve OnePlatform SDKs for **Java** and **iOS** are coming soon. Their requirements will be
listed here when they are released.

---

## The network

Every SDK talks to the server over HTTPS (or HTTP where your server allows it). Make sure:

- the server URL resolves and is reachable from the machine or device running your app;
- any proxy or firewall in between lets the traffic through;
- the server's TLS certificate is trusted by the machine or device.

A network problem shows up as `TRANSPORT_ERROR`. See
[How to handle errors](../how-to/07-handle-errors.md).

---

## Next

[Naming across the SDKs](04-naming-across-sdks.md): how one name reads in each language.

[Back to Before you start](README.md)

---

<sub>Document version 1.2.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
