# Changelog

# Table of contents

# Introduction

This document focuses on the architectual concept of the project and where interference is needed to enforce the demanded requirements. As this project is based on an already functioning project, the main archticture and its reasonening will be provided through external documents.

# System Overview

The software is implemented as a server application. Services are provided over Hypertext Transfer Protocol (Secure) (HTTPS). Therefore the application server will be reachable from the internet. A connection to an AAS Server is also needed, so that the application can use the AAS Data provided in the AAS Server, which shall be fetched via the REST-API.

# Architectural Concept and Sytsem Design

The base for the architecture and system design are from the Frauenhofer project. The documentation can be found here:
https://aasportal.readthedocs.io/en/latest/architecture.html

# Project structure

The project is devided in four functional concepts. The "aas-lib", "aas-potal", "aas-server" and "common".

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/a360f46b-d37f-4c71-89f3-1b3f8b9aeddc)

The main focus of this project will be on the portal and server.

## AAS-Portal

The AAS-portal is the applications UI. It allows the user to interact with the application and displayes requestet data.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/a8263f8c-677d-4086-bafd-9cc0b4f32ce2)

The displayed header functions ("View", "Dashboard", "Start",...) all have their own folder in the portal folder.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/a692458e-7ba6-4452-9c2f-d06965a093c1)

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/0acfff52-8e1f-4002-ab02-8efdaae61225)

The buttons below can influence the display of the shown data.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/0c0a9b81-e73d-42a1-9333-cea00b184843)




# Needed interference


