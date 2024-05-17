**TINF22F Software-Engineering**  
**Practical Project 2023/2024**  
  
**Project:** AAS Webclient

**Customer:**
Markus Rentschler, Ivan Bogicevic  
Rotebühlstraße 133, 70197 Stuttgart

**Project Information:**
- **Project Leader:** Ilir Emini (inf22198@lehre.dhbw-stuttgart.de)
- **Product Manager:** David Bauer (inf22167@lehre.dhbw-stuttgart.de)
- **System Architect:** Lara Lorke (inf22132@lehre.dhbw-stuttgart.de), Armin Taktar (inf22148@lehre.dhbw-stuttgart.de)
- **Documentation:** Ümmühan Ay (inf22124@lehre.dhbw-stuttgart.de)
- **Developer:** Rafael Sancho Pernas (inf22078@lehre.dhbw-stuttgart.de)
- **Test Manager:** Kyle Zieher (inf22210@lehre.dhbw-stuttgart.de)

**Version History:**

| Version | Date       | Author     | Comments                                          |
|---------|------------|------------|---------------------------------------------------|
| 0.1     | 29.04.2024 | Kyle Zieher| Initial draft with table of contents and basic structure |
| 0.2     | 05.05.2024 | Kyle Zieher| Added detailed test cases and strategies          |
| 1.0     | 14.05.2024 | Kyle Zieher| Finalized the documentation                       |





