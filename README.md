```mermaid
flowchart TD
    Start(["START"]) --> Init["Initialize priority queue, active list,<br/>undo stack, hierarchy tree, and 3x3 grid;<br/>set live allocations = 0"]
    Init --> ReadMenu[/"DISPLAY MAIN MENU & READ CHOICE (1-8)"/]
    ReadMenu --> EOFCheck{"END OF INPUT<br/>REACHED?"}
    EOFCheck -->|YES| ExitSummary
    EOFCheck -->|NO| ChoiceBranch{"WHICH OPTION<br/>SELECTED?"}

    %% 1. Ingest New Order
    ChoiceBranch -->|1| IngestID[/"INPUT ORDER ID"/]
    IngestID --> UniqueID{"ORDER ID UNIQUE IN<br/>QUEUE & ACTIVE LIST?"}
    UniqueID -->|NO| DupMsg[/"DISPLAY DUPLICATE ORDER ID ERROR"/]
    DupMsg --> ReadMenu
    UniqueID -->|YES| IngestDetails[/"INPUT CUSTOMER NAME, ORDER TYPE,<br/>CUSTOMER TYPE, ITEMS & PAYMENT METHOD"/]
    IngestDetails --> CustBranch{"CUSTOMER TYPE?"}
    CustBranch -->|PWD| RulePWD["Set Priority = 2 (Highest)<br/>Set Discount = 20% (Verify ID)"]
    CustBranch -->|SENIOR CITIZEN| RuleSenior["Set Priority = 1 (Priority Lane)<br/>Set Discount = 20% (Verify ID)"]
    CustBranch -->|PREGNANT| RulePreg["Set Priority = 1 (Priority Lane)<br/>Set Discount = 0%"]
    CustBranch -->|REGULAR| RuleReg["Set Priority = 0 (Standard Lane)<br/>Set Discount = 0%"]
    RulePWD --> CalcOrder["Sum item quantities * unit prices;<br/>apply discount to get net total;<br/>assign arrival sequence (seq)"]
    RuleSenior --> CalcOrder
    RulePreg --> CalcOrder
    RuleReg --> CalcOrder
    CalcOrder --> EnqueueOrder["Insert into priority queue:<br/>higher priority first;<br/>equal priority -> smaller seq first"]
    EnqueueOrder --> EnqueueMsg[/"DISPLAY QUEUED ORDER & PRIORITY LANE"/]
    EnqueueMsg --> ReadMenu

    %% 2. Process Next Order
    ChoiceBranch -->|2| QueueEmpty{"INCOMING QUEUE<br/>EMPTY?"}
    QueueEmpty -->|YES| QueueEmptyMsg[/"DISPLAY EMPTY QUEUE MESSAGE"/]
    QueueEmptyMsg --> ReadMenu
    QueueEmpty -->|NO| EmpInput[/"INPUT PROCESSING EMPLOYEE ID"/]
    EmpInput --> ProcessOrder["Dequeue front order; record employee ID;<br/>append to active list; increment<br/>grid[order_type][priority]; push PROCESS to undo stack"]
    ProcessOrder --> ProcessMsg[/"DISPLAY PROCESSED ORDER"/]
    ProcessMsg --> ReadMenu

    %% 3. Undo Last Action
    ChoiceBranch -->|3| StackEmpty{"UNDO STACK<br/>EMPTY?"}
    StackEmpty -->|YES| StackEmptyMsg[/"DISPLAY NOTHING TO UNDO"/]
    StackEmptyMsg --> ReadMenu
    StackEmpty -->|NO| PopUndo["Pop latest action from undo stack"]
    PopUndo --> UndoKind{"LAST ACTION<br/>WAS PROCESS?"}
    UndoKind -->|YES| RevertProcess["Remove order from active list & free node;<br/>decrement grid[order_type][priority];<br/>clear employee ID; re-insert into queue<br/>preserving original priority & seq"]
    UndoKind -->|NO| RevertRemove["Restore order to active list;<br/>increment grid[order_type][priority]"]
    RevertProcess --> UndoMsg[/"DISPLAY UNDO CONFIRMATION"/]
    RevertRemove --> UndoMsg
    UndoMsg --> ReadMenu

    %% 4. Sort & Search Records
    ChoiceBranch -->|4| ActiveEmpty{"ACTIVE LIST<br/>EMPTY?"}
    ActiveEmpty -->|YES| ActiveEmptyMsg[/"DISPLAY NO ACTIVE ORDERS"/]
    ActiveEmptyMsg --> ReadMenu
    ActiveEmpty -->|NO| SortOrders["Copy active order references to temp arrays;<br/>run merge sort by order ID;<br/>tally comparisons & element moves"]
    SortOrders --> SortMsg[/"DISPLAY SORTED ORDERS, COMPARISONS & MOVES"/]
    SortMsg --> TargetInput[/"INPUT TARGET ORDER ID (0 = SKIP)"/]
    TargetInput --> RunSearch{"TARGET ID<br/>!= 0?"}
    RunSearch -->|NO| FreeTemp["Free temporary arrays"]
    RunSearch -->|YES| BinSearch["Binary search sorted range by order ID:<br/>check midpoint, narrow low/high,<br/>count search steps"]
    BinSearch --> SearchMsg[/"DISPLAY SEARCH RESULT & STEP COUNT"/]
    SearchMsg --> FreeTemp
    FreeTemp --> ReadMenu

    %% 5. View Organizational Hierarchy
    ChoiceBranch -->|5| RunTraversals["Traverse cafe hierarchy tree:<br/>pre-order, in-order, and post-order"]
    RunTraversals --> TravMsg[/"DISPLAY PRE-ORDER, IN-ORDER & POST-ORDER"/]
    TravMsg --> ReadMenu

    %% 7. View Queue & Active Orders
    ChoiceBranch -->|7| ViewLists[/"DISPLAY INCOMING QUEUE & ACTIVE ORDERS"/]
    ViewLists --> ReadMenu

    %% 8. Complete / Remove an Active Order
    ChoiceBranch -->|8| RemInput[/"INPUT ORDER ID TO REMOVE"/]
    RemInput --> FoundActive{"ORDER ID IN<br/>ACTIVE LIST?"}
    FoundActive -->|NO| NotFoundMsg[/"DISPLAY ORDER NOT FOUND"/]
    NotFoundMsg --> ReadMenu
    FoundActive -->|YES| RemoveActive["Unlink & free order from active list;<br/>decrement grid[order_type][priority];<br/>push REMOVE to undo stack"]
    RemoveActive --> RemMsg[/"DISPLAY REMOVED ORDER CONFIRMATION"/]
    RemMsg --> ReadMenu

    %% 6. Executive Dashboard & Clean Exit
    ChoiceBranch -->|6| ExitSummary["Compute
