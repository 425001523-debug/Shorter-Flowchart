# flowchart TD
    Start([Start: main]) --> Init["Initialize Data Structures<br/>• PriorityQueue (new)<br/>• ActiveList (new)<br/>• UndoStack (new)<br/>• Hierarchy Binary Tree (buildTree)<br/>• int grid[3][3] = {0}"]
    
    Init --> Menu["Display Menu (Options 1–8)<br/>Read User Choice (or EOF -> 6)"]
    
    Menu --> Switch{Choice?}
    
    Switch -->|1| Opt1["1. Ingest New Order<br/>Validate unique ID, apply 20% discount<br/>(PWD/Senior only) & enqueue by priority"]
    Switch -->|2| Opt2["2. Process Next Order<br/>Dequeue front -> Add to ActiveList<br/>grid[cat][prio]++ -> Push ACT_PROCESS"]
    Switch -->|3| Opt3["3. Undo Last Action<br/>Pop UndoStack & reverse<br/>(Re-queue or Restore to ActiveList)"]
    Switch -->|4| Opt4["4. Sort & Search Records<br/>Copy ActiveList pointers -> Merge Sort<br/>by Order ID -> Binary Search"]
    Switch -->|5| Opt5["5. View Hierarchy<br/>Traverse Binary Tree:<br/>Pre-order, In-order, Post-order"]
    Switch -->|7| Opt7["7. View All<br/>Display PriorityQueue & ActiveList"]
    Switch -->|8| Opt8["8. Complete / Remove Order<br/>Remove from ActiveList -> grid[cat][prio]--<br/>-> Push ACT_REMOVE to UndoStack"]
    
    Opt1 & Opt2 & Opt3 & Opt4 & Opt5 & Opt7 & Opt8 --> Menu
    
    Switch -->|6 or EOF| Opt6["6. Executive Dashboard & Exit<br/>Print 3x3 Matrix & Financial Totals<br/>Export active orders to hay_cafe_export.sql"]
    
    Opt6 --> Cleanup["Manual Memory Cleanup<br/>• delete queue (~PriorityQueue)<br/>• delete active (~ActiveList)<br/>• delete undo (~UndoStack)<br/>• destroyTree(root) [Post-order]"]
    
    Cleanup --> LeakCheck{"g_allocs == 0?"}
    LeakCheck -->|Yes| ZeroLeak["Print: ZERO memory leaks"]
    LeakCheck -->|No| LeakWarn["Print: LEAK DETECTED!"]
    ZeroLeak & LeakWarn --> EndNode([End Program])
