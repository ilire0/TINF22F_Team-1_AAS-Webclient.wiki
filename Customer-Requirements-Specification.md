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

### **<Feature_1> Improved Usability**

The application has some lacks in the following categories:

#### **<Feature_1.1> Error Handling**

##### **<Feature_.1.1.1>**
Error Handling is not clear in its description for the user and its UI is not modern. It should be clear, that the user sees a clear error message with modern design.

##### **<Feature_1.1.2>**
Some error messages don't appear in the way they should, f.e. when a user tries to add a seever url, which is not correct, no error appears. There need to be more error messages in the application.

#### **<Feature_1.2> Structure of functions**

##### **<Feature_1.2.1>**
The user should have a clear structure of the function in the application. there should be a button in form of a question mark, where the user is redirected to the user mabnal of the application.

##### **<Feature_1.2.2>**
It has to be clear for the user, where the functions can be found, f.e. the searchbar should be there, where the asset should be seen.


### **<Feature_2> Support of Server-Browsing and direct URL-call**

#### **<Feature 2.1> Server Connection needs to be possible**

Right now there is no Server Connection possible. A server connection needs to be established.

#### **<Feature 2.2> Server Browsing via the table of contents**

The application has a table of contents. When the user clicks on one chapter, he will be redirected to this page.


### **<Feature_3> Definition of a Default-“User“-Mode** and an "Expert-mode"

Two modes need to be implemented in the application: The user and the expert mode.

#### <Feature_3.1> User Mode
In the User Mode, only the relevant information can be seen of the assets, such as the manufcaturer, the name, the id and the nameplate-generator.
#### **<Feature_3.2> Expert Mode**
In the Expert mode,  the user sees all information about the asset, also the materials. 

