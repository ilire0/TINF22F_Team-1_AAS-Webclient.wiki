# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 03.11.23   | Ümmühan Ay   | first one      |
|   1.1   | 04.11.23   | Ümmühan Ay, Rafael Pernas Sancho  | last for this semester      |
|   1.2   | 08.03.24   | Ümmühan Ay  | first for this semester  |
|   1.3   | 13.03.24   | Ümmühan Ay  | Diagrams are now in it  |   
|   1.4   | 12.04.24   | Ümmühan Ay  | Use Cases were changed |     


# Table of contents


1. [Goals of the project](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#goals-of-the-project)

1. [Product Environment](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-environment)
 
1. [Product Usage](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-usage)

    - [Features](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#features)

      - [Use Cases](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#use-cases)


# Goals of the project

The goal of the project is the further development of an AAS web client. There was already a predecessor group working on the project. The predecessor group provided the main features of the project such as frontend and backend, but the client still has some shortcomings that need to be addressed. Among other things, the application should be made more user-friendly by allowing support for server browsing and URL direct calls to individual AAS. In addition, it must be possible to see only the relevant information in user mode. Furthermore, the nameplate generator needs to be fixed and the submodel "Hierarchical Structures enabling Bills of Material" should be supported in the application. There should be a structured online user documentation (using mkDocs). The application should be tested against a diverse AAS server infrastructure. Lastly, the application should be set up in a user-friendly manner on the host system.

# Product environment

The AASPortal (Asset Administation Shell) is a model of the so-called digital twin and is so far the most important tool for Industry 4.0. A digital twin is the representation of a mostly physical object in reality. The image must match the physical object in terms of external characteristics. The predecessor project is based on a project of the Fraunhofer Institute (Link to the Repository: https://github.com/FraunhoferIOSB/AASPortal).

At the beginning of the project, it was discovered that the server was not working, so we wrote to the Fraunhofer Institute on GitHub. We had to decide whether to work with the previous group's project, or to work with the AAS-project of another further studigroup. We decided us for the projects of the previous students.


# Product Usage

## Features

Following Features are defined for the Improvements:

### **<Feature_1> Error Handling**

The application has some lacks in the following categories:

#### **<Feature_.1.1> Clear Error Messages**
Errors are not clear in their description for the user and its UI is not modern. It should be clear, that the user sees a clear error message with modern design.

#### **<Feature_1.2> Error Cases are Missing**
Not every Error Case is catched or defined. For example, if a server-url is not available, the site is loading forever without giving any further feedback. The relevant error cases have to be defined and the errors should be structured in a way to help the user to know what went wrong.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/d6aa344f-9058-44c7-9de5-32ce12673127)
<sub> Page is loading without an end, because the url is not available. And no error appears, although it should. </sub>


### **<Feature_2> Integration of the Nameplate-Generator according to IEC 63365**

#### <Feature_2.1> **Implementation of the nameplate-generator**

The Nameplate-Generator should be successfully implemented in the AAS-Webclient project. This means, that when an asset is selected, the QR is Immediately displayed. When the QR-Code is scanned it has to return information about the asset. 

For more information about the namaplate-generator, follow this link:

https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate


#### **<Feature_2.2> Documentation**

There manual has to be updated about the namepate-generator, which has to be defined in a chapter. 

Here can you find the repository for the nameplate-generator: 

https://github.com/TTRSF/TINF22F-Team2-Nameplate-Generator


### **<Feature_3> Support of the Submodel „Hierarchical Structures enabling Bills of Material“**

Every asset has a structure in its building. The first object is the asset itself (for example a car). When an user clicks on it, a birghter table should be opened, where the parts of the object can be clicked on (wheel, backmirror, and so on). When the user clicks on the parted pieces of the objects he can see the scope of materials, which are needed for each part of the object. //Verlinkungen hier

For more information, follow this link:

https://github.com/admin-shell-io/submodel-templates/tree/main/published/Hierarchical%20Structures%20enabling%20Bills%20of%20Material/1/0



## Use Cases

### **<Use Case 1> Hosting of the project of the Github-Project**

The user is able to use the project by clicking on a link in GitHub.


### **<Use Case 2> User-friendly Installation of the Webapplication to the Host-System**

The application can be installed in an uncomplicated way to the Host-system.


### **<Use Case 3> Improved Usability**

#### <Use Case 3.1> User Mode
The user wants an user mode, where he only sees the relevant information of the assets, such as the manufcaturer, the name, the id and the nameplate-generator. It should be like that, that the default user sees a clear, structured design of the page and that the user knows here to find these information. 

#### **<Use Case 3.2> Expert Mode**
The user wants an expert mode, where he sees all information about the asset, also the materials and the url for the asset (s. Use Case 4).

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/d72ae9ac-1d7e-4618-9780-1094b617bbec)

<sub> Too much information for the default user. In User mode only the most important information should be seen. </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/96cc4b52-bd26-4709-9abe-ae272972a825)

<sub> Switch Function: how the user should switch to User or Expert Mode </sub>

#### **<Use Case 3.3> Menu Navigation**
The user wants a context-senisitive navigation in the application. All components should appear in the form they should. This is not the case e.g., the filter function is not shown is some cases, when the server-url is given.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/691c2f3e-75aa-496b-a8ce-7e3844bb2628)

<sub> This is the  general way the header should look like. In some cases, this structure does not appear e.g. the filter function for the year are not seen when an asset is called. </sub>


### **<Use Case 4> Support of Server-Browsing and direct URL-call**


#### **<Use Case 4.1> Server Browsing via the table of contents**

The user wants to use a table of contents. When the user clicks on one chapter, he will be redirected to this page.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/369f7ea1-30a4-45c8-8800-077d6f7e5d1e)

<sub> The table of contents could be designed somewhere under the searchbar e.g. </sub>

#### **<Use Case 4.2> Calling asset by URL**

The user wants to call the asset by an url. The whole url should be only available in the expert mode. The url istself shall the response the JSON Formatation of the assets.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/95c2c943-0689-4f2c-ae1d-33c6f338fa97)

<sub> In the expert mode: Here should be the url,where the assets can be downloaded as a JSON file </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/4833f1da-fd51-4f2d-94e1-b0ce11a6b278)

<sub> What the downloaded asset should show for example </sub>



