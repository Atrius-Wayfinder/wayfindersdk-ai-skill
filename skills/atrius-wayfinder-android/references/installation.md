# Installation and project setup (Android SDK 4.2.10)

Adds `com.locuslabs:locuslabs-android-sdk:4.2.10` to an app: toolchain requirements, Maven repository and deploy token, Gradle (KTS and Groovy), Application-class initialisation, manifest, and permissions.

Sources:
- https://docs.atrius.com/docs/getting-started-1
- https://docs.atrius.com/docs/minimum-hardware-software-requirements-1
- https://docs.atrius.com/docs/sdk-installation-1
- https://docs.atrius.com/docs/sdk-reference-docs-1
- SDK 4.2.8 source and the published 4.2.8 AAR/Gradle module metadata (the build requirements below come from these)

## 1. Requirements (confirmed by Atrius for 4.2.8)

| Item | Requirement | Notes |
|---|---|---|
| `minSdk` | **24** (Android 7.0) | AAR manifest `minSdkVersion 24` |
| `compileSdk` | **37** | The published AAR declares `minCompileSdk=37`; the build fails below 37 (`checkAarMetadata`). |
| `targetSdk` | Your choice. Atrius tests against 37 | Targeting 36+ means predictive back is on, so handle back through `OnBackPressedDispatcher` (see displaying-the-map.md). |
| Android Gradle Plugin | **8.9.1 or newer**, and it must support compileSdk 37 | The SDK forces `androidx.activity:activity:1.13.0`, which declares `minAndroidGradlePluginVersion=8.9.1`. Atrius builds 4.2.10 with AGP 9.0.1 and Gradle 9.5.0. |
| Kotlin | **2.1.0 or newer** (2.2.x recommended) | SDK classes carry Kotlin metadata 2.2.0, and the SDK pulls in `kotlin-stdlib 2.2.10`. Kotlin 2.1 reads 2.2 metadata; 1.x and 2.0 fail with "incompatible version of Kotlin". |
| JDK / bytecode | Run Gradle on **JDK 21** | SDK classes are Java 21 bytecode (class version 65). `javac` on JDK 17 cannot read them, so any Java source that references SDK classes fails to compile. Android Studio's bundled JBR 21 works. |
| Core library desugaring | Not required | AAR metadata says `coreLibraryDesugaringEnabled=false` |
| Device | Phones, **portrait**. Tablets not supported | BLE hardware only matters if *your* positioning provider uses beacons |
| Network | Internet on first load of each venue, unless you bundle a map pack | See venue-data-and-headless.md |

Transitive libraries you will inherit (4.2.8): MapLibre Android `org.maplibre.gl:android-sdk:11.13.5`, Retrofit 2.9.0 + Gson, Room 2.7.2, Glide 4.15.1, WorkManager 2.10.0, AndroidX Fragment 1.8.5, AppCompat 1.7.0, Material 1.12.0, kotlinx-coroutines 1.8.0. The module also publishes dependency *constraints*, including `androidx.activity` 1.13.0, `okhttp` 4.12.0, `okio` 3.17.0 and `kotlin-stdlib` ≥ 2.1.21. If the app already uses a different MapLibre or Mapbox GL version, expect version conflicts.

## 2. The GitLab deploy token

The SDK is hosted in a GitLab Maven registry that needs a deploy token in the `Deploy-Token` header. Atrius publishes the token, so it is **not a secret** and can be committed:

```properties
# gradle.properties (project or ~/.gradle/)
gitLabDeployToken=uyYcyrT7LQiJ7HLH8z6A
```

Without it, Gradle gets `401 Unauthorized` from gitlab.com.

Some AI tools' safety checks block writing anything that looks like a credential into a file. If yours does, ask the user to add the `gitLabDeployToken=…` line to `gradle.properties` themselves. Don't build with a placeholder token, because a clean checkout then fails to resolve the SDK.

## 3. Repositories (settings file)

