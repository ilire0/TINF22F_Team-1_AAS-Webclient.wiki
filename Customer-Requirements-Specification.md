# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 03.11.23   | Ümmühan Ay   | first one      |


# Table of contents

1. [Problems during the project](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#problems-during-the-project)

1. [Goals of the project](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#goals-of-the-project)

1. [Product Environment](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-environment)
 
1. [Product Usage](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-usage)

    - [Use Cases](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#use-cases)

     - [Requirements](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#requirements)

  
5. [Product Data](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-data)

6. [Other Product Characteristics](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#other-product-characteristics)

# Problems during the project

At the beginning of the project, it was discovered that the server was not working, so we wrote to the Fraunhofer Institute on GitHub. We had to decide whether to work with the previous group's project, or to work with the AAS-project of the Fraunhofer Institute.

# Goals of the project

The goal of the project is the further development of an AAS web client. There was already a predecessor group working on the project. The predecessor group provided the main features of the project such as frontend and backend, but the client still has some shortcomings that need to be addressed. Among other things, the application should be made more user-friendly by allowing support for server browsing and URL direct calls to individual AAS. In addition, it must be possible to see only the relevant information in user mode. Furthermore, the nameplate generator needs to be fixed and the submodel "Hierarchical Structures enabling Bills of Material" should be supported in the application. There should be a structured online user documentation (using mkDocs). The application should be tested against a diverse AAS server infrastructure. Lastly, the application should be set up in a user-friendly manner on the host system.

# Product environment

The AASPortal (Asset Administation Shell) is a model of the so-called digital twin and is so far the most important tool for Industry 4.0. A digital twin is the representation of a mostly physical object in reality. The image must match the physical object in terms of external characteristics. The predecessor project is based on a project of the Fraunhofer Institute.

# Product Usage
## Use Cases

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/43f99651-6996-4020-a89c-381e41fec85a)

<sub> Use Case Diagram </sub>

Following Use Cases are defined for the Improvements:

### **<Use Case 1> User has quick access to the Tools in the application**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The User can make and manage a dashboard and can call it with HEBOM. | The application itself. | Needs running server or HEBOM | Existing Dashboards are shown in drop-down menu. New dashboards get added (Connection to HEBOM is needed). | Every end-user of the application. | When the user presses the plus symbol, a new dashboard is created. When the user presses onto the drop-down menu all the existing dashboards are shown. |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/7c7d3ce6-36a4-4624-afb0-1e49a8ab1a36)

<sub> User has no visible Dashboard. </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/29c98807-40fe-4b3f-81ab-1a555eae8cff)

<sub> Activity Diagram </sub>

### **<Use Case 2> User knows the functions of the components in the application**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Every Button has a function, which triggers an event. Buttons with no clear intrsuctions will be deleted. The buttons functions descriptions will appear are hovered. | The application itself. | Needs running server. | A suitable event is triggered by clicking on the buttons. If you hover over a button, its function is displayed | Server: Frontend und Backend. | Hover und Onclick der Buttons. |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/c00e8725-bc13-4b3a-bca8-40d804fee8e8)

<sub> Functions of the buttons are not clear. </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/9cbaf295-7ada-4274-9667-e284b6af78de)

<sub> how the user knows the function of the component </sub>

**Use Case Objective:** Every Button has a function, which triggers an event. Buttons with no clear intrsuctions will be deleted. The buttons functions descriptions will appear are hovered.

**System Boundary:** The application itself.

**Precondition:** Needs running server.

**Postcondition on success:** A suitable event is triggered by clicking on the buttons. If you hover over a button, its function is displayed

**Involved User:** Server: Frontend und Backend.

**Trigger Event:** Hover und Onclick der Buttons.

### **<Use Case 3> User is able to switch to other languages**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The user should be provided with a holistic translation of the website. | The application itself. | Running Server, existing Translation. | The entire web application is translated into the selected language. | Every-end user of the application. | Selection of the language |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/2cf40a4d-278c-4471-855e-60f98c418e44)
<sub> Languages are mixed here. </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/c11c3fd5-4af8-4528-9008-063505fd6dc3)
<sub> Changing language </sub>

### **<Use Case 4> Clear Error Detection for the User**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Output errors should have a uniform display and provide meaningful error messages. The error messages should also disappear after a while. | The application itself. | Running Server. | Correct and meaningful display of errors. | Every-end User of the Application | various (forgotten email, wrong password...). |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/0502fc78-b2f3-471c-8245-992d8876714b)
<sub> Errors are not descripted clearly. </sub>

### **<Use Case 5> User can call AAS via URL**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| By entering the URL of an AAS object, the object should be displayed. | The application itself. | Running server, expansion to other servers. | The desired object is displayed by entering the URL. | Every-end User of the Application. | Enter in the search function. |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/6b44fbf6-e7c2-4732-90f1-8c70fd9858be)
<sub> Calling AAS with URL </sub>

### **<Use Case 6> User can select many assets at the same time**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The Assets | The application itself. | Running Server. | Searched Objects will be displayed. | Every-end User of the Application. | Input of the filter input. |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/f7a4f9c7-c32a-45b4-844b-c33ab6e8a2a7)
<sub> The User can only select the assets with clicking on the checkboxes. </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/baf553f3-25df-4953-9d8c-bac58edb3ef3)
<sub> Users selects Assets </sub>

