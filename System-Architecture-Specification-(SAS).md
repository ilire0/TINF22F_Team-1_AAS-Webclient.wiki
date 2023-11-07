# Changelog

# Table of contents

# Introduction

This document focuses on the architectual concept of the project and where interference is needed to enforce the demanded requirements. As this project is based on an already functioning project, the main archticture and its reasonening will be provided through external documents.

# System Overview

The software is implemented as a server application. Services are provided over Hypertext Transfer Protocol (Secure) (HTTPS). Therefore the application server will be reachable from the internet. A connection to an AAS Server is also needed, so that the application can use the AAS Data provided in the AAS Server, which shall be fetched via the REST-API.

# Architectural Concept and Sytsem Design

The base for the architecture is from the Frauenhofer project. It can be found here:
https://aasportal.readthedocs.io/en/latest/architecture.html

# Project structure

The project is devided in several functional concepts. The "aas-lib", "aas-potal", "aas-server" and "common".

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/a360f46b-d37f-4c71-89f3-1b3f8b9aeddc)





# Needed interference


