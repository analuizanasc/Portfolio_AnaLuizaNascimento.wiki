### **Complaint creation**

**BR002** | The complete address of the complaint is the combination of street, number, and complement.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC004 | Create a complaint with only `street` and `complement` and verify an error | 🟢 Low |

**BR006** | New complaints start with zero likes.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC011 | Create a new complaint and verify that the like counter is initialized to 0 | 🟢 Low |

---
### **Complaint visibility and filtering**

**BR014** | Approved complaints can be searched by the complainant's name.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC028 | Search for a non-existent complainant name and verify that the return is empty | 🟢 Low |

**BR017** | The number of likes is displayed as a total count.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC031 | View a complaint with 0 likes and verify that the number 0 is displayed | 🟢 Low |
| TC032 | View a complaint with 1 like and verify that the number 1 is displayed | 🟢 Low |
| TC033 | View a complaint with N likes and verify that the number N is displayed | 🟢 Low |

**BR025** | Residents search for complaints within a radius of up to 10km.
| ID | Test Condition | Priority |
| :--- | :--- | :--- |
| TC035 | Search for complaints and verify that a result 10km away is included | 🟢 Low |