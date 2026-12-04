# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 |Student |Orders food, pays food, can pay utang or add to prepaid wallet|
| 2 |Parent |Orders food, pays food, can pay utang or add to prepaid wallet of an existing student|
| 3 |Cashier |Processes payments and orders |
| 4 |Order |Contains the food and drinks that comprise the student's order along with their prices. |
| 5 |Price Manager |Can edit prices of the food & drinks |
| 6 |Balance/Wallet |The balance of a student. |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | | |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 |Parents |adds |money |
| 2 |Students |order |food |
| 3 |Canteen |deducts |money |
| 4 |Parent |adds |money |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |Customer |Student and Parent, they can buy food and add money to their balance. |
| 2 |Staff |Manages payments, Student balances, orders, prices |
| 3 | | |
| 4 | | |
| 5 | | |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Customer

**Purpose:**  
________________To buy food, and to spend money.__________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

### Class No. 2

**Class Name:** __________Canteen staff________________________

**Purpose:**  
___________To manage all transactions and edits prices_______________________________________

#### Attributes

| Attribute | Description |
|---|---|
|Staff ID |The ID of the staff |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
|Change Price |allows staff to edit the prices of the foods |
| | |
| | |
| | |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 |Customer |Association |Canteen staff |Canteen Staff changes price and customers buy the food |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.

