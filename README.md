# HAY Cafe POS & Ordering System — Summary Flowchart

```mermaid
flowchart TD
    Start([Start: main]) --> Init["Initialize Data Structures<br/>PriorityQueue, ActiveList, UndoStack,<br/>Binary Tree & 3x3 Grid"]
    
    Init --> Menu["Display Menu (1–8)<br/>Read User Choice"]
    Menu --> Switch{Action Type?}

    Switch -->|"1: Ingest Order"| Ingest["Validate ID & Apply 20% Discount (PWD/Senior)<br/>Enqueue into PriorityQueue (Urgency + FIFO)"]
    Switch -->|"2: Process Order"| Process["Dequeue Highest Priority -> Add to ActiveList<br/>Update 3x3 Grid -> Push to UndoStack"]
    Switch -->|"3: Undo / 8: Remove"| Manage["UndoStack: Reverse Last Action<br/>or Remove Completed Order from ActiveList"]
    Switch -->|"4, 5, 7: View & Analyze"| View["• Option 4: Merge Sort & Binary Search<br/>• Option 5: Binary Tree Traversals<br/>• Option 7: Display Queue & ActiveList"]

    Ingest & Process & Manage & View --> Menu

    Switch -->|"6 or EOF: Exit"| Exit["Print Executive Dashboard<br/>Export SQL (hay_cafe_export.sql)"]
    Exit --> Cleanup["Free All Dynamic Memory (delete)<br/>Verify Zero Memory Leaks (g_allocs == 0)"]
    Cleanup --> EndNode([End Program])
