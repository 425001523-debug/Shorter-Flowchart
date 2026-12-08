# HAY Cafe POS & Ordering System

A console-based Point-of-Sale and order-processing system for a cafe, written in **C++** as the Data Structures Final Milestone. All core structures are hand-built with manual memory management (`new` / `delete`) and **no STL containers**.

> Domain: Cafe order processing (equivalent to *Option B: Order Fulfillment*)

---

## Features

- Take cafe orders with up to 10 different menu items each
- **Priority queue** so PWD, Senior Citizen, and Pregnant customers are served ahead of regular customers
- Automatic **20% discount** for PWD and Senior Citizen customers
- Process, undo, and remove orders
- Sort and search active orders with performance counters
- View the cafe's organizational hierarchy with tree traversals
- Executive dashboard summarizing orders and sales
- **SQL export** of active orders for loading into the HAY Cafe database
- Built-in **memory leak check** at exit (live allocations must end at 0)

---

## Module Map

| # | Module | Data Structure | Implementation |
|---|--------|----------------|----------------|
| 1 | Pointers & Memory | Dynamic allocation | Every node is created with `new` and freed with `delete`; a global `g_allocs` counter tracks live allocations |
| 2 | 2D Array | `int grid[3][3]` | Order Type (rows) x Customer Priority (columns) |
| 3 | Linked List | `ActiveList` | Doubly linked list of processed (active) orders |
| 4 | Queue | `PriorityQueue` | Singly linked priority queue: the incoming order buffer |
| 5 | Stack | `UndoStack` | Linked stack that records process/remove actions for undo |
| 6 | Sort + Search | Merge Sort + Binary Search | Operates on a dynamic array of node pointers, with comparison and move counters |
| 7 | Binary Tree | Cafe hierarchy | Pre-order, In-order, and Post-order traversals |

---

## Priority Rules

The incoming queue is a 3-level priority queue. Higher levels are served first.

| Level | Customer Type | Discount |
|-------|---------------|----------|
| 2 | PWD | 20% |
| 1 | Senior Citizen **and** Pregnant (shared priority lane) | Senior: 20%, Pregnant: none |
| 0 | Regular | none |

- Customers on the **same level** are served first-come, first-served, tracked by an arrival sequence number (`seq`).
- Pregnant customers receive priority but **no discount**.
- Cashiers are reminded to verify a valid PWD/Senior ID before the discount is applied.

---

## Menu

| ID | Category | Item | Status | Price (PHP) |
|----|----------|------|--------|-------------|
| 1 | Coffee | Espresso | Regular | 90.00 |
| 2 | Coffee | Caffe Latte | Regular | 140.00 |
| 3 | Coffee | Iced Americano | Regular | 110.00 |
| 4 | Matcha | Matcha Latte | Regular | 150.00 |
| 5 | Non-coffee | Strawberry Milk | Regular | 130.00 |
| 6 | Pastry | Butter Croissant | Regular | 85.00 |
| 7 | Pastry | Blueberry Muffin | Regular | 95.00 |
| 8 | Pastry | Cheesecake Slice | Limited Offer | 160.00 |
| 9 | Coffee | Cold Brew | Regular | 125.00 |
| 10 | Non-coffee | Ube Latte | Regular | 145.00 |

---

## Building and Running

Requires a C++11 (or newer) compiler.

```bash
g++ -std=c++11 -o haycafe main.cpp
./haycafe
```

On Windows (MinGW):

```bash
g++ -std=c++11 -o haycafe.exe main.cpp
haycafe.exe
```

> Replace `main.cpp` with your source file name.

---

## Main Menu

| Option | Action | Data Structure Used |
|--------|--------|---------------------|
| 1 | Ingest New Order | Priority Queue (enqueue) |
| 2 | Process Next Order | Queue dequeue -> Linked List + Matrix + Stack |
| 3 | Undo Last Action | Stack |
| 4 | Sort & Search Records | Merge Sort + Binary Search |
| 5 | View Organizational Hierarchy | Binary Tree |
| 6 | Executive Dashboard & Clean Exit | 2D Array, SQL export |
| 7 | View Queue & Active Orders | Queue + Linked List |
| 8 | Complete / Remove an Active Order | Linked List + Stack |

