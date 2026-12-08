```mermaid
flowchart TD
    Start(["Start System"]) --> Loop{"Read Menu Choice 1-8<br/>(or End-of-File -> 6)"}

    Loop -->|"1: Ingest Order"| CheckID{"Order ID Unique<br/>in Queue & Active?"}
    CheckID -->|No| RejectID["Reject Duplicate ID"]
    CheckID -->|Yes| Collect["Collect Customer, Order Type,<br/>Customer Type, Unique Items & Qty,<br/>and Payment Method"]
    Collect --> PrioRule{"Customer Type?"}
    PrioRule -->|PWD| L2["Priority = 2 (Highest)<br/>Discount = 20%"]
    PrioRule -->|Senior Citizen| L1S["Priority = 1 (Priority Lane)<br/>Discount = 20%"]
    PrioRule -->|Pregnant| L1P["Priority = 1 (Priority Lane)<br/>Discount = 0%"]
    PrioRule -->|Regular| L0["Priority = 0 (Standard Lane)<br/>Discount = 0%"]
    L2 --> Calc["Compute Gross, Discount, Net<br/>Assign Arrival Sequence (seq++)"]
    L1S --> Calc
    L1P --> Calc
    L0 --> Calc
    Calc --> Enqueue["Insert into Priority Queue:<br/>Higher Priority First;<br/>Equal Priority -> Smaller seq First"]

    Loop -->|"2: Process Next"| QEmpty{"Incoming Queue<br/>Empty?"}
    QEmpty -->|Yes| NoQ["Report Empty Queue"]
    QEmpty -->|No| Dequeue["Pop Front Order, Assign Employee,<br/>Append to Active List,<br/>Increment [Order Type][Priority] Grid,<br/>Push PROCESS to Undo Stack"]

    Loop -->|"3: Undo Last"| SEmpty{"Undo Stack<br/>Empty?"}
    SEmpty -->|Yes| NoS["Report Nothing to Undo"]
    SEmpty -->|No| UndoType{"Last Action<br/>Type?"}
    UndoType -->|PROCESS| RevProc["Remove from Active List & Free Node,<br/>Decrement Grid, Clear Employee,<br/>Re-insert into Queue Keeping Priority & seq"]
    UndoType -->|REMOVE| RevRem["Restore Order to Active List,<br/>Increment Grid"]

    Loop -->|"4: Sort & Search"| AEmpty{"Active List<br/>Empty?"}
    AEmpty -->|Yes| NoA["Report No Active Orders"]
    AEmpty -->|No| SortAlg["Copy Active Pointers to Temp Arrays,<br/>Merge Sort by Order ID (Count Moves/Cmps)"]
    SortAlg --> WantSearch{"Search Target<br/>Order ID?"}
    WantSearch -->|Yes| BinSearch["Binary Search Sorted Range:<br/>Compare Midpoint, Halve Low/High<br/>Until Found or Low > High"]
    WantSearch -->|No| FreeSort["Free Temp Arrays"]
    BinSearch --> FreeSort

    Loop -->|"5: Hierarchy"| Trav["Traverse Cafe Tree:<br/>Pre-order, In-order, Post-order"]
    Loop -->|"7: View All"| Disp["Display Queue & Active Orders"]
    Loop -->|"8: Remove Active"| RemOrder["Unlink Order by ID from Active List,<br/>Decrement Grid, Push REMOVE to Undo Stack"]

    RejectID --> Loop
    Enqueue --> Loop
    NoQ --> Loop
    Dequeue --> Loop
    NoS --> Loop
    RevProc --> Loop
    RevRem --> Loop
    NoA --> Loop
    FreeSort --> Loop
    Trav --> Loop
    Disp --> Loop
    RemOrder --> Loop

    Loop -->|"6: Dashboard & Exit / EOF"| DashSQL["Print 3x3 Grid & Sales Summary,<br/>Export Active Orders to SQL File"]
    DashSQL --> Teardown["Free All Queue, Active, Stack & Tree Nodes<br/>(Post-order for Tree)"]
    Teardown --> LeakCheck{"Live Allocations<br/>Equal Zero?"}
    LeakCheck -->|Yes| ExitClean(["Exit: Zero Memory Leaks"])
    LeakCheck -->|No| ExitLeak(["Exit: Memory Leak Detected"])
```
