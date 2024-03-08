# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 03.11.23   | Ümmühan Ay   | first one      |
|   1.1   | 04.11.23   | Ümmühan Ay, Rafael Pernas Sancho  | last for this semester      |
|   1.2   | 08.03.24   | Ümmühan Ay  | first for this semester  |    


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
At the beginning of the project, it was discovered that the server was not working, so we wrote to the Fraunhofer Institute on GitHub. We had to decide whether to work with the previous group's project, or to work with the AAS-project of another further studigroup. We decided us for the projects of the previous students.


# Product Usage
## Use Cases

Following Use Cases are defined for the Improvements:

### **<Use Case 1> Improved Usability**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The user can access and manage the application tools quickly and efficiently. | The application itself. | The application and the AAS server are running. The URl direct call is possible.| - UI looks modern, - Better explaining error messages for the user, - user knows how to use the application.| Every end-user of the application. | When the user clicks on the server menue, he has a choice between adding a server or see all the currect servers. When he makes an unallowed operation, a clear, error message appears with a clear error message. |


### **<Use Case 2> Support of Server-Browsing and direct URL-call**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| When person searches the url of the server in the searchbar and enters, the according asset of the server will be shown and if it doesen`t exist an error message will be shown. | The application itself. | Needs running server. | Its possible to search the servers in the searchbar and that they will bappear on the screen, when they are choosen. | Server: Frontend und Backend. | Writing an URL to the searchbar and pushing enter.|


### **<Use Case 3> Definition of a Default-“User“-Mode** and an "Expert-mode"

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Two seperate ways to view assets. In the User mode, oly the relevant information of teh assset is seen and in the expert mode all information. | The application itself. | Needs running server. | Two buttons need to be defined. The one starts the user mode of the application the other one, the other one in the expert mode. | Server: Frontend und Backend. | Onclick der Buttons.|


### **<Use Case 4> Integration of the Nameplate-Generator according to IEC 63365**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The nameplat egenrator of the other team is integrated in the project. | The application itself. | Other team is finished with Nameplate generator.| Assets are all in included in the qr code and when the qr code is called, a new page is opened and all the assets are shown in a good style on the screen. | Every-end user of the application. | Selecting the according asset. Scanning the QR-code.  |


### **<Use Case 5> Support of the Submodel „Hierarchical Structures enabling Bills of Material“**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| All assets and all parts are in a folder. In the folder is the main asset and in the other folders are the parts of the asset. | The application itself. | Running Server, existing Translation. Collision with the namplate Generator. | When an asset is clicked, a folder appears on the first page, where the asset is parted into smaller pieces | Every-end user of the application. | Clicking on the server url. |



### **<Use Case 6> Hosting  of the Functionality of the Github-Project**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The application functionality is hosted in the Github project. | The web application and GitHub | The Github project is available and the application is ready for hosting. | The application functionality is successfully hosted in the Github project. |  Developers and Administrators |User starts application locally via GitHub. |


### **<Use Case 7> User-friendly Installation of the Webapplication to the Host-System**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The web application can be installed on the host system in a user-friendly way. | The web application and host system. |Web application and host system The host system is prepared and the installation instructions are available. | The web application is successfully installed on the host system. | Every-end User of the Application. | When the installation of the web application is started on the host system. |


# Goals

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