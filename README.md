<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>GlobeConnect - From African Farm to German Home</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:#FFF8F0;color:#222}
header{background:#0B3D2E;color:#fff;padding:18px;text-align:center}
header h1{margin:0;font-size:26px}header p{margin:6px 0 0;opacity:.9}
.tabs{display:flex;gap:8px;overflow:auto;padding:12px;background:#fff;position:sticky;top:0}
.tabs button{border:0;padding:10px 14px;border-radius:20px;background:#E8F0EB;cursor:pointer;white-space:nowrap;font-weight:700}
.tabs button.active{background:#0B3D2E;color:#fff}
.wrap{max-width:980px;margin:auto;padding:14px}
.card{background:#fff;border-radius:16px;padding:16px;box-shadow:0 4px 18px rgba(0,0,0,.07);margin-bottom:14px}
h2{margin:0 0 8px;color:#0B3D2E}h3{margin:14px 0 6px;color:#0B3D2E}
label{display:block;margin:10px 0 4px;font-weight:700;font-size:13px}
input,select,textarea{width:100%;padding:11px;border:1px solid #ddd;border-radius:10px;font-size:15px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
@media(max-width:600px){.row{grid-template-columns:1fr}}
.btn{background:#E67E22;color:#fff;border:0;padding:12px 16px;border-radius:10px;font-weight:800;cursor:pointer;width:100%;margin-top:12px}
.btn2{background:#0B3D2E}.btn3{background:#111}
table{width:100%;border-collapse:collapse;font-size:14px}th,td{border:1px solid #eee;padding:8px;text-align:left}
th{background:#0B3D2E;color:#fff}.pill{display:inline-block;background:#FFF0DE;color:#8A4A00;padding:5px 10px;border-radius:20px;font-size:12px;font-weight:800}
.toggle{display:flex;background:#eee;border-radius:20px;padding:4px;gap:4px}
.toggle button{flex:1;border:0;padding:10px;border-radius:16px;font-weight:800;cursor:pointer;background:transparent}
.toggle button.on{background:#0B3D2E;color:#fff}
.kpi{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px}
.kpi div{background:#F6F9F7;border-radius:12px;padding:12px;text-align:center}
.kpi b{font-size:20px;color:#0B3D2E;display:block}
.small{font-size:13px;color:#666}
</style>
</head>
<body>
<header><h1>🌍 GlobeConnect</h1><p>From African Farm to German Home • Partner Dashboard</p><p class="pill">Buyer View • Farmer • Accounting • FBA</p></header>

<div class="tabs" id="tabs">
<button class="active" onclick="show('buyer',this)">Buyer View</button>
<button onclick="show('starter',this)">Starter</button>
<button onclick="show('farmer',this)">Farmer Form</button>
<button onclick="show('calc',this)">Calculator & Shipments</button>
<button onclick="show('acct',this)">Accounting (Automated) HGB/IFRS</button>
</div>

<div class="wrap">

<!-- BUYER -->
<div id="buyer" class="card">
<h2>Buyer View - Shop Authentic</h2>
<p>Shea Butter, Coffee, Gua Sha Sets - Direct from Uganda & Ghana farmers to Germany.</p>
<div class="row">
<div class="card"><h3>🧴 Shea Butter 250g</h3><p>Raw, unrefined from Ghana. <b>€14.90</b></p><button class="btn" onclick="addToCalc('Shea Butter',14.9)">Add to Calculator</button></div>
<div class="card"><h3>☕ Coffee 500g</h3><p>Uganda Arabica. <b>€12.50</b></p><button class="btn" onclick="addToCalc('Coffee',12.5)">Add to Calculator</button></div>
</div>
<div class="card"><h3>💎 Gua Sha Set</h3><p>Rose Quartz + Shea Oil. <b>€24.90</b></p><button class="btn" onclick="addToCalc('Gua Sha Set',24.9)">Add to Calculator</button></div>
</div>

<!-- STARTER -->
<div id="starter" class="card" style="display:none">
<h2>Starter - Your First Order</h2>
<p>Start small, test market, grow.</p>
<label>Your Name</label><input id="sName" placeholder="Ritah Namubiru">
<label>What do you want to sell in Germany?</label><select id="sProd"><option>Shea Butter</option><option>Coffee</option><option>Gua Sha Set</option></select>
<button class="btn" onclick="alert('Saved! Go to Calculator to see your profit.')">Save Starter Plan</button>
</div>

<!-- FARMER -->
<div id="farmer" class="card" style="display:none">
<h2>Farmer Form - Uganda / Ghana</h2>
<label>Farmer Name</label><input id="fName" placeholder="e.g. Amina - Tamale">
<label>Country</label><select id="fCountry"><option>Uganda</option><option>Ghana</option></select>
<label>Product & Quantity (kg)</label><input id="fQty" type="number" placeholder="e.g. 100">
<label>Price per kg (UGX/GHS)</label><input id="fPrice" type="number" placeholder="e.g. 15000">
<button class="btn" onclick="saveFarmer()">Save Farmer & Send to Accounting</button>
<p class="small" id="fMsg"></p>
</div>

<!-- CALCULATOR + FBA -->
<div id="calc" class="card" style="display:none">
<h2>Calculator & Shipments</h2>
<div class="toggle"><button id="tNormal" class="on" onclick="setMode('normal')">Normal D2C Mode</button><button id="tFba" onclick="setMode('fba')">Amazon FBA EU (Germany) Mode</button></div>

<label>Product</label><select id="cProd" onchange="syncProd()"><option>Shea Butter</option><option>Gua Sha Set</option><option>Coffee</option></select>
<div class="row">
<div><label>Supplier Cost (UGX / GHS / CNY)</label><input id="cSupplier" type="number" value="5000"></div>
<div><label>Selling Price in Germany (€)</label><input id="cSell" type="number" value="14.9"></div>
</div>
<div class="row">
<div><label>Freight & Customs Duty (€)</label><input id="cFreight" type="number" value="2.5"></div>
<div><label>EU Import VAT % (Germany = 19%)</label><input id="cVat" type="number" value="19"></div>
</div>
<div id="fbaFields" style="display:none">
<div class="row">
<div><label>EUDR Compliance Cost (€)</label><input id="cEudr" type="number" value="0.8"></div>
<div><label>Amazon FBA Fees (€) - Referral + FBA + Storage</label><input id="cFbaFee" type="number" value="4.2"></div>
</div>
<p class="small">FBA Mode: Calculates Net Profit after Amazon fees + EUDR + VAT. For Shea, Gua Sha, Coffee.</p>
</div>
<label>Quantity</label><input id="cQty" type="number" value="100">
<button class="btn" onclick="calcProfit()">Calculate Net Profit Margin</button>
<div class="kpi" style="margin-top:12px">
<div><span>Total Cost / unit</span><b id="kCost">€0</b></div>
<div><span>Net Profit / unit</span><b id="kProfit">€0</b></div>
<div><span>Net Profit Margin</span><b id="kMargin">0%</b></div>
</div>
<button class="btn btn2" onclick="pushToR2R()">Push Shipment into R2R Journal Staging →</button>
<p class="small" id="calcMsg"></p>

<h3>Shipments</h3>
<table><thead><tr><th>Product</th><th>Qty</th><th>Mode</th><th>Margin</th><th>Status</th></tr></thead><tbody id="shipBody"><tr><td>Shea Butter</td><td>100</td><td>Normal</td><td>32%</td><td>Ready</td></tr></tbody></table>
</div>

<!-- ACCOUNTING R2R -->
<div id="acct" class="card" style="display:none">
<h2>Accounting (Automated) HGB/IFRS - SAP S/4HANA R2R Workbench</h2>
<p class="small">Decision Rule: Choose Local Adaptation or Global Standardization. System auto-creates balanced journal.</p>

<div class="toggle"><button id="rLocal" class="on" onclick="setRule('local')">Local Adaptation<br><small>Uganda URA / Ghana Mobile Money & Withholding Tax</small></button><button id="rGlobal" onclick="setRule('global')">Global Standardization<br><small>German HGB / IFRS • Universal Journal ACDOCA</small></button></div>
<p id="ruleDesc" class="small" style="margin-top:8px"><b>Local Mode:</b> Withholding Tax 6% (Uganda) / 5% Ghana, Mobile Money fees booked, URA e-invoicing. HGB mapping applied on consolidation.</p>

<div class="row">
<div><label>Transaction Type</label><select id="jType" onchange="autoJournal()"><option value="inventory">Inventory Purchase - Farmer</option><option value="grir">GR/IR Clearing - Goods Received</option><option value="sales">Sales - Amazon FBA / D2C</option><option value="esg">ESG Scope 3 Carbon Accrual</option></select></div>
<div><label>Amount (€)</label><input id="jAmt" type="number" value="1250" oninput="autoJournal()"></div>
</div>

<h3>Balanced Debit / Credit Journal Entry</h3>
<table><thead><tr><th>Account</th><th>Description</th><th>Debit (€)</th><th>Credit (€)</th></tr></thead><tbody id="jBody"></tbody></table>
<p><b>Total Debit: <span id="tDebit">0</span> € | Total Credit: <span id="tCredit">0</span> € | <span id="balStatus" style="color:green">✅ BALANCED</span></b></p>

<button class="btn btn2" onclick="addStaged()">Add to Staging Table</button>
<button class="btn btn3" onclick="downloadSAP()">⬇ Download SAP S/4HANA JournalEntryBulkCreateRequest JSON</button>

<h3>R2R Journal Staging Table</h3>
<table><thead><tr><th>Date</th><th>Type</th><th>Rule</th><th>Amount</th><th>Status</th></tr></thead><tbody id="stageBody"></tbody></table>
<p class="small">Export format matches SAP S/4HANA Cloud: JournalEntryBulkCreateRequest - ready for ACDOCA posting.</p>
</div>

</div>

<script>
let mode='normal', rule='local', staged=[];
function show(id,btn){document.querySelectorAll('.wrap > div').forEach(d=>d.style.display='none');document.getElementById(id).style.display='block';document.querySelectorAll('#tabs button').forEach(b=>b.classList.remove('active'));btn.classList.add('active')}
function setMode(m){mode=m;document.getElementById('tNormal').className=m=='normal'?'on':'';document.getElementById('tFba').className=m=='fba'?'on':'';document.getElementById('fbaFields').style.display=m=='fba'?'block':'none'}
function setRule(r){rule=r;document.getElementById('rLocal').className=r=='local'?'on':'';document.getElementById('rGlobal').className=r=='global'?'on':'';document.getElementById('ruleDesc').innerHTML=r=='local'?'<b>Local Mode:</b> Withholding Tax 6% (Uganda) / 5% Ghana, Mobile Money fees booked, URA e-invoicing.':'<b>Global Mode:</b> German HGB / IFRS - Universal Journal ACDOCA, No Withholding, VAT 19% reverse, ESG disclosure.';autoJournal()}
function addToCalc(name,price){show('calc',document.querySelectorAll('#tabs button')[3]);document.getElementById('cProd').value=name;document.getElementById('cSell').value=price;calcProfit()}
function syncProd(){let p=document.getElementById('cProd').value;document.getElementById('cSell').value=p=='Coffee'?12.5:p=='Gua Sha Set'?24.9:14.9}
function saveFarmer(){let n=document.getElementById('fName').value||'Farmer';document.getElementById('fMsg').innerText='✅ Saved '+n+' - Ready for payment via Mobile Money. Sent to Accounting Staging.';document.getElementById('jAmt').value=document.getElementById('fPrice').value||500;autoJournal()}
function calcProfit(){
let sell=parseFloat(document.getElementById('cSell').value)||0, sup=parseFloat(document.getElementById('cSupplier').value)||0;
let supEur=sup>100?sup/4200:sup/15; // rough UGX/GHS to EUR
let freight=parseFloat(document.getElementById('cFreight').value)||0, vat=parseFloat(document.getElementById('cVat').value)||0;
let eudr=mode=='fba'?parseFloat(document.getElementById('cEudr').value)||0:0;
let fba=mode=='fba'?parseFloat(document.getElementById('cFbaFee').value)||0:0;
let vatAmt=sell*vat/100;
let totalCost=supEur+freight+eudr+fba;
let profit=sell-totalCost-vatAmt*0.2; // simplified net after VAT reclaim
let margin=sell>0?(profit/sell*100):0;
document.getElementById('kCost').innerText='€'+totalCost.toFixed(2);
document.getElementById('kProfit').innerText='€'+profit.toFixed(2);
document.getElementById('kMargin').innerText=margin.toFixed(1)+'%';
document.getElementById('calcMsg').innerText=mode=='fba'?'Amazon FBA EU Mode: After FBA €'+fba+' + EUDR €'+eudr+' + VAT 19%, your margin is '+margin.toFixed(1)+'%':'Normal Mode margin: '+margin.toFixed(1)+'%';
return {profit,margin,totalCost,sell};
}
function autoJournal(){
let amt=parseFloat(document.getElementById('jAmt').value)||0, type=document.getElementById('jType').value;
let rows=[];
let wht=rule=='local'?amt*0.06:0;
let net=amt-wht;
if(type=='inventory'){rows=[['1400 Inventory','Inventory - Shea/Coffee',amt,''],['1600 GR/IR or 1200 Bank / Mobile Money','Farmer Payment '+(rule=='local'?'- WHT 6%':'') ,'',net],['1700 Withholding Tax Payable','URA Withholding', '',wht||'-']];}
if(type=='grir'){rows=[['1400 Inventory','GR - Goods Received',amt,''],['1600 GR/IR Clearing','IR Clearing', '',amt]];}
if(type=='sales'){let vatAmt=amt*0.19;rows=[['1200 Bank / Amazon Clearing','Sales Revenue',amt,''],['4000 Revenue','Sales - FBA/D2C','',amt-vatAmt],['2200 VAT Payable 19%','German VAT','',vatAmt]];}
if(type=='esg'){let carb=amt*0.05;rows=[['6300 ESG Carbon Expense','Scope 3 Carbon Accrual',carb,''],['2800 ESG Provision','Carbon Provision','',carb]];}
let html='';let d=0,c=0;rows.forEach(r=>{let dv=parseFloat(r[2])||0, cv=parseFloat(r[3])||0;d+=dv;c+=cv;html+='<tr><td>'+r[0]+'</td><td>'+r[1]+'</td><td>'+(r[2]||'')+'</td><td>'+(r[3]||'')+'</td></tr>'});document.getElementById('jBody').innerHTML=html;document.getElementById('tDebit').innerText=d.toFixed(2);document.getElementById('tCredit').innerText=c.toFixed(2);document.getElementById('balStatus').innerText=Math.abs(d-c)<0.01?'✅ BALANCED':'❌ NOT BALANCED';document.getElementById('balStatus').style.color=Math.abs(d-c)<0.01?'green':'red';
}
function addStaged(){let amt=document.getElementById('jAmt').value, type=document.getElementById('jType').value;staged.push({amt,type,rule});let row='<tr><td>'+new Date().toLocaleDateString()+'</td><td>'+type+'</td><td>'+rule+'</td><td>€'+amt+'</td><td>Staged for SAP</td></tr>';document.getElementById('stageBody').innerHTML+=row;alert('Added to R2R Staging!')}
function pushToR2R(){let r=calcProfit();let prod=document.getElementById('cProd').value;let qty=document.getElementById('cQty').value;let total=(r.totalCost*qty).toFixed(0);document.getElementById('jAmt').value=total;show('acct',document.querySelectorAll('#tabs button')[4]);autoJournal();let row='<tr><td>'+new Date().toLocaleDateString()+'</td><td>sales - '+prod+' ('+mode+')</td><td>'+rule+'</td><td>€'+total+'</td><td>From Calculator</td></tr>';document.getElementById('stageBody').innerHTML+=row;alert('Shipment pushed to R2R Journal Staging! Go to Accounting tab.');}
function downloadSAP(){
let amt=document.getElementById('jAmt').value;
let payload={JournalEntryBulkCreateRequest:{CompanyCode:'DE01',AccountingDocumentType:'SA',PostingDate:new Date().toISOString().slice(0,10),Items:[{GLAccount:'1400',DebitCreditCode:'S',AmountInTransactionCurrency:amt,DocumentItemText:'GlobeConnect - '+document.getElementById('jType').value+' - Rule:'+rule},{GLAccount:'1200',DebitCreditCode:'H',AmountInTransactionCurrency:amt,DocumentItemText:'ACDOCA Universal Journal'}]}};
let blob=new Blob([JSON.stringify(payload,null,2)],{type:'application/json'});let a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='JournalEntryBulkCreateRequest.json';a.click();
}
autoJournal();calcProfit();
</script>
</body>
</html>
