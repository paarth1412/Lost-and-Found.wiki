# ER Diagram

This page describes the Entity–Relationship (ER) model for the **Lost and Found Management System**.  
The ER design focuses on correct identification of entities, relationships, keys, and constraints as required for a DBMS laboratory project.

---

## Entities

### User
- **Primary Key:** `user_id`
- Attributes:
  - name
  - email (unique)
  - phone
  - password
  - role (user / admin)
  - created_at

A user can report items, search for items, and request claims.  
An admin is a special type of user responsible for verification.

---

### Item
- **Primary Key:** `item_id`
- Attributes:
  - title
  - description
  - category
  - image_url
  - status (lost / found / claimed)
  - reported_at
- **Foreign Key:**
  - reported_by → User(user_id)

An item represents an object reported as lost or found in the system.

---

### LostReport
- **Primary Key:** `lost_report_id`
- Attributes:
  - location
  - report_date
  - contact_info
  - notes
- **Foreign Key:**
  - item_id → Item(item_id)

Stores additional details specific to lost items.

---

### FoundReport
- **Primary Key:** `found_report_id`
- Attributes:
  - location
  - report_date
  - contact_info
  - notes
- **Foreign Keys:**
  - item_id → Item(item_id)
  - found_by → User(user_id)

Stores details related to found items.

---

### Claim
- **Primary Key:** `claim_id`
- Attributes:
  - status (requested / approved / rejected)
  - requested_at
  - resolved_at
- **Foreign Keys:**
  - item_id → Item(item_id)
  - claimant_id → User(user_id)
  - resolved_by → User(user_id)

Used to manage the item verification and claim approval process.

---

## Relationships

- A **User** can report **multiple Items**  
  (User 1 — N Item)

- An **Item** can have **zero or more LostReports**  
  (Item 1 — N LostReport)

- An **Item** can have **zero or more FoundReports**  
  (Item 1 — N FoundReport)

- An **Item** can have **multiple Claim requests**, but only one can be approved  
  (Item 1 — N Claim)

- A **User** can submit **multiple Claims**  
  (User 1 — N Claim)

- An **Admin (User)** verifies Claims and updates Item status

---

## Cardinality and Participation

- Participation of Item in LostReport and FoundReport is **total**
- Participation of User in Item reporting is **partial**
- Claim participation is **optional** until a claim is requested
- Item status changes are controlled through Claim verification

---

## Design Constraints

- Primary keys uniquely identify each entity
- Foreign keys maintain referential integrity
- Item status ensures controlled state transitions
- Email in User entity is unique
- Deletion of items cascades to related reports

---

## Summary

The ER model clearly represents the relationships between users, items, reports, and claims in the Lost and Found system.  
The design follows standard DBMS principles, ensures data integrity, and supports verification through controlled relationships.
