```mermaid
flowchart TD
    Start(["START"]) --> Init["Init Queue, Active List, Undo Stack,<br/>Hierarchy Tree & 3x3 Grid; allocs = 0"]
    Init --> Menu[/"DISPLAY MENU & READ CHOICE (1-8)"/]
    Menu --> EOF{"EOF?"}
    EOF -->|YES| ExitOpt
    EOF -->|NO| Opt{"OPTION?"}

    Opt -->|1| Ingest["Check unique ID; set priority (PWD=2,<br/>Senior/Pregnant=1, Regular=0) & discount<br/>(20% PWD/Senior); calc total & seq; push Queue"]
    Opt -->|2| Proc["Pop highest-prio/earliest-seq order;<br/>set employee, add Active List, update Grid,<br/>push PROCESS to Undo Stack"]
    Opt -->|3| Undo["Pop Undo Stack: reverse PROCESS<br/>(back to Queue at orig prio/seq) or<br/>REMOVE (back to Active List) & update Grid"]
    Opt -->|4| Sort["If Active List non-empty: copy ptrs,<br/>Merge Sort by ID (count cmps/moves),<br/>optional Binary Search, free temp arrays"]
    Opt -->|5| Tree["Traverse Tree: Pre-order,<br/>In-order & Post-order"]
    Opt -->|7| View["Display Queue & Active List"]
    Opt -->|8| Rem["Remove ID from Active List,<br/>update Grid, push REMOVE to Undo Stack"]
    Opt -->|6| ExitOpt["Print 3x3 Grid & sales summary;<br/>export active orders to SQL"]

    Ingest --> Menu
    Proc --> Menu
    Undo --> Menu
    Sort --> Menu
    Tree --> Menu
    View --> Menu
    Rem --> Menu

    ExitOpt --> Free["Free Queue, Active List, Undo Stack<br/>& Tree (post-order)"]
    Free --> Leak{"allocs == 0?"}
    Leak -->|YES| OK[/"ZERO MEMORY LEAKS"/]
    Leak -->|NO| Warn[/"LEAK DETECTED"/]
    OK --> Stop(["END"])
    Warn --> Stop
```
