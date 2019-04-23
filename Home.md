# ArcGIS Runtime SDK for .NET

This is the repository for all code, issues and scrum backlog for the .NET SDK.

# Common repos
* [API Design](https://devtopia.esri.com/runtime/runtime-mapping-api-design)
* [Test Design](https://devtopia.esri.com/runtime/common-test)
* [Doc HT](https://devtopia.esri.com/runtime/common-doc)
* [Samples HT](https://devtopia.esri.com/runtime/common-samples)

---

# Vision / Scope

### Update 6

<details><summary>Vision / Scope - Update 6</summary><p>

In the Update 6 release the .NET team will:

1. Support planned new ArcGIS Runtime features (e.g. Utility Network)

2. Triage and resolve customer reported issues.

3. Improve the stability and reliability of automated tests

4. Research (and if appropriate implement) performance benchmark tests, reduce memory allocation, nullable reference types.

5. Continue and complete migration of test cases/scenarios from manual UI to automated UI framework.

</details></p>


### Update 5 

<details><summary>Vision / Scope - Update 5</summary><p>

In the Update 5 release the .NET team will add support for planned new ArcGIS Runtime features and continue the work on improving the test reporting and migration from manual UI testing to automated UI testing.

1. Support planned new ArcGIS Runtime features.

2. Triage and resolve customer reported issues.

3. Comprehensive/consistent test reporting framework to enable comparison of failures across test runs on .NET platforms (Android, iOS, UWP, and WPF) 

4. Continue and complete migration of test cases/scenarios from manual UI to automated UI framework.

</details></p>

### Update 4

<details><summary>Vision / Scope - Update 4</summary><p>

Goal: Release .NET SDK v100.4 including new ArcGIS Runtime Features: KML, Offline Map APIs, and MrSid raster support. Additional home team will focus on a more comprehensive/consistent test reporting framework to enable comparison of failures across test runs on .NET platforms (Android, iOS, UWP, and WPF) and on incrementally moving manual UI tests to an automated UI test framework.

#### Detail of work for Update 4:

1. ArcGIS Runtime Features: KML, Offline Map APIs, and MrSid raster support.

2. Comprehensive/consistent test reporting framework to enable comparison of failures across test runs on .NET platforms (Android, iOS, UWP, and WPF) 

3. Device cloud testing evaluation and initial implementation.

</details></p>

### Under Consideration

<details><summary>Vision / Scope - Under Consideration</summary><p>

- Sign In UI in Toolkit
- Improved Visual Studio project templates
</details></p>

---

# Team
* _Scrum Master:_ Nidhi Kumar
* _Product Owner:_ Mike Branscomb <MBranscomb@esri.com>
* _Dev Lead:_  Morten Nielsen 
* _API Engineers:_ 
    * Aditya Togani <ATogani@esri.com>
    * Greg DeStigter <GDeStigter@esri.com> 
    * Jennifer Nery <JNery@esri.com>
    * Matvei Stefarov <MStefarov@esri.com>
    * Preeti Maske <PMaske@esri.com>
    * Rich Zwaap <rzwaap@esri.com> (Xamarin Lead) 
    * Tony Wakim <twakim@esri.com>
* _SDK Engineers:_ 
    * Samples HT 
    * Doc HT 

## Meetings
* [Sprint planning](https://devtopia.esri.com/runtime/dotnet-api/wiki/Sprint-Planning)
* Scrum
* Sprint review & retrospective
* Iterate
* Release retrospective

## Scrum
* When: 
* Who: the HT 
* Where: M3NW Scrum Meeting Area

## Slack Channel
* dotnet-development
* Scrum status, OOO
* Burn down charts
* Any/all other discussions

## Issues
* Create issues in respective repos  (e.g. c-api, runtime-mapping-api-design, dotnet-api, dotnet-sdk, common-samples, common-doc)

# Resources:

...

# Archive

This is the repository for all code, issues and Scrum backlog for the .NET APIs (Desktop, Phone and Store).

For the .NET SDK code, issues and Scrum backlog see the [.NET SDK repo](/runtime/dotnet-sdk).

# How we do things
## Issues and Scrum backlog
* We use ESRIs [scrum/issue management process](../../../devtopia/issues-management/wiki) for all our work
* [API repo issues](/runtime/dotnet-api/issues) for API work
* [SDK repo issues](/runtime/dotnet-sdk/issues) for SDK work
* [Toolkit repo issues](https://github.com/Esri/arcgis-toolkit-dotnet/issues) for Toolkit work (note vNext branch)
* Please see the [Development Process](wiki/Dev-Process) Wiki for details.

## Design
Overall runtime design are tracked [here](/runtime/runtime-sdk-release-plan/wiki/Runtime-Design-Process). Some .Net designs are here:
* [Licensing](wiki/Licensing)
* [Labeling](/mike0000/api-design-labeling#readme)
* [Interop](wiki/Interop)
* [Rendering](wiki/Rendering)

## Testing and release
* [Overall Test Plan](https://devtopia.esri.com/runtime/dotnet-api/wiki/Testing-The-API)
* [Unit Tests - Quick Status](https://devtopia.esri.com/runtime/dotnet-api#unit-tests)
* [Unit Tests - Full view on Jenkins](http://apptest_master:8080/view/DotNet/)
* [Functional Tests](/runtime/dotnet-test-functional)
* [Test designs (Common)](https://devtopia.esri.com/runtime/common-test/wiki)

## Development Environment
* Visual Studio 2013 Update 4 
* Recommended to install [Visual Studio 2013 Powertools](https://visualstudiogallery.msdn.microsoft.com/dbcb8670-889e-4a54-a226-a48a15e4cace.) in order to make sure Tabs are aligned properly. This becomes and issue when Tabs are mixed and trying to view code in GitHub.
* Windows 8.1+ (to support Store and Phone 8.1 features)
* Github setup 
    * [Visual Studio's Git client](wiki/Git-from-Visual-Studio-for-.NET-API-development)
    * Source tree
* Building the API 
    * [10.2.6](/runtime/dotnet-api/wiki/Building-the-10-2-6-API)
    * [Quartz](/runtime/dotnet-api/wiki/Building-the-API)
* [C# Coding Guidelines](wiki/C%23-Coding-Standards)

# Resources
* [Team calendar](http://devinfo/Software%20Releases/ArcGISOff-CycleRelease/ProjectGroups/appsGroup/coreAPIs/sdkDotNet/Project%20Documents/Project%20Management/dotNet_Team_Calendar_2015.xlsx)
* [Dependency report](http://devinfo/Software%20Releases/ArcGISOff-CycleRelease/ProjectGroups/appsGroup/Group%20Documents/dependencies.xls)
* [Daily Burndown](http://devinfo/Software%20Releases/ArcGISOff-CycleRelease/ProjectGroups/appsGroup/coreAPIs/sdkDotNet/Project%20Documents/Project%20Management/dailyburndown.xls)
* [ArcGIS Runtime for .NET SDK - internal web site (Guide docs | LibRef API | OMD's | Samples | etc.)](http://developersdev.arcgis.com/net/)
* [ArcGIS Runtime for .NET SDK - external web site (Guide docs | LibRef API | OMD's | Samples | etc.)](http://developers.arcgis.com/net/)

# Retrospectives
* [Retrospective Quartz Beta 1 Summary](https://devtopia.esri.com/runtime/dotnet-api/wiki/Retrospective-Summary-Quartz-Beta-1)
* [Retrospective 10.2.7 Summary](/runtime/dotnet-api/wiki/Retrospective-Summary-10.2.7)
* [Retrospective 10.2.6 Summary](/runtime/dotnet-api/wiki/Retrospective-Summary-10.2.6)
* [Retrospective 10.2.5 Summary](/runtime/dotnet-api/wiki/Retrospective-Summary-10.2.5)
* [Retrospective 10.2.4 Summary](/runtime/dotnet-api/wiki/Retrospective-Summary-10.2.4) 
* [Retrospective 10.2.3 Summary](/runtime/dotnet-api/wiki/Retrospective-Summary-10.2.3) 

