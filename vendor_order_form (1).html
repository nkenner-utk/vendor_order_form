<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vendor Order Form</title>
<style>
  :root {
    --primary: #1a5276;
    --primary-light: #2980b9;
    --accent: #e74c3c;
    --bg: #f4f6f9;
    --card: #ffffff;
    --border: #dce1e8;
    --text: #2c3e50;
    --text-light: #7f8c8d;
    --row-alt: #f9fbfd;
    --success: #27ae60;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.5;
    padding: 2rem 1rem;
  }

  .form-container {
    max-width: 960px;
    margin: 0 auto;
    background: var(--card);
    border-radius: 10px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.08);
    overflow: hidden;
  }

  .form-header {
    background: linear-gradient(135deg, var(--primary), var(--primary-light));
    color: #fff;
    padding: 2rem 2.5rem;
  }

  .form-header h1 { font-size: 1.6rem; font-weight: 600; margin-bottom: 0.25rem; }
  .form-header p { opacity: 0.85; font-size: 0.95rem; }

  .form-body { padding: 2rem 2.5rem; }

  .section-title {
    font-size: 1.05rem;
    font-weight: 600;
    color: var(--primary);
    border-bottom: 2px solid var(--primary-light);
    padding-bottom: 0.4rem;
    margin-bottom: 1.2rem;
  }

  .field-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem 1.5rem;
    margin-bottom: 2rem;
  }

  .field-group { display: flex; flex-direction: column; }
  .field-group.full { grid-column: 1 / -1; }

  .field-group label {
    font-size: 0.82rem; font-weight: 600; text-transform: uppercase;
    letter-spacing: 0.4px; color: var(--text-light); margin-bottom: 0.3rem;
  }

  .field-group input,
  .field-group textarea,
  .field-group select {
    padding: 0.55rem 0.75rem;
    border: 1.5px solid var(--border);
    border-radius: 6px;
    font-size: 0.95rem;
    font-family: inherit;
    color: var(--text);
    transition: border-color 0.2s;
  }

  .field-group input:focus,
  .field-group textarea:focus,
  .field-group select:focus {
    outline: none;
    border-color: var(--primary-light);
    box-shadow: 0 0 0 3px rgba(41,128,185,0.12);
  }

  .item-count-section {
    display: flex; align-items: flex-end; gap: 1rem;
    margin-bottom: 2rem; flex-wrap: wrap;
  }

  .item-count-section .field-group { flex: 0 0 180px; }

  .item-count-section input[type="number"] {
    text-align: center; font-size: 1.1rem; font-weight: 600;
  }

  .btn {
    display: inline-flex; align-items: center; gap: 0.4rem;
    padding: 0.6rem 1.4rem; border: none; border-radius: 6px;
    font-size: 0.9rem; font-weight: 600; cursor: pointer;
    transition: background 0.2s, transform 0.1s;
  }

  .btn:active { transform: scale(0.97); }
  .btn-primary { background: var(--primary-light); color: #fff; }
  .btn-primary:hover { background: var(--primary); }

  .btn-success {
    background: var(--success); color: #fff;
    font-size: 1rem; padding: 0.75rem 2.5rem;
  }
  .btn-success:hover { background: #219a52; }

  .btn-csv {
    background: #2c3e50; color: #fff;
    font-size: 1rem; padding: 0.75rem 2.5rem;
  }
  .btn-csv:hover { background: #1a252f; }

  .items-section { margin-bottom: 2rem; }

  .items-table-wrap {
    overflow-x: auto;
    border: 1.5px solid var(--border);
    border-radius: 8px;
  }

  .items-table { width: 100%; border-collapse: collapse; min-width: 700px; }

  .items-table thead th {
    background: var(--primary); color: #fff;
    font-size: 0.78rem; text-transform: uppercase;
    letter-spacing: 0.5px; padding: 0.75rem 0.6rem;
    text-align: left; white-space: nowrap;
  }

  .items-table thead th:first-child { width: 42px; text-align: center; }

  .items-table tbody tr { border-bottom: 1px solid var(--border); }
  .items-table tbody tr:nth-child(even) { background: var(--row-alt); }

  .items-table tbody td { padding: 0.5rem 0.5rem; vertical-align: middle; }

  .items-table tbody td:first-child {
    text-align: center; font-weight: 700;
    color: var(--primary-light); font-size: 0.9rem;
  }

  .items-table input, .items-table textarea {
    width: 100%; padding: 0.4rem 0.5rem;
    border: 1.5px solid var(--border); border-radius: 5px;
    font-size: 0.9rem; font-family: inherit; color: var(--text);
  }

  .items-table input:focus, .items-table textarea:focus {
    outline: none; border-color: var(--primary-light);
  }

  .items-table input[type="number"] { text-align: right; }

  .items-table textarea { resize: vertical; min-height: 34px; height: 34px; }

  .col-qty { width: 80px; }
  .col-price { width: 110px; }
  .col-subtotal { width: 110px; }

  .subtotal-display {
    background: var(--row-alt); font-weight: 600;
    text-align: right; padding-right: 0.7rem !important;
    font-size: 0.95rem; color: var(--primary);
  }

  .totals-bar { display: flex; justify-content: flex-end; margin-top: 1rem; margin-bottom: 2rem; }

  .totals-box {
    background: var(--primary); color: #fff;
    padding: 1rem 1.8rem; border-radius: 8px;
    font-size: 1.25rem; font-weight: 700; letter-spacing: 0.3px;
  }
  .totals-box span { opacity: 0.8; font-weight: 400; margin-right: 0.5rem; }

  .notes-section { margin-bottom: 2rem; }

  .notes-section textarea {
    width: 100%; padding: 0.65rem 0.75rem;
    border: 1.5px solid var(--border); border-radius: 6px;
    font-family: inherit; font-size: 0.95rem;
    resize: vertical; min-height: 80px; color: var(--text);
  }

  .submit-bar {
    display: flex; justify-content: flex-end; gap: 1rem;
    padding-top: 1rem; border-top: 1px solid var(--border);
    flex-wrap: wrap;
  }

  .empty-state {
    text-align: center; padding: 3rem 1rem;
    color: var(--text-light); font-size: 1rem;
  }
  .empty-state .icon { font-size: 2.5rem; margin-bottom: 0.5rem; }

  /* Toast notification */
  .toast {
    position: fixed; bottom: 2rem; right: 2rem;
    background: var(--success); color: #fff;
    padding: 1rem 1.6rem; border-radius: 8px;
    font-weight: 600; font-size: 0.95rem;
    box-shadow: 0 4px 16px rgba(0,0,0,0.2);
    opacity: 0; transform: translateY(20px);
    transition: opacity 0.3s, transform 0.3s;
    z-index: 999;
  }
  .toast.show { opacity: 1; transform: translateY(0); }

  @media print {
    body { padding: 0; background: #fff; }
    .form-container { box-shadow: none; }
    .btn, .item-count-section { display: none !important; }
    .items-table input, .items-table textarea,
    .field-group input, .field-group textarea {
      border: none; padding: 0; background: transparent;
    }
  }

  @media (max-width: 640px) {
    .field-grid { grid-template-columns: 1fr; }
    .form-body { padding: 1.2rem 1rem; }
    .form-header { padding: 1.5rem 1rem; }
  }
</style>
</head>
<body>

<div class="form-container">
  <div class="form-header">
    <h1>📋 Purchase Order Form</h1>
    <p>Enter vendor details and the number of line items to generate the order below. Export to CSV when done.</p>
  </div>

  <div class="form-body">
    <!-- Vendor Information -->
    <h2 class="section-title">Vendor Information</h2>
    <div class="field-grid">
      <div class="field-group">
        <label for="vendorName">Vendor / Company Name</label>
        <input type="text" id="vendorName" placeholder="e.g. Acme Supply Co.">
      </div>
      <div class="field-group">
        <label for="vendorContact">Contact Name</label>
        <input type="text" id="vendorContact" placeholder="e.g. Jane Smith">
      </div>
      <div class="field-group">
        <label for="vendorEmail">Email</label>
        <input type="email" id="vendorEmail" placeholder="vendor@example.com">
      </div>
      <div class="field-group">
        <label for="vendorPhone">Phone</label>
        <input type="tel" id="vendorPhone" placeholder="(555) 123-4567">
      </div>
      <div class="field-group full">
        <label for="vendorAddress">Address</label>
        <input type="text" id="vendorAddress" placeholder="Street, City, State, ZIP">
      </div>
    </div>

    <!-- Order Details -->
    <h2 class="section-title">Order Details</h2>
    <div class="field-grid">
      <div class="field-group">
        <label for="poNumber">PO Number</label>
        <input type="text" id="poNumber" placeholder="PO-2026-001">
      </div>
      <div class="field-group">
        <label for="orderDate">Order Date</label>
        <input type="date" id="orderDate">
      </div>
      <div class="field-group">
        <label for="deliveryDate">Requested Delivery Date</label>
        <input type="date" id="deliveryDate">
      </div>
      <div class="field-group">
        <label for="paymentTerms">Payment Terms</label>
        <select id="paymentTerms">
          <option value="">— Select —</option>
          <option value="Net 15">Net 15</option>
          <option value="Net 30">Net 30</option>
          <option value="Net 45">Net 45</option>
          <option value="Net 60">Net 60</option>
          <option value="Due on Receipt">Due on Receipt</option>
          <option value="COD">COD</option>
        </select>
      </div>
    </div>

    <!-- Number-of-Items Selector -->
    <h2 class="section-title">Line Items</h2>
    <div class="item-count-section">
      <div class="field-group">
        <label for="itemCount">Number of Items</label>
        <input type="number" id="itemCount" min="1" max="100" value="1">
      </div>
      <button class="btn btn-primary" onclick="generateRows()">⚙ Generate Rows</button>
    </div>

    <!-- Dynamic Items Table -->
    <div class="items-section" id="itemsSection">
      <div class="empty-state">
        <div class="icon">📦</div>
        <p>Set the number of items above and click <strong>Generate Rows</strong> to begin.</p>
      </div>
    </div>

    <!-- Notes -->
    <h2 class="section-title">Additional Notes</h2>
    <div class="notes-section">
      <textarea id="orderNotes" placeholder="Special instructions, shipping requirements, etc."></textarea>
    </div>

    <!-- Action Buttons -->
    <div class="submit-bar">
      <button class="btn btn-primary" onclick="window.print()">🖨 Print</button>
      <button class="btn btn-csv" onclick="exportCSV()">📥 Export CSV</button>
      <button class="btn btn-success" onclick="exportCSV()">✅ Submit &amp; Download</button>
    </div>
  </div>
</div>

<!-- Toast -->
<div class="toast" id="toast"></div>

<script>
  // Default today's date
  document.getElementById('orderDate').valueAsDate = new Date();

  function generateRows() {
    const n = Math.max(1, Math.min(100, parseInt(document.getElementById('itemCount').value) || 1));
    const section = document.getElementById('itemsSection');

    let html = `
      <div class="items-table-wrap">
        <table class="items-table" id="itemsTable">
          <thead>
            <tr>
              <th>#</th>
              <th>Item Description</th>
              <th>Specs / Notes</th>
              <th class="col-qty">Qty</th>
              <th class="col-price">Unit Price</th>
              <th class="col-subtotal">Subtotal</th>
            </tr>
          </thead>
          <tbody>`;

    for (let i = 1; i <= n; i++) {
      html += `
            <tr>
              <td>${i}</td>
              <td><input type="text" id="desc_${i}" placeholder="Item name"></td>
              <td><textarea id="spec_${i}" placeholder="Details..."></textarea></td>
              <td><input type="number" id="qty_${i}" class="col-qty" min="0" value="0" oninput="calcRow(${i})"></td>
              <td><input type="number" id="price_${i}" class="col-price" min="0" step="0.01" value="0.00" oninput="calcRow(${i})"></td>
              <td class="subtotal-display" id="sub_${i}">$0.00</td>
            </tr>`;
    }

    html += `</tbody></table></div>
      <div class="totals-bar">
        <div class="totals-box"><span>Grand Total:</span> <span id="grandTotal">$0.00</span></div>
      </div>`;

    section.innerHTML = html;
  }

  function calcRow(i) {
    const qty = parseFloat(document.getElementById(`qty_${i}`).value) || 0;
    const price = parseFloat(document.getElementById(`price_${i}`).value) || 0;
    const sub = qty * price;
    document.getElementById(`sub_${i}`).textContent = '$' + sub.toFixed(2);
    calcTotal();
  }

  function calcTotal() {
    const cells = document.querySelectorAll('[id^="sub_"]');
    let total = 0;
    cells.forEach(c => { total += parseFloat(c.textContent.replace('$', '')) || 0; });
    const gt = document.getElementById('grandTotal');
    if (gt) gt.textContent = '$' + total.toFixed(2);
  }

  /* ---- CSV Export ---- */
  function escapeCSV(value) {
    const str = String(value == null ? '' : value);
    if (str.includes(',') || str.includes('"') || str.includes('\n') || str.includes('\r')) {
      return '"' + str.replace(/"/g, '""') + '"';
    }
    return str;
  }

  function exportCSV() {
    const n = parseInt(document.getElementById('itemCount').value) || 0;
    const table = document.getElementById('itemsTable');

    if (!table || n < 1) {
      showToast('⚠ Please generate item rows first.', '#e74c3c');
      return;
    }

    // Gather vendor & order header info
    const vendor = {
      name:     document.getElementById('vendorName').value,
      contact:  document.getElementById('vendorContact').value,
      email:    document.getElementById('vendorEmail').value,
      phone:    document.getElementById('vendorPhone').value,
      address:  document.getElementById('vendorAddress').value
    };

    const order = {
      po:       document.getElementById('poNumber').value,
      date:     document.getElementById('orderDate').value,
      delivery: document.getElementById('deliveryDate').value,
      terms:    document.getElementById('paymentTerms').value,
      notes:    document.getElementById('orderNotes').value
    };

    // Build CSV rows
    const rows = [];

    // Header metadata section
    rows.push(['PURCHASE ORDER EXPORT'].map(escapeCSV).join(','));
    rows.push([]);
    rows.push(['Vendor Name', 'Contact', 'Email', 'Phone', 'Address'].map(escapeCSV).join(','));
    rows.push([vendor.name, vendor.contact, vendor.email, vendor.phone, vendor.address].map(escapeCSV).join(','));
    rows.push([]);
    rows.push(['PO Number', 'Order Date', 'Delivery Date', 'Payment Terms'].map(escapeCSV).join(','));
    rows.push([order.po, order.date, order.delivery, order.terms].map(escapeCSV).join(','));
    rows.push([]);

    // Line items header
    rows.push(['Line #', 'Item Description', 'Specs / Notes', 'Qty', 'Unit Price', 'Subtotal'].map(escapeCSV).join(','));

    let grandTotal = 0;

    for (let i = 1; i <= n; i++) {
      const desc  = document.getElementById(`desc_${i}`).value;
      const spec  = document.getElementById(`spec_${i}`).value;
      const qty   = parseFloat(document.getElementById(`qty_${i}`).value) || 0;
      const price = parseFloat(document.getElementById(`price_${i}`).value) || 0;
      const sub   = qty * price;
      grandTotal += sub;

      rows.push([i, desc, spec, qty, price.toFixed(2), sub.toFixed(2)].map(escapeCSV).join(','));
    }

    rows.push([]);
    rows.push(['', '', '', '', 'GRAND TOTAL', grandTotal.toFixed(2)].map(escapeCSV).join(','));

    // Notes
    if (order.notes.trim()) {
      rows.push([]);
      rows.push(['Notes:'].map(escapeCSV).join(','));
      rows.push([order.notes].map(escapeCSV).join(','));
    }

    // Build blob & trigger download
    const csvContent = rows.join('\r\n');
    const blob = new Blob(['\uFEFF' + csvContent], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);

    const a = document.createElement('a');
    const filename = (order.po || 'purchase_order').replace(/[^a-zA-Z0-9_-]/g, '_') + '.csv';
    a.href = url;
    a.download = filename;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);

    showToast('✅ CSV downloaded as ' + filename);
  }

  function showToast(msg, bg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.style.background = bg || 'var(--success)';
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 3000);
  }
</script>

</body>
</html>