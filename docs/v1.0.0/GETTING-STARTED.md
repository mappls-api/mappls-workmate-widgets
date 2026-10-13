[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Getting Started & Installation

[Back to Documentation](README.md)

This guide covers setting up the **Workmate Nearby UI Widget** for Android. The Workmate Nearby UI Widget is a self-contained UI module with multiple dependencies, including the core **Workmate SDK** and **Mappls Mapping Platform**.

---

## Prerequisites

Before integrating the widget, ensure your development environment satisfies the following requirements:

- **Android Studio:** Giraffe (2022.3.1) or newer recommended
- **Minimum SDK Version:** Android API Level 21 (Lollipop) or higher
- **Target SDK Version:** Android API Level 34 / 35
- **Java Version:** Java 8 or Java 11+
- **AndroidX:** Project must be migrated to AndroidX (`android.useAndroidX=true` in `gradle.properties`)
- **Workmate Core SDK Account:** A valid Mappls / Workmate developer credential and initialized user session

---

## [Add Repositories]()

Add the Mappls and Workmate Maven repositories to your project's Gradle configuration.

### Below AGP 7.0.0 — Project-level `build.gradle`

```groovy
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://maven.mappls.com/repository/mappls/' }
        maven { url 'https://maven.mappls.com/repository/workmate/' }
    }
}
```

### Above AGP 7.0.0 — `settings.gradle`

```groovy
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven { url 'https://maven.mappls.com/repository/mappls/' }
        maven { url 'https://maven.mappls.com/repository/workmate/' }
    }
}
```

### Kotlin DSL — `settings.gradle.kts`

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://maven.mappls.com/repository/mappls/") }
        maven { url = uri("https://maven.mappls.com/repository/workmate/") }
    }
}
```

---

## [Add the SDK Dependencies]()

In your app-level `build.gradle` (or `build.gradle.kts`), add the Workmate Nearby UI Widget along with the required core Workmate dependency and standard AndroidX UI libraries:

### Groovy (`app/build.gradle`)

```groovy
dependencies {
    // Workmate Core SDK (Required core dependency)
    implementation 'com.mappls.sdk:mappls-workmate:1.4.0'

    // Workmate Nearby UI Widget
    implementation 'com.mappls.sdk.workmate:mappls-workmate-nearby-ui:1.0.0'

    // Required AndroidX Support & UI Libraries
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'androidx.fragment:fragment-ktx:1.6.2'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    implementation 'com.google.android.material:material:1.11.0'
}
```

### Kotlin DSL (`app/build.gradle.kts`)

```kotlin
dependencies {
    // Workmate Core SDK (Required core dependency)
    implementation("com.mappls.sdk:mappls-workmate:1.4.0")

    // Workmate Nearby UI Widget
    implementation("com.mappls.sdk.workmate:mappls-workmate-nearby-ui:1.0.0")

    // Required AndroidX Support & UI Libraries
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("androidx.fragment:fragment-ktx:1.6.2")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")
    implementation("com.google.android.material:material:1.11.0")
}
```

---

## [Manifest Permissions]()

The Workmate Nearby UI Widget displays the current user's position on the map and calculates radial distance to nearby clients. Ensure your `AndroidManifest.xml` includes the necessary location and network permissions:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Required for network communication and map tiles -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <!-- Required for device location display and proximity checks -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

    <application
        android:allowBackup="true"
        android:theme="@style/Theme.MaterialComponents.DayNight.NoActionBar">
        <!-- App components -->
    </application>

</manifest>
```