If the User stretches a window with its mouse on the assets, those will be selected. If the User clicks then on the delete-button, the selected Assets will be deleted.

### **<Use Case 7> User can sort and filter**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| The user should still be able to filter the objects by entering specific characteristics, e.g. if the ID or name is not known (by year e.g.). It should be also possible to sort the assets. | The application itself. | Running Server. | Searched Objects will be displayed. | Every-end User of the Application. | Input of the filter input. |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/bef7b247-f3e3-4e42-8b07-1464c6033df4)
<sub> filtered only by names </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/d7061115-bbab-4be9-b39a-2c7a0444194f)
<sub> Sorted by alphabet </sub>

### **<Use Case 8> User can download Assets**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| It should be possible to download the assets easily with a click of the button. | The application itself. | Running Server. | Uploaded objects are displayed in the list, downloaded objects are saved locally on the user device. | Every-end User of the Application. | Up- and Downloadbutton. |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/3da0fb39-ec8b-4a75-85d2-ce9c6c710335)
<sub> Download of the Assets is not possible </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/c4843a51-66e8-409a-83ad-37d309b9e04f)
<sub> Download; acitivty diagram </sub>

### <Use Case 9>: Support of the Plate Generator according to IEC 63365 

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| It should be easy for the user to get the most important information about the product with this tool by scanning the QR-Code. | Nameplate-Generator. | Connection to the Nameplate-Generator. | QR-Code can be scanned, product data can be generated by Nameplate generator. | Experts and Every-End User. | Clicking on the Nameplate. |

**Use Case Objective:** It should be easy for the user to get the most important information about the product with this tool by scanning the QR

**Use Case Objective:** It should be easy for the user to get the most important information about the product with this tool by scanning the QR-Code.

**System Boundary:** Nameplate-Generator.

**Precondition:** Connection to the Nameplate-Generator.

**Postcondition on success:** QR-Code can be scanned, product data can be generated by Nameplate generator.

**Involved User:** Experts and Every-End User.

**Trigger Event:** Clicking on the Nameplate.


### <Use Case 10>: Improve and expand the view of AAS objects (expert and light mode) 

**Use Case Objective:** The user should have an expert and light mode available, which influences the detail of the display of the AAS objects.

**System Boundary:** The application itself.

**Precondition:** Running Server.

**Postcondition on success:** Light mode shows the most important information, expert mode shows all information.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Button for switching mode.


### <Use Case 11> User can see the relevant information with changed window size

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/9b720015-2f4d-4f61-9ae9-2c5aba75fcf6)

<sub> No Transparency in the formatation </sub>



**Use Case Objective:** The information about the assets f.e. the ID should be shown on a smaller window.

**System Boundary:** The application itself.

**Precondition:** Not required.

**Postcondition on success:** All relevant information can be seen, no full sized window required.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Minimizing the window.


## Requirements

Nameplate
Expert mode/light mode


## REQ1/ Dashboard/ ##

The Dashboard should be shown on the Webpage.

## REQ2/ Visual Components/ ##

The functions of the Visual Components have to be clear for the user.

## REQ3/ Correct Translation/ ##

The web page should eb translated in the choosen language.

## REQ4/ Download Access/ ##

The user is able to download the asset and he can decide, where he wants to download it.

## REQ5/ Filter(Year)and Sort by Alphabet ##

The user can filter the assets by year and sort them by year and alphabetically.

## REQ6/ Dashboard Operations/ ##

The user is able to use the dashboard Intuitively. The user can add and delete dashboards and can add new one and can change their names.

## REQ7/ Error handling/ ##

The application shows the user correct error messages.

## REQ8/ Get AAS by URL-Call/ ##

The user can call and get an asset by its URL.

## REQ9/ Nameplate-Generator/ ##

The QR-Code has to involve the correct product data and it should be possible to scan it.

## REQ10/ Expert mode/Light mode/ ##

The user sees all information of the asset in the expert mode. In the light mode, the user only sees the relevant information.

# Product Data

The endpoints are unique names for AAS-Container. These container can be AASX Server, OPC UA Server or AAS Registry. The mentioned servers deliver the data.

# Other Product Characteristics

**Usability**

The Application is User friendly and has a comfort Design.

**Adaptivity**

The Application is adaptive in its formation.

**Browsing**

The Web page should work on every Browser.