{"shapeIds":["EKxVXClwrO5","ktDSzOuFVBL","SUNHCq2GldD","1Xv9zCbF4ul","UmvmKpbjDkV","ecajCDfw5V3","npfOi5pdFGn","rnGMt1rev2L","9EMwYH6czgv","3ij2p1apCnc","cp4Fhod9nWF"],"selected":false,"copyEdata":true,"shapesToCopy":[{"data":{"id":"EKxVXClwrO5","defId":"creately.umlactivity.start","version":1,"x":481,"y":249.95160611862116,"type":"basic","zIndex":1,"style":{"fillColor":"#429288","lineColor":"#429288"},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710325389250},"connectorIds":["ktDSzOuFVBL"],"scaleX":2.004839388137888,"userSetWidth":40.09678776275774,"scaleY":2.004839388137888,"userSetHeight":40.09678776275774},"bounds":{"top":249.95160611862116,"left":481,"width":40.0967877627578,"height":40.09678776275774},"type":"basic"},{"data":{"id":"ktDSzOuFVBL","texts":{},"type":"connector","hidden":false,"defId":"creately.connector.default","version":1,"path":{"headId":"h","h":{"id":"h","x":521,"y":270,"shapeId":"EKxVXClwrO5","prevId":null,"gluepointId":"P9d4172UDLb","gluepointLocked":true,"nextId":"t","bumps":[],"direction":180},"tailId":"t","t":{"id":"t","x":621,"y":270,"shapeId":"1Xv9zCbF4ul","nextId":null,"prevId":"h","gluepointId":"pbnadF9Wirq","gluepointLocked":false,"bumps":[[]],"direction":0,"c2":null,"c1":null}},"zIndex":25,"style":{"lineColor":"#1a1a1a"},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710325883871},"visible":true},"bounds":{"top":270,"left":521,"width":100,"height":0},"type":"connector"},{"data":{"id":"SUNHCq2GldD","texts":{},"type":"connector","hidden":false,"defId":"creately.connector.default","version":1,"path":{"headId":"h","h":{"id":"h","x":861,"y":270,"shapeId":"1Xv9zCbF4ul","prevId":null,"gluepointId":"P9d4172UDLb","gluepointLocked":true,"nextId":"p1","bumps":[],"direction":180},"p1":{"x":886,"y":270,"c2":null,"c1":{"x":886.0000090320743,"y":270},"bumps":[[],[]],"id":"p1","prevId":"h","nextId":"t"},"tailId":"t","t":{"id":"t","x":911,"y":270,"shapeId":"rnGMt1rev2L","nextId":null,"prevId":"p1","gluepointId":"pbnadF9Wirq","gluepointLocked":false,"bumps":[[],[]],"direction":0,"c2":null,"c1":{"x":886.0000090320743,"y":269.9967553517323}}},"zIndex":26,"style":{"lineColor":"#1a1a1a"},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710325909712},"visible":true},"bounds":{"top":270,"left":861,"width":50,"height":0},"type":"connector"},{"data":{"id":"1Xv9zCbF4ul","defId":"creately.basic.roundedrectangle","version":6,"x":621,"y":230,"type":"basic","texts":{"identifier":{"primary":true,"x":0.5,"y":0.5,"alignX":0,"alignY":0,"wordWrap":true,"content":[{"align":"center","link":null,"underline":false,"text":"Client is in default User Mode on the main page and clicks on the option “Switch Mode”","bold":false,"italic":false,"strikeout":false,"color":"#4b4b4b","size":10,"font":"noto_regular"}],"width":220,"height":55.20000076293945,"rendering":"carota","_alignX":0,"handlebars":"{}","minWidth":50.81,"wrapWidth":240.0000180641486}},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710325802016},"defaultBounds":{"top":0,"left":0,"width":160,"height":100},"zIndex":24,"connectorIds":["ktDSzOuFVBL","SUNHCq2GldD"],"scaleY":0.8,"autoResizeHeight":false,"userSetHeight":80,"editedBy":[{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326078736}],"scaleX":1.5000001129009288,"autoResizeWidth":false,"userSetWidth":240.00001806414866},"bounds":{"top":230,"left":621,"width":240.00001806414866,"height":80},"type":"basic"},{"data":{"id":"UmvmKpbjDkV","defId":"creately.basic.roundedrectangle","version":6,"x":1250,"y":220,"type":"basic","texts":{"identifier":{"primary":true,"x":0.5,"y":0.5,"alignX":0,"alignY":0,"wordWrap":true,"content":[{"size":10,"font":"noto_regular","color":"#4b4b4b","bold":false,"italic":false,"underline":false,"strikeout":false,"align":"center","script":"normal","text":"\n"},{"align":"center","link":null,"underline":false,"text":"User switches to Expert Mode\n","bold":false,"italic":false,"strikeout":false,"color":"#4b4b4b","size":10,"font":"noto_regular"},{"size":10,"font":"noto_regular","color":"#4b4b4b","bold":false,"italic":false,"underline":false,"strikeout":false,"align":"center","script":"normal","text":"\n"}],"width":200,"height":55.20000076293945,"rendering":"carota","_alignX":0,"handlebars":"{}","minWidth":35.88}},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710325998602},"defaultBounds":{"top":0,"left":0,"width":160,"height":100},"zIndex":31,"connectorIds":["ecajCDfw5V3"],"editedBy":[{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326068987}],"scaleX":1.375},"bounds":{"top":220,"left":1250,"width":220,"height":100},"type":"basic"},{"data":{"id":"ecajCDfw5V3","texts":{},"type":"connector","hidden":false,"defId":"creately.connector.default","version":1,"path":{"headId":"h","h":{"id":"h","x":1031,"y":270,"shapeId":"rnGMt1rev2L","prevId":null,"gluepointId":"P9d4172UDLb","gluepointLocked":true,"nextId":"p1","bumps":[],"direction":180},"p1":{"x":1140,"y":270,"c2":null,"c1":{"x":1140.4967526094983,"y":269.9967553517323},"bumps":[[],[]],"id":"p1","prevId":"h","nextId":"t"},"tailId":"t","t":{"id":"t","x":1250,"y":270,"shapeId":"UmvmKpbjDkV","nextId":null,"prevId":"p1","gluepointId":"pbnadF9Wirq","gluepointLocked":false,"bumps":[[],[]],"direction":0,"c2":null,"c1":{"x":1140.4967526094983,"y":270}}},"zIndex":32,"style":{"lineColor":"#1a1a1a"},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326051101},"visible":true},"bounds":{"top":270,"left":1031,"width":219,"height":0},"type":"connector"},{"data":{"id":"npfOi5pdFGn","defId":"creately.basic.text","version":"2","x":1090,"y":210,"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326086376},"defaultBounds":{"top":0,"left":0,"width":120,"height":40},"type":"basic","zIndex":33,"connectorIds":[],"editedBy":[{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326104025}],"texts":{"main":{"rendering":"carota","content":[{"size":10,"font":"noto_regular","color":"#4b4b4b","bold":false,"italic":false,"underline":false,"strikeout":false,"align":"left","script":"normal","text":"\n"},{"align":"left","link":null,"underline":false,"text":"yes","bold":false,"italic":false,"strikeout":false,"color":"#4b4b4b","size":10,"font":"noto_regular"}],"_alignX":-1,"height":36.79999923706055,"width":20.700000762939453,"handlebars":"{}","minWidth":20.71}},"scaleY":1.5},"bounds":{"top":210,"left":1090,"width":120,"height":60},"type":"basic"},{"data":{"defId":"creately.basic.diamond","type":"basic","version":2,"enableTiptap":true,"name":"Diamond","defaultBounds":{"top":0,"left":0,"width":100,"height":100},"texts":{"identifier":{"primary":true,"x":0.5,"y":0.5,"alignX":0,"alignY":0,"wordWrap":true,"content":[{"align":"center","link":null,"underline":false,"text":"User clicks on Expert Mode","bold":false,"italic":false,"strikeout":false,"color":"rgb(75, 75, 75)","size":10,"font":"noto_regular"}],"width":85.57,"height":36.8,"id":"identifier","rendering":"carota","_alignX":0,"handlebars":"{}","minWidth":43.97,"wrapWidth":119.99350521899643,"html":""}},"style":{"lineThickness":2,"lineColor":"#1a1a1a"},"id":"rnGMt1rev2L","x":911,"y":210,"endpoints":{"from":{"x":1,"y":0.5},"to":{"x":0,"y":0.5}},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710325646341},"zIndex":18,"connectorIds":["SUNHCq2GldD","3ij2p1apCnc","ecajCDfw5V3"],"editedBy":[{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326111376}],"scaleY":1.1999351070346453,"userSetHeight":119.99351070346455,"scaleX":1.1999350521899643,"userSetWidth":119.99350521899646,"data":{"description":{"value":"<primary-text-node showbutton=\"true\"><summary dir=\"ltr\" inactive=\"true\" contenteditable=\"false\">User clicks on Expert Mode</summary><div dir=\"ltr\" data-type=\"detailsContent\"><p style=\"text-align: center\" dir=\"ltr\"><span style=\"color: rgb(75, 75, 75); font-size: 10pt; font-family: noto_regular\">User clicks on Expert Mode</span></p></div></primary-text-node><p></p>"}}},"bounds":{"top":210,"left":911,"width":119.99350521899646,"height":119.99351070346455},"type":"basic"},{"data":{"id":"9EMwYH6czgv","defId":"creately.basic.roundedrectangle","version":6,"x":880,"y":420,"type":"basic","texts":{"identifier":{"primary":true,"x":0.5,"y":0.5,"alignX":0,"alignY":0,"wordWrap":true,"content":[{"size":10,"font":"noto_regular","color":"#4b4b4b","bold":false,"italic":false,"underline":false,"strikeout":false,"align":"center","script":"normal","text":"\n"},{"align":"center","link":null,"underline":false,"text":"User stays in User Mode\n","bold":false,"italic":false,"strikeout":false,"color":"#4b4b4b","size":10,"font":"noto_regular"},{"size":10,"font":"noto_regular","color":"#4b4b4b","bold":false,"italic":false,"underline":false,"strikeout":false,"align":"center","script":"normal","text":"\n"}],"width":160,"height":55.20000076293945,"rendering":"carota","_alignX":0,"handlebars":"{}","minWidth":35.88}},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710325998602},"defaultBounds":{"top":0,"left":0,"width":160,"height":100},"zIndex":29,"connectorIds":["3ij2p1apCnc"],"editedBy":[{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326041689}],"scaleX":1.125},"bounds":{"top":420,"left":880,"width":180,"height":100},"type":"basic"},{"data":{"id":"3ij2p1apCnc","texts":{},"type":"connector","hidden":false,"defId":"creately.connector.default","version":1,"path":{"headId":"h","h":{"id":"h","x":971,"y":330,"shapeId":"rnGMt1rev2L","prevId":null,"gluepointId":"BRZfYLOPiRa","gluepointLocked":true,"nextId":"p1","bumps":[],"direction":-90},"p1":{"x":970,"y":375,"c2":null,"c1":{"x":970.9967526094982,"y":374.9967553517323},"bumps":[[],[]],"id":"p1","prevId":"h","nextId":"t"},"tailId":"t","t":{"id":"t","x":970,"y":420,"shapeId":"9EMwYH6czgv","nextId":null,"prevId":"p1","gluepointId":"0FUuJlNPewl","gluepointLocked":false,"bumps":[[],[]],"direction":90,"c2":null,"c1":{"x":970,"y":374.9967553517323}}},"zIndex":30,"style":{"lineColor":"#1a1a1a"},"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326010989},"visible":true},"bounds":{"top":330,"left":970,"width":1,"height":90},"type":"connector"},{"data":{"id":"cp4Fhod9nWF","defId":"creately.basic.text","version":"2","x":980,"y":350,"createdBy":{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326120487},"defaultBounds":{"top":0,"left":0,"width":120,"height":40},"type":"basic","zIndex":34,"connectorIds":[],"editedBy":[{"userId":"2C312FCC-B329-6FE5-FC3B-B5EE96F3A3B0","time":1710326124476}],"texts":{"main":{"rendering":"carota","content":[{"align":"left","link":null,"underline":false,"text":"no","bold":false,"italic":false,"strikeout":false,"color":"#4b4b4b","size":10,"font":"noto_regular"}],"_alignX":-1,"height":18.399999618530273,"width":16.3125,"handlebars":"{}"}}},"bounds":{"top":350,"left":980,"width":120,"height":40},"type":"basic"}],"dataDefs":{}}


### **<Feature_4> Integration of the Nameplate-Generator according to IEC 63365**

#### <Feature_4.1> **Implementation of the nameplate-generator**

The Nameplate-Generator should be successfully implemented in the AAS-Webclient project. This means, that when an asset is called, that the asset with his specifications has a prepared QR-Code. When the QR-Code is scanned it should return the graphical version of the asset.

#### **<Feature_4.2> documentation**

There should be a link to the documentation of the nameplate-generator.


### **<Feature_5> Support of the Submodel „Hierarchical Structures enabling Bills of Material“**

#### **<Feature_5.1> Every asset has a hierarchical structure** 

Every asset has a structure in its building. The first object is the asset itself (for example a car). When an user clicks on it, a birghter table should be opened, where the parts of the object can be clicked on (wheel, backmirror, and so on). When the user clicks on the parted pieces of the objects he can see the scope of materials, which are needed for each part of the object.


## Use Cases


### **<Use Case 1> Hosting of the project of the Github-Project**

The user is able to use the project by clicking on a link in GitHub.



### **<Use Case 2> User-friendly Installation of the Webapplication to the Host-System**

The application can be installed in an uncomplicated way to the Host-system.


