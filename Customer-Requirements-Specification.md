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

### **<Feature_1>Improved Usability**

The application has some lacks in the following categories:

#### **Error Handling**
1. Error Handling is not clear in its description for the user and its UI is not modern. It should be clear, that the user sees a clear error message with 
  modern design.
1. Some error messages don't appear in the way they should, f.e. when a user tries to add a seever url, which is not correct, no error appears. There 
  need to be more error messages in the application.

#### **Structure of functions**
- The user should have a clear structure of the function in the application. there should be a button in form of a question mark, where the user is 
  redirected to the user mabual of the application.
- It has to be clear for the user, where the functions can be found, f.e. the searchbar should be there, where the asset should be seen.

### **<Feature_2>Support of Server-Browsing and direct URL-call**

The application shall have two kind of modes:

- 



### **Definition of a Default-“User“-Mode** and an "Expert-mode"



### **Integration of the Nameplate-Generator according to IEC 63365**




### **Support of the Submodel „Hierarchical Structures enabling Bills of Material“**





### **<Use Case 1> Hosting  of the Functionality of the Github-Project**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The application functionality is hosted in the Github project. | The web application and GitHub | The Github project is available and the application is ready for hosting. | The application functionality is successfully hosted in the Github project. |  Developers and Administrators |User starts application locally via GitHub. |


### **<Use Case 2> User-friendly Installation of the Webapplication to the Host-System**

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