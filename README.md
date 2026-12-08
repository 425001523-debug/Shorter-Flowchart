```mermaid
flowchart TD
    Start(["Start main()<br/>new PriorityQueue, ActiveList, UndoStack<br/>buildTree(), grid[3][3] = 0"]) --> Menu{"Choose 1–8<br/>(or g_eof -> 6)"}

    Menu -->|"1: Ingest"| Ingest["Check unique ID & valid inputs<br/>Set custType -> prio (0/1/2) & discount (20% PWD/Senior)<br/>computeTotals(), seq = ++g_seq -> q.push(r)"]
    Menu -->|"2: Process Next"| Proc["q.pop(r) -> set employeeId<br/>list.add(r) -> grid[cat][prio]++<br/>push ACT_PROCESS to UndoStack"]
    Menu -->|"3: Undo Last"| Undo{"Pop UndoStack"}
    Menu -->|"4: Sort & Search"| Sort["If list.size() > 0: new LNode*[n] arr & tmp<br/>mergeSort() by rec.id (g_cmp, g_moves)<br/>Optional Binary Search -> delete[] arr & tmp"]
    Menu -->|"5: Hierarchy"| Tree["preorder(), inorder(), postorder() on root"]
    Menu -->|"7: View All"| View["q.display() and list.display()"]
    Menu -->|"8: Remove Active"| Rem["list.remove(id, r) -> grid[cat][prio]--<br/>push ACT_REMOVE to UndoStack"]
    Menu -->|"6: Dashboard & Exit / EOF"| Exit["dashboard() + exportSQL()<br/>(writes hay_cafe_export.sql)"]

    Undo -->|ACT_PROCESS| UndoP["list.remove(r.id) -> grid[cat][prio]--<br/>r.employeeId = 0 -> q.push(r)"]
    Undo -->|ACT_REMOVE| UndoR["list.add(r) -> grid[cat][prio]++"]

    Ingest --> Menu
    Proc --> Menu
    UndoP --> Menu
    UndoR --> Menu
    Sort --> Menu
    Tree --> Menu
    View --> Menu
    Rem --> Menu

    Exit --> Clean["delete queue, active, undo<br/>destroyTree(root) [post-order]"]
    Clean --> Check{"g_allocs == 0?"}
    Check -->|Yes| OK(["Exit: ZERO memory leaks"])
    Check -->|No| Err(["Exit: LEAK DETECTED!"])
```
