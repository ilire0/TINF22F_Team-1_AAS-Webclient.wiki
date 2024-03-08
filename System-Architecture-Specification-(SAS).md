# Changelog


| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 04.11.23   | Lara Lorke   |         |
|   1.1   | 05.11.23   | Lara Lorke   |         |
|   1.2   | 07.11.23   | Lara Lorke   |         |
|   1.3   | 08.03.24   | Lara Lorke   |         |

deployment diagramm!!!!

# Table of contents

# 1. Introduction
This document describes the architecture of the AAS web client, a web application for managing assets and generating digital nameplates according to DIN standards. The architecture was developed to meet the quality assurance attributes of maintainability, performance, compatibility, and reliability.

# 2. Scope
The AAS web client allows the management of assets through a user interface and the generation of digital nameplates based on the provided asset data. The user can either directly input asset data or refer to an AAS server to retrieve the necessary data.

# 3. System Overview

## 3.1 Environment
The AAS web client is a client-side single-page application developed with React.js. The application communicates via HTTP(S) with a RESTful API backend, which retrieves the required data from an external AAS server.

## 3.2 Software Environment
The application was developed using React.js and utilizes JavaScript for logic and CSS for styling. Additionally, the Bootstrap framework was used for further styling.

# 4. Architecture

## 4.1 Architecture Concept
The AAS web client follows a client-side architecture concept, utilizing React.js for the user interface. The application communicates via HTTP(S) with a RESTful API backend, which retrieves the required data from an external AAS server. Storage is done using JSON in a specifically designated file.

## 4.2 Architecture Model
The AAS web client is divided into several components, each fulfilling specific functions:

•    Header: Contains the header element of the application with the name and the current server. (Already implemented)
•    Filter: Allows users to filter assets based on certain criteria. (Implementation required)
•    ItemView: Displays a list of assets and allows users to select an asset. (Already implemented)
•    AssetBody: Displays detailed information about a selected asset. (Already implemented)
•    ServerMenu: Provides a dropdown list for selecting the AAS server. (Already implemented)

# 5. System Design

The system design encompasses the following aspects:

•    User Interface: The user interface is intuitively designed, allowing users to interact with the application. (Partially implemented)
•    Data Processing: The application processes data entered by users as well as data retrieved from external AAS servers to generate digital nameplates. (Implementation required)
•    Communication: The application communicates via HTTP(S) with an external AAS server to retrieve and store asset data. (Partially implemented)

# 6. Interfaces

## 6.1 User Interface
The user interface of the AAS web client is accessible via a web browser, allowing users to interact with the application.

## 6.2 Backend Interface
The backend of the AAS web client provides a RESTful API through which users can interact with the system. The backend is implemented with JavaScript. Data is stored in a JSON file.

# 7. Data Flow
The data flow in the AAS web client includes the following steps:

1.    The user accesses the user interface via a web browser.
2.    The user interface interacts with the backend through the RESTful API to retrieve and store data.
3.    The backend communicates with external AAS servers to retrieve asset data.
4.    The user interface is updated to display the retrieved asset data and allow the user to select assets.

# 8. Storage
Data can be stored in a local JSON file. This file is read upon application startup and displayed in the web client. Changes made will also modify the JSON file.

# 9. Conclusion
The architecture of the AAS web client was developed to enable efficient asset management through a user-friendly interface. By using React.js for the user interface and a RESTful API backend, a modular and scalable architecture is ensured, meeting the project's requirements.