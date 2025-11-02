### **Complaint creation**

**BR002** | The complete address of the complaint is the combination of street, number, and complement.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC003 | Create a complaint with valid `street`, `number`, and `complement` and verify if the address is combined correctly | 🟡 Medium |
| TC005 | Create a complaint with an invalid `number` field (text) and expect an error | 🟡 Medium |

**BR003** | Geographical coordinates are generated for each complaint based on the address.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC007 | Create a complaint with an invalid/non-existent address and verify if the system handles the geocoding error | 🟡 Medium |

**BR027** | The complaint must be classified into a valid type.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC012 | Create a complaint with one of the 6 valid types ("security", "health", etc.) | 🟡 Medium |
| TC013 | Try to create a complaint with an invalid type (e.g., "leisure") and expect an error | 🟡 Medium |

---
### **Complaint like**

**BR007** | A resident can only like a complaint that exists.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC014 | Try to like a complaint with an existing ID | 🟡 Medium |
| TC015 | Try to like a complaint with a non-existent ID and expect an error | 🟡 Medium |

**BR008** | A resident cannot like the same complaint more than once.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC016 | Like a complaint for the first time and verify if the like count increases | 🟡 Medium |

---
### **Complaint approval and deletion (admin)**

**BR009** | Only existing complaints can be approved.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC018 | Try to approve a complaint with an existing ID | 🟡 Medium |
| TC019 | Try to approve a complaint with a non-existent ID and expect an error | 🟡 Medium |

**BR011** | Only existing complaints can be deleted.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC021 | Try to delete a complaint with an existing ID | 🟡 Medium |
| TC022 | Try to delete a complaint with a non-existent ID and expect an error | 🟡 Medium |

---
### **Complaint visibility and filtering**

**BR013** | Approved complaints can be filtered by type.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC025 | Filter complaints by an invalid type and verify if the returned list is empty | 🟡 Medium |

**BR014** | Approved complaints can be searched by the complainant's name.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC026 | Search by the exact name of a complainant and verify if the correct complaint is returned | 🟡 Medium |
| TC027 | Search by the name of a complainant using different upper/lower case letters and check the return | 🟡 Medium |

---
### **Authentication and authorization**

**BR018** | The system differentiates between `admin` and `resident` profiles.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC039 | Try to log in with invalid credentials and expect an authentication error | 🟡 Medium |

---
### **Resident management**

**BR021** | Resident registration requires specific fields.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC045 | Try to register a resident without filling a mandatory field (e.g., `name`) and expect an error | 🟡 Medium |
| TC046 | Try to register a resident with a field in an invalid format (e.g., `cpf`) and expect an error | 🟡 Medium |

**BR022** | The resident's `email` must be unique.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC048 | Register a resident with a new email and verify if the registration is successful | 🟡 Medium |