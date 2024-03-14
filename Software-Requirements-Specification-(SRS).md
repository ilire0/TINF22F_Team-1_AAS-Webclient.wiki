# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 04.11.23   | Lara Lorke, Armin Taktar  | First Try      |
|   1.1   | 05.11.23   | Lara Lorke, Armin Taktar  | Second Try     |
|   1.2   | 08.03.24   | Lara Lorke
|   1.3   | 14.03.24   | Armin Taktar

# Table of contents

# 1. Introduction
The Software Requirements Specification (SRS) outlines the objectives and functionalities of the AAS web client project. This document delineates the improvements required to enhance the usability, functionality, and performance of the existing system. The primary goal is to address deficiencies identified in the predecessor project while incorporating additional features to meet customer requirements effectively.

# 2.Scope
The scope of the project encompasses the refinement and extension of the AAS web client. It includes enhancing usability through improved error handling, structuring functions, and supporting server browsing and direct URL calls. Additionally, the implementation of default user modes, integration of the nameplate generator, and support for hierarchical structures enabling Bills of Material are within the project scope. The software will be thoroughly tested against diverse AAS server infrastructures to ensure compatibility and robustness.

# 2.1 System Overview
The AAS web client serves as a crucial tool for Industry 4.0, facilitating access to digital twin representations of physical objects. The project builds upon the framework established by the Fraunhofer Institute, aiming to rectify existing deficiencies and incorporate new functionalities to enhance user experience and utility.

# 3. Analyse of the Problems
The predecessor project laid the foundation for the AAS web client but exhibited shortcomings in various areas, including usability, error handling, and functionality. Lack of clear error messages, unintuitive user interface design, and absence of essential features such as server browsing and URL direct calls necessitate immediate attention.
////Following Problems were found:

 1. Mapping error for retrieved shells
The application retrieves shell objects, but can not properly map and therefore show them.

 2. No clear error descriptions
When an error occurs the user is left in the dark as to why certain functions (such as mapping the objects) can not be executed.

 3. AAS-Call through URL is not possible
As of now specific shells can not be displayed by simply calling them with their URL.

 4. Donwloading is not possible////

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






