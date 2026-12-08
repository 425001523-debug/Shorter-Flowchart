<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HAY Cafe POS — Instant Flowchart</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 20px;
      font-family: system-ui, -apple-system, sans-serif;
      background: #0b1120;
      color: #f1f5f9;
    }
    h1 { margin: 0 0 4px; font-size: 1.3rem; }
    p { margin: 0 0 18px; color: #94a3b8; font-size: 0.9rem; }
    .board {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
    }
    .lane {
      flex: 1 1 240px;
      background: #111827;
      border: 1px solid #1f2937;
      border-radius: 10px;
      padding: 12px;
    }
    .lane h2 {
      margin: 0 0 10px;
      font-size: 0.95rem;
      color: #38bdf8;
    }
    .box {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 7px;
      padding: 8px 10px;
      font-size: 0.84rem;
      line-height: 1.35;
    }
    .dec {
      background: #2a1f0d;
      border-color: #d97706;
    }
    .arr {
      text-align: center;
      color: #64748b;
      font-size: 0.9rem;
      line-height: 1.2;
      margin: 3px 0;
    }
  </style>
</head>
<body>
  <h1>HAY Cafe POS &amp; Ordering System</h1>
  <p>Instant flowchart across main menu, priority/discount, undo/fulfillment, and sort/search.</p>

  <div class="board">
    <div class="lane">
      <h2>Main Loop</h2>
      <div class="box">new Queue, ActiveList, UndoStack; buildTree(); grid[3][3] = 0</div>
      <div class="arr">↓</div>
      <div class="box dec">Choice 1–8 (or EOF → 6)</div>
      <div class="arr">↓</div>
      <div class="box">1: Ingest | 2: Process | 3: Undo | 4: Sort &amp; Search | 5: Tree | 7: View | 8: Remove</div>
      <div class="arr">↓ (6 or EOF)</div>
      <div class="box">Dashboard + exportSQL() → delete structs &amp; tree → g_allocs == 0?</div>
    </div>

    <div class="lane">
      <h2>Priority &amp; Discount</h2>
      <div class="box">Unique ID check (Queue &amp; ActiveList)</div>
      <div class="arr">↓</div>
      <div class="box dec">Customer Type (0–3)</div>
      <div class="arr">↓</div>
      <div class="box">2 PWD: prio 2, 20% off<br>1 Senior: prio 1, 20% off<br>1 Pregnant: prio 1, 0% off<br>0 Regular: prio 0, 0% off</div>
      <div class="arr">↓</div>
      <div class="box">computeTotals() → seq = ++g_seq → push PriorityQueue</div>
    </div>

    <div class="lane">
      <h2>Fulfillment &amp; Undo</h2>
      <div class="box">2 Process: pop Queue → ActiveList, grid++, push ACT_PROCESS</div>
      <div class="arr">↓</div>
      <div class="box">8 Remove: remove ActiveList → grid--, push ACT_REMOVE</div>
      <div class="arr">↓</div>
      <div class="box dec">3 Undo: pop UndoStack</div>
      <div class="arr">↓</div>
      <div class="box">ACT_PROCESS: free ActiveList node, grid--, re-push Queue<br>ACT_REMOVE: restore ActiveList, grid++</div>
    </div>

    <div class="lane">
      <h2>Sort, Search &amp; Tree</h2>
      <div class="box dec">ActiveList non-empty?</div>
      <div class="arr">↓</div>
      <div class="box">new LNode*[n] arr &amp; tmp → mergeSort() by id (g_cmp, g_moves)</div>
      <div class="arr">↓</div>
      <div class="box">Binary search target ID → delete[] arr &amp; tmp</div>
      <div class="arr">↓</div>
      <div class="box">Tree traversals: Pre-order, In-order, Post-order (safe delete)</div>
    </div>
  </div>
</body>
</html>
