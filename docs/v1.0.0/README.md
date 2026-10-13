[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Workmate Nearby UI Widget v1.0.0 — Android

**Technical High-Level Design Document — LTFS & IDFC**

Field-force Nearby Client UI Widget for Android Applications.

The **Workmate Nearby UI Widget** provides a complete, reusable UI component for Nearby Client functionality, including map rendering, client listing, search, filtering, and client selection. Built on top of the Mappls Mapping Platform and Workmate Core SDK, this widget enables distributed field teams to locate, inspect, and interact with nearby clients seamlessly.

The Workmate Nearby UI Widget has multiple dependencies, including the core dependency on Workmate SDK.

---

## [Table of Contents]()

### Setup & Integration
- [Getting Started & Installation](GETTING-STARTED.md)

### Widget Specification & Reference
- [Workmate Nearby UI Widget Guide](NEARBY-WIDGET.md)
  - [3. SDK Components and Responsibilities](NEARBY-WIDGET.md#3-sdk-components-and-responsibilities)
    - [3.1 MapplsNearbyClientFragment](NEARBY-WIDGET.md#31-mapplsnearbyclientfragment)
    - [3.2 MapplsNearbyClientOptions](NEARBY-WIDGET.md#32-mapplsnearbyclientoptions)
    - [3.3 IMapplsNearbyClientCallback](NEARBY-WIDGET.md#33-imapplsnearbyclientcallback)
  - [4. Integration Flow & Code Examples](NEARBY-WIDGET.md#4-integration-flow)
    - [Kotlin Implementation](NEARBY-WIDGET.md#kotlin-implementation)
    - [Java Implementation](NEARBY-WIDGET.md#java-implementation)
  - [5. Responsibility Matrix](NEARBY-WIDGET.md#5-responsibility-matrix)
  - [6. Error Handling and Lifecycle](NEARBY-WIDGET.md#6-error-handling-and-lifecycle)
  - [7. Conclusion](NEARBY-WIDGET.md#7-conclusion)

---

## 1. Overview

The Workmate Nearby UI Widget provides a complete, reusable UI component for Nearby Client functionality, including map rendering, client listing, search, filtering, and client selection.

The widget is responsible for managing the complete widget flow internally. The customer application (LTFS/IDFC) only needs to initialize and display the widget by providing the required configuration through `MapplsNearbyClientOptions`.

Once the user completes an interaction or triggers a supported action, the widget communicates the relevant information back to the customer application through `IMapplsNearbyClientCallback`. The customer application is responsible for handling the callback and performing any application-specific business logic.

This approach minimizes integration effort and avoids requiring the customer application to implement individual widget components or manage the internal flow.

---

## 2. Architecture and Responsibilities

The integration follows a configuration-driven, SDK-managed architecture.

```mermaid
flowchart TD
    A["<div style='text-align:center;'><b>Customer Application (LTFS / IDFC)</b><br/><br/>Provides configuration, launches the widget, and handles callbacks</div>"]
    B["<div style='text-align:center;'><b>MapplsNearbyClientOptions</b><br/><br/>Defines widget configuration and required customization</div>"]

    subgraph Widget ["<div style='text-align:center; padding-bottom: 8px;'><b>MapplsNearbyClientFragment</b><br/><br/><span style='font-size:0.9em; font-weight:normal;'>Workmate Nearby Widget SDK — manages the complete UI and functionality</span></div>"]
        direction TB
        D["Map Component"]
        E["Client Listing Card"]
        F["Search Functionality"]
        G["Filter Functionality"]

        %% Enforces the 2x2 grid layout
        D ~~~ E
        F ~~~ G
        D --- F
        E --- G
    end

    H["<div style='text-align:center;'><b>IMapplsNearbyClientCallback</b><br/><br/>Returns the required result or event information to the customer application</div>"]
    I["<div style='text-align:center;'><b>Customer Application Handling</b><br/><br/>Executes application-specific actions based on the callback</div>"]

    A --> B
    B --> Widget
    Widget --> H
    H --> I

    %% Hide helper alignment links
    linkStyle 0,1,2,3 stroke-width:0px;

    %% Styling
    classDef default fill:#121212,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef innerCard fill:#1e1e1e,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    
    class A,B,H,I default;
    class D,E,F,G innerCard;
    style Widget fill:#181818,stroke:#ffffff,stroke-width:1.5px,color:#ffffff;
```

---

## 3. SDK Components and Responsibilities

The following classes form the primary integration interface for the Workmate Nearby UI Widget:

| Package | Class | Responsibility |
|---|---|---|
| `com.mappls.sdk.workmate.ui.nearby` | `MapplsNearbyClientFragment` | Handles the complete Nearby Client functionality and UI, including the map component, client listing cards, search, filtering, and internal user interactions. |
| `com.mappls.sdk.workmate.ui.nearby.model` | `MapplsNearbyClientOptions` | Defines the configuration and customization options required by the widget. The widget uses these options to determine its behavior and presentation. |
| `com.mappls.sdk.workmate.ui.nearby.callback` | `IMapplsNearbyClientCallback` | Provides callbacks containing the required information for the customer application to process and handle application-specific actions. |

For a complete breakdown of each component's API, see [Workmate Nearby UI Widget Guide](NEARBY-WIDGET.md#3-sdk-components-and-responsibilities).

---

## 4. Integration Flow

The customer integration should remain minimal. The expected high-level flow is as follows:

1. **Configure:** The customer application creates `MapplsNearbyClientOptions` with the required widget settings.
2. **Launch:** The application initializes and displays `MapplsNearbyClientFragment` using the supported SDK integration API.
3. **Execute:** The widget internally manages the map, client listing, search, filtering, and user interactions.
4. **Notify:** When a supported interaction requires application-level handling, the widget invokes `IMapplsNearbyClientCallback`.
5. **Handle:** The customer application processes the callback and executes the corresponding business operation.

---

## 5. Responsibility Matrix

| Functionality | Workmate Nearby UI Widget | Customer Application |
|---|---|---|
| **Widget initialization and UI** | Responsible | Supplies configuration and hosts the widget |
| **Map rendering and marker management** | Responsible | No separate implementation required |
| **Client listing cards** | Responsible | Supplies configuration as required |
| **Search UI and internal flow** | Responsible | Handles only customer-managed operations if exposed by the integration contract |
| **Filter UI and internal flow** | Responsible | Supplies configuration as required |
| **Map and list synchronization** | Responsible | No separate implementation required |
| **Widget configuration** | Interprets and applies options | Creates and provides options |
| **Callback invocation** | Responsible | Registers the callback |
| **Navigation or exit business logic** | Reports the relevant interaction through the callback | Responsible for handling the callback |
| **Customer-specific application navigation** | Exposes the relevant event | Responsible |
| **Customer-specific business processing** | Not responsible unless explicitly part of the SDK contract | Responsible |

---

## 6. Error Handling and Lifecycle

The widget should handle its internal loading, map, search, filtering, and client-list states. Where an issue requires application-level handling, the widget should report it through the documented callback or error mechanism, if provided.

The customer application remains responsible for:
- Hosting the fragment within the appropriate lifecycle.
- Supplying valid configuration.
- Handling callback events safely.
- Performing application-level navigation and business operations.
- Managing the destination screen or flow after the widget requests an action.

The exact callback methods, payloads, and error-reporting behavior must follow the published SDK API.

---

## 7. Conclusion

The Workmate Nearby UI Widget provides an encapsulated solution for Nearby Client functionality. `MapplsNearbyClientFragment` manages the complete widget UI and internal behavior, `MapplsNearbyClientOptions` allows the customer application to configure the widget, and `IMapplsNearbyClientCallback` communicates the required information back to the application.

Consequently, LTFS and IDFC do not need to implement the map, client listing, search, or filter components separately. Their responsibility is limited to configuring and displaying the widget, registering and handling callbacks, and executing application-specific business logic when notified by the widget.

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
