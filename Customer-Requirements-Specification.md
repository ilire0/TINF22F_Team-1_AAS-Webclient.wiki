# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 03.11.23   | Ümmühan Ay   | first one      |
|   1.1   | 04.11.23   | Ümmühan Ay, Rafael Pernas Sancho  | last for this semester      |


# Table of contents


1. [Goals of the project](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#goals-of-the-project)

1. [Product Environment](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-environment)
 
1. [Product Usage](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-usage)

    - [Use Cases](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#use-cases)

      - [Requirements (overview)](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#requirements-goals)

4. [Other Product Characteristics](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#other-product-characteristics)


# Goals of the project

The goal of the project is the further development of an AAS web client. There was already a predecessor group working on the project. The predecessor group provided the main features of the project such as frontend and backend, but the client still has some shortcomings that need to be addressed. Among other things, the application should be made more user-friendly by allowing support for server browsing and URL direct calls to individual AAS. In addition, it must be possible to see only the relevant information in user mode. Furthermore, the nameplate generator needs to be fixed and the submodel "Hierarchical Structures enabling Bills of Material" should be supported in the application. There should be a structured online user documentation (using mkDocs). The application should be tested against a diverse AAS server infrastructure. Lastly, the application should be set up in a user-friendly manner on the host system.

# Product environment

The AASPortal (Asset Administation Shell) is a model of the so-called digital twin and is so far the most important tool for Industry 4.0. A digital twin is the representation of a mostly physical object in reality. The image must match the physical object in terms of external characteristics. The predecessor project is based on a project of the Fraunhofer Institute.
At the beginning of the project, it was discovered that the server was not working, so we wrote to the Fraunhofer Institute on GitHub. We had to decide whether to work with the previous group's project, or to work with the AAS-project of the Fraunhofer Institute.


# Product Usage
## Use Cases

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/43f99651-6996-4020-a89c-381e41fec85a)

<sub> Use Case Diagram </sub>

Following Use Cases are defined for the Improvements:

### **<Use Case 1> Improved Usability**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The user can access and manage the application tools quickly and efficiently. | The application itself. | The application and the AAS server are running. The URl direct call is possible.| - UI looks modern, - Better explaining error messages for the user, - user knows how to use the application.| Every end-user of the application. | When the user clicks on the server menue, he has a choice between adding a server or see all the currect servers. When he makes an unallowed operation, a clear, error message appears with a clear error message. |


### **<Use Case 2> Support of Server-Browsing and direct URL-call**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| User can add and delete dashboards.| The application itself. | Needs running server. | Adding dashboard is possible, deleting dashboard is possible | Server: Frontend und Backend. | Onvlick the delete or add buttons |


### **<Use Case 3> Definition of a Default-“User“-Mode**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Every Button has a function, which triggers an event. Buttons with no clear intrsuctions will be deleted. The buttons functions descriptions will appear are hovered. | The application itself. | Needs running server. | A suitable event is triggered by clicking on the buttons. If you hover over a button, its function is displayed | Server: Frontend und Backend. | Hover und Onclick der Buttons. |


### **<Use Case 4> Integration of the Nameplate-Generator according to IEC 63365**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The user should be provided with a holistic translation of the website. | The application itself. | Running Server, existing Translation. | The entire web application is translated into the selected language. | Every-end user of the application. | Selection of the language |


### **<Use Case 5> Unterstützung des Submodells „Hierarchical Structures enabling Bills of Material“**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The user should be provided with a holistic translation of the website. | The application itself. | Running Server, existing Translation. | The entire web application is translated into the selected language. | Every-end user of the application. | Selection of the language |



### **<Use Case 6> Hosting  of the Functionality of the Github-Project**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Output errors should have a uniform display and provide meaningful error messages. The error messages should also disappear after a while. | The application itself. | Running Server. | Correct and meaningful display of errors. | Every-end User of the Application | various (forgotten email, wrong password...). |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/0502fc78-b2f3-471c-8245-992d8876714b)
<sub> Errors are not descripted clearly. </sub>


### **<Use Case 7> User-friendly Installation of the Webapplication to the Host-System**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| By entering the URL of an AAS object, the object should be displayed. | The application itself. | Running server, expansion to other servers. | The desired object is displayed by entering the URL. | Every-end User of the Application. | Enter in the search function. |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/6b44fbf6-e7c2-4732-90f1-8c70fd9858be)

<sub> Calling AAS with URL </sub>

# Goals

Here are the listed requirements of the goals:

**G1/ Get AAS by URL-Call/** 

The user can call and get an asset by its URL.

**G2/ Display Assets/** 

The assets should be displayed clearly.

**G3/ Nameplate-Generator/**

The QR-Code has to involve the correct product data and it should be possible to scan it.

**G4/ Mode Managing/**

The user sees all information of the asset in the expert mode. In the light mode, the user only sees the relevant information.

**G5/Documentation/**

It should exist a clear documenattion with mkDOcS.

**G6/Host-System/**

The application should be tested against a diverse AAS server infrastructure.

**G7/Testing aganst adiverse AAS Server Infrastructure/**

The application should be set up in a user-friendly manner on the host system.


# Other Product Characteristics

**Usability**

The Application is User friendly and has a comfort Design.

**Adaptivity**

The Application is adaptive in its formation.

**Reliablity**

The Web page should do, what it should do.