Put the repository in `dependencyResolutionManagement`. Projects that still declare repositories in a top-level `build.gradle` `allprojects { repositories { … } }` block should add the same `maven { … }` entry there instead.

### Kotlin DSL: `settings.gradle.kts`

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven {
            name = "GitLab"
            url = uri("https://gitlab.com/api/v4/groups/locuslabs/-/packages/maven")
            credentials(HttpHeaderCredentials::class) {
                name = "Deploy-Token"
                value = providers.gradleProperty("gitLabDeployToken").orNull
                    ?: error("Missing gitLabDeployToken in gradle.properties")
            }
            authentication {
                create<HttpHeaderAuthentication>("header")
            }
        }
    }
}

rootProject.name = "MyApp"
include(":app")
```

### Groovy DSL: `settings.gradle`

```groovy
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven {
            url "https://gitlab.com/api/v4/groups/locuslabs/-/packages/maven"
            name "GitLab"
            credentials(HttpHeaderCredentials) {
                name = 'Deploy-Token'
                value = gitLabDeployToken      // from gradle.properties
            }
            authentication {
                header(HttpHeaderAuthentication)
            }
        }
    }
}
```

JitPack is **not** needed: the SDK resolves all of its dependencies from `google()` and `mavenCentral()`. Older docs listed `maven { url 'https://jitpack.io' }`; existing projects can remove it.

## 4. Dependency (module `build.gradle(.kts)`)

### Kotlin DSL

```kotlin
android {
    compileSdk = 37
    defaultConfig {
        minSdk = 24
        targetSdk = 37 // or your current target
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17 // 17 or 21; the toolchain itself must be JDK 21
        targetCompatibility = JavaVersion.VERSION_17
    }
}
// Kotlin JVM target: keep it equal to compileOptions.targetCompatibility
// (kotlin { compilerOptions { jvmTarget.set(JvmTarget.JVM_17) } } or kotlinOptions { jvmTarget = "17" })

dependencies {
    implementation("com.locuslabs:locuslabs-android-sdk:4.2.10")
}
```

### Groovy

```groovy
android {
    compileSdk 37
    defaultConfig { minSdk 24 }
}
dependencies {
    implementation 'com.locuslabs:locuslabs-android-sdk:4.2.10'
}
```

### Version catalog (optional)

```toml
# gradle/libs.versions.toml
[versions]
wayfinder = "4.2.10"
[libraries]
wayfinder-sdk = { module = "com.locuslabs:locuslabs-android-sdk", version.ref = "wayfinder" }
```

Then use `implementation(libs.wayfinder.sdk)`.

## 5. Initialise in a custom `Application`

Initialise in `Application.onCreate()`, not in an Activity. Background work, such as the WorkManager analytics sync and restored fragments after process death, can run before any Activity's `onCreate`, and every SDK entry point calls `requireApplicationContext()` / `requireAccountID()`.

```kotlin
import android.app.Application
import com.locuslabs.sdk.llpublic.LLConfiguration

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        val config = LLConfiguration.singleton
        config.applicationContext = applicationContext   // FIRST: other setters need it
        config.accountID = BuildConfig.WAYFINDER_ACCOUNT_ID // ask the user for their account ID
        // Optional global options (see theming-and-ui.md / displaying-the-map.md), e.g.:
        // config.enableWorldView = false
    }
}
```

```java
// Java
LLConfiguration.Companion.getSingleton().setApplicationContext(getApplicationContext());
LLConfiguration.Companion.getSingleton().setAccountID("<ACCOUNT_ID>");
```

- `accountID` cannot be set to `null`; that throws `IllegalArgumentException`. The setter also does blocking work on its first change, generating an install ID.
- **Account ID:** ask the user for theirs. `A11F4Y6SZRXH4X` is Atrius's **public demo account (testing only)**. It contains sample venues such as `lax` and must never ship. You can expose the real ID through `buildConfigField` or a resource. An account ID is not a secret like the deploy token, but keep it configurable.
- `LLConfiguration` and `LLDependencyInjector` are **process-wide singletons**. Their settings apply to every map instance.

## 6. Manifest

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- REQUIRED: download map data -->
    <uses-permission android:name="android.permission.INTERNET" />
    <!-- REQUIRED in practice: without it the SDK's connectivity check always reports
         "offline", so first-time venue downloads fail -->
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <application
        android:name=".MyApplication"
        android:allowBackup="true"
        android:supportsRtl="true"
        android:theme="@style/Theme.MyApp"> <!-- AppCompat/MaterialComponents theme if the host is AppCompatActivity -->

        <activity
            android:name=".MapActivity"
            android:exported="false"
            android:windowSoftInputMode="adjustNothing" />
    </application>
</manifest>
```

