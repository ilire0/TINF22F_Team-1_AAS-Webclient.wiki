# Changelog


| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 04.11.23   | Armin Taktar, Lara Lorke  |       |
|   1.1   | 05.11.23   | Armin Taktar, Lara Lorke  |     |
|   1.2   | 07.11.23   | Armin Taktar, Lara Lorke  |     |


# Table of contents

# 1. Introduction

This document focuses on the architectual concept of the project and where interference is needed to enforce the demanded requirements. As this project is based on an already functioning project, the main archticture and its reasonening will be provided through external documents.

This entire document is based on the Frauenhofer architecture document as their project is the base for this. The documentation of Frauenhofer can be found here: https://aasportal.readthedocs.io/en/latest/gettingstarted.html

# 2. System Architecture Overview

The software is implemented as a server application. Services are provided over Hypertext Transfer Protocol (Secure) (HTTPS). Therefore the application server will be reachable from the internet. A connection to an AAS Server is also needed, so that the application can use the AAS Data provided in the AAS Server, which shall be fetched via the REST-API.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/126584b7-d051-488a-8aa7-c41c65d0ae32)

# 3. Architecture Principles

In the development for the improvment of the AAS Webclient  a set of architectural principles has been established to ensure that the project prioritizes maintainability, code readability, and consistency. These principles play a crucial role in fostering the long-term success of the software.

### 3.1. Maintainability

The architecture places a strong emphasis on maintainability, which is vital for the sustainability of the AAS Webclient. The key elements of maintainability include:

Modularity: The architecture is designed with modularity in mind, ensuring that each component has a well-defined responsibility. This modularity allows for easier maintenance, updates, or replacements of individual modules without causing disruptions to the entire system.

Version Control: To facilitate collaboration among the development team and maintain a comprehensive history of code changes, version control systems will be implemented. This ensures that the codebase can be effectively managed and tracked over time.

Documentation: Extensive documentation is maintained, providing valuable insights into the architecture, component interactions, and coding standards. The documentation encompasses code comments, architectural diagrams, and a developer's guide, making it a valuable resource for developers and contributors.

### 3.2. Code Readability and Understandability

The architectural principles also focus on code readability and understandability, as clear and comprehensible code is fundamental to long-term success. Key aspects in this regard include:

Coding Standards: The project strictly adheres to a set of coding standards and guidelines that promote code readability and consistency. These standards encompass naming conventions, code structure, and documentation practices to create a unified and accessible codebase.

Use of Descriptive Names: Variables, functions, and classes are named descriptively to clearly convey their purpose. This naming approach significantly enhances code understandability without the need for excessive comments.

Comments and Documentation: While code comments are used judiciously, they play a crucial role in explaining complex or non-intuitive logic. Additionally, comprehensive documentation provides a high-level overview of the software's architecture and components, aiding developers in understanding the system.

### 3.3. Uniformity and Consistency

Consistency and uniformity are essential aspects of the project's architecture. These principles ensure that the project maintains a predictable and cohesive structure, facilitating code management and development collaboration. Key considerations include:

Consistent Design Patterns: The project enforces the use of consistent design patterns and coding styles across the entire codebase. This standardization ensures a uniform and predictable structure throughout the software.

Review and Quality Assurance: Regular code reviews and quality assurance checks are conducted to confirm the consistent application of coding standards and architectural guidelines. These processes are instrumental in upholding the project's standards.

Refactoring: Continuous refactoring is encouraged to address code smells and enhance code maintainability. In the context of refactoring, efforts prioritize consistency and readability, thereby contributing to the overall quality of the codebase.

By adhering to these architectural principles, the AAS Webclient Software Enhancement Project not only meets its short-term objectives but also positions itself for long-term success, ensuring easier maintenance and providing a comprehensible codebase for developers, both now and in the future.


# 4. Architectural Patterns and Styles

The patterns and styles follow the Frauenhofer company rules. T

# 5. Key Components

AASPortal is a mono-repository project. It is implemented using the npm workspaces concept. The project consists of four workspaces:

   - aas-portal: The browser app of AASPortal.

   - aas-server: The Node.js server app of AASPortal.

   - aas-lib: UI components and services in an Angular library.

   - common: Types and functions used by aas-portal and aas-server.

This project focuses on the improvment of two key components:

## 5.1. AAS Portal (User Interface)

