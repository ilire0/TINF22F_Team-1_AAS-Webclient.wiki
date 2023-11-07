# Changelog

# Table of contents

# 1. Introduction

This document focuses on the architectual concept of the project and where interference is needed to enforce the demanded requirements. As this project is based on an already functioning project, the main archticture and its reasonening will be provided through external documents.

    Briefly describe the purpose of this document.
    Provide an overview of the AAS Webclient Software Enhancement Project.

# 2. System Architecture Overview


The software is implemented as a server application. Services are provided over Hypertext Transfer Protocol (Secure) (HTTPS). Therefore the application server will be reachable from the internet. A connection to an AAS Server is also needed, so that the application can use the AAS Data provided in the AAS Server, which shall be fetched via the REST-API.

The base for the architecture and system design are from the Frauenhofer project. The documentation can be found here:
https://aasportal.readthedocs.io/en/latest/architecture.html

# 3. Architecture Principles

In the development for the improvment of the AAS Webclient  a set of architectural principles has been established to ensure that the project prioritizes maintainability, code readability, and consistency. These principles play a crucial role in fostering the long-term success of the software.

## 3.1. Maintainability

The architecture places a strong emphasis on maintainability, which is vital for the sustainability of the AAS Webclient. The key elements of maintainability include:

Modularity: The architecture is designed with modularity in mind, ensuring that each component has a well-defined responsibility. This modularity allows for easier maintenance, updates, or replacements of individual modules without causing disruptions to the entire system.

Version Control: To facilitate collaboration among the development team and maintain a comprehensive history of code changes, version control systems will be implemented. This ensures that the codebase can be effectively managed and tracked over time.

Documentation: Extensive documentation is maintained, providing valuable insights into the architecture, component interactions, and coding standards. The documentation encompasses code comments, architectural diagrams, and a developer's guide, making it a valuable resource for developers and contributors.

## 3.2. Code Readability and Understandability

The architectural principles also focus on code readability and understandability, as clear and comprehensible code is fundamental to long-term success. Key aspects in this regard include:

Coding Standards: The project strictly adheres to a set of coding standards and guidelines that promote code readability and consistency. These standards encompass naming conventions, code structure, and documentation practices to create a unified and accessible codebase.

Use of Descriptive Names: Variables, functions, and classes are named descriptively to clearly convey their purpose. This naming approach significantly enhances code understandability without the need for excessive comments.

Comments and Documentation: While code comments are used judiciously, they play a crucial role in explaining complex or non-intuitive logic. Additionally, comprehensive documentation provides a high-level overview of the software's architecture and components, aiding developers in understanding the system.

## 3.3. Uniformity and Consistency

Consistency and uniformity are essential aspects of the project's architecture. These principles ensure that the project maintains a predictable and cohesive structure, facilitating code management and development collaboration. Key considerations include:

Consistent Design Patterns: The project enforces the use of consistent design patterns and coding styles across the entire codebase. This standardization ensures a uniform and predictable structure throughout the software.

Review and Quality Assurance: Regular code reviews and quality assurance checks are conducted to confirm the consistent application of coding standards and architectural guidelines. These processes are instrumental in upholding the project's standards.

Refactoring: Continuous refactoring is encouraged to address code smells and enhance code maintainability. In the context of refactoring, efforts prioritize consistency and readability, thereby contributing to the overall quality of the codebase.

By adhering to these architectural principles, the AAS Webclient Software Enhancement Project not only meets its short-term objectives but also positions itself for long-term success, ensuring easier maintenance and providing a comprehensible codebase for developers, both now and in the future.


# 4. Architectural Patterns and Styles

    Specify the architectural patterns and styles used in the AAS Webclient.
    For example, mention if it follows a Model-View-Controller (MVC) pattern.

# 5. Key Components

The AAS Webclient Software Enhancement Project comprises two key components:

## 5.1. AAS Portal (User Interface)

The AAS Portal serves as the user interface (UI) and has been redesigned for a more modern and user-friendly experience. It emphasizes intuitive navigation and responsiveness.

![grafik](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/125368894/a360f46b-d37f-4c71-89f3-1b3f8b9aeddc)

## 5.2. AAS Server (Data Provider)

The AAS Server is responsible for data management, security, and scalability. It ensures reliable and secure data delivery to the AAS Portal, adapting to changing data demands.

These core components, the AAS Portal and the AAS Server, together form the foundation of the AAS Webclient, providing a feature-rich and dependable user experience.

# 6. Technologies and Frameworks

The AAS Webclient Software Enhancement Project employs a range of technologies and frameworks to meet its objectives, including:

   - JavaScript (JS): Utilized for client-side scripting and enhancing user interactivity.
   - TypeScript (TS): Enhancing code maintainability and scalability through static typing.
   - JSON: Employed for data interchange between the client and server.
   - CSS: Styling and layout design for the AAS Portal's user interface.
   - HTML: Markup language used to structure the content of web pages.
   - Docker: Containerization technology for streamlining deployment and managing dependencies.

    Specify the technologies and frameworks used in the project.
    Mention programming languages, libraries, and tools.

# 7. Data Flow and Communication

    Illustrate data flow within the AAS Webclient.
    Describe how different components communicate with each other.


# 9. Performance and Scalability

    Discuss strategies for optimizing performance and scalability.
    Mention any caching mechanisms or load balancing techniques.

# 10. Error Handling and Logging

    Define how errors are handled and logged within the system.
    Include details about error reporting and debugging.

# 11. Deployment Architecture

    Describe the deployment architecture, including server configurations and hosting platforms.

# 12. Integration Points

    Identify external systems or APIs that the AAS Webclient interacts with.
    Explain how these integrations are managed.

# 15. Future Considerations

    Discuss any plans for future enhancements or scalability beyond the scope of this project.

# Introduction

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

Within these folders are the respective functions of eacht section.

## AAS-Server

# Needed interference

## Case1

To display an existing or a new dashboard it is necessary to interfere in the portal section dashboard.


