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

**<Use Case 1> User can see the Dashboard**

When the Application runs and the user switches to the View Dashbaord, there is no Dashboard on the screen. The User should be able to see the Dashboard immadiately.

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/c3270835-9cdb-4cd9-aeaa-ac2e970d88bc)


**<Use Case 2> User is able to see statistics about the assets**

We found two buttons in the project, which can't be selected. The function of the buttons are unknown and not clear.

**<Use Case 3> User is able to switch to the language german**

When the language is switched to German, not all sentences are translated well in the german language.



![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/d7dd6e37-58b8-4eb7-83a9-e18b24b5fdf5)



**<Use Case 4> User can use the dashboard**


![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/8db2e114-35e0-4f78-93d2-6bfaad50324e)



The User has the possibility to add and delete Dashboards. 

**<Use Case 5> User doesen`t have to write Endpoints, if he wants to add a server**

**<Use Case 6> User can select many assets at the same time, instead of clicking on their checkbuttons**

If the User stretches a window with its mouse on the assets, those will be selected. If the User clicks then on the delete-button, the selected Assets will be deleted,

**<Use Case 7> User can see, how the assets are listed alphabetically**

The application doesen`t show the options name, just the pictures. So it is not always clear, which funtions the buttons have. The User is able to see the options functions by cursing with the mouse on it.

**<Use Case 8> User is able to see more than one asset in the Function view**

The application just show one selected Asset in the View Option. The User should be able to see more than one Asset on this view; the maximum should be twenty Assets.










**<Use Case 9> User can download Assets**

The application always throws an error, when the user tries to download an asset. The User should be able to download the assets. If even a Error appears, the error shall shwo why teh download wasn`t successful with a short description in the UI.

## Requirements
# Product Data
# Other Product Characteristics