> **Note:** On Android 6.0 (API level 23) and higher, runtime location permissions (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`) must be requested from the user before launching the widget for full location functionality.

---

## [Quick-Start Example]()

Once dependencies are synced and runtime permissions are granted, you can launch the widget inside any `Activity` or container view:

### Kotlin

```kotlin
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.mappls.sdk.workmate.ui.nearby.MapplsNearbyClientFragment
import com.mappls.sdk.workmate.ui.nearby.model.MapplsNearbyClientOptions
import com.mappls.sdk.workmate.ui.nearby.callback.IMapplsNearbyClientCallback

class NearbyActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_nearby)

        if (savedInstanceState == null) {
            // 1. Configure widget options
            val options = MapplsNearbyClientOptions.Builder()
                .setShowUserLocation(true)
                .setEnableSearch(true)
                .setEnableFilter(true)
                .build()

            // 2. Instantiate fragment with options
            val nearbyFragment = MapplsNearbyClientFragment.newInstance(options)

            // 3. Register callback listener
            nearbyFragment.setNearbyClientCallback(object : IMapplsNearbyClientCallback {
                override fun onClientSelected(clientData: Any?) {
                    // Handle client selection (e.g. view client details)
                }

                override fun onNavigateToClient(clientData: Any?) {
                    // Launch turn-by-turn navigation in host app
                }

                override fun onWidgetExit() {
                    // Close activity or pop backstack
                    finish()
                }

                override fun onError(errorCode: Int, errorMessage: String) {
                    // Handle widget error
                }
            })

            // 4. Attach fragment to container
            supportFragmentManager.beginTransaction()
                .replace(R.id.fragment_container, nearbyFragment)
                .commit()
        }
    }
}
```

For complete API details and advanced customization, see the [Workmate Nearby UI Widget Guide](NEARBY-WIDGET.md).

---

For any queries and support, please contact: 

[<img src="https://about.mappls.com/images/mappls-logo.svg" height="40"/> </p>](https://about.mappls.com/api/)
Email us at [wmsupport@mapmyindia.com](mailto:wmsupport@mapmyindia.com)

![](https://www.mapmyindia.com/api/img/icons/support.png)
[Support](https://about.mappls.com/contact/)
Need support? contact us!

<br></br>
<br></br>

[<p align="center"> <img src="https://cdn.jsdelivr.net/gh/glincker/thesvg@main/public/icons/stack-overflow/default.svg" height="40"/> ](https://stackoverflow.com/questions/tagged/mappls-api)[![](https://www.mapmyindia.com/api/img/icons/blog.png)](https://about.mappls.com/blog/)[<img src="https://cdn.jsdelivr.net/gh/glincker/thesvg@main/public/icons/github/mono.svg" height="40"/> ](https://github.com/mappls-api)[<img src="https://mmi-api-team.s3.ap-south-1.amazonaws.com/API-Team/npm-logo.one-third%5B1%5D.png" height="40"/> </p>](https://www.npmjs.com/org/mapmyindia) 

[<p align="center"> <img src="https://www.mapmyindia.com/june-newsletter/icon4.png"/> ](https://www.facebook.com/Mapplsofficial)[![](https://www.mapmyindia.com/june-newsletter/icon2.png)](https://twitter.com/mappls)[![](https://www.mapmyindia.com/newsletter/2017/aug/llinkedin.png)](https://www.linkedin.com/company/mappls/)[![](https://www.mapmyindia.com/june-newsletter/icon3.png)](https://www.youtube.com/channel/UCAWvWsh-dZLLeUU7_J9HiOA)

<div align="center">@ Copyright 2026 CE Info Systems Ltd. All Rights Reserved.</div>

<div align="center"> <a href="https://about.mappls.com/api/terms-&-conditions">Terms & Conditions</a> | <a href="https://about.mappls.com/about/privacy-policy">Privacy Policy</a> | <a href="https://about.mappls.com/pdf/mapmyIndia-sustainability-policy-healt-labour-rules-supplir-sustainability.pdf">Supplier Sustainability Policy</a> | <a href="https://about.mappls.com/pdf/Health-Safety-Management.pdf">Health & Safety Policy</a> | <a href="https://about.mappls.com/pdf/Environment-Sustainability-Policy-CSR-Report.pdf">Environmental Policy & CSR Report</a>

<div align="center">Customer Care: +91-9999333223</div>
