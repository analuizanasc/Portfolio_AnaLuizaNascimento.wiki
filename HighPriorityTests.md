### **Complaint creation**

**BR001** | New complaints receive a unique and sequential ID.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC001 | Create a complaint and verify that an ID has been generated | 🔴 High |
| TC002 | Create two complaints in sequence and verify that the ID of the second is greater than the first | 🔴 High |

**BR003** | Geographical coordinates are generated for each complaint based on the address.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC006 | Create a complaint with a valid address and verify that the coordinates are generated | 🔴 High |

**BR004** | Complaints can be created anonymously.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC008 | Create a complaint with the anonymity option marked as `true` and verify that the complainant's ID is not saved | 🔴 High |
| TC009 | Create a complaint with the anonymity option marked as `false` and verify that the complainant's ID is saved | 🔴 High |

**BR005** | All new complaints are initially set with the status "not approved".
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC010 | Create a new complaint and verify that its initial status is "not approved" | 🔴 High |

---
### **Complaint like**

**BR008** | A resident cannot like the same complaint more than once.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC017 | Try to like the same complaint a second time with the same user and verify that the count does not increase | 🔴 High |

---
### **Complaint approval and deletion (admin)**

**BR010** | Approving a complaint changes its status to "approved".
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC020 | Approve a complaint with the status "not approved" and verify that the status changes to "approved" | 🔴 High |

---
### **Complaint visibility and filtering**

**BR012** | The public can only view approved complaints.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC023 | List complaints in public view and verify that only complaints with the status "approved" are displayed | 🔴 High |

**BR013** | Approved complaints can be filtered by type.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC024 | Filter complaints by a valid type and verify that only complaints of that type are returned | 🔴 High |

**BR016** | Complainant ID and status are hidden from the public.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC029 | View a non-anonymous complaint in public view and confirm that the complainant's ID is not displayed | 🔴 High |
| TC030 | View a complaint in public view and confirm that the status field is not displayed | 🔴 High |

**BR025** | Residents search for complaints within a radius of up to 10km.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC034 | Search for complaints and verify that a result 9.9km away is included | 🔴 High |
| TC036 | Search for complaints and verify that a result 10.1km away is not included | 🔴 High |

---
### **Authentication and authorization**

**BR018** | The system differentiates between `admin` and `resident` profiles.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC037 | Log in with `admin` credentials and verify that the returned profile is `admin` | 🔴 High |
| TC038 | Log in with `resident` credentials and verify that the returned profile is `resident` | 🔴 High |

**BR019** | Approve, delete, and view pending functions are restricted to `admin`.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC040 | Try to approve a complaint with a `resident` user and expect an authorization error | 🔴 High |
| TC041 | Try to delete a complaint with a `resident` user and expect an authorization error | 🔴 High |
| TC042 | Try to view pending complaints with a `resident` user and expect an authorization error | 🔴 High |

**BR020** | Liking and searching by region are restricted to `resident`.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC043 | Try to like a complaint with an `admin` user and expect an authorization error | 🔴 High |
| TC044 | Try to search for complaints by region with an `admin` user and expect an authorization error | 🔴 High |

---
### **Resident management**

**BR022** | The resident's `email` must be unique.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC047 | Try to register a new resident with an email that already exists in the system and expect an error | 🔴 High |