# Changelog

# Table of contents

1. [Problems during the project](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#problems-during-the-project)

1. [Goals of the project](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#goals-of-the-project)

1. [Product Environment](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-environment)
 
1. [Product Usage](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#product-usage)

      - [Business Processes](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/wiki/Customer-Requirements-Specification#business-processes)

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
## Business Processes
## Use Cases

Following Use Cases are defined for the Improvements:

### **<Use Case 1> User has quick access to the Tools in the application**

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/7c7d3ce6-36a4-4624-afb0-1e49a8ab1a36)

<sub> User has no visible Dashboard. </sub>


![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/29c98807-40fe-4b3f-81ab-1a555eae8cff)

<sub> Activity Diagram </sub>

**Use Cases Objective:** The User can make and manage a dashboard and can call it with HEBOM.

**System Boundary:** The application itself.

**Precondition:** Needs running server or HEBOM

**Postcondition on success:** Existing Dashboards are shown in drop-down menu. New dashboards get added (Connection to HEBOM is needed).

**Involved Users:** Every end-user of the application.

**Trigger Event:** When the user presses the plus symbol, a new dashboard is created. When the user presses onto the drop-down menu all the existing dashboards are shown.


### **<Use Case 2> User knows the functions of the components in the application**

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/c00e8725-bc13-4b3a-bca8-40d804fee8e8)

<sub> Functions of the buttons are not clear. </sub>


**Use Case Objective:** Every Button has a function, which triggers an event. Buttons with no clear intrsuctions will be deleted. The buttons functions descriptions will appear are hovered. 

**System Boundary:** The application itself.

**Precondition:** Needs running server. 

**Postcondition on success:** A suitable event is triggered by clicking on the buttons. If you hover over a button, its function is displayed

**Involved User:** Server: Frontend und Backend.

**Trigger Event:** Hover und Onclick der Buttons.

### **<Use Case 3> User is able to switch to other languages**

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/2cf40a4d-278c-4471-855e-60f98c418e44)
<sub> Languages are mixed here. </sub>


![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/c11c3fd5-4af8-4528-9008-063505fd6dc3)
<sub> Changing language </sub>

**Use Case Objective:** The user should be provided with a holistic translation of the website.

**System Boundary:** The application itself.

**Precondition:** Running Server, existing Translation.

**Postcondition on success:** The entire web application is translated into the selected language.

**Involved User:** Every-end user of the application. 

**Trigger Event:** Selection of the language


### **<Use Case 4> Clear Error Detection for the User**

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/0502fc78-b2f3-471c-8245-992d8876714b)
<sub> Errors are not descripted clearly. </sub>

**Use Case Objective:** Output errors should have a uniform display and provide meaningful error messages. The error messages should also disappear after a while.

**System Boundary:** The application itself.

**Precondition:** Running Server.

**Postcondition on success:** Correct and meaningful display of errors.

**Involved User:** Every-end User of the Application

**Trigger Event:** various (forgotten email, wrong password...).


### **<Use Case 5> User can call AAS via URL**


![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/6b44fbf6-e7c2-4732-90f1-8c70fd9858be)

<sub> Calling AAS with URL </sub>

**Use Case Objective:** By entering the URL of an AAS object, the object should be displayed.

**System Boundary:** The application itself.

**Precondition:** Running server, expansion to other servers.

**Postcondition on success:** The desired object is displayed by entering the URL.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Enter in the search function.

### **<Use Case 6> User can select many assets at the same time**


![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/f7a4f9c7-c32a-45b4-844b-c33ab6e8a2a7)

<sub> The User can only select the assets with clicking on the checkboxes. </sub>


If the User stretches a window with its mouse on the assets, those will be selected. If the User clicks then on the delete-button, the selected Assets will be deleted.

**Use Case Objective:** The Assets

**System Boundary:** The application itself.

**Precondition:** Running Server.

**Postcondition on success:** Searched Objects will be displayed.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Input of the filter input.

### **<Use Case 7> User has a filter with many functions**

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/bef7b247-f3e3-4e42-8b07-1464c6033df4)

<sub> The filter can only filter by name </sub>

**Use Case Objective:** The user should still be able to filter the objects by entering specific characteristics, e.g. if the ID or name is not known.

**System Boundary:** The application itself.

**Precondition:** Running Server.

**Postcondition on success:** Searched Objects will be displayed.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Input of the filter input.


### **<Use Case 8> User can store many assets in the function view**

**Use Case Objective:** More Assets, which were selected, can be seen in the section View. It is not possible to store the assets.
 
**System Boundary:** The application itself.

**Precondition:** Running Server.

**Postcondition on success:** Searched Objects will be displayed.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Clicking and downloading the Assets.


### **<Use Case 9> User can download Assets**

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/3da0fb39-ec8b-4a75-85d2-ce9c6c710335)

<sub> Download of the Assets is not possible </sub>


**Use Case Objective:** It should be possible to download the assets easily with a click of the button.

**System Boundary:** The application itself.

**Precondition:** Running Server.

**Postcondition on success:** Uploaded objects are displayed in the list, downloaded objects are saved locally on the user device.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Up- and Downloadbutton.

### <Use Case 10>: Support of the Plate Generator according to IEC 63365 

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/c4843a51-66e8-409a-83ad-37d309b9e04f)

<sub> Download </sub>

**Use Case Objective:** It should be easy for the user to get the most important information about the product with this tool by scanning the QR-Code.

**System Boundary:** Nameplate-Generator.

**Precondition:** Connection to the Nameplate-Generator.

**Postcondition on success:**

**Involved User:** Experts and Every-End User.

**Trigger Event:** Clicking on the Nameplate.


### <Use Case 11>: Improve and expand the view of AAS objects (expert and light mode) 

**Use Case Objective:** The user should have an expert and light mode available, which influences the detail of the display of the AAS objects.

**System Boundary:** The application itself.

**Precondition:** Running Server.

**Postcondition on success:** Light mode shows the most important information, expert mode shows all information.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Button for switching mode.

### <Use Case 12> User can see the relevant information with changed window size

**Use Case Objective:** The information about the assets f.e. the ID should be shown on a smaller window.

**System Boundary:** The application itself.

**Precondition:** Not required.

**Postcondition on success:** All relevant information can be seen, no full sized window required.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Minimizing the window.

### <Use Case 13> User can registrate and login

**Use Case Objective:** Login is required for people, who are normal users or experts.

**System Boundary:** The application itself.

**Precondition:** Running Server.

**Postcondition on success:** User will be login and his name is on the screen.

**Involved User:** Every-end User of the Application.

**Trigger Event:** Login and Registration Button.


## Requirements


## REQ1/ Server Validation/ ##

## REQ2/ Visual Components/ ##

## REQ3/ Dashboard/ ##

## REQ4/ Automatic translation/ ##

## REQ5/ Download Access/ ##

## REQ6/ Sort by Alphabet/Year/ ##

## REQ7/ Save the Assets/ ##

## REQ8/ Dashboard Operations/ ##


# Product Data
# Other Product Characteristics