---

## How It Works

### 1. Ingest New Order
Prompts for a unique Order ID, customer name, order type (Dine-in / Take-out / Delivery), customer type, then the items (each must be different; raise the quantity instead of repeating), and the payment method (Cash / eWallet / Card). Totals and discounts are computed, and the order is inserted into the priority queue at the correct position.

### 2. Process Next Order
Dequeues the highest-priority order, asks for the processing Employee ID, adds it to the Active List, increments the dashboard grid cell, and pushes the action to the undo stack.

### 3. Undo Last Action
Pops the stack:
- **Undo PROCESS**: removes the order from the Active List (freeing its node) and returns it to the queue at its original priority position.
- **Undo REMOVAL**: restores the order to the Active List.

### 4. Sort & Search
Sorts active orders by Order ID using **Merge Sort** on an array of node pointers and reports comparisons and element moves. Then runs a **Binary Search** for a target Order ID, reporting the steps taken and the handling employee and payment method.

### 5. Organizational Hierarchy
Displays the cafe's binary tree in all three traversals, each with an explanation of what it represents:

```
HAY Cafe Head Office (Store Manager)
â”œâ”€â”€ Dine-in Section
â”‚   â”œâ”€â”€ Barista Station (Baristas)
â”‚   â””â”€â”€ Cashier Counter (Cashiers, PWD/Senior lane)
â””â”€â”€ Take-out & Delivery Hub
    â”œâ”€â”€ Kitchen (Cooks)
    â””â”€â”€ Delivery Riders (Riders)
```

- **Pre-order**: top-down chain of command
- **In-order**: left-to-right sweep following the order flow
- **Post-order**: bottom-up reporting (also the safe order to free tree memory)

### 6. Executive Dashboard & Clean Exit
Shows the Order Type x Customer Priority matrix with row/column totals, queue and active counts, net sales, discounts given, and pregnant-customer orders. Then it writes `hay_cafe_export.sql` and exits, freeing all memory.

### 7. View Queue & Active Orders
Shows the incoming queue (in serving order, with priority-lane markers) and all active orders.

### 8. Complete / Remove an Active Order
Removes an order from the Active List by ID. The removal is pushed to the undo stack so it can be reversed.

---

## Data Model

Each order is stored as a `Record`:

| Field | Description |
|-------|-------------|
| `id` | Order ID (`Orders.order_id`) |
| `customer` | Customer name |
| `category` | 0 Dine-in, 1 Take-out, 2 Delivery |
| `custType` | 0 Regular, 1 Senior, 2 PWD, 3 Pregnant |
| `priority` | Urgency level 0-2, derived from `custType` |
| `itemCount`, `menuId[]`, `qty[]` | Order line items (up to 10) |
| `gross`, `discount`, `net` | Computed totals |
| `employeeId` | Set when the order is processed |
| `payMethod` | 0 Cash, 1 eWallet, 2 Card |
| `seq` | Arrival sequence (FIFO tiebreaker) |

---

## SQL Export

On exit, `hay_cafe_export.sql` is generated in the working directory. It contains:

- `INSERT IGNORE` statements for the `Menu_Item` table
- For each active order: inserts into `Customer`, `Orders`, `Order_Details`, and `Payment`

The file targets MySQL/MariaDB syntax (`FROM DUAL`, `NOW()`, `INSERT IGNORE`). Customer names are escaped to handle apostrophes.

---

## Memory Management

- Every node (queue, list, stack, tree) is allocated with `new` and freed with `delete`.
- A global counter `g_allocs` increments on each allocation and decrements on each free.
- On exit, destructors free all list structures, `destroyTree` frees the tree in post-order, and the program prints either `ZERO memory leaks` or `LEAK DETECTED!`.

---

## Input Handling

- Empty input is rejected.
- Numeric input is validated against allowed ranges.
- Duplicate Order IDs and duplicate items within one order are rejected.
- If stdin closes (EOF), the program exits gracefully through the normal cleanup path.

---

## Limitations

- Data lives in memory only; it is lost on exit except for the SQL export of **active** orders.
- Orders still waiting in the queue are not included in the SQL export.
- No STL containers are used for core structures by design (`std::string` is used for text).
