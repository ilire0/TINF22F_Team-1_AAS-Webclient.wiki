# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 04.11.23   | Armin Taktar  | First Try      |
|   1.1   | 05.11.23   | Armin Taktar  | Second Try     |
|   1.2   | 08.03.24   | Armin Taktar
|   1.3   | 14.03.24   | Armin Taktar

# Table of contents

# 1. Introduction
The purpose of this document is to delineate the intricate requirements essential for the progressive evolution of the AAS-Webclient. It serves as a comprehensive guide for developers, stakeholders, and project managers to understand the project's objectives and the desired outcomes. By clearly defining the goals and functionalities, this document aims to streamline the development process, foster effective communication among team members, and ensure alignment with the project's overarching vision. Furthermore, it provides a reference point for evaluating the success and effectiveness of the implemented solutions, ultimately contributing to the enhancement of asset administration in the context of Industry 4.0.

# 2.Scope
The scope of the AAS-Webclient project encompasses both the frontend and backend enhancements aimed at augmenting the usability, functionality, and reliability of the application. It spans the development, testing, and deployment phases, encompassing various aspects such as user interaction, data management, error handling, and system performance. Additionally, the scope extends to addressing specific deficiencies identified in the predecessor group's project, including the improvement of server browsing, error handling, mode differentiation, and integration of the nameplate generator. The project also entails ensuring compatibility with diverse AAS server infrastructures and facilitating user-friendly installation on the host system. Furthermore, the scope encompasses the creation of structured online user documentation to facilitate user adoption and support. Overall, the project seeks to deliver a robust, intuitive, and feature-rich asset administration shell tailored to meet the needs of both novice users and experts in the field of asset management.

# 2.1 System Overview
The AAS web client serves as a crucial tool for Industry 4.0, facilitating access to digital twin representations of physical objects. The project builds upon the framework established by the Fraunhofer Institute, aiming to rectify existing deficiencies and incorporate new functionalities to enhance user experience and utility.

# 3. Product Environment

The AAS Web Client is a crucial tool in the context of Industry 4.0, facilitating the management of digital twins. It builds upon the work of previous groups and is based on a project initiated by the Fraunhofer Institute. The application should be tested against diverse AAS server infrastructures to ensure compatibility.

# 4. Use Cases

| Use Case ID| UC01|
| --- | --- |
| Description | The user can access the project by clicking on a link within GitHub. |
| Involved Roles | User, GitHub |
| System Boundary | GitHub |
| Precondition | The project must already exist. |
| Postcondition on Success | The project is successfully published on GitHub. |
| Triggering Event | By clicking on a specific link the project will get opened |

| Use Case ID| UC02|
| --- | --- |
| Description | Installing the web application onto the host system is made user-friendly, ensuring a straightforward installation process. |
| Involved Roles | User, System Administrator |
| System Boundary | Host System |
| Precondition | None |
| Postcondition on Success | Successful installation of the web application onto the host system |
| Triggering Event | Initiated by the user requesting installation of the web application |

| Use Case ID| UC03|
| --- | --- |
| Description | Improved Usability: The user seeks a more intuitive and user-friendly experience within the web application. This includes providing options for both User Mode and Expert Mode to cater to different user preferences. In User Mode, users desire a simplified interface displaying only essential asset information, while Expert Mode offers access to comprehensive asset details. Additionally, users request context-sensitive navigation for smoother interaction, ensuring all components are appropriately displayed based on the user's context and requirements. |
| Involved Roles | User |
| System Boundary | Web Application |
| Precondition | Toggle Button with expert and user mode existing|
| Postcondition on Success | By clicking on the toggle Button the Mode will switch. |
| Triggering Event | User's desire for enhanced usability features |

| Use Case ID| UC03|
| --- | --- |
| Description | Support of Server-Browsing and Direct URL Call: The web application provides functionality for server browsing and direct URL calls to assets. This includes features such as Server Browsing via the Table of Contents and Calling Assets by URL. Additionally, users can navigate servers efficiently using a table of contents, and access asset information through URLs, with full URLs accessible only in Expert Mode. |
| Involved Roles | User |
| System Boundary | Web Application |
| Precondition | None |
| Postcondition on Success | Improved accessibility to assets through server browsing and direct URL calls and having a button to click on to download JSON code |
| Triggering Event | User's need for efficient access to assets |

