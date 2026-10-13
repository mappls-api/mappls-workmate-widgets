[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Workmate Nearby UI Widget - Android

**Field-Force Nearby Client UI Widget for Android Applications**

Powered by India's most comprehensive mapping and location intelligence platform — Mappls.

The **Workmate Nearby UI Widget** provides a complete, reusable UI component for Nearby Client functionality, including interactive map rendering, client listing cards, search, filtering, and client selection. Built for organizations operating distributed field forces (such as LTFS and IDFC), the widget encapsulates the entire nearby client discovery and exploration workflow into a turn-key Android Fragment (`MapplsNearbyClientFragment`).

The Workmate Nearby UI Widget has multiple dependencies, including a core dependency on the **Workmate SDK** and the **Mappls Mapping Platform**.

By adopting a configuration-driven, SDK-managed architecture, customer applications can integrate rich spatial client exploration with minimal boilerplate—supplying runtime configuration via `MapplsNearbyClientOptions` and handling user actions through `IMapplsNearbyClientCallback`.

---

## [Documentation History]()

| Version | Release Date | Notes |
|---|---|---|
| [v1.0.0](docs/v1.0.0/README.md) | Latest | Initial release — Technical High-Level Design & Integration Documentation |

---

## [Table of Contents]()

### Setup & Integration
- [Getting Started & Installation](docs/v1.0.0/GETTING-STARTED.md)
  - [Repository Configuration](docs/v1.0.0/GETTING-STARTED.md#add-repositories)
  - [SDK Dependencies](docs/v1.0.0/GETTING-STARTED.md#add-the-sdk-dependencies)
  - [Manifest Permissions](docs/v1.0.0/GETTING-STARTED.md#manifest-permissions)

### Architecture & Design
- [High-Level Design Overview](docs/v1.0.0/README.md#1-overview)
- [Architecture & Workflow Diagram](docs/v1.0.0/README.md#2-architecture-and-responsibilities)
- [SDK Components Overview](docs/v1.0.0/README.md#3-sdk-components-and-responsibilities)

### UI Widget Specification
- [Workmate Nearby UI Widget Guide](docs/v1.0.0/NEARBY-WIDGET.md)
  - [MapplsNearbyClientFragment](docs/v1.0.0/NEARBY-WIDGET.md#31-mapplsnearbyclientfragment)
  - [MapplsNearbyClientOptions](docs/v1.0.0/NEARBY-WIDGET.md#32-mapplsnearbyclientoptions)
  - [IMapplsNearbyClientCallback](docs/v1.0.0/NEARBY-WIDGET.md#33-imapplsnearbyclientcallback)
  - [Integration Flow & Code Examples](docs/v1.0.0/NEARBY-WIDGET.md#4-integration-flow)
    - [Kotlin Implementation](docs/v1.0.0/NEARBY-WIDGET.md#kotlin-implementation)
    - [Java Implementation](docs/v1.0.0/NEARBY-WIDGET.md#java-implementation)
  - [Responsibility Matrix](docs/v1.0.0/NEARBY-WIDGET.md#5-responsibility-matrix)
  - [Error Handling & Lifecycle](docs/v1.0.0/NEARBY-WIDGET.md#6-error-handling-and-lifecycle)
  - [Conclusion](docs/v1.0.0/NEARBY-WIDGET.md#7-conclusion)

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
