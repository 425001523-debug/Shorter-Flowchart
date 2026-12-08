```mermaid
flowchart TD
    Start(["START: HAY CAFE POS"]) --> Init["Initialize Queue, ActiveList, UndoStack,<br/>Tree, and 3x3 Grid; set g_allocs = 0"]
    Init --> MenuIO[/"DISPLAY MAIN MENU & READ CHOICE (1-8)"/]
    MenuIO --> EOFCheck{"EOF REACHED?"}
    EOFCheck -->|YES| Opt6
    EOFCheck -->|NO| OptSwitch{"SELECT OPTION"}

    %% Option 1: Ingest
    OptSwitch -->|1| IngestID[/"INPUT ORDER ID"/]
    IngestID --> DupID{"ID UNIQUE IN QUEUE<br/>& ACTIVE LIST?"}
    DupID -->|NO| DupErr[/"PRINT DUPLICATE ID ERROR"/]
    DupErr --> MenuIO
    DupID -->|YES| IngestData[/"INPUT CUSTOMER, ORDER TYPE,<br/>CUSTOMER TYPE, ITEMS & PAYMENT"/]
    IngestData --> PrioDec{"CUSTOMER TYPE?"}
    PrioDec -->|PWD| Prio2["Set Priority = 2<br/>Set Discount = 20%"]
    PrioDec -->|SENIOR CITIZEN| Prio1S["Set Priority = 1<br/>Set Discount = 20%"]
    PrioDec -->|PREGNANT| Prio1P["Set Priority = 1<br/>Set Discount = 0%"]
    PrioDec -->|REGULAR| Prio0["Set Priority = 0<br/>Set Discount = 0%"]
    Prio2 --> CalcTot["Compute Gross, Discount, Net<br/>Set seq = ++g_seq"]
    Prio1S --> CalcTot
    Prio1P --> CalcTot
    Prio0 --> CalcTot
    CalcTot --> Enqueue["Enqueue to PriorityQueue<br/>(Higher Prio First, Smaller seq First)"]
    Enqueue --> EnqOut[/"PRINT QUEUED CONFIRMATION"/]
    EnqOut --> MenuIO

    %% Option 2: Process Next
    OptSwitch -->|2| QEmpty{"QUEUE EMPTY?"}
    QEmpty -->|YES| QEmptyOut[/"PRINT EMPTY QUEUE"/]
    QEmptyOut --> MenuIO
    QEmpty -->|NO| EmpIn[/"INPUT EMPLOYEE ID"/]
    EmpIn --> PopQ["Pop Highest-Priority Order<br/>Set employeeId; Add to ActiveList<br/>Increment grid[type][prio]<br/>Push PROCESS to UndoStack"]
    PopQ --> ProcOut[/"PRINT PROCESSED ORDER"/]
    ProcOut --> MenuIO

    %% Option 3: Undo Last
    OptSwitch -->|3| SEmpty{"UNDO STACK EMPTY?"}
    SEmpty -->|YES| SEmptyOut[/"PRINT NOTHING TO UNDO"/]
    SEmptyOut --> MenuIO
    SEmpty -->|NO| PopS["Pop Top Action from UndoStack"]
    PopS --> ActDec{"ACTION == PROCESS?"}
    ActDec -->|YES| UndoP["Remove from ActiveList & Free Node<br/>Decrement grid[type][prio]<br/>Clear employeeId; Re-push to Queue"]
    ActDec -->|NO| UndoR["Re-add Order to ActiveList<br/>Increment grid[type][prio]"]
    UndoP --> UndoOut[/"PRINT UNDO RESULT"/]
    UndoR --> UndoOut
    UndoOut --> MenuIO

    %% Option 4: Sort & Search
    OptSwitch -->|4| AEmpty{"ACTIVE LIST EMPTY?"}
    AEmpty -->|YES| AEmptyOut[/"PRINT NO ACTIVE ORDERS"/]
    AEmptyOut --> MenuIO
    AEmpty -->|NO| SortStep["Copy Active Node Pointers<br/>Merge Sort by Order ID<br/>Count Comparisons & Moves"]
    SortStep --> SortedOut[/"DISPLAY SORTED ORDERS & COUNTERS"/]
    SortedOut --> SearchIn[/"INPUT TARGET ID (0 = SKIP)"/]
    SearchIn --> WantBS{"TARGET != 0?"}
    WantBS -->|NO| FreeArr["Free Temp Pointer Arrays"]
    WantBS -->|YES| BinSearch["Binary Search Sorted Array<br/>Update lo / mid / hi & Count Steps"]
    BinSearch --> BSOut[/"DISPLAY SEARCH RESULT"/]
    BSOut --> FreeArr
    FreeArr --> MenuIO

    %% Option 5: Hierarchy
    OptSwitch -->|5| Trav["Run Pre-order, In-order,<br/>and Post-order Traversals"]
    Trav --> TravOut[/"DISPLAY HIERARCHY TRAVERSALS"/]
    TravOut --> MenuIO

    %% Option 7: View All
    OptSwitch -->|7| ViewOut[/"DISPLAY QUEUE & ACTIVE ORDERS"/]
    ViewOut --> MenuIO

    %% Option 8: Remove Active
    OptSwitch -->|8| RemIn[/"INPUT ORDER ID TO REMOVE"/]
    RemIn --> RemFound{"ORDER FOUND IN<br/>ACTIVE LIST?"}
    RemFound -->|NO| RemErr[/"PRINT NOT FOUND"/]
    RemErr --> MenuIO
    RemFound -->|YES| RemStep["Unlink & Free Node from ActiveList<br/>Decrement grid[type][prio]<br/>Push REMOVE to UndoStack"]
    RemStep --> RemOut[/"PRINT REMOVED CONFIRMATION"/]
    RemOut --> MenuIO

    %% Option 6: Dashboard & Clean Exit
    OptSwitch -->|6| Opt6["Print 3x3 Grid & Sales Summary<br/>Export Active Orders to hay_cafe_export.sql"]
    Opt6 --> Cleanup["Delete Queue, ActiveList, UndoStack<br/>Post-order Destroy Tree"]
    Cleanup --> LeakDec{"g_allocs == 0?"}
    LeakDec -->|YES| LeakOK[/"PRINT ZERO MEMORY LEAKS"/]
    LeakDec -->|NO| LeakBad[/"PRINT LEAK DETECTED"/]
    LeakOK --> End(["END"])
    LeakBad --> End
```