| Use Case ID| UC03|
| --- | --- |
| Description | Support of Server-Browsing and Direct URL Call: The web application provides functionality for server browsing and direct URL calls to assets. This includes features such as Server Browsing via the Table of Contents and Calling Assets by URL. Additionally, users can navigate servers efficiently using a table of contents, and access asset information through URLs, with full URLs accessible only in Expert Mode. Creating a button "JSON Download" to download the JASON data of the object |
| Involved Roles | User |
| System Boundary | Web Application |
| Precondition | The button should exist and have the right JSON information of the object|
| Postcondition on Success | Improved accessibility to assets through server browsing and direct URL calls and having a button to click on to download JSON code |
| Triggering Event | Button |



# 5  Functional Requirements 
These requirements aim to ensure that the AAS Web Client meets user needs effectively while adhering to standards of usability, reliability, and efficiency. The requirements are divided in two categories frontend and backend.

The frontend of the AAS-Webclient serves as the user-facing interface, responsible for presenting information, facilitating user interactions, and delivering an intuitive user experience. It encompasses various components and features aimed at enabling users to efficiently access, visualize, and manage digital twins of assets.

The backend of the AAS-Webclient constitutes the underlying infrastructure responsible for processing user requests, managing data, and orchestrating interactions with external servers and resources. It encompasses server-side logic, databases, APIs, and other components essential for the seamless operation of the application. The backend plays a crucial role in ensuring the reliability, security, and performance of the system, handling tasks such as server validation, asset retrieval, error handling, and mode differentiation.

## Frontend
| FR ID | FR01|
| --- | --- |
| Description | User can browse through AAS-list or look for specific AAS with an URL. |
| Originator | User |
| Fit Criterion | Interface shows a list of AAS-objects with which the user can interact. There is a search bar that accepts URLs, fetches objects, and displays them on the interface. There should be a button for downloading the assets in JSON Format |

![Calling asset by URL](https://github.com/ilire0/TINF22F_Team-1_AAS-Webclient/assets/137303068/f3c16aa0-f5a5-4018-8343-23e165693726)





| FR ID | FR02|
| --- | --- |
| Description | User can switch between "expert" and "default" mode. |
| Originator | User |
| Fit Criterion | Expert mode displays more information when an object is clicked on, while default mode shows only the most important information. |

![All Components appear in the way they should](https://github.com/ilire0/TINF22F_Team-1_AAS-Webclient/assets/137303068/7078d455-2256-420d-a206-25c87f2fd824)






| FR ID | FR03|
| --- | --- |
| Description | Nameplates can be generated with the "Nameplate Generator". |
| Originator | User, Nameplate Generator |
| Fit Criterion | The Nameplate Generator must be accessible within the web application, and users can create nameplates with it on the web application. |

![Documentation](https://github.com/ilire0/TINF22F_Team-1_AAS-Webclient/assets/137303068/1b146efb-4f1f-4d01-b1c4-31c359b52bc0)



## Backend
| FR ID | FR04|
| --- | --- |
| Description | The submodel HEBOM is supported by the web application. |
| Originator | User, BOM |
| Fit Criterion | Bills of material can be accessed or created through the application. |

![Support of the Submodel „Hierarchical Structures enabling Bills of Material“](https://github.com/ilire0/TINF22F_Team-1_AAS-Webclient/assets/137303068/7a76b610-47b9-4478-82cd-92de0f02e97f)



# 5  Non-functional Requirements 

## Frontend
| NFR ID | NFR01|
| --- | --- |
| Description | The web application can be hosted with GitHub. |
| Originator | Developer Team, GitHub |
| Fit Criterion | Users can access and use the web application via GitHub. |

## Backend
| NFR ID | NFR02|
| --- | --- |
| Description | Source code and system should be easily installed on new host-systems. |
| Originator | User |
| Fit Criterion | With few commands, it should be possible to start the application on local systems. |

## Backend
| NFR ID | NFR03|
| --- | --- |
| Description |  Upon the occurrence of a server error, the user is presented with a popup notification message. |
| Originator | User |
| Fit Criterion | The popup notification appears promptly upon detection of a server error. |