## Table of Contents
1. [Introduction](#2-introduction)  

   1.1. [Purpose](#21-purpose)  

   1.2. [Scope](#22-scope)  

   1.3. [Product names and attributes](#23-product-names-and-attributes)  

2. [Features](#3-features)  

3. [Overall strategy and approach](#4-overall-strategy-and-approach)  

   3.1. [Testing strategy](#41-testing-strategy)  

   3.2. [System testing entrance criteria](#42-system-testing-entrance-criteria)  

   3.3. [Test preparation](#43-test-preparation)  

   3.4. [Testing Types](#44-testing-types)  

      3.4.1. [Usability testing](#441-usability-testing)  

      3.4.2. [Functional testing](#442-functional-testing)  

   3.5. [Suspension Criteria and Resumption Requirements](#45-suspension-criteria-and-resumption-requirements)  

      3.5.1. [Suspension Criteria](#451-suspension-criteria)  

      3.5.2. [Resumption Requirements](#452-resumption-requirements)  

4. [Test equipment](#5-test-equipment)  

5. [Test data](#6-test-data)  

6. [Test specifications](#7-test-specifications)  

   6.1. [Naming Conventions](#71-naming-conventions)  

   6.2. [Test cases <TC-ASSET>](#72-test-cases-tc-asset)  

      6.2.1. [Test case <001-TC-ASSET-SERVER>](#721-test-case-001-tc-asset-server)  

      6.2.2. [Test case <002-TC-ASSET-ERROR>](#722-test-case-002-tc-asset-error)  

      6.2.3. [Test case <003-TC-ASSET-BROWSING>](#723-test-case-003-tc-asset-browsing)  

      6.2.4. [Test case <004-TC-ASSET-MODE>](#724-test-case-004-tc-asset-mode)  

      6.2.5. [Test case <005-TC-ASSET-BOM>](#725-test-case-005-tc-asset-bom)  

      6.2.6. [Test case <006-TC-ASSET-BACKEND>](#726-test-case-006-tc-asset-backend)  


---

## 1. Introduction

The AAS-Webclient is designed to be a comprehensive solution for managing and interacting with Asset Administration Shells (AAS) in a network environment. This System Test Plan (STP) outlines the approach, coverage, methods, and schedules that will be used in the system testing of the AAS-Webclient. This document serves as a blueprint to ensure the application meets all its technical and functional requirements as specified in the project documentation.

### 1.1 Purpose

The purpose of this document is to summarize the results of the system testing phase of the AAS-Webclient project. It provides an overview of the testing activities, test results, and the quality of the system being tested.

### 1.2 Scope

This STP covers the following aspects:
- Functional testing to verify each function of the software as per the SRS.
- Usability testing to ensure the interface is intuitive and conforms to specified user requirements.

### 1.3 Product names and attributes

The following test object will be examined:

| Ref.-Id | Product Number | Product Name | Product Description |
|---------|----------------|--------------|---------------------|
| 1       | Build v1.0 (commit d5094d5) | AAS-Webclient | User-friendly web-tool for displaying AAS-Servers and its contents while providing filter and search functionalities |







## 2. Features

The following requirements must be verified through the testing process. The table below shows the mapping between the requirements from the SRS and the corresponding Test suites or Test cases.

| Requirement ID | Functionality | Priority | Test case ID |
|----------------|---------------|----------|--------------|
| REQ10: Server Data Display | Displays the right data from the AASX-Server in a meaningful way | A | 001-TC-ASSET-SERVER |
| REQ20: Error Handling | Handle and report errors like server not available, server not found, etc. | B | 002-TC-ASSET-ERROR |
| REQ30: Support of Server browsing and direct URL-call | Download information for a selected asset | A | 003-TC-ASSET-BROWSING |
| REQ40: User-/Expert-Mode | Switch between normal information or detailed information of a selected asset | A | 004-TC-ASSET-MODE |
| REQ50: Hierarchical Structures enabling Bills of Material | Shows sub-models for each asset | A | 005-TC-ASSET-BOM |
| REQ60: Backend server connection | Runs the application without a server connection | A | 006-TC-ASSET-BACKEND |








## 3. Overall strategy and approach

### 3.1 Testing strategy

The test strategy for the AAS-Webclient involves a combination of Requirements-Based Testing and Exploratory testing to cover all features and functionalities of the software. The strategy is outlined with the intent to detect defects in the testing cycle, ensuring good software quality and meeting the set requirements.

### 3.2 System testing entrance criteria

In order to start system testing, the software has to be signed off as ready by the development team.

### 3.3 Test preparation

Two main application cases can be identified: server management and asset exploration.
- **Server management:** This involves adding AAS-Servers to the application, fetching data, detecting false server-URLs, and throwing errors when a server cannot be reached. It ensures all assets within the server are loaded.
- **Asset exploration:** This involves browsing through assets after a successful server connection, viewing asset names and preview images, searching for assets by name, filtering by manufacturers, and sorting by year. Users can select an asset to see detailed information, including sub-models.

### 3.4 Testing Types

#### 3.4.1 Usability testing

User interface cosmetic presentation and content will be tested for accuracy and general usability. The goal of usability testing is to ensure consistent and appropriate access and navigation to the different functionalities of the application.

#### 3.4.2 Functional testing

The goal of functional testing is to ensure that all requirements and functions specified in the SRS are working according to the expectations. This includes functional requirements, business goals, conditions, and other requests such as issue resolutions, change requests, or feedback.

### 3.5 Suspension Criteria and Resumption Requirements

This section specifies the criteria to suspend or resume testing activities on the items associated with this test plan.

#### 3.5.1 Suspension Criteria

Testing will be suspended if an incident is found that does not allow further testing of the application. If changes are made to the frontend or backend, testing will pause until the test manager decides that the resumption requirements are met.

#### 3.5.2 Resumption Requirements

Testing will resume when the functionality causing the suspension has been fixed and retested successfully. The entire system test plan will be re-executed to ensure the bug-fix did not cause other problems.






## 4. Test Equipment

The following prerequisites are required for testing:
- A computer with a browser supporting HTML5 standards
- A working internet connection







## 5. Test data

All the data for the application is provided by AAS-Servers through REST-calls. The only input required from the user is a JSON file to start the application if the server is currently not running.






## 6. Test specifications

### 6.1 Naming Conventions

Test cases and test suites will be named using the following structure:
- **Test case:** SEQNR-TC-TCFUNC  
  - **SEQNR:** Sequential numbering of the test case (e.g., 001)
  - **TCFUNC:** Abbreviation for the related requirement  


### 6.2 Test cases <TC-ASSET>

#### 6.2.1 Test case <001-TC-ASSET-SERVER>

| Test case ID | 001-TC-ASSET-SERVER |
|--------------|----------------------|
| Name         | Server Data Display  |
| Req.-ID      | REQ10                |
| Description  | The test case verifies the correct functionality of the connection between AASX-Server and the AAS-Webclient. It displays an error message if the given URL is incorrect. The test setup consists of a computer with an active internet connection and a working browser. |

| **Step** | **Action**                                        | **Expected Result**                                                                                            |
|----------|---------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| 1        | Click on the button “Server Menu” in the upper right corner | Dropdown server menu opens providing an input field for a server URL as well as some predefined AAS-server URLs |
| 2        | Click on one of the predefined Server URLs        | The selected URL is displayed as the current server and its assets are loaded on the left side of the screen (names and preview images) |
| **Status** | **Passed** |  


#### 6.2.2 Test case <002-TC-ASSET-ERROR>

| Test case ID | 002-TC-ASSET-ERROR |
|--------------|----------------------|
| Name         | Error Handling       |
| Req.-ID      | REQ20                |
| Description  | The test case verifies code functionality and quality along with better user experience. It verifies the display of an error message if the server is not available. The test setup consists of a computer with an active internet connection and a working browser. |

| **Step** | **Action**                                        | **Expected Result**                                                                                            |
|----------|---------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| 1        | Click on the button “Server Menu” in the upper right corner | Dropdown server menu opens providing an input field for a server URL as well as some predefined AAS-server URLs |
| 2        | Click on one of the predefined Server URLs        | The selected URL is not reachable and the server data can’t be accessed. It displays the error: “Server not available”. |
| **Status** | **Passed** |  


#### 6.2.3 Test case <003-TC-ASSET-BROWSING>

| Test case ID | 003-TC-ASSET-BROWSING |
|--------------|------------------------|
| Name         | Support of Server browsing and direct URL-call |
| Req.-ID      | REQ30                  |
| Description  | The test case verifies the successful download of all the asset information of the selected asset. The test setup consists of a computer with an active internet connection and a working browser. |

| **Step** | **Action**                        | **Expected Result**                                              |
|----------|-----------------------------------|------------------------------------------------------------------|
| 1        | Select “Expert Mode”.             | Toggled switch “Expert Mode”.                                    |
| 2        | Select an asset listed from the left side. | The selected asset is shown with detailed information.            |
| 3        | Click on the button “JSON download”. | The asset with all its information should be downloaded. Visible on the top right side of your browser. |
| **Status** | **Passed** |  


#### 6.2.4 Test case <004-TC-ASSET-MODE>

| Test case ID | 004-TC-ASSET-MODE |
|--------------|---------------------|
| Name         | User-/Expert-Mode   |
| Req.-ID      | REQ40               |
| Description  | The test case verifies the functionality of the “User Mode” and “Expert Mode” switch on the AAS-Webclient Navbar. It should validate the difference of shown information for each mode. The test setup consists of a computer with an active internet connection and a working browser. |

| **Step** | **Action**                     | **Expected Result**                                        |
|----------|--------------------------------|------------------------------------------------------------|
| 1        | “User Mode” is set as default. Click on an asset. | Normal information of the selected asset is shown.         |
| 2        | Select “Expert Mode” and click on the same asset or any other asset again. | Detailed information is shown of the selected asset.       |
| **Status** | **Passed** |  


#### 6.2.5 Test case <005-TC-ASSET-BOM>

| Test case ID | 005-TC-ASSET-BOM |
|--------------|-------------------|
| Name         | Hierarchical Structures enabling Bills of Material |
| Req.-ID      | REQ50             |
| Description  | The test case verifies the correct visualization of the sub models of a selected asset. The test setup consists of a computer with an active internet connection and a working browser. |

| **Step** | **Action**                      | **Expected Result**                                        |
|----------|---------------------------------|------------------------------------------------------------|
| 1        | Select “Expert Mode” and select an asset. | Switch changes to “Expert Mode” and the asset shows detailed information. |
| 2        | Click on the “Assetsubmodels” button. | The dedicated sub models of the selected asset should be shown in numerical order with a link. |
| **Status** | **Passed** |  


#### 6.2.6 Test case <006-TC-ASSET-BACKEND>

| Test case ID | 006-TC-ASSET-BACKEND |
|--------------|-----------------------|
| Name         | Backend server connection |
| Req.-ID      | REQ60                 |
| Description  | The test case verifies the use of the application without a server connection to the AASX-Server. The test setup consists of a computer with an active internet connection and a working browser. |

| **Step** | **Action**                                        | **Expected Result**                                                                                 |
|----------|---------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| 1        | Click on the button “Server Menu” in the upper right corner | Dropdown server menu opens providing an input field for a server URL as well as some predefined AAS-server URLs |
| 2        | Click on the last URL in the list where it says “localhost” | The selected URL is displayed as the current server and its assets are loaded on the left side of the screen (names and preview images). It imitates the real Server just for demonstration purposes because the AASX-Server doesn’t run successfully. |
| **Status** | **Passed** |


---

Link to the original pdf in git:
https://github.com/ilire0/TINF22F_Team-1_AAS-Webclient/blob/main/Documentation/TINF22F_STP_Team_1_1v0.pdf

