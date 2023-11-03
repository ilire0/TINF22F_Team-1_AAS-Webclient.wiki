# Changelog
# Table of contents
# Introduction
The purpose of this document is to provide a detailed description of the software architecture for the AAS-Webclient.
# Scope
# System Overview
The system provides the user with a graphical user interface with the possibility of sorting products and filtering them by properties. There is a possibility that the user can include his own products by adding his own server.
## System Environment
### AAS-Portal
The AASPortal is an Angular based WEB application. The UI is implemented with the Bootstrap 5 frontend toolkit in conjunction with Bootstrap widgets (ng-bootstrap). For managing the global and local state of the application the NgRx framework is used.
### AAS-Server
AASServer is a Node.js WEB application. The REST API provided by AASServer is realized with the WEB framework Express. For authentication the concept JSON Web Tokens is used. The implementation uses the module jsonwebtoken. The AASServer provides an OpenAPI-compliant REST API. To create the living documentation of the REST API the module swagger-ui-express is used. For the access to Asset Administration Shells in an OPC UA server the node-opcua framework is used.
# Non-Functional Requirements
# Data Model
# Analyse of Exisitng Solutions