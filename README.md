# HAY Cafe POS & Ordering System — Program Flowchart

```mermaid
flowchart TD
    Start([Start: main]) --> Init["Initialize Structures<br/>• PriorityQueue *queue = new PriorityQueue()<br/>• ActiveList *active = new ActiveList()<br/>• UndoStack *undo = new UndoStack()<br/>• TNode *root = buildTree()<br/>• int grid[3][3] = {0}"]

    Init --> Menu["Display Menu (Options 1–8)<br/>Read choice (1–8) or EOF -> 6"]

    Menu --> Switch{Menu Choice?}

    %% Option 1: Ingest
    Switch -->|1: Ingest| UniqueCheck{"ID already in<br/>queue or active?"}
    UniqueCheck -->|Yes| DupErr["Print Error: Use unique ID"] --> Menu
    UniqueCheck -->|No| ReadDetails["Read Customer, Order Type (0-2),<br/>Cust Type (0-3), Items & Pay Method"]
    ReadDetails --> CustType{Customer Type?}
    CustType -->|"1: Senior / 2: PWD"| Disc20["Set Priority = 1 or 2<br/>Apply 20% Discount"]
    CustType -->|"3: Pregnant"| PrioNoDisc["Set Priority = 1<br/>No Discount (0%)"]
    CustType -->|"0: Regular"| RegNoDisc["Set Priority = 0<br/>No Discount (0%)"]
    Disc20 & PrioNoDisc & RegNoDisc --> Enqueue["Compute Totals & Push to PriorityQueue<br/>(Ordered by Urgency, then arrival seq)"] --> Menu

    %% Option 2: Process Next
    Switch -->|2: Process| QEmpty{Queue Empty?}
    QEmpty -->|Yes| QEmptyMsg["Print: Incoming queue is empty"] --> Menu
    QEmpty -->|No| Dequeue["Pop Front from PriorityQueue<br/>Assign employeeId -> Add to ActiveList<br/>grid[category][priority]++<br/>Push ACT_PROCESS to UndoStack"] --> Menu

    %% Option 3: Undo
    Switch -->|3: Undo| StackEmpty{UndoStack Empty?}
    StackEmpty -->|Yes| NoUndo["Print: Nothing to undo"] --> Menu
    StackEmpty -->|No| PopUndo{Popped Action?}
    PopUndo -->|ACT_PROCESS| UndoProc["Remove from ActiveList (delete node)<br/>grid[category][priority]--<br/>Re-push to PriorityQueue"] --> Menu
    PopUndo -->|ACT_REMOVE| UndoRem["Re-add to ActiveList (new node)<br/>grid[category][priority]++"] --> Menu

    %% Option 4: Sort & Search
    Switch -->|4: Sort & Search| ActiveEmpty4{ActiveList Empty?}
    ActiveEmpty4 -->|Yes| NoSort["Print: No active records"] --> Menu
    ActiveEmpty4 -->|No| MergeSort["Copy LNode* pointers to dynamic array<br/>Run Merge Sort by Order ID<br/>Optional Binary Search -> delete[] arrays"] --> Menu

    %% Option 5: Hierarchy
    Switch -->|5: Hierarchy| TreeTrav["Traverse Binary Tree (root):<br/>1. Pre-order (Top-down)<br/>2. In-order (Floor sweep)<br/>3. Post-order (Bottom-up)"] --> Menu

    %% Option 7: View All
    Switch -->|7: View All| DisplayAll["Display PriorityQueue (front to back)<br/>Display ActiveList (head to tail)"] --> Menu

    %% Option 8: Complete / Remove
    Switch -->|8: Remove| ActiveEmpty8{ActiveList Empty?}
    ActiveEmpty8 -->|Yes| NoRem["Print: No active orders"] --> Menu
    ActiveEmpty8 -->|No| FindRemove{"Order ID found<br/>in ActiveList?"}
    FindRemove -->|No| NotFound["Print: Order ID not found"] --> Menu
    FindRemove -->|Yes| DoRemove["Remove & delete node from ActiveList<br/>grid[category][priority]--<br/>Push ACT_REMOVE to UndoStack"] --> Menu

    %% Option 6: Dashboard & Exit
    Switch -->|6 or EOF: Exit| Dashboard["Print Executive Dashboard<br/>(3x3 Matrix, Net Sales, Discounts)<br/>Export ActiveList to hay_cafe_export.sql"]

    Dashboard --> Cleanup["Free All Dynamic Memory<br/>• delete queue (~PriorityQueue)<br/>• delete active (~ActiveList)<br/>• delete undo (~UndoStack)<br/>• destroyTree(root) [Post-order]"]

    Cleanup --> LeakCheck{"g_allocs == 0?"}
    LeakCheck -->|Yes| ZeroLeak["Print: ZERO memory leaks"]
    LeakCheck -->|No| LeakWarn["Print: LEAK DETECTED!"]
    ZeroLeak & LeakWarn --> EndNode([End: Return 0])
```
