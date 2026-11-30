<a href="https://www.extrieve.com/"><img src="../images/extrieve-logo.svg" alt="Extrieve" width="120"></a>

# How to Use the Built-in Screens (Android)

Put the whole Extrieve OnePlatform app (sign-in, Home, work lists, the maker form, the checker's
review and the AI Maker) inside your Android app with one call.

[Back to the how-to guides](README.md)

**Before you start**

- [Prerequisites](../prerequisites/README.md): what to have ready before you write code.
- [Access and accounts](../prerequisites/02-access-and-accounts.md): the server URL, tenant, a user
  login, and the licences this page uses.
- [Environment](../prerequisites/03-environment.md): the Android versions and tools.
- [The big picture](../prerequisites/01-concepts/01-big-picture.md),
  [Workflow](../prerequisites/01-concepts/07-workflow.md) and [Cases](../prerequisites/01-concepts/08-cases.md):
  what the screens show.

> **Android only.** The built-in screens are part of the Extrieve OnePlatform SDK for Android. The
> SDK for **.NET has no screens**: your app draws everything and calls the SDK for the data. On
> .NET, start with [How to set up the SDK](01-set-up-the-sdk.md). Built-in screens for iOS will come
> with the Extrieve OnePlatform SDK for iOS, which is **coming soon**.

---

## 1. Choose: built-in screens or your own

| | Built-in screens | Your own screens (headless) |
|---|---|---|
| What you write | A configuration and one `PowerFlowUi.launch…` call. | Every screen. The SDK gives you data. |
| Look and flow | The SDK's design and wording, under its own theme. | Yours. |
| Document scanning, AI Maker, Aadhaar masking | Included. | Not included: the AI reading is part of the screens only. |
| Where to read next | This page. | [Set up the SDK](01-set-up-the-sdk.md), then [create a case](03-create-a-case.md). |

You can mix both. Put a tile for one of your own screens on the SDK's Home, and give that screen
the session the SDK signed in (see [step 7](#7-add-your-own-screens-to-home)).

---

## 2. Add the SDK

The SDK is one Android library. Its screens, their permissions (`INTERNET`, `CAMERA`) and its
file provider merge into your app from it: you add no manifest entries.

**a. Repositories.** In `settings.gradle`:

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://expack.extrieve.in/maven/' }   // Extrieve OnePlatform SDK, QuickCapture
    }
}
```

**b. The dependency.** In `app/build.gradle`:

```groovy
dependencies {
    implementation 'com.extrieve.powerflow:PowerFlowSDK:27.0.0'
}
```

That one line brings the libraries the SDK uses with it. If Extrieve gave you the file
`powerflow-sdk-27.0.0-standalone.aar` instead, copy it into `app/libs/` and list those libraries
yourself:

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
    implementation 'com.extrieve.quickcapture:QCv4_PLUS:4.3.1'
}
```

The SDK already contains the platform core. Do **not** add `com.extrieve:powerflowcore` or
`org.json:json` as well.

**c. Android settings.** In the same file:

```groovy
android {
    defaultConfig {
        minSdk 21
        vectorDrawables.useSupportLibrary = true
        ndk { abiFilters 'arm64-v8a', 'armeabi-v7a' }   // the scanner is ARM-only
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}
```

To try **Scan**, use an ARM device or an ARM emulator image.

---

## 3. Set the licences and keys

Set these **once, at start-up**, for example in your `Application` class, before any screen
opens. The values come from Extrieve. The SDK carries none of them: keep them out of source
control (for example in `~/.gradle/gradle.properties`), read them into your own `BuildConfig`,
and pass them here.

