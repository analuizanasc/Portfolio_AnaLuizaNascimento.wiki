## 1.0. Complaint creation

| Rule ID | Business Rule |
|----------|-----------------------|
| RN001 | New complaints receive a unique and sequential ID. |
| RN002 | The full address of a complaint is the combination of street, number, and complement. |
| RN003 | Geographic coordinates are generated for each complaint based on the provided address. |
| RN004 | Complaints can be submitted anonymously; in this case, the complainant’s ID is not stored. |
| RN005 | All new complaints are initially set to the status “not approved.” |
| RN006 | New complaints start with zero likes. |

## 2.0. Complaint likes

| Rule ID | Business Rule |
|----------|-----------------------|
| RN007 | A resident can only like an existing complaint. |
| RN008 | A resident cannot like the same complaint more than once. |

## 3.0. Complaint approval

| Rule ID | Business Rule |
|----------|-----------------------|
| RN009 | Only existing complaints can be approved. |
| RN010 | Approving a complaint updates its status to “approved.” |

## 4.0. Complaint deletion

| Rule ID | Business Rule |
|----------|-----------------------|
| RN011 | Only existing complaints can be deleted. |

## 5.0. Complaint visibility and filtering

| Rule ID | Business Rule |
|----------|-----------------------|
| RN012 | The public can only view approved complaints. |
| RN013 | Approved complaints can be filtered by category. |
| RN014 | Approved complaints can be searched by complainant name (case-insensitive). |
| RN015 | There is a dedicated view for pending (not approved) complaints. |

## 6.0. Data formatting for public view

| Rule ID | Business Rule |
|----------|-----------------------|
| RN016 | When displaying complaints publicly, the complainant ID and approval status must be hidden. |
| RN017 | The number of likes must be shown as a total count, not as a list of individual residents who liked the complaint. |

## 7.0. Authentication and authorization

| Rule ID | Business Rule |
|----------|-----------------------|
| RN018 | The system distinguishes between two user roles: `admin` and `resident`. |
| RN019 | Approval, deletion, and viewing of pending complaints are restricted to users with the `admin` role. |
| RN020 | Only users with the `resident` role can like a complaint or perform regional searches. |

## 8.0. Resident management

| Rule ID | Business Rule |
|----------|-----------------------|
| RN021 | Registering a new resident requires providing `name`, `cpf`, `zip code`, `address`, `number`, `household size`, `email`, and `password`. |
| RN022 | The `email` used during registration must be unique within the system. |
| RN023 | Resident passwords must be securely stored using encryption (hashing). |
| RN024 | Geographic coordinates are generated for each resident based on their address. |

## 9.0. Complaint filtering and data

| Rule ID | Business Rule |
|----------|-----------------------|
| RN025 | Residents can search for approved complaints within a radius of up to 10 km from their registered address. |
| RN026 | The creation date and time of each complaint must be recorded. |
| RN027 | Each complaint must be classified under one of the following categories: “domestic violence,” “security,” “health,” “public transport,” “neighborhood,” or “infrastructure.” |