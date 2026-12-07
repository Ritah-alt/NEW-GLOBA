# NEW-GLOBA
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GlobeConnect — 6-Place Sync & SAP S/4HANA R2R Workbench</title>
  <style>
    :root {
      --bg: #0f172a;
      --surface: #1e293b;
      --surface-2: #162032;
      --surface-hover: #334155;
      --border: #334155;
      --primary: #38bdf8;
      --primary-dark: #0284c7;
      --accent: #34d399;
      --warn: #fbbf24;
      --text: #f8fafc;
      --text-muted: #94a3b8;
      --danger: #f87171;
      --radius: 12px;
      --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.4);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background: rgba(30, 41, 59, 0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      padding: 0.9rem 1.75rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--primary);
    }

    .logo span { color: var(--text); }

    .sync-badge {
      font-size: 0.75rem;
      background: rgba(52, 211, 153, 0.14);
      color: var(--accent);
      border: 1px solid rgba(52, 211, 153, 0.35);
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      font-weight: 600;
    }

    .nav-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
    }

    .tab-btn {
      background: transparent;
      border: 1px solid transparent;
      color: var(--text-muted);
      padding: 0.48rem 0.85rem;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.86rem;
      transition: all 0.2s;
    }

    .tab-btn:hover {
      color: var(--text);
      background: var(--surface-hover);
    }

    .tab-btn.active {
      background: rgba(56, 189, 248, 0.15);
      color: var(--primary);
      border-color: rgba(56, 189, 248, 0.35);
    }

    main {
      max-width: 1240px;
      width: 100%;
      margin: 0 auto;
      padding: 1.75rem;
      flex: 1;
    }

    .view-section { display: none; }
    .view-section.active { display: block; animation: fadeIn 0.2s ease; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* 6-Place Sync Strip */
    .sync-strip {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1rem 1.25rem;
      margin-bottom: 1.5rem;
      box-shadow: var(--shadow);
    }

    .sync-strip-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
      margin-bottom: 0.85rem;
    }

    .sync-strip-title { font-size: 0.9rem; font-weight: 700; }
    .sync-strip-sub { font-size: 0.8rem; color: var(--text-muted); }

    .places-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 0.65rem;
    }

    .place-node {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.6rem 0.75rem;
      font-size: 0.8rem;
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
    }

    .place-node-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 700;
    }

    .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--accent); display: inline-block; }
    .dot.warn { background: var(--warn); }

    /* Panels & Grids */
    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.4rem;
      box-shadow: var(--shadow);
      margin-bottom: 1.5rem;
    }

    .panel-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
      margin-bottom: 1.1rem;
    }

    .panel-header h2 { font-size: 1.15rem; }

    .two-col {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
      gap: 1.5rem;
    }

    .form-group { margin-bottom: 0.95rem; }
    .form-group label {
      display: block;
      margin-bottom: 0.35rem;
      font-weight: 600;
      font-size: 0.84rem;
      color: var(--text-muted);
    }

    input, select, textarea {
      width: 100%;
      background: var(--bg);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 0.62rem 0.85rem;
      border-radius: 8px;
      font-size: 0.92rem;
      outline: none;
    }

    input:focus, select:focus, textarea:focus { border-color: var(--primary); }

    .btn {
      padding: 0.62rem 1rem;
      border-radius: 8px;
      border: none;
      font-weight: 600;
      font-size: 0.86rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
      transition: 0.2s;
    }

    .btn-primary { background: var(--primary); color: #0f172a; }
    .btn-primary:hover { background: #7dd3fc; }
    .btn-accent { background: var(--accent); color: #0f172a; }
    .btn-accent:hover { background: #6ee7b7; }
    .btn-secondary { background: var(--bg); color: var(--text); border: 1px solid var(--border); }
    .btn-secondary:hover { background: var(--surface-hover); }
    .btn-warn { background: rgba(251, 191, 36, 0.16); color: var(--warn); border: 1px solid rgba(251, 191, 36, 0.4); }

    /* Offline Banner */
    .offline-status-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
      padding: 0.8rem 1rem;
      border-radius: 10px;
      margin-bottom: 1.15rem;
      border: 1px solid rgba(52, 211, 153, 0.45);
      background: rgba(52, 211, 153, 0.08);
    }

    .offline-status-bar.is-offline {
      border-color: rgba(251, 191, 36, 0.55);
      background: rgba(251, 191, 36, 0.08);
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      font-size: 0.82rem;
      font-weight: 700;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      background: rgba(52, 211, 153, 0.18);
      color: var(--accent);
    }

    .status-pill.offline {
      background: rgba(251, 191, 36, 0.2);
      color: var(--warn);
    }

    /* Mode Switch & Tables */
    .mode-switch {
      display: inline-flex;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.2rem;
      gap: 0.2rem;
    }

    .mode-btn {
      background: transparent;
      border: none;
      color: var(--text-muted);
      padding: 0.45rem 0.8rem;
      border-radius: 6px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
    }

    .mode-btn.active { background: var(--primary); color: #0f172a; }

    .table-wrap { overflow-x: auto; margin-top: 0.75rem; }
    table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
    th, td {
      text-align: left;
      padding: 0.72rem 0.85rem;
      border-bottom: 1px solid var(--border);
    }
    th { color: var(--text-muted); font-weight: 700; background: var(--bg); }
    .num { text-align: right; font-variant-numeric: tabular-nums; }
    .tag {
      display: inline-block;
      padding: 0.2rem 0.55rem;
      border-radius: 6px;
      font-size: 0.75rem;
      font-weight: 700;
    }
    .tag-blue { background: rgba(56, 189, 248, 0.16); color: var(--primary); }
    .tag-green { background: rgba(52, 211, 153, 0.16); color: var(--accent); }
    .tag-warn { background: rgba(251, 191, 36, 0.16); color: var(--warn); }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 0.85rem;
      margin-bottom: 1.1rem;
    }

    .kpi-card {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 0.85rem;
    }

    .kpi-label { font-size: 0.76rem; color: var(--text-muted); margin-bottom: 0.3rem; }
    .kpi-val { font-size: 1.25rem; font-weight: 700; color: var(--primary); }
    .kpi-val.green { color: var(--accent); }

    footer {
      text-align: center;
      padding: 1.25rem;
      color: var(--text-muted);
      font-size: 0.8rem;
      border-top: 1px solid var(--border);
    }
  </style>
</head>
<body>

<header>
  <div class="logo">
    🌐 GlobeConnect <span>• SAP S/4HANA R2R &amp; EU Trade</span>
    <span class="sync-badge">Founded by Namubiru Ritah</span>
  </div>
  <nav class="nav-tabs">
    <button class="tab-btn active" onclick="switchTab('onboarding', this)">1. Farmer Onboarding (Offline)</button>
    <button class="tab-btn" onclick="switchTab('r2r', this)">2. Accounting (HGB/IFRS R2R)</button>
    <button class="tab-btn" onclick="switchTab('fba', this)">3. Amazon FBA Germany</button>
    <button class="tab-btn" onclick="switchTab('tari', this)">4. Tari AI &amp; Audit</button>
  </nav>
</header>

<main>
  <!-- 6-Place Sync Bar -->
  <div class="sync-strip">
    <div class="sync-strip-top">
      <div>
        <div class="sync-strip-title">6-Place Real-Time Architecture Sync</div>
        <div class="sync-strip-sub">EUDR (EU) 2023/1115 • CBAM (EU) 2023/956 • CSRD/ESRS • SAP S/4HANA ACDOCA Universal Journal</div>
      </div>
      <span class="sync-badge" id="globalSyncStatus">● All 6 Nodes Synchronized</span>
    </div>
    <div class="places-grid">
      <div class="place-node"><div class="place-node-head">1. Dashboard <span class="dot"></span></div><span id="node1Count">10 Active Shipments</span></div>
      <div class="place-node"><div class="place-node-head">2. Products &amp; GPS <span class="dot"></span></div><span>EUDR Polygons Verified</span></div>
      <div class="place-node"><div class="place-node-head">3. Accounting R2R <span class="dot"></span></div><span id="node3Count">HGB / IFRS Balanced</span></div>
      <div class="place-node"><div class="place-node-head">4. Audit Trail <span class="dot"></span></div><span>Immutable Hash Log</span></div>
      <div class="place-node"><div class="place-node-head">5. Document Vault <span class="dot"></span></div><span>URA TIN + EUR.1 + DDS</span></div>
      <div class="place-node"><div class="place-node-head">6. Tari AI Agent <span class="dot"></span></div><span>ELSTER &amp; URA Rules Active</span></div>
    </div>
  </div>

  <!-- TAB 1: FARMER / SUPPLIER ONBOARDING WITH OFFLINE MODE -->
  <section id="view-onboarding" class="view-section active">
    <div class="panel">
      <div class="panel-header">
        <h2>Form 1 • Farmer / Cooperative EUDR &amp; Local Payout Capture</h2>
        <button class="btn btn-warn" onclick="toggleNetworkSimulation()" id="simNetBtn">Simulate Rural Offline Mode</button>
      </div>

      <div class="offline-status-bar" id="offlineBanner">
        <div>
          <span class="status-pill" id="netPill">● Online — Direct Cloud &amp; SAP Sync</span>
          <span style="margin-left:0.6rem; font-size:0.84rem; color:var(--text-muted);" id="offlineHint">Entries push immediately to EUDR Vault &amp; R2R Staging.</span>
        </div>
        <div style="display:flex; align-items:center; gap:0.75rem;">
          <span style="font-size:0.83rem;">Pending Offline Queue: <strong id="pendingQueueCount">0</strong></span>
          <button class="btn btn-accent" onclick="syncOfflineQueue()">Sync Offline Queue Now</button>
        </div>
      </div>

      <div class="two-col">
        <div>
          <div class="form-group">
            <label>Farmer / Cooperative Name</label>
            <input type="text" id="farmerName" value="Rwenzori Women Shea & Coffee Coop" />
          </div>
          <div class="form-group">
            <label>Origin Country &amp; Local Tax Regime</label>
            <select id="originCountry">
              <option value="UG">Uganda (URA 6% WHT + Mobile Money Payout)</option>
              <option value="GH">Ghana (GRA WHT + COCOBOD / Shea Trace)</option>
              <option value="CM">Cameroon (MINFI Export Levy + GPS Polygon)</option>
            </select>
          </div>
          <div class="form-group">
            <label>Commodity &amp; EUDR Category</label>
            <select id="commodityType">
              <option value="Shea Butter (Unrefined Grade A)">Shea Butter (Unrefined Grade A — Cosmetic/Food)</option>
              <option value="Arabica Coffee (Washed AA)">Arabica Coffee (Washed AA — HS 0901)</option>
              <option value="Gua Sha Rose Quartz Sets">Gua Sha Rose Quartz Sets (HS 7116 — Non-EUDR)</option>
            </select>
          </div>
          <div class="two-col" style="gap:0.85rem;">
            <div class="form-group">
              <label>Farm GPS Polygon Coordinates</label>
              <input type="text" id="gpsCoords" value="0.3476° N, 32.5825° E (Deforestation-Free)" />
            </div>
            <div class="form-group">
              <label>Farmgate Payout (EUR Equivalent)</label>
              <input type="number" id="farmgateEur" value="2400" />
            </div>
          </div>
          <button class="btn btn-primary" onclick="captureFarmerRecord()">Save Farmer Record &amp; Generate R2R Entry</button>
        </div>

        <div>
          <h3 style="font-size:0.98rem; margin-bottom:0.65rem;">Captured Field Records (LocalStorage Persistent)</h3>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Supplier</th>
                  <th>Commodity</th>
                  <th class="num">EUR Value</th>
                  <th>Sync Status</th>
                </tr>
              </thead>
              <tbody id="farmerTableBody"></tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- TAB 2: SAP S/4HANA R2R WORKBENCH -->
  <section id="view-r2r" class="view-section">
    <div class="panel">
      <div class="panel-header">
        <div>
          <h2>SAP S/4HANA Record-to-Report (R2R) Workbench</h2>
          <p style="font-size:0.83rem; color:var(--text-muted); margin-top:0.2rem;">Decision Framework: Local Adaptation (URA/MoMo) vs. Global Standardization (German HGB / IFRS ACDOCA)</p>
        </div>
        <div style="display:flex; flex-wrap:wrap; gap:0.65rem; align-items:center;">
          <div class="mode-switch">
            <button class="mode-btn active" id="btnGlobalMode" onclick="setR2RMode('global')">Global Standard (SAP ACDOCA HGB/IFRS)</button>
            <button class="mode-btn" id="btnLocalMode" onclick="setR2RMode('local')">Local Adaptation (Uganda URA / MoMo)</button>
          </div>
          <button class="btn btn-accent" onclick="downloadSapJson()">⬇ Download SAP JSON Payload</button>
        </div>
      </div>

      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-label">Ledger Standard</div>
          <div class="kpi-val" id="r2rLedgerLabel">HGB / IFRS (0L)</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Total Debits (EUR)</div>
          <div class="kpi-val green" id="r2rTotalDebit">€ 0.00</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Total Credits (EUR)</div>
          <div class="kpi-val green" id="r2rTotalCredit">€ 0.00</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">Scope 3 ESG Carbon Accrual</div>
          <div class="kpi-val" id="r2rCarbonTotal">€ 145.00</div>
        </div>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>SAP G/L Account</th>
              <th>Posting Description</th>
              <th>Governance Pillar</th>
              <th>Tax / ESG Code</th>
              <th class="num">Debit (EUR)</th>
              <th class="num">Credit (EUR)</th>
            </tr>
          </thead>
          <tbody id="r2rTableBody"></tbody>
        </table>
      </div>
    </div>

    <div class="panel">
      <div class="panel-header">
        <h2>Decision Framework Matrix: Standardization vs. Localization vs. ESG</h2>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>R2R Process Step</th>
              <th>Global Standard (SAP S/4HANA Core)</th>
              <th>Local Adaptation (Africa Origin / DE Dest.)</th>
              <th>ESG / Green Ledger Integration</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>1. Supplier Settlement</strong></td>
              <td>SAP Ariba / BP Master (Vendor Account)</td>
              <td>Uganda Mobile Money API + 6% URA WHT</td>
              <td>Mandatory EUDR Geolocation DDS ID</td>
            </tr>
            <tr>
              <td><strong>2. Goods Receipt &amp; Transit</strong></td>
              <td>ACDOCA Inventory in Transit (G/L 140100)</td>
              <td>EUR.1 Preferential Origin &amp; Customs ATLAS</td>
              <td>Scope 3 Sea/Air Freight tCO2e Accrual</td>
            </tr>
            <tr>
              <td><strong>3. Statutory &amp; Tax Close</strong></td>
              <td>Parallel Valuation: IFRS (0L) &amp; HGB (2L)</td>
              <td>German ELSTER UStVA (19% Import VAT)</td>
              <td>CSRD / ESRS E1 Audit-Ready Disclosure</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- TAB 3: AMAZON FBA GERMANY CALCULATOR -->
  <section id="view-fba" class="view-section">
    <div class="panel">
      <div class="panel-header">
        <h2>Amazon FBA EU (Germany) Landed-Cost &amp; Margin Simulator</h2>
        <span class="tag tag-blue">Destination: Amazon DE Fulfillment Center (19% MwSt)</span>
      </div>

      <div class="two-col">
        <div>
          <div class="form-group">
            <label>Select Amazon FBA Product SKU</label>
            <select id="fbaProduct" onchange="presetFbaProduct()">
              <option value="shea">Organic Whipped Shea Butter 250ml (Uganda/Ghana)</option>
              <option value="guasha">Rose Quartz Gua Sha &amp; Roller Gift Set</option>
              <option value="coffee">Single-Origin Rwenzori Arabica Coffee 500g</option>
            </select>
          </div>
          <div class="two-col" style="gap:0.85rem;">
            <div class="form-group">
              <label>Batch Quantity (Units)</label>
              <input type="number" id="fbaUnits" value="500" oninput="calculateFba()" />
            </div>
            <div class="form-group">
              <label>Target Amazon.de Selling Price (€ incl. VAT)</label>
              <input type="number" id="fbaPrice" value="22.90" step="0.10" oninput="calculateFba()" />
            </div>
          </div>
          <div class="two-col" style="gap:0.85rem;">
            <div class="form-group">
              <label>Unit EXW Supplier Cost (€)</label>
              <input type="number" id="fbaCost" value="3.80" step="0.10" oninput="calculateFba()" />
            </div>
            <div class="form-group">
              <label>Air/Sea Freight + Customs Duty per Unit (€)</label>
              <input type="number" id="fbaFreight" value="1.65" step="0.05" oninput="calculateFba()" />
            </div>
          </div>
          <div class="two-col" style="gap:0.85rem;">
            <div class="form-group">
              <label>Amazon DE Referral + FBA Pick/Pack Fee (€)</label>
              <input type="number" id="fbaFees" value="6.45" step="0.05" oninput="calculateFba()" />
            </div>
            <div class="form-group">
              <label>EUDR / CSRD Compliance &amp; Packaging Overhead (€)</label>
              <input type="number" id="fbaEsg" value="0.45" step="0.05" oninput="calculateFba()" />
            </div>
          </div>
          <button class="btn btn-primary" onclick="pushFbaToR2R()">Push FBA Batch to SAP S/4HANA R2R Journal</button>
        </div>

        <div>
          <div class="kpi-grid">
            <div class="kpi-card">
              <div class="kpi-label">Net Selling Price (ex. 19% DE VAT)</div>
              <div class="kpi-val" id="resNetPrice">€ 19.24</div>
            </div>
            <div class="kpi-card">
              <div class="kpi-label">Total Landed + FBA Cost / Unit</div>
              <div class="kpi-val" id="resTotalCost">€ 12.35</div>
            </div>
            <div class="kpi-card">
              <div class="kpi-label">Net Profit per Unit</div>
              <div class="kpi-val green" id="resUnitProfit">€ 6.89</div>
            </div>
            <div class="kpi-card">
              <div class="kpi-label">Net Profit Margin (%)</div>
              <div class="kpi-val green" id="resMargin">35.8%</div>
            </div>
          </div>

          <div class="panel" style="background:var(--bg); margin-bottom:0;">
            <h3 style="font-size:0.95rem; margin-bottom:0.6rem;">Batch Summary (500 Units -> Amazon DE)</h3>
            <p style="font-size:0.86rem; color:var(--text-muted); line-height:1.55;" id="fbaSummaryText">
              Total Batch Revenue (Net): <strong>€9,621.85</strong> • Total Landed Cost: <strong>€6,175.00</strong> • Projected Net Batch Profit: <strong style="color:var(--accent);">€3,446.85</strong>. Ready to post to SAP ACDOCA.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- TAB 4: TARI AI & AUDIT TRAIL -->
  <section id="view-tari" class="view-section">
    <div class="panel">
      <div class="panel-header">
        <h2>Tari AI — Compliance &amp; SAP S/4HANA R2R Advisor</h2>
        <span class="tag tag-green">Cites EUDR, CBAM, CSRD, HGB, IFRS, ELSTER &amp; URA</span>
      </div>
      <div class="form-group">
        <label>Ask Tari AI about SAP R2R Localization, EUDR, or Amazon DE VAT</label>
        <div style="display:flex; gap:0.6rem;">
          <input type="text" id="tariInput" placeholder="e.g., How do we map Uganda Mobile Money payouts to German HGB?" />
          <button class="btn btn-primary" onclick="askTari()">Ask Tari</button>
        </div>
      </div>
      <div id="tariResponse" style="background:var(--bg); border:1px solid var(--border); border-radius:10px; padding:1rem; font-size:0.9rem; line-height:1.6; color:var(--text);">
        <strong>Tari AI Ready:</strong> Ask how GlobeConnect bridges African informal supplier payouts, EUDR geolocation checks, German HGB/IFRS parallel ledgers, and Amazon FBA EU VAT compliance.
      </div>
    </div>
  </section>
</main>

<footer>
  GlobeConnect • Design Science Research (DSR) Artifact by Namubiru Ritah • Balancing Global Standardization, Local Adaptation &amp; ESG Compliance in SAP S/4HANA R2R
</footer>

<script>
  let isSimulatedOffline = false;
  let r2rMode = 'global';

  let farmerRecords = JSON.parse(localStorage.getItem('gc_farmers')) || [
    { name: 'Rwenzori Women Shea Coop', country: 'UG', commodity: 'Shea Butter (Unrefined Grade A)', eur: 2400, synced: true },
    { name: 'Tamale Shea Collectors', country: 'GH', commodity: 'Shea Butter (Unrefined Grade A)', eur: 1850, synced: true }
  ];

  let journalEntries = [
    { glGlobal: '140100', glLocal: 'URA-WHT-06', descGlobal: 'Inventory in Transit — EUDR Verified Batch', descLocal: 'Mobile Money Coop Payout + 6% URA WHT', pillar: 'Global / Local', code: 'EUDR-DDS-2026', debit: 4250.00, credit: 0.00 },
    { glGlobal: '211000', glLocal: 'MOMO-CLR-01', descGlobal: 'GR/IR Clearing Account (ACDOCA)', descLocal: 'Uganda / Ghana Supplier Clearing Payable', pillar: 'Standardization', code: 'HGB §246 / IFRS', debit: 0.00, credit: 4250.00 },
    { glGlobal: '684500', glLocal: 'ESG-SCOPE3', descGlobal: 'Scope 3 Logistics Carbon Offset Expense', descLocal: 'Freight tCO2e Compliance Provision', pillar: 'ESG Green Ledger', code: 'CSRD ESRS E1', debit: 145.00, credit: 0.00 },
    { glGlobal: '309000', glLocal: 'PROV-ESG-01', descGlobal: 'Accrued Sustainability & CBAM/EUDR Reserve', descLocal: 'Audit-Ready ESG Accrual Reserve', pillar: 'ESG Green Ledger', code: 'EU 2023/1115', debit: 0.00, credit: 145.00 }
  ];

  function switchTab(viewId, btn) {
    document.querySelectorAll('.view-section').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById('view-' + viewId).classList.add('active');
    btn.classList.add('active');
  }

  function toggleNetworkSimulation() {
    isSimulatedOffline = !isSimulatedOffline;
    const banner = document.getElementById('offlineBanner');
    const pill = document.getElementById('netPill');
    const hint = document.getElementById('offlineHint');
    const btn = document.getElementById('simNetBtn');

    if (isSimulatedOffline) {
      banner.classList.add('is-offline');
      pill.classList.add('offline');
      pill.textContent = '⚠ Offline Mode — Saving Locally to Device';
      hint.textContent = 'Field entries queued in LocalStorage until internet returns.';
      btn.textContent = 'Restore Online Connection';
    } else {
      banner.classList.remove('is-offline');
      pill.classList.remove('offline');
      pill.textContent = '● Online — Direct Cloud & SAP Sync';
      hint.textContent = 'Entries push immediately to EUDR Vault & R2R Staging.';
      btn.textContent = 'Simulate Rural Offline Mode';
    }
  }

  function renderFarmers() {
    const tbody = document.getElementById('farmerTableBody');
    tbody.innerHTML = '';
    let pending = 0;

    farmerRecords.forEach(r => {
      if (!r.synced) pending++;
      const statusHtml = r.synced
        ? '<span class="tag tag-green">Synced to R2R</span>'
        : '<span class="tag tag-warn">Pending Offline Sync</span>';
      tbody.innerHTML += `
        <tr>
          <td><strong>${r.name}</strong><br><span style="font-size:0.75rem;color:var(--text-muted);">${r.country}</span></td>
          <td>${r.commodity}</td>
          <td class="num">€ ${Number(r.eur).toFixed(2)}</td>
          <td>${statusHtml}</td>
        </tr>
      `;
    });

    document.getElementById('pendingQueueCount').textContent = pending;
    localStorage.setItem('gc_farmers', JSON.stringify(farmerRecords));
  }

  function captureFarmerRecord() {
    const name = document.getElementById('farmerName').value.trim();
    const country = document.getElementById('originCountry').value;
    const commodity = document.getElementById('commodityType').value;
    const eur = parseFloat(document.getElementById('farmgateEur').value) || 0;
    if (!name || eur <= 0) return;

    const synced = !isSimulatedOffline;
    farmerRecords.unshift({ name, country, commodity, eur, synced });

    if (synced) {
      journalEntries.push(
        { glGlobal: '140100', glLocal: country + '-MOMO-IN', descGlobal: `Inventory in Transit — ${name}`, descLocal: `${country} Local Cooperative Settlement (${commodity})`, pillar: 'Local -> Global', code: 'EUDR-OK', debit: eur, credit: 0 },
        { glGlobal: '211000', glLocal: country + '-WHT-CLR', descGlobal: 'GR/IR Clearing Account (ACDOCA)', descLocal: `${country} Tax & Supplier Clearing`, pillar: 'Standardization', code: 'HGB/IFRS', debit: 0, credit: eur }
      );
      renderR2R();
    }
    renderFarmers();
  }

  function syncOfflineQueue() {
    let syncedCount = 0;
    farmerRecords.forEach(r => {
      if (!r.synced) {
        r.synced = true;
        syncedCount++;
        journalEntries.push(
          { glGlobal: '140100', glLocal: r.country + '-SYNC', descGlobal: `Offline Synced Batch — ${r.name}`, descLocal: `${r.country} Field Capture Synced`, pillar: 'Offline Sync', code: 'EUDR-OK', debit: r.eur, credit: 0 },
          { glGlobal: '211000', glLocal: r.country + '-CLR', descGlobal: 'GR/IR Clearing Account (ACDOCA)', descLocal: 'Supplier Clearing Liability', pillar: 'Standardization', code: 'HGB/IFRS', debit: 0, credit: r.eur }
        );
      }
    });
    if (isSimulatedOffline) toggleNetworkSimulation();
    renderFarmers();
    renderR2R();
    alert(syncedCount > 0 ? `Synced ${syncedCount} offline field record(s) into SAP S/4HANA R2R!` : 'All records are already synchronized.');
  }

  function setR2RMode(mode) {
    r2rMode = mode;
    document.getElementById('btnGlobalMode').classList.toggle('active', mode === 'global');
    document.getElementById('btnLocalMode').classList.toggle('active', mode === 'local');
    document.getElementById('r2rLedgerLabel').textContent = mode === 'global' ? 'HGB / IFRS (0L)' : 'Local URA / GRA Tax';
    renderR2R();
  }

  function renderR2R() {
    const tbody = document.getElementById('r2rTableBody');
    tbody.innerHTML = '';
    let totD = 0, totC = 0;

    journalEntries.forEach(j => {
      totD += j.debit;
      totC += j.credit;
      const acct = r2rMode === 'global' ? j.glGlobal : j.glLocal;
      const desc = r2rMode === 'global' ? j.descGlobal : j.descLocal;
      tbody.innerHTML += `
        <tr>
          <td><span class="tag tag-blue">${acct}</span></td>
          <td>${desc}</td>
          <td>${j.pillar}</td>
          <td><span class="tag tag-green">${j.code}</span></td>
          <td class="num">${j.debit > 0 ? '€ ' + j.debit.toFixed(2) : '—'}</td>
          <td class="num">${j.credit > 0 ? '€ ' + j.credit.toFixed(2) : '—'}</td>
        </tr>
      `;
    });

    document.getElementById('r2rTotalDebit').textContent = '€ ' + totD.toFixed(2);
    document.getElementById('r2rTotalCredit').textContent = '€ ' + totC.toFixed(2);
  }

  function downloadSapJson() {
    const payload = {
      MessageHeader: { ID: 'GC-SAP-' + Date.now(), CreationDateTime: new Date().toISOString() },
      JournalEntryBulkCreateRequest: {
        CompanyCode: 'DE01',
        LedgerGroup: r2rMode === 'global' ? '0L_IFRS_HGB' : 'LOC_AFRICA_TAX',
        Currency: 'EUR',
        Items: journalEntries
      }
    };
    const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = 'SAP_S4HANA_ACDOCA_Payload.json';
    a.click();
  }

  function presetFbaProduct() {
    const p = document.getElementById('fbaProduct').value;
    if (p === 'shea') {
      document.getElementById('fbaPrice').value = 22.90;
      document.getElementById('fbaCost').value = 3.80;
      document.getElementById('fbaFreight').value = 1.65;
      document.getElementById('fbaFees').value = 6.45;
      document.getElementById('fbaEsg').value = 0.45;
    } else if (p === 'guasha') {
      document.getElementById('fbaPrice').value = 24.90;
      document.getElementById('fbaCost').value = 4.10;
      document.getElementById('fbaFreight').value = 1.35;
      document.getElementById('fbaFees').value = 6.75;
      document.getElementById('fbaEsg').value = 0.20;
    } else {
      document.getElementById('fbaPrice').value = 18.50;
      document.getElementById('fbaCost').value = 4.50;
      document.getElementById('fbaFreight').value = 1.80;
      document.getElementById('fbaFees').value = 5.40;
      document.getElementById('fbaEsg').value = 0.55;
    }
    calculateFba();
  }

  function calculateFba() {
    const units = parseFloat(document.getElementById('fbaUnits').value) || 0;
    const grossPrice = parseFloat(document.getElementById('fbaPrice').value) || 0;
    const cost = parseFloat(document.getElementById('fbaCost').value) || 0;
    const freight = parseFloat(document.getElementById('fbaFreight').value) || 0;
    const fees = parseFloat(document.getElementById('fbaFees').value) || 0;
    const esg = parseFloat(document.getElementById('fbaEsg').value) || 0;

    const netPrice = grossPrice / 1.19; // Remove 19% German VAT
    const totalUnitCost = cost + freight + fees + esg;
    const unitProfit = netPrice - totalUnitCost;
    const margin = netPrice > 0 ? (unitProfit / netPrice) * 100 : 0;

    document.getElementById('resNetPrice').textContent = '€ ' + netPrice.toFixed(2);
    document.getElementById('resTotalCost').textContent = '€ ' + totalUnitCost.toFixed(2);
    document.getElementById('resUnitProfit').textContent = '€ ' + unitProfit.toFixed(2);
    document.getElementById('resMargin').textContent = margin.toFixed(1) + '%';

    const batchRev = netPrice * units;
    const batchCost = totalUnitCost * units;
    const batchProfit = unitProfit * units;

    document.getElementById('fbaSummaryText').innerHTML = `
      Total Batch Revenue (Net of 19% DE VAT): <strong>€${batchRev.toFixed(2)}</strong> •
      Total Landed + FBA Cost: <strong>€${batchCost.toFixed(2)}</strong> •
      Projected Net Profit: <strong style="color:var(--accent);">€${batchProfit.toFixed(2)}</strong>.
    `;
    return { units, batchCost, esgTotal: esg * units, prodName: document.getElementById('fbaProduct').selectedOptions[0].text };
  }

  function pushFbaToR2R() {
    const data = calculateFba();
    const invVal = +(data.batchCost - data.esgTotal).toFixed(2);
    const esgVal = +data.esgTotal.toFixed(2);

    journalEntries.push(
      { glGlobal: '140200', glLocal: 'FBA-DE-INV', descGlobal: `Amazon FBA DE Stock — ${data.prodName} (${data.units}u)`, descLocal: 'German Warehouse Landed Inventory', pillar: 'Global R2R', code: 'DE-19%-UST', debit: invVal, credit: 0 },
      { glGlobal: '684500', glLocal: 'FBA-ESG-OH', descGlobal: 'EUDR & Sustainable Packaging Allocation', descLocal: 'CSRD Product Footprint Cost', pillar: 'ESG Green Ledger', code: 'CSRD-E1', debit: esgVal, credit: 0 },
      { glGlobal: '211000', glLocal: 'FBA-CLR-DE', descGlobal: 'FBA Landed Cost & Logistics Clearing', descLocal: 'Customs / Freight / Supplier Payable', pillar: 'Standardization', code: 'HGB/IFRS', debit: 0, credit: +(invVal + esgVal).toFixed(2) }
    );
    renderR2R();
    alert('Amazon FBA Germany batch posted to SAP S/4HANA R2R Workbench!');
  }

  function askTari() {
    const q = document.getElementById('tariInput').value.toLowerCase();
    const box = document.getElementById('tariResponse');
    if (q.includes('momo') || q.includes('uganda') || q.includes('ura') || q.includes('hgb')) {
      box.innerHTML = '<strong>Tari AI (Localization Rule):</strong> In Uganda, informal cooperative payouts via Mobile Money trigger a 6% URA Withholding Tax rule in the <em>Local Adaptation Layer</em>. GlobeConnect automatically translates that voucher into standardized SAP S/4HANA <code>ACDOCA</code> G/L Account <code>140100 (Inventory in Transit)</code> for German HGB (§246) and IFRS parallel reporting.';
    } else if (q.includes('fba') || q.includes('vat') || q.includes('germany')) {
      box.innerHTML = '<strong>Tari AI (Amazon FBA Germany):</strong> German Amazon FBA sales include 19% Umsatzsteuer (MwSt). Import VAT paid at German customs (ATLAS) is recoverable as <em>Vorsteuer</em> via ELSTER, while EUDR Due Diligence Statement (DDS) references must be linked to the batch before customs release.';
    } else {
      box.innerHTML = '<strong>Tari AI Analysis:</strong> Your current ledger is balanced under parallel IFRS (0L) and German HGB (2L) rules, with EUDR geolocation hashes and Scope 3 carbon accruals attached for CSRD/ESRS audit readiness.';
    }
  }

  renderFarmers();
  renderR2R();
  calculateFba();
</script>
</body>
</html>
