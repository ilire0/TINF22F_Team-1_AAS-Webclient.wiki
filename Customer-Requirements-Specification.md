# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 03.11.23   | Ümmühan Ay   | first one      |
|   1.1   | 04.11.23   | Ümmühan Ay, Rafael Pernas Sancho  | last for this semester      |
|   1.2   | 08.03.24   | Ümmühan Ay  | first for this semester  |
|   1.3   | 13.03.24   | Ümmühan Ay  | Diagrams are now in it  |      


# Table of contents


1. [Goals of the project](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#goals-of-the-project)

1. [Product Environment](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-environment)
 
1. [Product Usage](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-usage)

    - [Features](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#features)

      - [Use Cases](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#use-cases)


# Goals of the project

The goal of the project is the further development of an AAS web client. There was already a predecessor group working on the project. The predecessor group provided the main features of the project such as frontend and backend, but the client still has some shortcomings that need to be addressed. Among other things, the application should be made more user-friendly by allowing support for server browsing and URL direct calls to individual AAS. In addition, it must be possible to see only the relevant information in user mode. Furthermore, the nameplate generator needs to be fixed and the submodel "Hierarchical Structures enabling Bills of Material" should be supported in the application. There should be a structured online user documentation (using mkDocs). The application should be tested against a diverse AAS server infrastructure. Lastly, the application should be set up in a user-friendly manner on the host system.

# Product environment

The AASPortal (Asset Administation Shell) is a model of the so-called digital twin and is so far the most important tool for Industry 4.0. A digital twin is the representation of a mostly physical object in reality. The image must match the physical object in terms of external characteristics. The predecessor project is based on a project of the Fraunhofer Institute.
At the beginning of the project, it was discovered that the server was not working, so we wrote to the Fraunhofer Institute on GitHub. We had to decide whether to work with the previous group's project, or to work with the AAS-project of another further studigroup. We decided us for the projects of the previous students.


# Product Usage

## Features

Following Use Cases are defined for the Improvements:

### **<Feature_1> Error Handling**

The application has some lacks in the following categories:

#### **<Feature_.1.1> Clear Error Messages**
Error Handling is not clear in its description for the user and its UI is not modern. It should be clear, that the user sees a clear error message with modern design.

#### **<Feature_1.2> Errors appear in the right place**
Some error messages don't appear in the way they should, f.e. when a user tries to add a server url, which is not correct, an error appears. There need to be more error messages in the application.

#### **<Feature_1.3> Some Error Cases are Missing**
Not every Error Case is catched or defined. For example, if a server-url is not available, the site is still loading, although it won`t show any results.


### **<Feature_2> Support of Server-Browsing and direct URL-call**

#### **<Feature 2.1> Server Connection needs to be possible**

Right now there is no Server Connection possible. A server connection needs to be established.

#### **<Feature 2.2> Server Browsing via the table of contents**

The application has a table of contents. When the user clicks on one chapter, he will be redirected to this page.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/8486b2de-8b13-473f-8a91-b04525e19876)
<sub>Activity Diagram of Server Browsing</sub>

#### **<Feature 2.3> Calling asset by URL**

It is possible to call the assets by the url. The whole url should be only available in the expert mode. The url istself shall the response the JSON Formatation of the assets.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/f2da1dd9-5ccb-44aa-9675-92f132511623)
<sub>Activity Diagram of the function adding new server</sub>


### **<Feature_3> Improved Userbility

Two modes need to be implemented in the application: The user and the expert mode.

#### <Feature_3.1> User Mode
In the User Mode, only the relevant information can be seen of the assets, such as the manufcaturer, the name, the id and the nameplate-generator. It should be like taht, that the default user sees a clear, structured design of the page and that the user knows here to find these information. 

#### **<Feature_3.2> Expert Mode**
In the Expert mode,  the user sees all information about the asset, also the materials.

#### **<Feature_3.3> All Components appear in the way they should**
The design of the documents should be clear. All components should appear in teh form they should. This is not the case e.g., the filter function is not shown is some cases, when the server-url is given.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/d1e74387-07e7-4795-8bbe-5c4df0e0f232)
<sub>Activity Diagram of switching modes</sub>

### **<Feature_4> Integration of the Nameplate-Generator according to IEC 63365**

#### <Feature_4.1> **Implementation of the nameplate-generator**

The Nameplate-Generator should be successfully implemented in the AAS-Webclient project. This means, that when an asset is called, that the asset with his specifications has a prepared QR-Code. When the QR-Code is scanned it should return the graphical version of the asset.

#### **<Feature_4.2> Documentation**

There should be a link to the documentation of the nameplate-generator. 

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/02cf6fc6-c9da-41d1-931a-718a6cc67358)
<sub>Activity Diagram of using teh nameplate-generator</sub>


### **<Feature_5> Support of the Submodel „Hierarchical Structures enabling Bills of Material“**

Every asset has a structure in its building. The first object is the asset itself (for example a car). When an user clicks on it, a birghter table should be opened, where the parts of the object can be clicked on (wheel, backmirror, and so on). When the user clicks on the parted pieces of the objects he can see the scope of materials, which are needed for each part of the object.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/3d01eef4-da5f-49ab-9ea7-71f3e5c8996e)
<sub>Acitivity Diagram: Viewing information about the asset</sub>


## Use Cases

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/58936049-d5b7-42a9-a2fd-03834d9ecbd7)

<sub>Use Case Diagram for the AAS-Webclient</sub>


### **<Use Case 1> Hosting of the project of the Github-Project**

The user is able to use the project by clicking on a link in GitHub.



### **<Use Case 2> User-friendly Installation of the Webapplication to the Host-System**

The application can be installed in an uncomplicated way to the Host-system.


