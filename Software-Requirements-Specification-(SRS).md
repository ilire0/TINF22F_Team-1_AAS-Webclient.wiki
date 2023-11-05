# Changelog

# Table of contents

# 1. Introduction
The purpose of this document is to provide a detailed description of the software architecture for the AAS-Webclient.
# Scope

# 2. System Overview

The system provides the user with a graphical user interface with the possibility of sorting products and filtering them by properties. There is a possibility that the user can include his own products by adding his own server.

## 3. System Environment

### 3.1 AAS-Portal
The AASPortal is an Angular based WEB application. The UI is implemented with the Bootstrap 5 frontend toolkit in conjunction with Bootstrap widgets (ng-bootstrap). For managing the global and local state of the application the NgRx framework is used.

### 3.2 AAS-Server
AASServer is a Node.js WEB application. The REST API provided by AASServer is realized with the WEB framework Express. For authentication the concept JSON Web Tokens is used. The implementation uses the module jsonwebtoken. The AASServer provides an OpenAPI-compliant REST API. To create the living documentation of the REST API the module swagger-ui-express is used. For the access to Asset Administration Shells in an OPC UA server the node-opcua framework is used.

# 4. Architectural Concept
The application is divided into two layers: the presentation layer and the execution layer.
The presentation layer comprises the graphical user interface, responsible for managing user interaction. It presents information to the user using data received from the execution layer and forwards requested changes to it.
The execution layer contains the majority of the intricate business logic. It receives requests from the presentation layer and responds with the requested data.

# 5. System Design
The application is designed in a frontend-backend architecture. The frontend represents the presentation layer, while the backend represents the execution layer. They communicate via REST: the frontend sends HTTP requests to and receives matching HTTP responses from the backend.
The frontend comprises a single module built on Angular and TypeScript. This module is accessible and operable through the user's web browser. Its primary responsibility is to showcase information and respond to user inputs. This is achieved by transmitting HTTP requests to the backend, which in turn provides the necessary data for display.

The backend, on the other hand, serves as a straight forward server module that facilitates CRUD (Create, Read, Update, Delete) operations through HTTP requests initiated by the frontend.

# 6. Analyse of the Problems



# 7. Analyse of Exisiting Solutions

## 7.1 Functional Requirements

### **FREQ1/Possible access to the dashboard/**

**Description:** It should be possible, that the dashboard is visible on the screen for the user. It has to be programmed the User interface for the dashboard and also a suitable backend. 

**Acceptance Points:**

- User can see the dashboard on the screen

- Information about the assets appear in realtime


**Related Use Case:** Use Case 1

**Originator:** Customer


### **FREQ2/Operations on the dashboards are possible/**

**Description:** Adding and Deleting Dashboards have to be possible for the use. It is only necessary to develop the User Interface and the backend.

**Acceptance Points:**

- User can add dashboard with a "plus-button"
- dashboard is only added, when the user gives the dashboard a name.
- User can delete a dashboard, with clicking on it and push the "delete-button"

**Related Use Case:** Use Case 2

**Originator:** Customer


### **FREQ3/Components do their functions/**

**Description:** It should be clear, which functions the UI-Components have. UI-Components have to be adapted to the View, in which the user is. The UI-Components have to described in a Pop-up, which the User sees, when he hovers on the affected component.

**Acceptance Points:** 

- Every Component is described
- Pop-ups with description appear, when user hovers over them
- Every pop-up has the same design for uniqueness

**Related Use Case:** Use case 3

**Originator:** Customer


### **FREQ4/Changing language is possible/**

**Description:** The User should have possibility to use the application in other languages. Two languages have to be availbale for the User.

**Acceptance Points:**

- Whole application can be translated in english

- Whole application can be translated to german

**Related Use Case:** Use Case 4

**Originator:** Customer


### **FREQ5/Clear Error Detction/**

**Description:**  It should be clear for the user, why a process couldn`t start; the user should get a clear error description. The descriptions should appear after a while for teh comfortability of the users.

**Acceptance Points:**

- Error messages are described clearly

- Error messages appear after 5 seconds

**Related Use Case:** Use Case 5

**Originator:** Customer


### **FREQ6/AAS-Access via URL/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **FREQ7/Display Asset information/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **FREQ8/Parallel Selection of Assets/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **FREQ9/Sort and Filter function/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **FREQ10/Download function/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **FREQ11/Support of the Plate Generator according to IEC 63365/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **FREQ12/Switch function between very detailed mode and less detailed mode (expert an light mode)/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **FREQ13/Adapted window-size for asset information/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **FREQ14/Login and Registration/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer



## 7.2 Non-Functional Requirements

### **NFREQ1/Usability/**

### **NFREQ2/Performance/**

### **NFREQ3/Availability/**

### **NFREQ4/Error Handling/**

### **NFREQ5/Data Privacy/**

### **NFREQ6/Documentation/**
