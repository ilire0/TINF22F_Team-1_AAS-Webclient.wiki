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


![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/909203b6-89e4-4002-a1a9-ee19400541f0)

--> Overview of six of the 9 Use Cases

Following Use Cases are defined for the Improvements:

**<Use Case 1> User can see the Dashboard**

When the Application runs and the user switches to the View Dashbaord, there is no Dashboard on the screen. The User should be able to see the Dashboard immadiately.




![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/e8b8de0d-37f4-45f4-a195-66c958c94a45)






**<Use Case 2> User is able to see statistics about the assets**

We found two buttons in the project, which can't be selected. The function of the buttons are unknown and not clear.

**<Use Case 3> User is able to switch to the language german**

When the language is switched to German, not all sentences are translated well in the german language.




![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/dd96de07-b542-404c-9353-195d475414f8)




**<Use Case 4> User can use the dashboard**

The User has the possibility to add and delete Dashboards. 




![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/fe92b53a-f9db-41ae-a2de-3be714cb434b)





**<Use Case 5> User doesen`t have to write Endpoints, if he wants to add a server**

**<Use Case 6> User can select many assets at the same time, instead of clicking on their checkbuttons**

If the User stretches a window with its mouse on the assets, those will be selected. If the User clicks then on the delete-button, the selected Assets will be deleted.




![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/89d8c69f-2d68-445d-80c9-f6791e31cf76)





**<Use Case 7> User can see, how the assets are listed alphabetically**

The application doesen`t show the options name, just the pictures. So it is not always clear, which funtions the buttons have. The User is able to see the options functions by cursing with the mouse on it.





![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/183a46b7-844c-41c2-8964-256879de7966)




**<Use Case 8> User is able to see more than one asset in the Function view**

The application just show one selected Asset in the View Option. The User should be able to see more than one Asset on this view; the maximum should be twenty Assets.





![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/71da1ca1-01eb-419b-9e80-58c31d360011)




**<Use Case 9> User can download Assets**

The application always throws an error, when the user tries to download an asset. The User should be able to download the assets. If even a Error appears, the error shall shwo why t dheownload wasn`t successful with a short description in the UI.




![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/4ea608f7-0ed7-4a15-8c4a-48276d257da2)





## Requirements


## REQ1/ Server Validation/ ##

## REQ2/ Visual Components to view Statistics/ ##

## REQ3/ Dashboard/ ##

## REQ4/ Automatic translation/ ##

## REQ5/ Download Access/ ##

## REQ6/ Sort by Alphabet/ ##

## REQ7/ Save the Assets/ ##

## REQ8/ Dashboard Operations/ ##


# Product Data
# Other Product Characteristics