| Call | Turns on | Without it |
|---|---|---|
| `PowerFlowUi.setDocumentScanLicense(licence)` | **Scan**: the QuickCapture camera scanner. The licence is issued for your app's application id. | Scan may report an invalid licence. **Take photo** and **Choose file** still work. |
| `PowerFlowUi.setDocumentAi(null, apiKey)` | The **AI Maker** reading documents. The first argument is not used: pass `null`. | The AI Maker opens, says *"Document reading is not set up in this app. Fill the form in by hand."*, and the user types every value. |
| `PowerFlowUi.setAadhaarMaskLicense(licence)` | Aadhaar masking without a watermark (see [step 8](#aadhaar-masking)). | Masking still works, with a demo watermark. |

```java
import android.app.Application;

import com.extrieve.powerflow.sdk.ui.PowerFlowUi;

public class MyApp extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        PowerFlowUi.setDocumentScanLicense(BuildConfig.QUICKCAPTURE_LICENCE);   // YOUR_QUICKCAPTURE_LICENCE
        PowerFlowUi.setDocumentAi(null, BuildConfig.DOCAI_API_KEY);             // YOUR_DOCUMENTAI_KEY
        PowerFlowUi.setAadhaarMaskLicense(BuildConfig.SPLICERAI_LICENCE);       // YOUR_SPLICERAI_LICENCE
    }
}
```

Declare the build fields in your app's `build.gradle`, and register the class in
`AndroidManifest.xml` with `android:name=".MyApp"` on `<application>`:

```groovy
android {
    defaultConfig {
        buildConfigField "String", "QUICKCAPTURE_LICENCE", "\"${project.findProperty('quickCaptureLicence') ?: ''}\""
        buildConfigField "String", "DOCAI_API_KEY", "\"${project.findProperty('docaiApiKey') ?: ''}\""
        buildConfigField "String", "SPLICERAI_LICENCE", "\"${project.findProperty('spliceraiLicence') ?: ''}\""
    }
    buildFeatures { buildConfig true }
}
```

---

## 4. Describe the server and launch a flow

Every flow starts from a `PowerFlowConfig` with the server URL and the tenant name. The other
settings have defaults that suit almost every app.

```java
import com.extrieve.powerflow.sdk.core.PowerFlowConfig;

PowerFlowConfig config = PowerFlowConfig.builder()
        .serverBaseUrl("https://host/powerflow")   // required
        .tenantName("YOUR_TENANT")                 // the tenant name
        .build();
```

| Setting | Default | Meaning |
|---|---|---|
| `serverBaseUrl` | none | **Required.** `build()` throws `IllegalArgumentException` when it is missing or blank. |
| `tenantName` | `""` | The tenant name. The sign-in screen will not sign in with an empty one. |
| `agentId` / `agentName` | `2` / `"WavesWeb"` | The agent the session opens as. Leave them: the screens choose the maker or checker after sign-in. |
| `connectTimeoutMs`, `readTimeoutMs` | `30000` | Network timeouts, in milliseconds. |
| `debugLogging` | `false` | `true` logs every request and response to Logcat (tag `PowerFlowHttp`). Development only. |

The config only fills in the sign-in screen: the user can change the server and tenant under
**Settings** before signing in.

### The launchers

All launchers are static methods on `PowerFlowUi` (`com.extrieve.powerflow.sdk.ui`). Call them on
the main thread. Each opens the SDK's screens and reports back once, when they close, through an
`ActivityResultLauncher<Intent>` that your activity registers.

| Launcher | What the user sees | What comes back |
|---|---|---|
| `launchMaker` | Sign in → Terms when needed → *Choose your agent* when the user holds more than one → Home: New case, work categories, AI Maker, My Bucket, Stages, and the checker's review. | `RESULT_OK` with the **last** case created from New case, a work category or AI Maker, when the user leaves with Back; else `RESULT_CANCELED`. |
| `launchReview` | Sign in → Terms when needed → the reviewing agent (asked only when there are several) → Home on that agent, with its stages and the review screen. | `RESULT_CANCELED` when the user leaves; `RESULT_ERROR` when the account holds no reviewing agent. |
| `launchWorkflow` | Sign in → the classic Create Case form, once. | `RESULT_OK` with the case, `RESULT_CANCELED`, or `RESULT_ERROR`. |
| `launchLogin` | The sign-in screen alone. The session stays open inside the SDK. | `RESULT_OK` with the session and the login id, or `RESULT_CANCELED`. |
| `launchHome` | Home, in the session `launchLogin` opened. No launcher argument. | Nothing. With no session open, Home closes at once. |
| `launchCreateCase` | The classic Create Case form, in the session `launchLogin` opened. It signs out when it closes. | `RESULT_OK` with the case, `RESULT_CANCELED`, or `RESULT_ERROR` "No active session. Please log in first." |

`launchMaker`, `launchReview` and `launchWorkflow` have an overload that pre-fills the sign-in
screen with a login id and a password; pass `null` to leave a field empty. They sign in and sign
out by themselves. `launchLogin` keeps its session open for `launchHome` and `launchCreateCase`;
it shows no terms or agent screen, so check `SI_MUST_ACCEPT_TERMS` in its result yourself.

Reworks and checker decisions are made on the server and are **not** reported to your app.

```java
import android.app.Activity;
import android.content.Intent;
import android.os.Bundle;

import androidx.activity.result.ActivityResult;
import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AppCompatActivity;

import com.extrieve.powerflow.sdk.core.PowerFlowConfig;
import com.extrieve.powerflow.sdk.ui.PowerFlowUi;

public class MainActivity extends AppCompatActivity {

    // Register as a field (or in onCreate): Android does not allow it after the activity starts.
    private final ActivityResultLauncher<Intent> platform = registerForActivityResult(
            new ActivityResultContracts.StartActivityForResult(), this::onPlatformResult);

    // Call this from your button.
    void openPlatform() {
        PowerFlowConfig config = PowerFlowConfig.builder()
                .serverBaseUrl("https://host/powerflow")
                .tenantName("YOUR_TENANT")
                .build();

        PowerFlowUi.launchMaker(this, config, platform);
        // Pre-filled: PowerFlowUi.launchMaker(this, config, "a.sample", null, platform);
        // A reviewer: PowerFlowUi.launchReview(this, config, platform);
    }

    private void onPlatformResult(ActivityResult result) { /* see step 5 */ }
}
```

<p>
  <img src="images/01-login.png" width="240" alt="Sign-in screen">
  <img src="images/02-choose-agent.png" width="240" alt="Choose your agent">
  <img src="images/03-home-maker.png" width="240" alt="Home screen, working as Maker">
</p>

---

## 5. Read the result

| Code | Value | Meaning |
|---|---|---|
| `Activity.RESULT_OK` | `-1` | Success. The extras hold the case and the session. |
| `Activity.RESULT_CANCELED` | `0` | The user backed out, or nothing was created. No extras. |
| `RESULT_ERROR` | `1` | The flow failed and closed. `ERROR_MESSAGE` says why. |

`RESULT_ERROR` is not a public constant, and neither are the extra keys: declare them in your app.
Every key starts with `com.extrieve.powerflow.sdk.ui.extra.`.

| Key (after the prefix) | Type | Set by | Holds |
|---|---|---|---|
| `CR_CASE_ID` | String | `launchMaker`, `launchWorkflow`, `launchCreateCase` | The case id the user saw, e.g. `REC-2026-0042`. Use it to identify the case. |
| `CR_WORK_ID` | long | same | The server's work id. Can be `0`. Its presence marks a case result. |
| `CR_QUEUE_NAME` | String | same | The queue the case was sent to. Can be `null`. |
| `CR_STATUS` | String | same | The server's status for the write, e.g. `"SUCCESS"`. |
| `SI_SESSION_KEY` | String | `launchMaker`, `launchWorkflow`, `launchLogin` | The session key. Treat it as a secret: never log it. |
| `SI_DISPLAY_NAME` | String | same | The user's display name. |
| `SI_AGENT_NAME` | String | same | The agent the user signed in under. |
| `SI_MUST_ACCEPT_TERMS` | boolean | same | `true` when terms consent is still pending. Normally `false`. |
| `LOGIN_ID` | String | `launchLogin` | The login id the user typed. |
| `ERROR_MESSAGE` | String | `launchReview`, `launchWorkflow`, `launchCreateCase` (with code `1`) | Why the flow failed. |

```java
private static final String EXTRA = "com.extrieve.powerflow.sdk.ui.extra.";
private static final int RESULT_ERROR = 1;

private void onPlatformResult(ActivityResult result) {
    Intent data = result.getData();
    if (result.getResultCode() == Activity.RESULT_OK && data != null
            && data.hasExtra(EXTRA + "CR_WORK_ID")) {
        String caseId = data.getStringExtra(EXTRA + "CR_CASE_ID");
        String queue = data.getStringExtra(EXTRA + "CR_QUEUE_NAME");
        Log.d(TAG, "Created " + caseId + " in " + queue);   // Created REC-2026-0042 in Checker
    } else if (result.getResultCode() == RESULT_ERROR && data != null) {
        Log.d(TAG, "Failed: " + data.getStringExtra(EXTRA + "ERROR_MESSAGE"));
    } else {
        Log.d(TAG, "Closed without a new case");
    }
}
```

---

## 6. What the user sees

- **Sign in.** Login id and password, with **Remember me on this device**. **Settings** shows the
  server and tenant from your configuration, which the user can change. When the server says the
  password must change, a screen sends the user to the web portal to change it. The terms are
  accepted as part of sign-in; a terms screen appears only when that fails.
- **Choose your agent.** A user with more than one agent picks the one to work as. On Home, the
  **Working as** chip switches agent later.
- **Home.** The greeting, **My Bucket**, **Stages**, the work categories, **AI Maker**,
  **New case**, a button to check for configuration changes, and **Sign out**. While a reviewing
  agent works, the maker's parts are hidden.
- **Work lists.** The cases waiting in My Bucket or at a stage, with search. A maker
  opens a case to rework it; a reviewer opens it in the review screen. **View details** shows a
  case read-only, without locking it.
- **New case.** Pick a category; the form is the category's entry stage, drawn from the
  [schema](../prerequisites/01-concepts/03-schema.md). **Document Info** holds a card per document type
  (**Scan** or **Attach**), **Record Info** the fields and checklists. Required fields are starred,
  dropdowns are filled from [masters](../prerequisites/01-concepts/05-masters.md), dates and times open
  a calendar and a clock. Each footer button is one of the stage's actions. **Submit** checks the
  whole form first and names every problem. When a conditional route matches, the user chooses
  the next stage before anything is sent.
- **Rework.** A maker corrects a case that was sent back, then sends it on or saves it as a draft.
- **Review.** The case is locked and shown read-only in tabs: Details, Documents, Remarks. Each
  action (such as **Approve** or **Reject**) asks for a reason, which is required to send
  a case back, and goes with the case as a remark. Leaving without a decision puts the case back.
- **Form updated.** If an administrator changed the form or its routing meanwhile, nothing is
  sent and the user submits again.

<p>
  <img src="images/04-new-case-documents.png" width="240" alt="New case, Document Info tab">
  <img src="images/06-switch-agent.png" width="240" alt="Switching agent from Home">
  <img src="images/09-checker-details.png" width="240" alt="Review screen, Details tab">
  <img src="images/12-checker-reject-sheet.png" width="240" alt="Rejecting a case asks for a reason">
</p>

The screens do not apply a field's custom conditions or scripts set up in the Admin Module; only
the stage rules shape the form (see [The schema](../prerequisites/01-concepts/03-schema.md#what-the-schema-does-not-cover)).

---

## 7. Add your own screens to Home

Put a tile for one of your own activities on the SDK's Home, in the maker's section under AI
Maker. A tap starts your activity on top of Home; when it finishes, the user is back on Home.
Register tiles before launching, for example in `Application.onCreate`. `clearHomeActions()`
removes them all.

```java
PowerFlowUi.addHomeAction("Retail Loans", "Consumer finance at the counter",
        R.drawable.ic_loans, RetailLoanActivity.class);   // 0 for the default icon
```

In that activity, `PowerFlowUi.getSessionClient()` gives the client the SDK's screens signed in,
for the headless calls of the other guides. Read it again in each `onCreate`: it is `null` when no
one is signed in. **Never** call `close()` or `logout()` on it; the SDK ends the session itself.

```java
@Override
protected void onCreate(Bundle state) {
    super.onCreate(state);
    PowerFlowClient client = PowerFlowUi.getSessionClient();
    if (client == null) { finish(); return; }   // nobody is signed in
    // client.getCategoriesBlocking(), client.submitMakerCaseBlocking(...): off the main thread
}
```

---

## 8. The AI Maker

The **AI Maker** creates a case like **New case**, with one difference: when the user scans or
attaches a document, the Extrieve DocumentAI service reads it and types what it finds into the
form. The user checks the values, corrects anything misread, and submits.

```
 user scans or         the document goes      DocumentAI reads    the mapping turns the     the values are
 attaches a       ->   to the DocumentAI  ->  it and returns  ->  AI's names into the  ->   typed into the
 document              service                fields              form's fields             form
```

### What the user sees

1. On Home, tap **AI Maker**. Only makers see it.
2. Pick the category and tap **Next**. The form opens on **Document Info**, as for a new case.
3. Scan or attach a document. The card says *"Reading the document…"* while it is read.
4. The values fill themselves in: the document's own fields, and case fields in **Record Info**.
   A message says how many, for example *"Prefilled 6 field(s) from Pan card india"*.
5. The user checks each value against the document. Dates are already in the field's format;
   amounts lose their digit grouping (`1,00,000` reads `100000`). A value that breaks the field's
   rules is marked red: for a date, pick it again with the calendar.
6. The user taps **Submit**. The case is created exactly as from **New case**.

<p>
  <img src="images/13-ai-maker-category.png" width="240" alt="AI Maker: select a work category">
</p>

### What an administrator sets up

Once, in the Admin Module. No app change is needed.

| What | Where | Why |
|---|---|---|
| A record named after the category, for example *Retail Loans* | The **Schema Fields Mapping** master | Without it, the category opens in the AI Maker but nothing is read. |
| One entry per document type to read | That record's document mapping: the document type (*PAN Card*), the AI's kind of document (`PAN_CARD_INDIA`), and which AI field goes into which form field | A document type with no entry is captured but not read. |
| Optionally, case fields filled from a document | That record's case field mapping | Fills **Record Info** too. |
| The AI's kind of document | The DocumentAI service | The service reads only the kinds it has configured. |

Use the same mapping and DocumentAI service as your web application's AI mode: a document the web
reads, the SDK reads too.

### Aadhaar masking

After an Aadhaar card is captured, its sheet shows **Mask Aadhaar number**, on by default. The
masking runs **on the device**, with Extrieve SplicerAI: the first eight digits are hidden, and
only the masked copy is shown and uploaded. If no number is found on a page, a masking screen
lets the user mask it by hand. The user can turn masking off, unless the document type requires
it in the Admin Module.

SplicerAI needs Google Play services, so it is not inside the SDK. To turn masking on, add this
one line, from the same Extrieve repository as the SDK:

```groovy
dependencies {
    implementation 'com.extrieve.splicer.aisdk:SplicerAIv2:2.0.30'   // 2.0.30 or later
}
```

Write it **without** `@aar`: that form leaves out what SplicerAI needs, and masking then fails.
Without SplicerAI, the sheet says masking is not available and the original is uploaded. Without
its licence ([step 3](#3-set-the-licences-and-keys)), the masked image carries a demo watermark.

### When a document is not read

The screen says *"Couldn't read the document. Please try again."*, or the card says
*"Captured — could not be read"*. To see why, filter Logcat by the tag `PowerFlowMaker` and look
for **AI extraction failed**.

| You see | Cause | Fix |
|---|---|---|
| `DocumentAI has no API key` | `setDocumentAi` was not called, or with an empty key. | Set the key at start-up ([step 3](#3-set-the-licences-and-keys)). |
| `HTTP 401 ... Invalid API key` | The key is wrong. | Use the key Extrieve issued. |
| `HTTP 400 ... Unknown document type: 'X'` | The mapping names a kind of document the service does not have. | Configure it on the service, or correct the mapping. |
| Nothing at all; the card just says *Captured* | The category has no mapping record, or no entry for this document type. | Add it in the Admin Module (above). |
| *"No fields to fill from this document."* | The document was read, but no AI field matched a form field. | Check the field names in the mapping against the form's fields. |

The AI reading is part of the built-in screens only. From your own screens, put the values your
own reader finds into the case yourself, as in [How to create a new case](03-create-a-case.md).

---

## 9. Host-app requirements

| | |
|---|---|
| Manifest | Nothing to add. The screens, the `INTERNET` and `CAMERA` permissions and the file provider merge in from the SDK. |
| Camera | Asked the first time the user taps **Scan**. Refusing still lets the user take a photo or choose a file. No storage permission is asked. |
| Plain `http://` servers | Android blocks plain HTTP from API 28. Use `https://`, or allow the host in your network security configuration for testing. |
| Emulator | The scanner is ARM-only: use an ARM device or ARM emulator image. |
| Activity | One that can call `registerForActivityResult`, such as an `AppCompatActivity`. |
| Theme | The screens run under the SDK's own theme, not your app's. Rotation keeps what the user typed. |
| Release builds | The SDK carries its own R8 rules; nothing to add. |

---

## Next

- [How to set up the SDK](01-set-up-the-sdk.md): the headless route, for your own screens.
- [How to create a new case](03-create-a-case.md): the same form, from your own code.
- [How to read the cases in a queue or stage](04-read-cases.md)
- [How to handle errors](07-handle-errors.md)
- Related products: [QuickCapture](https://github.com/ExtrieveTechnologies/QuickCapture) for
  document scanning, and [SplicerAI](https://github.com/ExtrieveTechnologies/SplicerAi) for KYC
  data extraction and Aadhaar masking.

[Back to the how-to guides](README.md)

---

<sub>Document version 1.2.4 · © 1996–2026 [Extrieve Technologies Pvt. Ltd.](https://www.extrieve.com/) All rights reserved. · [Developer support](mailto:devsupport@extrieve.com)</sub>
