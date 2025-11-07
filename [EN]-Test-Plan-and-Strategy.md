# Test Plan and Strategy

This document presents the Test Plan and Strategy for the **Complaint System API**, a platform designed for residents to log and track complaints, while administrators manage and moderate these requests.

![Complaints API](https://github.com/user-attachments/assets/45a4a67e-89b7-40fd-9d28-ab90cbb58485)

The structure of this plan is adapted from the ISO-29119-3 standard and is organized into the following sections:
*   [Epic and User Stories](#2-user-stories-and-test-effort-estimation)
*   [Test Conditions](#3-test-conditions-and-layers)
*   [Test Automation](#4-test-automation)
*   [Test Data Mapping](#5-test-data-mapping)
*   [Exploratory Testing](#6-exploratory-testing)

The automation project focuses on validating the business logic, component integration, and security of the API, using a robust set of tools from the Node.js ecosystem. Test design techniques such as **Equivalence Partitioning**, **Boundary Value Analysis**, and **State Transition Testing** were applied to define the test scenarios, ensuring effective coverage of the business rules.

## 1. Epic and General Test Effort Estimation

| Code  | Description      | Effort  |
| :---- | :--------------- | :------ |
| EP001 | Complaint System | 10 days |

## 2. User Stories and Test Effort Estimation

| Code  | Description                     | Effort |
| :---- | :------------------------------ | :----- |
| US001 | Complaint Creation              | 2 days |
| US002 | Complaint Likes                 | 1 day  |
| US003 | Complaint Approval and Deletion | 1 day  |
| US004 | Complaint Visibility and Filtering | 2 days |
| US005 | Authentication and Authorization | 2 days |
| US006 | Resident Management             | 2 days |

## 3. Test Conditions and Layers

### 3.1. US001: Complaint Creation

| ID    | Test Condition                                     | Expected Result                                | Priority   | Layer | Automation |
| :---- | :------------------------------------------------- | :--------------------------------------------- | :------- | :---- | :--------- |
| CT001 | Create a complaint                                 | A unique and sequential ID should be generated.| 🔴 High    | API   | Yes        |
| CT008 | Create an anonymous complaint                      | The complainant's ID is not saved.             | 🔴 High    | API   | Yes        |
| CT009 | Create a non-anonymous complaint                   | The complainant's ID is saved.                 | 🔴 High    | API   | Yes        |
| CT010 | Create a new complaint                             | The initial status should be "not approved".   | 🔴 High    | API   | Yes        |
| CT013 | Attempt to create a complaint with an invalid type | The system should return a validation error.   | 🟡 Medium  | API   | Yes        |
| CT005 | Create a complaint with an invalid `number` field (text) | The system should return a validation error.   | 🟡 Medium  | API   | Yes        |
| CT011 | Create a new complaint                             | The like counter is initialized to 0.          | 🟢 Low     | API   | Yes        |

### 3.2. US002: Complaint Likes

| ID    | Test Condition                                               | Expected Result                                | Priority   | Layer | Automation |
| :---- | :----------------------------------------------------------- | :--------------------------------------------- | :------- | :---- | :--------- |
| CT016 | Like a complaint for the first time                          | The like count increases by 1.                 | 🟡 Medium  | API   | No         |
| CT017 | Attempt to like the same complaint a second time             | The like count should not increase.            | 🟡 Medium  | API   | No         |
| CT015 | Attempt to like a non-existing complaint                     | The system should return a "not found" error.  | 🟢 Low     | API   | No         |

### 3.3. US003: Complaint Approval and Deletion

| ID    | Test Condition                               | Expected Result                                | Priority   | Layer | Automation |
| :---- | :------------------------------------------- | :--------------------------------------------- | :------- | :---- | :--------- |
| CT020 | Approve a complaint with "not approved" status | The status changes to "approved".              | 🔴 High    | API   | Yes        |
| CT021 | Attempt to delete an existing complaint      | The complaint is removed from the system.      | 🔴 High    | API   | Yes        |
| CT019 | Attempt to approve a non-existing complaint  | The system should return a "not found" error.  | 🟡 Medium  | API   | Yes        |

### 3.4. US004: Complaint Visibility and Filtering

| ID    | Test Condition                               | Expected Result                                | Priority   | Layer | Automation |
| :---- | :------------------------------------------- | :--------------------------------------------- | :------- | :---- | :--------- |
| CT023 | List complaints in public view               | Only "approved" complaints are displayed.      | 🔴 High    | API   | Yes        |
| CT029 | View a non-anonymous complaint in public view| The complainant's ID is not displayed.         | 🔴 High    | API   | Yes        |
| CT024 | Filter complaints by a valid type            | Only complaints of that type are returned.     | 🟡 Medium  | API   | No         |

### 3.5. US005: Authentication and Authorization

| ID    | Test Condition                               | Expected Result                                | Priority   | Layer | Automation |
| :---- | :------------------------------------------- | :--------------------------------------------- | :------- | :---- | :--------- |
| CT037 | Login with `admin` credentials               | The returned profile is `admin`.               | 🔴 High    | API   | Yes        |
| CT038 | Login with `resident` credentials            | The returned profile is `resident`.            | 🔴 High    | API   | Yes        |
| CT040 | Attempt to approve a complaint as a `resident` | The system returns an authorization error.     | 🔴 High    | API   | Yes        |
| CT039 | Attempt to login with invalid credentials    | The system returns an authentication error.    | 🟡 Medium  | API   | Yes        |

### 3.6. US006: Resident Management

| ID    | Test Condition                               | Expected Result                                | Priority   | Layer | Automation |
| :---- | :------------------------------------------- | :--------------------------------------------- | :------- | :---- | :--------- |
| CT048 | Register a resident with a new email         | The registration is successful.                | 🔴 High    | API   | Yes        |
| CT047 | Register a resident with an existing email   | The system returns an "email already registered" error. | 🔴 High    | API   | Yes        |
| CT045 | Register a resident with a missing required field | The system returns a required field error.     | 🟡 Medium  | API   | Yes        |

## 4. Test Automation

### 4.1. Automation Tools

| Tool      | Usage                             | Layer |
| :-------- | :-------------------------------- | :---- |
| Mocha     | Test framework for Node.js        | API   |
| Chai      | BDD/TDD assertion library         | API   |
| Supertest | Library for testing HTTP APIs     | API   |

### 4.2. Automated Test Cases

The selection of test cases for automation was based on a product risk analysis, considering the criticality of the features and the estimated time for project execution. Priority was given to the main flows that ensure the integrity and essential functioning of the system.

| User Story | Automated Test Cases                                      | Tools       |
| :--------- | :-------------------------------------------------------- | :---------- |
| US001      | All test cases for creation and field validation.         | Mocha, Chai |
| US003      | Test cases for approval and deletion by ID.               | Mocha, Chai |
| US004      | Test cases for visibility.                                | Mocha, Chai |
| US005      | Test cases for `admin` and `resident` login, and permissions validation. | Mocha, Chai |
| US006      | Test cases for resident registration, field validation, and unique email. | Mocha, Chai |

## 5. Test Data Mapping

| Test ID | Input Data                                                                    |
| :------ | :---------------------------------------------------------------------------- |
| CT001   | `{ "title": "Burnt out lightbulb", "type": "lighting", "street": "Test Street", "number": "123" }` |
| CT004   | `{ "title": "Accumulated trash", "type": "cleaning", "street": "Example Street" }` |
| CT013   | `{ "title": "Loud party", "type": "event", "street": "Street A", "number": "456" }` |
| CT015   | `{ "complaintId": "9999" }` (non-existing ID)                                  |
| CT039   | `{ "email": "nonexistent@user.com", "password": "wrongpassword" }`              |
| CT047   | `{ "name": "Repeated User", "email": "existing@email.com", "cpf": "12345678900" }` |

## 6. Exploratory Testing

To complement the structured tests, an exploratory testing approach will be applied using the **VADER** heuristic, which focuses on critical areas of the API.

VADER is a mnemonic for:
*   **V**erbs: Validate the correct and incorrect use of HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`).
*   **A**uthorization: Test access permissions by attempting actions with different profiles (`admin`, `resident`) and without authentication.
*   **D**ata: Send data in unexpected formats, such as incorrect types, null, empty, or malicious values (XSS, SQL Injection).
*   **E**rrors: Check if error messages are clear and if HTTP status codes are returned correctly.
*   **R**esponsiveness: Analyze the response time and behavior of the API under multiple requests.