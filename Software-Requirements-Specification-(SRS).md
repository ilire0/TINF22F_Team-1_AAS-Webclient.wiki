# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 04.11.23   | Lara Lorke, Armin Taktar  | First Try      |
|   1.1   | 05.11.23   | Lara Lorke, Armin Taktar  | Second Try     |

# Table of contents

1. [Introduction](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#table-of-contents)

1. [Scope](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#2-scope)

   - [2.1 System Overview](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#21-system-overview)

1. [Overall Description](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#3-overall-description)

   - [3.1 AAS-Portal](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#3-overall-description)

    - [3.2 AAS-Server](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#32-aas-server)
  
     - [3.3 Product Perspective](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#33-product-perspective)

      - [3.4 Architectural Concept](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#34-architectural-concept)
      
      - [3.5 System Design](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#35-system-design)

4. [Analyse of the problems](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#4-analyse-of-the-problems)

5. [Requirements](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#5-requirements)
 
   - [5.1 Functional Requirements](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#51-functional-requirements)

   - [5.2 Non-Functional Requirements](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Software-Requirements-Specification-(SRS)#52-non-functional-requirements)


# 1. Introduction
The purpose of this document is to provide a detailed description of the software architecture for the AAS-Webclient.

# 2. Scope 

## 2.1 System Overview

The system provides the user with a graphical user interface with the possibility of sorting products and filtering them by properties. There is a possibility that the user can include his own products by adding his own server.

# 3. Overall Description

## 3.1 AAS-Portal
The AASPortal is an Angular based WEB application. The UI is implemented with the Bootstrap 5 frontend toolkit in conjunction with Bootstrap widgets (ng-bootstrap). For managing the global and local state of the application the NgRx framework is used.

## 3.2 AAS-Server
AASServer is a Node.js WEB application. The REST API provided by AASServer is realized with the WEB framework Express. For authentication the concept JSON Web Tokens is used. The implementation uses the module jsonwebtoken. The AASServer provides an OpenAPI-compliant REST API. To create the living documentation of the REST API the module swagger-ui-express is used. For the access to Asset Administration Shells in an OPC UA server the node-opcua framework is used.

## 3.3 Product Perspective

### 3.3.1 User Interface

The already existing user interface consists of a header with "Start", "AAS", "View", "Dashboard", a drop-down button to select a language and a drop-down register/login button.
The body below consist of symbol buttons that allow to interact with the AAS objects that get displayed from a default selected database.


### 3.3.2 Hardware Interface

Since the application runs using the internet, it requires the aptitude to connect to it. Additionally, it shall support most devices by running on smart phone as well as computers.

### 3.3.3 Software Interface

AASPortal is a mono-repository project and is build using HTML, JavaScript, Typescript and CSS. It uses Angualr and requests data using the HTML5 fetch API.
Source and destination format of data include JSON.

## 3.4 Architectural Concept
The application is divided into two layers: the presentation layer and the execution layer.
The presentation layer comprises the graphical user interface, responsible for managing user interaction. It presents information to the user using data received from the execution layer and forwards requested changes to it.
The execution layer contains the majority of the intricate business logic. It receives requests from the presentation layer and responds with the requested data.

## 3.5 System Design
The application is designed in a frontend-backend architecture. The frontend represents the presentation layer, while the backend represents the execution layer. They communicate via REST: the frontend sends HTTP requests to and receives matching HTTP responses from the backend.
The frontend comprises a single module built on Angular and TypeScript. This module is accessible and operable through the user's web browser. Its primary responsibility is to showcase information and respond to user inputs. This is achieved by transmitting HTTP requests to the backend, which in turn provides the necessary data for display.

The backend, on the other hand, serves as a straight-forward server module that facilitates CRUD (Create, Read, Update, Delete) operations through HTTP requests initiated by the frontend.

# 4. Analyse of the Problems

Following Problems were found:

**1. No Dashboard and no operations are possible**

The Application shows some operation possibilities (adding and deleting dashboards) but there are no dashboards on the user screen.

**2. Mixed Languages**

The application translates itself incompleted.

**3. Descriptions are not clear, no clear error descriptions.**

The components of the application are not user-frienldy and not well described.

**4. AAS-Call per URL-Call not possible**

The Call per URL is not possible, because there is no Server-Connection to the selected assets. Thus The application can`t show the assets.

**5. Unappropriated window size**

The application doesent change its formatation, when it the window becomes smaller, so that the important information can`t be seen for the user.

**6. Parallel Selection is not possible**

The assets can`t be selected parallel, only a single asset can be selected by a checkbox, which takes too much time for the user.

**7.Downloading not possible**

The assets can`t be downloaded in variable formatations.

**8. Lack of Sorting and Filtering possibilities**

The assets can only be filtered by their names. 

# 5. Requirements

## 5.1 Functional Requirements

### FREQ1: Possible access to the dashboard

|   |   |
|---|---|
| **Description** | It should be possible, that the dashboard is visible on the screen for the user. It has to be programmed the User interface for the dashboard and also a suitable backend. |
| **Acceptance Points** | - User can see the dashboard on the screen <br> - Information about the assets appear in real-time |
| **Related Use Case** | Use Case 1 |
| **Originator** | Customer |

---

### FREQ2: Operations on the dashboards are possible

|   |   |
|---|---|
| **Description** | Adding and Deleting Dashboards have to be possible for the use. It is only necessary to develop the User Interface and the backend. |
| **Acceptance Points** | - User can add dashboard with a "plus-button" <br> - dashboard is only added, when the user gives the dashboard a name. <br> - User can delete a dashboard, with clicking on it and push the "delete-button" |
| **Related Use Case** | Use Case 2 |
| **Originator** | Customer |

---

### FREQ3: Components do their functions

|   |   |
|---|---|
| **Description** | It should be clear, which functions the UI-Components have. UI-Components have to be adapted to the View, in which the user is. The UI-Components have to described in a Pop-up, which the User sees, when he hovers on the affected component. |
| **Acceptance Points** | - Every Component is described <br> - Pop-ups with description appear, when user hovers over them <br> - Every pop-up has the same design for uniqueness |
| **Related Use Case** | Use case 3 |
| **Originator** | Customer |

---

### FREQ4: Changing language is possible

|   |   |
|---|---|
| **Description** | The User should have possibility to use the application in other languages. Two languages have to be available for the User. |
| **Acceptance Points** | - Whole application can be translated in English <br> - Whole application can be translated to German |
| **Related Use Case** | Use Case 4 |
| **Originator** | Customer |

---

### FREQ5: Clear Error Detection

|   |   |
|---|---|
| **Description** | It should be clear for the user, why a process couldn`t start; the user should get a clear error description. The descriptions should appear after a while for the comfortability of the users. |
| **Acceptance Points** | - Error messages are described clearly <br> - Error messages disappear after 5 seconds |
| **Related Use Case** | Use Case 5 |
| **Originator** | Customer |

---

### FREQ6: AAS-Access via URL

|   |   |
|---|---|
| **Description** | The user should be able to access a certain AAS object by putting the URL into the search bar in the "View" section. The AAS object gets displayed on the webpage. |
| **Acceptance Points** | - The search bar in the "View" section allows URL input <br> - The found AAS gets displayed immediately |
| **Related Use Case** | Use Case 6 |
| **Originator** | Customer |

---

### FREQ7: Display Asset information

|   |   |
|---|---|
| **Description** | When the user inspects an AAS the relevant information such as name, id etc. gets displayed in a clear overview next to the components picture. |
| **Acceptance Points** | - Shows big picture of AAS <br> - Displays information next to the picture in a table |
| **Related Use Case** | Use Case 7 |
| **Originator** | Customer |

---

### FREQ8: Parallel Selection of Assets

|   |   |
|---|---|
| **Description** | By selecting several AAS via the checkbox, the user can view all selected AAS in the "View" section. |
| **Acceptance Points** | - "View" section displays several AAS objects listed in a table |
| **Related Use Case** | Use Case 8 |
| **Originator** | Customer |

---

### FREQ9: Sort and Filter function

|   |   |
|---|---|
| **Description** | The user can put other attributes related to an AAS object into the search bar to find an object. |
| **Acceptance Points** | - Filters check all received attributes of an AAS, not only name and ID <br> - Fitting AAS get displayed |
| **Related Use Case** | Use Case 9 |
| **Originator** | Customer |

---

### FREQ10: Download function

|   |   |
|---|---|
| **Description** | AAS objects can be downloaded in XML or JSON format |
| **Acceptance Points** | - Download button with format selection <br> - Download button inactive if no AAS is selected, active if one or more AAS are selected |
| **Related Use Case** | Use Case 10 |
| **Originator** | Customer |

---

### FREQ11: Support of the Plate Generator according to IEC 63365

|   |   |
|---|---|
| **Description** | The Nameplate Generator should be integrated and improved in the application.|
| **Acceptance Points** | - API is implemented. <br> - Generator works (QR-Code can be scanned). <br> - fast Server connection  |
| **Related Use Case** | Use Case 11 |
| **Originator** | Customer |

---

### FREQ12: Switch function between very detailed mode and less detailed mode (expert and light mode)

|   |   |
|---|---|
| **Description** | The User can change the viewed information in the "View" section. "Light" mode automatically displays most relevant information (name, ID). "Expert" mode displays all available information. |
| **Acceptance Points** | - Switch button to change between "Expert" and "Light" mode. <br> - Selected mode influences displayed information |
| **Related Use Case** | Use Case 12 |
| **Originator** | Customer |

---

### FREQ13: Adapted window-size for asset information

|   |   |
|---|---|
| **Description** | The webpage is responsive to the screen size of a device. |
| **Acceptance Points** | - Webpage components adapt to screen size <br> - PC and mobile display |
| **Related Use Case** | Use Case 13 |
| **Originator** | Customer |

---

### FREQ14: Support of "Hierarchical Structures enabling Bills of Material"

|   |   |
|---|---|
| **Description** | The webpage should allow requests and display for available AAS on the dashboard. |
| **Acceptance Points** | - Parsing and organizing AAS data to construct a hierarchical representation of the BOM structure <br> - Displayed hierarchical structure of the BOM on the dashboard, showcasing the relationships between various AAS instances and their components  |
| **Related Use Case** | Use Case 14 |
| **Originator** | Customer |

---
### FREQ15: Error Handling

|   |   |
|---|---|
| **Description** | The system must provide comprehensive error handling and logging mechanisms to facilitate efficient troubleshooting and debugging. |
| **Acceptance Points** | - The system logs all errors, warnings, and exceptions, including relevant information such as error messages, timestamps, and the context in which they occurred. <br> - Error handling is consistent throughout the system, adhering to established error codes and messages. <br> - Error messages are user-friendly and provide guidance or relevant information to assist users in resolving issues. <br> - The error handling mechanism must be integrated with system monitoring tools and should be capable of generating alerts for critical errors. <br> - The system must maintain error logs with a history of errors, enabling the identification of recurring issues or patterns. |
| **Originator** | Customer |

---

## 5.2 Non-functional Requirements

### NFREQ1: Usability

|   |   |
|---|---|
| **Description** | The user should be able to understand how to use the web application and its buttons within 2 minutes. |
| **Acceptance Points** | - All buttons have a hover information <br> - All symbols used can not be misinterpreted <br> - A help button explains all functions available |
| **Originator** | Customer |

---

### NFREQ2: Performance

|   |   |
|---|---|
| **Description** | The software must consistently deliver high performance in terms of data processing speed and the generation of nameplates. This requirement also encompasses the efficient retrieval of AAS data from an external source when a reference is provided. |
| **Acceptance Points** | - Average response time not over 5 seconds |
| **Originator** | Customer |

---

### NFREQ3: Availability

|   |   |
|---|---|
| **Description** | The software must consistently deliver high performance in terms of data processing speed and the generation of nameplates. This requirement also encompasses the efficient retrieval of AAS data from an external source when a reference is provided. |
| **Acceptance Points** | - Average response time not over 3 seconds |
| **Originator** | Customer |

---


### NFREQ4: Reliability

|   |   |
|---|---|
| **Description** | The provided information of an AAS must be correct. Accessing existing AAS via URL must be ensured. |
| **Acceptance Points** | - Received information belongs to requested AAS / URL |
| **Originator** | Customer |

---

### NFREQ5: Documentation

|   |   |
|---|---|
| **Description** | Changes and new functions must be documented in the help section. |
| **Acceptance Points** | - All new functions and changes are explained in the help section. Dates ensure when changes were made. |
| **Originator** | Team |



### NFREQ6: Testing

|   |   |
|---|---|
| **Description** | Each Fulfilled Requirement needs to ne tested. |
| **Acceptance Points** | - Testing Protocols are complete.|
| **Originator** | Team |