AASPortal is an Angular based WEB application. The UI is implemented with the Bootstrap 5 frontend toolkit in conjunction with Bootstrap widgets (ng-bootstrap). For managing the global and local state of the application the NgRx framework is used.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/f43e9a90-7ffe-4e82-8f32-6cca4de4413d)

## 5.2. AAS Server (Data Provider)

AASServer is a Node.js WEB application. The REST API provided by AASServer is realized with the WEB framework Express. For authentication the concept JSON Web Tokens is used. The implementation uses the module jsonwebtoken. The AASServer provides an OpenAPI-compliant REST API. To create the living documentation of the REST API the module swagger-ui-express is used.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/6766be4c-aabf-4900-9a43-560454a48050)

For the access to Asset Administration Shells in an OPC UA server the node-opcua framework is used.

# 6. Technologies and Frameworks

The AAS Webclient Software Enhancement Project employs a range of technologies and frameworks to meet its objectives, including:

   - JavaScript (JS): Utilized for client-side scripting and enhancing user interactivity.
   - TypeScript (TS): Enhancing code maintainability and scalability through static typing.
   - JSON: Employed for data interchange between the client and server.
   - CSS: Styling and layout design for the AAS Portal's user interface.
   - HTML: Markup language used to structure the content of web pages.
   - Docker: Containerization technology for streamlining deployment and managing dependencies.
   - Angular: The Angular framework is used for building the user interface (UI) of the AAS Portal. It provides a robust structure for creating dynamic, single-page applications, ensuring a smooth and responsive user experience.

# 7. Error Handling and Logging

In the AAS Webclient Software Enhancement Project, a robust error handling and reporting mechanism is in place to ensure that errors are managed effectively and that users receive clear and meaningful error messages. The following key aspects define our approach to error handling:

### 7.1 Comprehensive Error Handling
The software includes comprehensive error handling mechanisms to identify and categorize different types of errors, such as validation errors, server errors, or unexpected exceptions.

### 7.2 Predefined Error Statements
Each error type is associated with a predefined error statement. These statements are designed to be informative and user-friendly, conveying the nature of the error and suggesting potential resolutions.

### 7.3 Centralized Error Logging
Errors are logged centrally, allowing the development team to monitor and analyze error occurrences. This logging provides valuable insights for debugging and continuous improvement.

### 7.4 User-Friendly Messages
Error messages are crafted to be user-friendly and non-technical, making it easier for end-users to understand the issue at hand and take appropriate actions.

### 7.5 Validation and Input Errors
When users encounter validation and input errors, the system provides clear guidance on the correct format or data required, allowing users to rectify the issue promptly.

### 7.6 Server and System Errors
In the case of server or system errors, the AAS Webclient informs users about the problem and, if possible, provides an estimated time for resolution or an alternative course of action.

### 7.7 Feedback and Reporting
The error messages encourage users to provide feedback or report the error to the support team. This user-driven feedback loop helps in identifying and addressing recurring issues.

### 7.8 Monitoring and Continuous Improvement
The centralized error logging also serves as a source of data for monitoring the software's stability and identifying areas that require improvement. The development team reviews and addresses errors systematically.

# 8. Authorization and Security

## 8.1 Authentication with Json Web Tokens

AASPortal uses JSON web tokens for authorization. Environment variables can be used to choose between HS256 or RS256 encryption. The expiration date of a token can also be defined via an environment variable.

The value is to be entered in seconds. By default, a token is valid for one week.
HS256 Encryption.

## 8.2 HS256 Encryption

HS256 (HMAC with SHA-256) involves a combination of a hashing function and one (secret) key that is shared between the two parties used to generate the hash that will serve as the signature. Since the same key is used both to generate the signature and to validate it, care must be taken to ensure that the key is not compromised.

## 8.3 HS256 Encryption

RS256 (RSA Signature with SHA-256) is an asymmetric algorithm, and it uses a public/private key pair: the identity provider has a private (secret) key used to generate the signature, and the consumer of the JWT gets a public key to validate the signature.

# 9. Endpoints

An endpoint is an URL and a unique name to an AAS container. An AAS container can be:

   - AASX Server

   - OPC UA Server

   - AAS Registry

   - Directory in a file system that contains *.aasx files

# 10. Submodels

Templates denote submodels or concrete submodel elements for creating and editing Asset Administration Shells.

# 11. API

The AASServer provides an OpenAPI-compliant REST API. The Swagger UI is accessible via the URL:

http://localhost/api-docs

# 12. Sources

Frauenhofer: https://aasportal.readthedocs.io/en/latest/gettingstarted.html
