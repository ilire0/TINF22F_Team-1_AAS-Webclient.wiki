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

# 6. Analyse of Exisiting Solutions

## 6.1 Functional Requirements

### **REQ1/Possible access to the dashboard/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ2/Operations on the dashboards are possible/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ3/Components do their functions/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ4/Changing language is possible/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ5/Clear Error Detction/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ6/AAS-Access via URL/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ7/Display Asset information/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ8/Parallel Selection of Assets/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ9/Sort and Filter function/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ10/Download function/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ11/Support of the Plate Generator according to IEC 63365/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ12/Switch function between very detailed mode and less detailed mode (expert an light mode)/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer


### **REQ13/Adapted window-size for asset information/**

**Description:** 

**Acceptance Points:**

**Related Use Case:**

**Originator:** Customer



## 6.2 Non-Functional Requirements