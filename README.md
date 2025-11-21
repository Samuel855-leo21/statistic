<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Financial Budget Table</title>
<style>
  :root{
    --border:#6b6b6b;
    --accent:#c0392b;
    --muted:#f7f7f7;
    --heading-font: "Times New Roman", Georgia, serif;
    --body-font: Arial, Helvetica, sans-serif;
  }

  body{
    font-family: var(--body-font);
    background: #fff;
    padding: 28px;
    color: #222;
    -webkit-font-smoothing:antialiased;
  }

  .container{
    max-width: 960px;
    margin: 12px auto;
    padding: 18px;
  }

  h1.title{
    font-family: var(--heading-font);
    text-align: center;
    font-size: 36px;
    letter-spacing: 1px;
    margin: 8px 0 22px 0;
    position: relative;
    display: inline-block;
    padding-bottom: 10px;
  }

  /* red underline like the picture */
  h1.title::after{
    content:"";
    position: absolute;
    left: 6%;
    right: 6%;
    bottom: -2px;
    height: 6px;
    background: rgba(192,57,43,0.14);
    border-bottom: 3px solid var(--accent);
    border-radius: 2px;
    transform: translateY(10px);
    z-index: -1;
  }

  table.budget{
    width: 100%;
    border-collapse: collapse;
    table-layout: fixed;
    font-size: 14px;
  }

  table.budget th,
  table.budget td{
    border: 1.6px solid var(--border);
    padding: 10px 12px;
    vertical-align: middle;
  }

  table.budget th{
    background: #f2f2f2;
    font-weight: 600;
    text-align: left;
  }

  /* Narrow columns for numeric data (currency) */
  .col-items { width: 26%; }
  .col-est   { width: 13%; text-align: right; }
  .col-actual{ width: 13%; text-align: right; }
  .col-diff  { width: 11%; text-align: center; }
  .col-notes { width: 24%; }

  /* Category vertical label styling */
  .category{
    writing-mode: vertical-rl;
    transform: rotate(180deg);
    text-align: center;
    font-weight: 700;
    background: var(--muted);
    padding: 6px;
  }

  /* Right align numeric content and format monospace look */
  td.number{
    text-align: right;
    font-family: "Courier New", monospace;
  }

  td.diff{
    text-align: center;
    font-weight: 600;
  }

  /* Totals row look */
  .tot-row td{
    font-weight: 700;
    background: #fafafa;
  }

  /* Net balance row emphasized */
  .net-row td{
    font-weight: 700;
    background: #fff;
  }

  /* small responsive tweak */
  @media (max-width:720px){
    .col-notes{ display:none; }
    h1.title::after{ left: 8%; right: 8%; }
    .category{ writing-mode: horizontal-tb; transform:none; padding:8px; }
  }
</style>
</head>
<body>
  <div class="container">
    <h1 class="title">FINANCIAL BUDGET TABLE</h1>

    <table class="budget" aria-label="Financial budget table">
      <thead>
        <tr>
          <th>Category</th>
          <th class="col-items">Items</th>
          <th class="col-est">Estimated Cost ($)</th>
          <th class="col-actual">Actual Cost ($)</th>
          <th class="col-diff">Difference ($)</th>
          <th class="col-notes">Notes</th>
        </tr>
      </thead>

      <tbody>
        <!-- Income block: rowspan covers Salary, Freelence Work, Investment, Total Income -->
        <tr>
          <td rowspan="4" class="category" aria-label="Income">Income</td>
          <td>Salary</td>
          <td class="number">2,500</td>
          <td class="number">2,500</td>
          <td class="diff">0</td>
          <td>Monthly Paycheck</td>
        </tr>

        <tr>
          <td>Freelence Work</td>
          <td class="number">800</td>
          <td class="number">750</td>
          <td class="diff">−50</td>
          <td>Design Project</td>
        </tr>

        <tr>
          <td>Investment</td>
          <td class="number">200</td>
          <td class="number">220</td>
          <td class="diff">+20</td>
          <td>Dividend earning</td>
        </tr>

        <tr class="tot-row">
          <td>Total Income</td>
          <td class="number">3,500</td>
          <td class="number">3,470</td>
          <td class="diff">−30</td>
          <td></td>
        </tr>

        <!-- Expenses block: rowspan covers 6 expense items + total expenses -->
        <tr>
          <td rowspan="7" class="category" aria-label="Expenses">Expenses</td>
          <td>Rent</td>
          <td class="number">900</td>
          <td class="number">900</td>
          <td class="diff">0</td>
          <td>Apartment Rent</td>
        </tr>

        <tr>
          <td>Utilities</td>
          <td class="number">150</td>
          <td class="number">175</td>
          <td class="diff">−25</td>
          <td>Electricity and Water</td>
        </tr>

        <tr>
          <td>Groceries</td>
          <td class="number">300</td>
          <td class="number">320</td>
          <td class="diff">−20</td>
          <td>Weekly Food Supplies</td>
        </tr>

        <tr>
          <td>Transportation</td>
          <td class="number">100</td>
          <td class="number">85</td>
          <td class="diff">+15</td>
          <td>Fuel and bus Fare</td>
        </tr>

        <tr>
          <td>Entertainment</td>
          <td class="number">120</td>
          <td class="number">100</td>
          <td class="diff">+20</td>
          <td>Movie and Outings</td>
        </tr>

        <tr>
          <td>Saving</td>
          <td class="number">500</td>
          <td class="number">500</td>
          <td class="diff">0</td>
          <td>Monthly Savings Goal</td>
        </tr>

        <tr class="tot-row">
          <td>Total Expenses</td>
          <td class="number">2,070</td>
          <td class="number">2,080</td>
          <td class="diff">−10</td>
          <td></td>
        </tr>

        <!-- Net balance row (no category cell) -->
        <tr class="net-row">
          <td></td>
          <td>Net Balance</td>
          <td class="number">1,430</td>
          <td class="number">1,390</td>
          <td class="diff">−40</td>
          <td>Surplus or deficit</td>
        </tr>

      </tbody>
    </table>
  </div>
</body>
</html>
