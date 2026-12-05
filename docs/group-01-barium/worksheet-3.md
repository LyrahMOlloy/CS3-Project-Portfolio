# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
|Customer|Student and Parent as subclasses, they can buy food and add money to their balance or pay. | Avoids duplicating shared attributes (like name and ID) and actions between students and parents.|
|Student|Subclass of Customer who buys food and holds a StudentAccount.|Tracks which specific student is placing an order and links them to their own account balance.|
|Parent|Subclass of Customer who can access StudentAccount.|Allows parents to monitor spending, deposit prepaid funds, and settle their child's unpaid debts.|
|Staff|Manages payments, Student balances, orders, prices |Groups common employee details and authentication while allowing divisions per job.|
|Cashier|Subclass of Staff who processes orders and payments.|Handles transactions, balance deductions, and cash top-ups.|
|PriceManager|Subclass of staff that manages prices.|Restricts menu price changes to authorized staff so cashiers cannot alter prices randomly.|
|Order|Represents a student's food and drink purchases.|Groups items bought in a single transaction and calculates the exact total to deduct from the balance.|
|FoodItem|Represents the food and drinks available for purchase, including their prices.|Keeps an organized menu of items and current prices that can be updated.|
|StudentAccount|Stores the student's personal information, balance, and transaction records.|Safely tracks remaining prepaid funds, unpaid debt, and full history so money isn't lost or miscalculated.|

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Customer -> Student, Parent | Inheritance. Student and Parent inherit the shared attributes and methods of Customer. |
| Staff -> Cashier, PriceManager | Inheritance. Cashier and PriceManager inherit common employee information and methods from Staff. |
| Student -> StudentAccount | Association. Each student has one StudentAccount that stores their balance and transaction history. |
| Parent -> StudentAccount | Association. A parent can access their child's StudentAccount to monitor spending and add money. |
| Cashier -> Order | Association. A cashier processes customer orders and handles their payments. |
| Order -> FoodItem | Association. An order can contain multiple food items, and a food item can appear in multiple orders. |
| PriceManager -> FoodItem | Association. The PriceManager updates and manages the prices of available food items. |
| StudentAccount -> Order | Association. A StudentAccount keeps a record of multiple orders and their corresponding transactions. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.


