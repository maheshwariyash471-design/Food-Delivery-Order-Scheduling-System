# Food Order Scheduling System (C)

A menu-driven Data Structures and Algorithms (DSA) mini-project
implemented in **C**. The system accepts food orders, schedules them,
processes them, and displays the order history.

## Data structures used

  -----------------------------------------------------------------------
  Data structure          Implementation          Purpose
  ----------------------- ----------------------- -----------------------
  Priority Queue          Array of                Stores high-priority
                          `struct Order *`        orders. Priority `1` is
                                                  processed first.

  Circular Queue          Fixed-size array        Stores regular orders
                                                  (priority `2` and `3`)
                                                  in FIFO order.

  Linked List             Dynamically allocated   Stores all order
                          nodes                   details and their
                                                  status.
  -----------------------------------------------------------------------

## Features

-   Place a food order with customer name, food name, and priority.
-   Assign a unique order ID automatically.
-   Process high-priority orders before regular orders.
-   Process regular orders in First In, First Out (FIFO) order.
-   Display all orders and their pending/completed status.
-   Use dynamic memory allocation for linked-list nodes.

## Requirements

-   A C compiler such as GCC.
-   Visual Studio Code (or another code editor).
-   The VS Code C/C++ extension is recommended for editing and
    debugging.

## Project files

``` text
Food_Order_System/
└── food_order.c
```

Save the C source code as `food_order.c`.

## How scheduling works

1.  When a customer places an order, the program creates an order node
    and adds it to the linked list.
2.  If priority is `1` (High), the order pointer is inserted into the
    priority queue.
3.  If priority is `2` (Medium) or `3` (Low), the order ID is inserted
    into the circular queue.
4.  When **Process Next Order** is selected, the program checks the
    priority queue first.
5.  If the priority queue is empty, it removes the oldest regular order
    from the circular queue.
6.  The corresponding linked-list node is found and its status is
    changed to completed.

**Scheduling rule:** High-priority orders are processed before regular
orders. Medium and low priority orders share one FIFO queue, so they are
processed in arrival order relative to each other.

## Compile and run in VS Code (Windows)

1.  Open the `Food_Order_System` folder in VS Code.

2.  Open `food_order.c`.

3.  Open the integrated terminal: **Terminal → New Terminal**.

4.  Compile:

    ``` bash
    gcc food_order.c -o food_order
    ```

5.  Run in PowerShell:

    ``` powershell
    .\food_order.exe
    ```

If `gcc` is not recognized, install a GCC toolchain (for example,
MinGW-w64) and add its `bin` directory to the Windows `PATH`. Reopen the
VS Code terminal after updating `PATH`.

## Menu options

``` text
1. Place Food Order
2. Process Next Order
3. Display All Orders
4. Exit
```

### Example test

Place these orders in this order:

  Customer   Food           Priority
  ---------- ---------- ------------
  Yash       Pizza           3 (Low)
  Rahul      Burger         1 (High)
  Aman       Sandwich     2 (Medium)

When **Process Next Order** is selected repeatedly, the expected order
is:

1.  Rahul --- Burger (High priority)
2.  Yash --- Pizza (regular FIFO)
3.  Aman --- Sandwich (regular FIFO)

The last two follow FIFO because both are stored in the same circular
queue.

## Important functions

  -----------------------------------------------------------------------
  Function                            Responsibility
  ----------------------------------- -----------------------------------
  `createOrder()`                     Allocates and appends a new order
                                      node to the linked list.

  `enqueue()`                         Inserts a regular order ID into the
                                      circular queue.

  `dequeue()`                         Removes the oldest regular order
                                      ID.

  `insertPriority()`                  Inserts a high-priority order into
                                      the priority queue.

  `deletePriority()`                  Selects and removes the
                                      highest-priority order.

  `findOrder()`                       Searches the linked list using an
                                      order ID.

  `placeOrder()`                      Takes customer input and schedules
                                      the new order.

  `processOrder()`                    Selects the next order and marks it
                                      completed.

  `displayOrders()`                   Displays all orders stored in the
                                      linked list.
  -----------------------------------------------------------------------

## Concepts demonstrated

-   **Structure:** Groups the fields belonging to one order.
-   **Pointer:** Stores the address of a linked-list node.
-   **Dynamic memory allocation:** `malloc()` creates nodes at runtime;
    `free()` releases them when exiting.
-   **FIFO:** First In, First Out.
-   **Circular indexing:** `(rear + 1) % SIZE` wraps the rear index back
    to zero.
-   **Priority scheduling:** The smaller priority number represents the
    higher priority (`1` is highest).

## Limitations

-   Orders are stored in memory only; they are not saved after the
    program exits.
-   The queues have a fixed capacity of 50 entries each.
-   There is no separate queue for medium and low priorities; both use
    the regular FIFO queue.
-   This is an educational console project, not a production ordering or
    payment system.

## Future improvements

-   Save order records in a file or database.
-   Add order cancellation and search options.
-   Add separate scheduling rules for medium and low priorities.
-   Build a graphical interface.
-   Add timestamps and estimated preparation times.

## Author

Add your name, roll number, course, and college details here before
submitting the project.