- The SDK's own manifest declares **no permissions**, so you must declare them.
- `android:exported` is mandatory on targetSdk 31+ for any activity with an intent-filter. The docs sample omits it.
- `windowSoftInputMode="adjustNothing"` is what the docs and Atrius's own test app use for the map screen. The SDK manages the keyboard over its bottom sheets.
- `allowBackup="true"` keeps the analytics `installID` across reinstalls. To back up only that data, include the shared-preferences file `ll_shared_preferences_file_version_2.xml` in your backup rules. The version number may change in future SDK releases.
- **Location and Bluetooth permissions are *not* needed by the SDK.** 4.2.10 has no built-in positioning engine. The blue dot comes only from `LLLocusMapsFragment.setCurrentLocation(...)`, which your app calls. Declare location/BLE permissions only if your chosen positioning provider needs them. See user-location-and-positioning.md. The docs' manifest lists `BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` and `RECEIVE_BOOT_COMPLETED`. Those entries are legacy: `RECEIVE_BOOT_COMPLETED` stopped being needed in SDK 3.1.0, and location stopped being required in 3.1.7.
- The SDK requests **no runtime permissions**.

## 7. R8 / ProGuard

The AAR ships consumer rules automatically, so you add nothing. What they do:
- `-keep class com.locuslabs.sdk.** { *; }`, plus Retrofit and Glide rules.
- **No log stripping since 4.2.9.** Through 4.2.8 the consumer rules carried `-assumenosideeffects class android.util.Log { d, e, i, w }`, which stripped `Log.d/e/i/w` from your **whole app** in minified builds. That rule is removed. The SDK keeps its own logging out of release builds at compile time, so the published AAR has no `android.util.Log` calls and writes nothing to logcat, minified or not. On 4.2.8, `Log.println(...)` and `Log.v` were not stripped; no workaround is needed on 4.2.9+.

## 8. Verify the installation

1. Run a Gradle sync. A `401`/`403` error means the token is missing or wrong. "Could not find com.locuslabs…" means the repository is missing from the settings file.
2. `minCompileSdk (37) … is greater than this module's compileSdk` means you must raise `compileSdk` to 37.
3. "Module was compiled with an incompatible version of Kotlin … metadata is 2.2.0" means you must upgrade the Kotlin plugin to 2.1 or newer.
4. "class file has wrong version 65.0" means Gradle is not running on JDK 21.
5. At runtime, check the SDK version with the `about:` search. Since 4.2.9 the SDK writes nothing to logcat (on 4.2.8 debug builds showed `Atrius Wayfinder Android SDK |4.2.8| received applicationContext`).

## Pitfalls

- Copying old docs' `compileSdk 35` / "Kotlin 1.6.10" leads to a build failure on 4.2.10.
- Leaving out `ACCESS_NETWORK_STATE` makes the SDK always think it is offline.
- Setting `accountID` before `applicationContext` breaks the analytics setup, which needs the context.
- Initialising inside an Activity leads to crashes or "must be set before calling any LocusMaps Android SDK APIs" after process death.
- Shipping the demo account `A11F4Y6SZRXH4X`.
- Expecting Gradle to handle the "Choose Groovy" step in the docs. Both DSLs work; most new projects use KTS (section 3).
