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
| 1 |Student |Purchases food using their prepaid wallet and can check their balance and transaction history.|
| 2 |Parent |Adds money to the student's prepaid wallet and pays outstanding debts.|
| 3 |Cashier |Processes student orders, receives payments, and records transactions.|
| 4 |Order |Contains the food and drinks purchased by a student, including their prices and total cost.|
| 5 |Price Manager |Manages and updates the prices of canteen products.|
| 6 |Balance/Wallet |Stores the student's available prepaid balance and tracks outstanding debt.|
| 7 |Food|Represents food and drinks sold by the canteen, including their names and prices.|
| 8 |Transaction|Records payments, purchases, and balance deductions.|
| 9 |Canteen Staff|Represents authorized employees who manage the canteen system.|
| 10 |Student Account|Stores the student's personal information, balance, and transaction records.|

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
| 1 |Parent|adds money to|StudentAccount|
| 2 |Student|makes an|Order|
| 3 |Cashier|processes|Order|
| 4 |Cashier|deducts amount from|Student Wallet|
| 5 |Price Manager|updates prices of|Food Item|
| 6 |Order|records|Transaction|
| 7 |Transaction|updates|Student Wallet|
| 8 |Student|checks|Student Account|

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |Customer|Student and Parent as subclasses, they can buy food and add money to their balance or pay. |
| 2 |Student|Subclass of Customer who buys food and holds a StudentAccount.|
| 3 |Parent|Subclass of Customer who can access StudentAccount.|
| 4 |Staff|Manages payments, Student balances, orders, prices |
| 5 |Cashier|Subclass of Staff who processes orders and payments.|
| 6 |PriceManager|Subclass of staff that manages prices.
| 7 |Order|Represents a student's food and drink purchases.|
| 8 |FoodItem|Represents the food and drinks available for purchase, including their prices.|
| 9 |StudentAccount|Stores the student's personal information, balance, and transaction records.|

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Customer

**Purpose:**  
Represents students and parents who interact with the canteen system by purchasing food or managing prepaid balances.

#### Attributes

| Attribute | Description |
|---|---|
|customer_id|unique customer identifier involving if customer is a parent or student.|
|name |name of customer |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
|PlaceOrder() |Creates new order for food items |
|ViewBalance() |Shows customer's prepaid balance |
|AddBalance() |Adds money to customer's prepaid balance |
|ViewOrderHistory() |Shows customer's previous orders |
|UpdateInfo() |Updates customer's details|

---

### Class No. 2

**Class Name:** Staff

**Purpose:**  
Manage transactions, deduct balance, manage prices

#### Attributes

| Attribute | Description |
|---|---|
| staff_id | Identification number of the staff member, includes if they are a cashier, or a price manager. |
| name | Name of the staff member. |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
|ProcessOrder() |Confirms and processes a customer's order |
|DeductBalance() |Deducts total order price from the student's account |
|UpdatePrice() |Updates a food item's price |
|AddFoodItem() |Adds a new food item to the menu |
|ViewTransactions() |Shows all transactions the staff handled |
---

---

### Class No. 3

**Class Name:** StudentAccount

**Purpose:**  
Stores the student's personal information, balance, and transaction records.

#### Attributes

| Attribute | Description |
|---|---|
| account_id |Account ID.|
|student_id | ID of student who owns the account. |
|wallet |Balance of the student |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
|GetBalance() |Returns current balance |
|AddFunds() |Adds funds to student's balance |
|DeductAmount() |Deducts payment amount from student's balance |
|CheckBalance() |Checks if the balance is enough to pay an order |
|ViewTransactions() |Shows the transaction history of the account |
---

---

### Class No. 3

**Class Name:** Order

**Purpose:**  
Contains total prices of food items in the order.

#### Attributes

| Attribute | Description |
|---|---|
|order_id |Order ID|
|order_date |Date of the order |
|totalAmt |Total of the prices of the food in the order|
|status |Paid or not paid? |

#### Methods

| Method Name | What does it do? |
|---|---|
|AddItem() |Adds a food item to the order |
|RemoveItem() |Removes a food item from the order |
|CalculateTotal() |Calculates total amount of food items in the order |
|GetOrderDetails() |Shows order details: ID, date, items, and total |

---

---

### Class No. 3

**Class Name:** FoodItem

**Purpose:**  
Contains information about the food on sale like its name and price.

#### Attributes

| Attribute | Description |
|---|---|
|itemID |ID of the item|
|name |Name of the item |
|price |price of the item |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
|GetDetails() |Shows item ID, name, and price |
|UpdatePrice() |Changes item price |
|UpdateName() |Changes item name |
|CheckAvailability() |Checks if item is available for sale |

---


**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 |Customer |Inheritance|Student|A Student is a type of Customer.|
| 2 |Customer|Inheritance|Parent|A Parent is a type of Customer.|
| 3 |CanteenStaff|Inheritance|Cashier|A Cashier is a type of CanteenStaff.|
| 4 |CanteenStaff|Inheritance|PriceManager|	A PriceManager is a type of CanteenStaff.|
| 5 |Student|Association|StudentAccount|Each student has an account that stores their data.|
| 6 |Order|Association|FoodItem|An order contains the food items purchased by a student.|

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.

