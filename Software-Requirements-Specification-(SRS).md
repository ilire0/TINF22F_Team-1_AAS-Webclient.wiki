# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 04.11.23   | Lara Lorke, Armin Taktar  | First Try      |
|   1.1   | 05.11.23   | Lara Lorke, Armin Taktar  | Second Try     |
|   1.2   | 08.03.24   | Lara Lorke
|   1.3   | 14.03.24   | Armin Taktar

# Table of contents

# 1. Introduction
The Asset Administration Shell (AAS) Web Client aims to enhance the usability of asset administration shells by providing a human-oriented interface for managing digital twins of assets. This document outlines the functional and non-functional requirements of the AAS Web Client.

# 2.Scope
The primary goal of the project is to improve the usability of the AAS Web Client by addressing existing shortcomings and implementing new features. This includes support for server browsing, direct URL calls to individual AAS, improved error handling, and integration of additional functionalities such as the nameplate generator and support for hierarchical structures enabling bills of material.

# 2.1 System Overview
The AAS web client serves as a crucial tool for Industry 4.0, facilitating access to digital twin representations of physical objects. The project builds upon the framework established by the Fraunhofer Institute, aiming to rectify existing deficiencies and incorporate new functionalities to enhance user experience and utility.

# 3. Product Environment

The AAS Web Client is a crucial tool in the context of Industry 4.0, facilitating the management of digital twins. It builds upon the work of previous groups and is based on a project initiated by the Fraunhofer Institute. The application should be tested against diverse AAS server infrastructures to ensure compatibility.

4. Product Usage

4.1 Features

 Feature 1.1: Error Handling

   Error messages should be clear and presented in a modern UI.
   Ensure appropriate error messages are displayed, particularly when adding a server URL.

Feature 1.2: Structure of Functions

   Provide a clear structure of functions within the application.
   Include a user manual accessible via a question mark button.
   Ensure intuitive placement of functions such as the search bar.

Feature 2: Support of Server-Browsing and Direct URL-Call

Feature 2.1: Server Connection

   Enable establishment of server connections within the application.

Feature 2.2: Server Browsing via Table of Contents

   Implement server browsing functionality using a table of contents.

Feature 2.3: Calling Asset by URL

   Allow adding assets via URL, ensuring proper validation and connection to valid URLs.

Feature 3: Definition of Default “User” Mode and “Expert Mode”

Feature 3.1: User Mode

   Display only relevant asset information in the user mode.
   Include manufacturer, name, ID, and nameplate generator.

Feature 3.2: Expert Mode

   Provide access to comprehensive asset information including materials in the expert mode.

Feature 4: Integration of Nameplate-Generator according to IEC 63365

Feature 4.1: Implementation of Nameplate-Generator

   Successfully implement the nameplate generator within the AAS Web Client.
   Generate QR codes for assets with specifications.

Feature 4.2: Documentation

   Include documentation for the nameplate generator within the application.

Feature 5: Support of Submodel “Hierarchical Structures enabling Bills of Material”

Feature 5.1: Hierarchical Structure

  Enable viewing hierarchical structures of assets, allowing users to explore parts and materials.

# 4. Use Cases

| Use Case ID| UC01|
| --- | --- |
| Description | Users can access the project via a link on GitHub. |
| Involved Roles | User, GitHub |
| System Boundary | GitHub |
| Precondition | The project is hosted on GitHub, and the user has access to the internet and a web browser. |
| Postcondition on Success | Users can navigate to the GitHub link provided and access the project repository. |
| Triggering Event | Users are informed of the project's GitHub link and decide to access it for viewing or collaboration. |

| Use Case ID| UC02|
| --- | --- |
| Description | Ensure the application can be easily installed on the host system. |
| Involved Roles | User, Host System |
| System Boundary | Host System |
| Precondition | The user has downloaded the application installation files or accessed installation instructions. |
| Postcondition on Success | The application is successfully installed on the host system with minimal user intervention. |
| Triggering Event | The user initiates the installation process by running the installer or following installation instructions provided. |

# 4. Functional Requirements

| FR ID | UC01|
| --- | --- |
| Description | User can brows through AAS-list or look for specific AAS with an URL |
| Originator | User |
| Fit Criterion | Interface show list of AAS-objects with user can interact with. There is a search bar which takes URLs, fetches Object and is displayed on the interface|

| FR ID | UC2|
| --- | --- |
| Description | User can switch between "expert" and "default" mode. |
| Originator | User |
| Fit Criterion | Expert-mode show more information when an object is clicked on. Default shows only most important. |

| FR ID | UC03|
| --- | --- |
| Description | Namplates can be generated with the "Nameplate Generator" |
| Originator | User, Nameplate Generator |
| Fit Criterion | The Nameplate Generator must be accessible within the web application. The user can create nameplates with it on the web application. |

| FR ID | UC04|
| --- | --- |
| Description | The submodel HEBOM is supported by the webapplication  |
| Originator | User, HEBOM |
| Fit Criterion | Bills of material can be accessed or created through the application |

#5 Non-functional Requirements

| NFR ID | UC01|
| --- | --- |
| Description | The web application can be hosted with GitHub|
| Originator | Developer Team, GitHub |
| Fit Criterion | User can access and use web application with GiHub |

| NFR ID | UC02|
| --- | --- |
| Description | Source code and system should be easily installed on new host-sytsem|
| Originator | User |
| Fit Criterion | With few commands it should be possible to start the application on local systems |

| NFR ID | UC03|
| --- | --- |
| Description | Usability should be improved |
| Originator | User |
| Fit Criterion | The user should be able to easily understand how the web application works, without looking it up. |






