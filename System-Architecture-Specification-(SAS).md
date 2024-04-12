# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 04.11.23   | Lara Lorke   |   Old Version Fix      |
|   1.1   | 05.11.23   | Lara Lorke   |   Old Version Fix      |
|   1.2   | 07.11.23   | Lara Lorke   |   Old Version Fix      |
|   1.3   | 08.03.24   | Lara Lorke   | Erasing old SAS, creating new one, added Introduction, Scope, System Overview, Architecture and System Design        |
|   1.4   | 27.03.24   | Lara Lorke   | Updated Scope, System Overview, added diagrams and pictures     |
|   1.5   | 29.03.24   | Lara Lorke   | Interfaces, Dateflow and Submodel        |

deployment diagramm!!!!

# Table of contents
1. [Introduction](#introduction)
2. [Scope](#scope)
    - [Architectural Structure](#architectural-structure)
    - [Functionality](#functionality)
    - [Dependencies and Interfaces](#dependencies-and-interfaces)
    - [Non-functional Requirements](#non-functional-requirements)
    - [Development and Maintenance](#development-and-maintenance)
    - [Documentation and Communication](#documentation-and-communication)
3. [System Overview](#system-overview)
    - [Scope of the System](#scope-of-the-system)
    - [Not in Scope](#not-in-scope)
    - [Adressed User](#addressed-user)
    - [System Environment](#system-environment)
    - [Software Environment](#software-environment)
4. [Architecture](#architecture)
    - [Architecture Origin](#architecture-origin)
    - [Architectural Concept](#architectural-concept)
    - [Architecture Model](#architecture-model)
    - [Architecture Components](#architecture-components)
5. [System Design](#system-design)
    - [User Interface](#user-interface)
    - [Data Processing](#data-processing)
    - [Communication](#communication)
6. [Interfaces](#interfaces)
    - [User Interface](#user-interface-1)
    - [Backend Interface](#backend-interface)
7. [Data Flow](#data-flow)
    - [Standard Activities](#standard-activities)
    - [Accessing the Nameplate Generator](#accessing-the-nameplate-generator)
    - [Error Handling of invalid URLs](#error-handling-of-invalid-urls)
8. [Submodel](#submodel)
9. [Technical Concept](#technical-concept)

# 1. Introduction
This document describes the architecture of the AAS web client, a web application for managing assets and generating digital nameplates according to DIN standards. The architecture was developed to meet the quality assurance attributes of maintainability, performance, compatibility, and reliability.

# 2. Scope
The Software Architecture Specification (SAS) for the AAS web client provides a detailed description of the architecture of the web client. Here are some potential benefits and meanings that can be derived from the document:

* Architectural Structure: The SAS describes the basic structure of the AAS web client, including its components, modules, and their interactions. This provides a clear understanding of how the software is structured and how the various parts are interconnected.

* Functionality: The SAS clearly outlines the functions offered by the AAS web client and how they are implemented within the architecture. Developers and other stakeholders can understand the capabilities of the web client and how they are technically implemented.

* Dependencies and Interfaces: The specification includes information about external systems, libraries, or services on which the AAS web client depends, as well as the interfaces used for communication between different components. This provides a clear understanding of how the web client interacts with other systems.

* Non-functional Requirements: The SAS may also include non-functional requirements such as performance, scalability, security, and maintainability. These aspects are crucial for the quality and reliability of the software and are defined in the architectural specification.

* Development and Maintenance: Developers can use the SAS to understand and develop or maintain the code of the AAS web client accordingly. The clear architectural description makes it easier for developers to get involved in the project and make changes without compromising the overall structure.

* Documentation and Communication: The SAS also serves as an important source of documentation for the entire development team and other stakeholders. It ensures that all parties have a common understanding of the architecture and operation of the AAS web client.

In summary, the Software Architecture Specification (SAS) provides a comprehensive insight into the architecture of the AAS web client, facilitating development, maintenance, and communication within the team.

# 3. System Overview

## 3.1 Scope of the System
The AAS web client is an application to display AAS objects. The display includes information and pictures (if provided) of each shell. Additionally it is also possible to access the Nameplate Generator ([Link](https://github.com/TTRSF/TINF22F-Team2-Nameplate-Generator)) and includes the display of the Hierarchical Structures enabling Bills of Material. 

## 3.2 Not in Scope
The AAS client does not allow creating, editing, deleting or downloading AAS objects and/or Hierarchical Structures enabeling Bills of Material. 
It ONLY displays information!

## 3.3 Adressed User
The AAS web client was developed for people working with AAS objects. 

## 3.4 System Environment
The application is a webapplication that runs locally on the user's computer. The client can be accessed via browser. A connection to an AAS server is needed to access AAS objects. Theses objects are retrived using REST.

## 3.5 Software Environment
The AAS web client is a client-side single-page application developed with React.js and utilizes JavaScript for logic and CSS for styling. Additionally, the Bootstrap framework was used for further styling. The application communicates via HTTP(S) with a RESTful API backend, which retrieves the required data from an external AAS server.


# 4. Architecture

## 4.1 Architecture Origin
The original architecture can be found here [Link](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/wiki/System-Architecture-Specification-(SAS)). In addition to the provided archtiecture is expanded by the following points.

## Architectural Concept
For the additional implementation the following concept will be used:
![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/08b2e6b9-cea1-46b3-833d-53842878237e)


## 4.3 Architecture Model
The layered architecture diagram illustrates the logical structure, describing the technical processes based on system objectives and user requirements. The presentation layer manages interactions between users and the software. The business layer houses objects responsible for executing business processes, reflecting the project's objectives. To obtain the necessary information for the business layer, the persistence layer contains AAS-Server requests to retrieve AAS data from an external AAS Server.
![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/7229af7e-b46a-4c63-8f8f-355b1cceabcd)

## 4.4 Architecture Components

The AAS web client is divided into several components, each fulfilling specific functions:

Header: Contains the header element of the application with the name and the current server. (Already implemented)
![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/32a466fe-39f1-448c-a9f7-a278fd259e62)

Additionally the header should allow the acces to the nameplate generator through a button.

Searchbar: Allows users to access specific assets based on a provided link. (Implementation required)
![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/d7e331b7-332d-4297-927e-a79d9de0ddb1)

ItemView: Displays a list of assets and allows users to select an asset. (Already implemented)
![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/42c44a5b-0f07-4544-a3ae-f4ba5bae480b)

AssetBody: Displays detailed information about a selected asset. (Already implemented, but needs to be improved) 
![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/844d500a-3af4-4478-b206-25ef427fee81)

HEBOM: If a AAS objects consists of several AAS objects it should be displayable as the Hierarchical Structures Enabling Bills of Material submodel implies. (Implementation required)

ServerMenu: Provides a dropdown list for selecting the AAS server. (Already implemented)
![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/f94fffc4-aa11-4b87-b373-11ba06054712)


# 5. System Design

The system design encompasses the following aspects:

User Interface: The user interface is intuitively designed, allowing users to interact with the application. (Partially implemented)

Data Processing: The application processes data entered by users as well as data retrieved from external AAS servers to generate digital nameplates. (Implementation required)

Communication: The application communicates via HTTP(S) with an external AAS server to retrieve and store asset data. (Partially implemented)

# 6. Interfaces

## 6.1 User Interface
The user interface of the AAS web client is accessible via a web browser, allowing users to interact with the application. The frontend is developed with HTML, JavaScript, React and BootStrap.

## 6.2 Backend Interface
The backend of the AAS web client provides a RESTful API through which users can interact with the system. The backend is implemented with JavaScript. Data is stored in a JSON file.

# 7. Data Flow

## 7.1 Standard Activities
The data flow for standard activities in the AAS web client includes the following steps:

1.    The user accesses the user interface via a web browser.
2.    The user interface proviedes a searchbar and a server selection to interact with the backend through the RESTful API to retrieve and store data.
3.    The backend communicates with external AAS servers to retrieve asset data.
4.    The user interface is updated to display the retrieved asset data and allow the user to select assets.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/5d17131e-ec7b-442a-8eb2-4c7c0ecdcef3)

## 7.2 Accessing the Nameplate Generator
The data flow for access to the nameplate generator includes the following steps:

1.    The user accesses the user interface via a web browser.
2.    The user interface displayes a button to interact with the backend through the RESTful API to recieve access to the nameplate generator.
3.    The backend communicates with the external nameplate generator API to provide it's functions.
4.    The user interface is updated to display the nameplate generator.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/78b1196c-86c9-4c61-9d5d-6c78b5b1c710)

## 7.3 Error Handling of invalid URLs
The data flow for invalid URLs (Server or specific AAS object) includes flowing steps:

1. The user accesses the user interface via a web browser and types in an invalid URL.
2. The user interfaces communicates the incalid URL to the backend.
3. The backend requests invalid URL from server / requests invalid server URL.
4. The backend recieves error or awaits 10 seconds request time.
5. The backend returns error to user interface.
6. The user interface displayes error message.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/9f6d4d3d-3386-43c2-acfc-a29fd85f022f)

# 8. Submodel

The Hierarchical Structures Enabling Bills of Material (HEBOM) is a submodell to structure the hierarchical part order of an AAS object. Find out more about this here:
https://aasrepo.digitaltwin-vdma.org/viewer/aHR0cHM6Ly9hYXMuZGlnaXRhbHR3aW4tdmRtYS5vcmcvYWFzL1ZkbWFSb2JvdGljcw

https://github.com/admin-shell-io 

https://github.com/admin-shell-io/submodel-templates/tree/main/published/Hierarchical%20Structures%20enabling%20Bills%20of%20Material/1/0

To display the hierarchical structure of an AAS object the user needs to provide the data containing the structure.

# 9. Technical Concept