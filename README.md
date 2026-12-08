<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HAY Cafe POS — Summary Flowchart</title>
  <style>
    body {
      margin: 0;
      padding: 24px;
      font-family: system-ui, -apple-system, sans-serif;
      background: #0f172a;
      color: #e2e8f0;
    }
    h1 {
      margin: 0 0 16px;
      font-size: 1.25rem;
      color: #f8fafc;
    }
    .flow {
      display: flex;
      flex-direction: column;
      align-items: center;
      max-width: 680px;
      margin: 0 auto;
    }
    .box {
      width: 100%;
      background: #1e293b;
      border: 1px solid #475569;
      border-radius: 8px;
      padding: 12px 16px;
      font-size: 0.9rem;
      line-height: 1.45;
    }
    .box strong {
      color: #38bdf8;
    }
    .arrow {
      font-size: 1.1rem;
      color: #94a3b8;
      margin: 6px 0;
    }
  </style>
</head>
<body>
  <h1>HAY Cafe POS &amp; Ordering System — Summary Flowchart</h1>
  <div class="flow">
    <div class="box">
      <strong>1. Start &amp; Menu Loop:</strong> Initialize structures and 3x3 grid, then loop over options 1–8 (or exit on end-of-input).
    </div>
    <div class="arrow">↓</div>
    <div class="box">
      <strong>2. Priority &amp; Discount (Ingest):</strong> Check unique order ID, assign priority (PWD = 2, Senior / Pregnant = 1, Regular = 0) with arrival sequence (seq) FIFO tie-breaking, apply 20% discount only to PWD and Senior Citizen, and enqueue.
    </div>
    <div class="arrow">↓</div>
    <div class="box">
      <strong>3. Fulfillment, Removal &amp; Undo:</strong> Move orders between priority queue and active list, update 3x3 grid, and reverse PROCESS or REMOVE actions via undo stack.
    </div>
    <div class="arrow">↓</div>
    <div class="box">
      <strong>4. Sort, Search &amp; Tree:</strong> Run merge sort and optional binary search on active order IDs using temporary arrays, and traverse cafe hierarchy tree.
    </div>
    <div class="arrow">↓</div>
    <div class="box">
      <strong>5. Dashboard, SQL Export &amp; Cleanup:</strong> Print totals/matrix, write active orders to SQL, free all dynamically allocated nodes and trees, and verify live allocations equal zero.
    </div>
  </div>
</body>
</html>
