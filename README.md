[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Workmate Nearby Clients UI Widget - Android

## Overview
The Workmate Nearby Clients UI Widget provides a self-contained, reusable UI component for Nearby Client field workflows—including Mappls map rendering centered on the user's current GPS location, configurable search radius visualization, client markers, paginated client cards, search, filtering, and client/task check-in & check-out.

The widget follows a configuration-driven, SDK-managed architecture. The host application only needs to initialize the Workmate SDK, host `MapplsNearbyClientFragment` (with optional `MapplsNearbyClientOptions`), and implement `IMapplsNearbyClientCallback` to handle host-level actions such as selection processing or exiting the screen.

---

## Prerequisites & Setup

### 1. Gradle Repositories & Dependency
Add the Mappls and Workmate Maven repositories in the project's `settings.gradle` / `settings.gradle.kts`:

```groovy
dependencyResolutionManagement {
  repositories {
    mavenCentral()
    maven { url = uri("https://maven.mappls.com/repository/mappls/") }
    maven { url = uri("https://maven.mappls.com/repository/workmate/") }
  }
}
```

Add the Workmate SDK dependency in the module-level `build.gradle`:

```groovy
implementation("com.mappls.sdk:mappls-workmate-nearby-ui:1.0.0~beta1")
```

The widget module (`Workmatesdk-NearbyWidget`, namespace `com.mappls.sdk.workmate.ui.nearby`) is built against `compileSdk 35` with `minSdk 23` and Java/Kotlin 11, and uses view binding and data binding. It brings in the Mappls Map SDK (`com.mappls.sdk:mappls-android-sdk`) along with `workmate-core` and `workmate-apis`, so the host application's `minSdk` must be 23 or higher — note that `workmate-core` itself only requires 21.
### 2. Setup Mappls Keys
Add your API keys to the SDK 
~~~kotlin
MapplsAccountManager.getInstance().restAPIKey = "SET_REST_API_KEY"
MapplsAccountManager.getInstance().mapSDKKey = "SET_MAP_KEY"
MapplsAccountManager.getInstance().atlasClientId = "SET_CLIENT_ID"
MapplsAccountManager.getInstance().atlasClientSecret = "SET_CLIENT_SECRET"
~~~


### 3. Initialise Workmate SDK
Initialise the Workmate SDK
#### Kotlin
~~~kotlin
WorkmateCoreManager.getInstance().initialize(binding.userEmail.text.toString(), object:
    IWorkmateAuthListener {
      override fun onSuccess() {
          //Handle Success
      }

      override fun onError(code: Int, message: String) {
        //Handle Error
      }
})
~~~

### 4. To Open Mappls Nearby Client UI
```kotlin
    // Uses device GPS current location as center by default
    val options = MapplsNearbyClientOptions()

    supportFragmentManager.beginTransaction()
        .replace(
            R.id.fragment_container_view,
            MapplsNearbyClientFragment.newInstance(options)
        )
        .commit()

```
#### `MapplsNearbyClientOptions`
`com.mappls.sdk.workmate.ui.nearby.model.MapplsNearbyClientOptions` is a `@Parcelize` data class with two optional constructor arguments, so it can be created with no arguments at all. By default no coordinates are required — the widget uses the device's current GPS location as the center:

```kotlin
// Defaults: current GPS location, 100 km radius
val options = MapplsNearbyClientOptions()

// Explicit center and radius
val options = MapplsNearbyClientOptions(
    initialLocation = LatLng(28.6139, 77.2090),
    searchRadius = 5_000
)
```

#### Parameter Details
1. `initialLocation (LatLng?)`: Optional initial center location (`com.mappls.sdk.maps.geometry.LatLng`) override. Default: `null` (uses GPS current location, or last known device location if GPS is unavailable).
2. `searchRadius (Int)`: Nearby clients search radius **in metres**. Default: `MapplsNearbyClientOptions.DEFAULT_RADIUS_METERS` = `100000` (100 km).

Both arguments are annotated `@JvmOverloads`, so Java callers can use `new MapplsNearbyClientOptions()`, `new MapplsNearbyClientOptions(latLng)` or `new MapplsNearbyClientOptions(latLng, radius)`.

### 5. Implement the Callback (`IMapplsNearbyClientCallback`)
`com.mappls.sdk.workmate.ui.nearby.callback.IMapplsNearbyClientCallback`. The widget binds automatically in `onAttach`, preferring the parent `Fragment` and falling back to the hosting `Activity` (whichever implements the interface), and releases the reference in `onDetach`. Implement this interface on the host component:

- `onClose()` — **required.**
  - **Role:** Notifies the host application when the user exits the widget via the toolbar back button or system back press from the default browsing state (typically handled by closing the container or calling `finish()`).
- `onClientSelected(client: NearbyClient)` — **optional**, the interface declares an empty default body, so Kotlin hosts may omit it.
  - **Role:** Notifies the host application whenever the user selects a client inside the widget.
  - **Where triggered:** Invoked automatically when the user taps either a **client pin on the map** or a **client card in the carousel** (alongside opening the widget's collapsed client detail bottom sheet).
  - **How utilized:** The host application utilizes this method to receive the selected `NearbyClient` payload and perform its own application-specific handling.

#### `NearbyClient` Callback Payload
`com.mappls.sdk.workmate.ui.nearby.model.NearbyClient`, a `Serializable` data class. Every field is a `String` except `isCheckedIn`.

| Field | Type | Description |
| :--- | :--- | :--- |
| `clientId` | `String` | Unique client identifier. |
| `userId` | `String` | Assigned user ID. |
| `name` | `String` | Client display name. |
| `address` | `String` | Client street/location address. |
| `distance` | `String` | Formatted distance from the active center (e.g., `"1.2 km"`). |
| `lastVisited` | `String` | Formatted date of the last visit to this client. |
| `contactPerson` | `String` | Primary contact name. |
| `email` | `String` | Contact email address. |
| `coordinates` | `String` | Comma-separated `"latitude,longitude"` string (can be used to launch navigation). |
| `createdOn` | `String` | Client creation timestamp/date. |
| `userName` | `String` | Assigned user name. Defaults to `""`. |
| `isCheckedIn` | `Boolean` | Current check-in status of the client. Defaults to `false`; this is the one mutable (`var`) field. |

---

## UI Color, Radius & Font Customization

The widget defines theme tokens in `res/values/colors.xml` and `res/values/dimens.xml`. The host application can override any of these resource names in its own `res/values/` files to match its brand styling:

### Colors (`res/values/colors.xml`)
```xml
<resources>
    <color name="mappls_workmate_nearby_client_ui_primary">#155EFB</color>
    <color name="mappls_workmate_nearby_client_ui_on_primary">#FFFFFF</color>
    <color name="mappls_workmate_nearby_client_ui_text_primary">#212121</color>
    <color name="mappls_workmate_nearby_client_ui_text_secondary">#546988</color>
    <color name="mappls_workmate_nearby_client_ui_card_background">#FFFFFF</color>
    <color name="mappls_workmate_nearby_client_ui_sheet_background">#FFFFFF</color>
    <color name="mappls_workmate_nearby_client_ui_divider">#F0F4F6</color>
    <color name="mappls_workmate_nearby_client_ui_pin_tint">#155EFB</color>
    <color name="mappls_workmate_nearby_client_ui_radius_fill">#155EFB</color>
    <color name="mappls_workmate_nearby_client_ui_radius_stroke">#155EFB</color>
    <color name="mappls_workmate_nearby_client_ui_status_pending_text">#AF7E2F</color>
    <color name="mappls_workmate_nearby_client_ui_status_overdue_text">#A33B4B</color>
</resources>
```

| Color Token | Default | Usage |
| :--- | :--- | :--- |
| `mappls_workmate_nearby_client_ui_primary` | `#155EFB` | Primary actions, active toggles, check-in/out accents, and count badge. |
| `mappls_workmate_nearby_client_ui_on_primary` | `#FFFFFF` | Text/icons rendered on top of `mappls_workmate_nearby_client_ui_primary`. |
| `mappls_workmate_nearby_client_ui_text_primary` | `#212121` | Primary titles, client names, and labels. |
| `mappls_workmate_nearby_client_ui_text_secondary` | `#546988` | Subtitles, secondary metadata, and search/hint icons. |
| `mappls_workmate_nearby_client_ui_card_background` | `#FFFFFF` | Client/task card and control surfaces. |
| `mappls_workmate_nearby_client_ui_sheet_background` | `#FFFFFF` | Persistent bottom sheet surface. |
| `mappls_workmate_nearby_client_ui_divider` | `#F0F4F6` | Hairline dividers between rows and controls. |
| `mappls_workmate_nearby_client_ui_pin_tint` | `#155EFB` | Tint color for client location pins on the map. |
| `mappls_workmate_nearby_client_ui_radius_fill` | `#155EFB` | Search radius circle fill on the map. |
| `mappls_workmate_nearby_client_ui_radius_stroke` | `#155EFB` | Dashed border stroke of the search radius circle. Opacity comes from `mappls_workmate_nearby_client_ui_radius_stroke_alpha`. |
| `mappls_workmate_nearby_client_ui_status_pending_text` | `#AF7E2F` | Text color for `Pending` task status pills. |
| `mappls_workmate_nearby_client_ui_status_overdue_text` | `#A33B4B` | Text color for `Overdue` task status pills. |

### Radius Opacity (`res/values/dimens.xml`)
```xml
<resources>
    <item name="mappls_workmate_nearby_client_ui_radius_fill_alpha" format="float" type="dimen">0.15</item>
    <item name="mappls_workmate_nearby_client_ui_radius_stroke_alpha" format="float" type="dimen">0.8</item>
</resources>
```
---

## Error Codes
The widget surfaces the error codes of the underlying SDK. These are the entries of `com.mappls.sdk.workmate.utils.ErrorCode` (`workmate-core`) in full — codes 1–7 come from initialisation, and 1000–1012 from the workday, client and task flows the widget drives.

| Code | Name | Message |
|------|------|---------|
| 1 | `MISSING_CLIENT_ID` | Missing client id |
| 2 | `MISSING_CLIENT_SECRET` | Missing client secret |
| 3 | `MISSING_EMAIL` | Missing email |
| 4 | `MISSING_USER_INFO` | User not found |
| 5 | `INTOUCH_NOT_INITIALISED` | Intouch not initialised |
| 6 | `PERMISSION_GRANTED_ERROR` | Location Permission not provided |
| 7 | `WORKMATE_SDK_NOT_INITIALISED` | Workmate SDK not initialised call initWorkmateSDK first |
| 1000 | `WORKMATE_SDK_NOT_INITIALISED_WITH_CONFIG` | Workmate not initialised call initialize first          |
| 1001 | `LOCATION_NOT_AVAILABLE` | Location not available                                  |
| 1002 | `INTERNET_NOT_AVAILABLE` | Internet not available                                  |
| 1003 | `WORKDAY_NOT_STARTED` | Workday not started                                     |
| 1004 | `ALREADY_CHECK_IN` | You are already checked in                              |
| 1005 | `CLIENT_ON_HOLD_CHECKIN` | Client is on hold cannot check-in                       |
| 1006 | `CLIENT_RESUME_CHECKIN` | Client is resumed cannot check-in                       |
| 1007 | `CLIENT_NOT_CHECKIN` | Client is not check-in                                  |
| 1008 | `TASK_ON_HOLD_CHECKIN` | Task is on hold cannot check-in                         |
| 1009 | `TASK_RESUME_CHECKIN` | Task is resumed cannot check-in                         |
| 1010 | `TASK_NOT_CHECKIN` | Task is not check-in                                    |
| 1011 | `NO_SYNC_DATA_AVAILABLE` | No sync data available                                  |
| 1012 | `OFFLINE_LIMIT_EXCEED` | Offline Limit Exceeded                                  |

Starting a workday that is already active, and ending one when none is active, are reported outside the enum with code `400` (`"Workday already started"` / `"No workday started"`). See [Error Handling.md](../Error%20Handling.md).

<br><br><br>

For any queries and support, please contact:

[<img src="https://about.mappls.com/images/mappls-logo.svg" height="40"/> </p>](https://about.mappls.com/api/)

Email us at [apisupport@mappls.com](mailto:apisupport@mappls.com)

![](https://www.mapmyindia.com/api/img/icons/support.png)

[Support](https://about.mappls.com/contact/)

Need support? contact us!

<br></br>

<br></br>

[<p align="center"> <img src="https://www.mapmyindia.com/api/img/icons/stack-overflow.png"/> ](https://stackoverflow.com/questions/tagged/mappls-api)[![](https://www.mapmyindia.com/api/img/icons/blog.png)](https://about.mappls.com/blog/)[![](https://www.mapmyindia.com/api/img/icons/gethub.png)](https://github.com/Mappls-api)[<img src="https://mmi-api-team.s3.ap-south-1.amazonaws.com/API-Team/npm-logo.one-third%5B1%5D.png" height="40"/> </p>](https://www.npmjs.com/org/mapmyindia)

[<p align="center"> <img src="https://www.mapmyindia.com/june-newsletter/icon4.png"/> ](https://www.facebook.com/Mapplsofficial)[![](https://www.mapmyindia.com/june-newsletter/icon2.png)](https://twitter.com/mappls)[![](https://www.mapmyindia.com/newsletter/2017/aug/llinkedin.png)](https://www.linkedin.com/company/mappls/)[![](https://www.mapmyindia.com/june-newsletter/icon3.png)](https://www.youtube.com/channel/UCAWvWsh-dZLLeUU7_J9HiOA)

<div  align="center">@ Copyright 2026 CE Info Systems Ltd. All Rights Reserved.</div>

<div  align="center">  <a  href="https://about.mappls.com/api/terms-&-conditions">Terms & Conditions</a> | <a  href="https://about.mappls.com/about/privacy-policy">Privacy Policy</a> | <a  href="https://about.mappls.com/pdf/mapmyIndia-sustainability-policy-healt-labour-rules-supplir-sustainability.pdf">Supplier Sustainability Policy</a> | <a  href="https://about.mappls.com/pdf/Health-Safety-Management.pdf">Health & Safety Policy</a> | <a  href="https://about.mappls.com/pdf/Environment-Sustainability-Policy-CSR-Report.pdf">Environmental Policy & CSR Report</a>

<div  align="center">Customer Care: +91-9999333223</div>
