[application_gestion_stock_dpva_v6_2_turbines (1).html](https://github.com/user-attachments/files/29551772/application_gestion_stock_dpva_v6_2_turbines.1.html)
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Application Gestion de Stock DPVa - V6 Deux turbines M25_021</title>
<style>
:root{
  --bg:#f4f7fb;--card:#ffffff;--text:#1f2937;--muted:#6b7280;--blue:#155e75;--blue2:#0e7490;
  --green:#16a34a;--orange:#f59e0b;--red:#dc2626;--border:#d8e0ea;--soft:#eef7fa;
}
*{box-sizing:border-box}
body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--text)}
header{background:linear-gradient(135deg,var(--blue),var(--blue2));color:white;padding:22px 20px}
header h1{margin:0;font-size:26px;letter-spacing:.2px}
header p{margin:8px 0 0;opacity:.92;font-size:14px}
.container{max-width:1450px;margin:auto;padding:18px}
.nav{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px}
.nav button{border:0;background:#dbeafe;color:#0f172a;padding:11px 14px;border-radius:12px;font-weight:700;cursor:pointer}
.nav button.active{background:var(--blue);color:white}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:18px}
.kpi{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:16px;box-shadow:0 8px 22px rgba(15,23,42,.06)}
.kpi .label{font-size:13px;color:var(--muted);font-weight:700;text-transform:uppercase}.kpi .value{font-size:34px;font-weight:800;margin-top:8px}.kpi.green .value{color:var(--green)}.kpi.orange .value{color:var(--orange)}.kpi.red .value{color:var(--red)}.kpi.blue .value{color:var(--blue)}
.panel{display:none}.panel.active{display:block}
.card{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:16px;box-shadow:0 8px 22px rgba(15,23,42,.06);margin-bottom:16px}
.card h2{margin:0 0 12px;color:var(--blue);font-size:20px}.card h3{margin:0 0 10px;color:#0f172a;font-size:17px}
.filters{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:10px;margin-bottom:12px}
input,select,textarea{width:100%;padding:10px 11px;border:1px solid var(--border);border-radius:10px;background:white;font-size:14px}textarea{min-height:70px;resize:vertical}
.formgrid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.formgrid .wide{grid-column:span 2}.formgrid .full{grid-column:1/-1}
.btn{border:0;border-radius:10px;padding:10px 13px;font-weight:700;cursor:pointer;background:var(--blue);color:white}.btn.secondary{background:#475569}.btn.green{background:var(--green)}.btn.orange{background:var(--orange)}.btn.red{background:var(--red)}.btn.light{background:#e2e8f0;color:#0f172a}.btn.small{padding:7px 9px;font-size:12px}
.tablewrap{overflow:auto;border:1px solid var(--border);border-radius:14px}table{border-collapse:collapse;width:100%;background:white;min-width:1050px}th,td{border-bottom:1px solid #e5e7eb;padding:10px;text-align:left;font-size:13px;vertical-align:top}th{background:#ecfeff;color:#164e63;position:sticky;top:0;z-index:1}tr:hover{background:#f8fafc}
.badge{display:inline-block;padding:5px 9px;border-radius:999px;color:white;font-weight:800;font-size:12px}.ok{background:var(--green)}.near{background:var(--orange)}.low{background:var(--red)}
.alert{border-left:7px solid var(--red);background:#fff1f2;padding:12px;border-radius:12px;margin:8px 0}.alert.orange{border-color:var(--orange);background:#fffbeb}.muted{color:var(--muted);font-size:13px}.actions{display:flex;gap:6px;flex-wrap:wrap}.two{display:grid;grid-template-columns:1fr 1fr;gap:16px}.notice{background:var(--soft);border:1px solid #bae6fd;border-radius:14px;padding:12px;color:#164e63;margin-bottom:14px}.mobile-card{display:none}
@media(max-width:900px){.grid{grid-template-columns:repeat(2,1fr)}.filters,.formgrid,.two{grid-template-columns:1fr}.formgrid .wide{grid-column:auto}header h1{font-size:21px}.container{padding:12px}.nav button{flex:1}.tablewrap{display:none}.mobile-card{display:block}.mitem{background:white;border:1px solid var(--border);border-radius:14px;padding:12px;margin-bottom:10px}.mitem h4{margin:0 0 6px;color:var(--blue)}.mrow{font-size:13px;margin:3px 0}.grid{gap:10px}.kpi .value{font-size:26px}}
@media(max-width:520px){.grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
  <h1>Application Gestion de Stock DPVa</h1>
  <p>Espaces verts · Arrosage · Stock en temps réel · Alertes de commande · Historique des mouvements</p>
</header>
<div class="container">
  <div class="nav">
    <button class="active" onclick="showPanel('dashboard',this)">Tableau de bord</button>
    <button onclick="showPanel('products',this)">Produits</button>
    <button onclick="showPanel('movements',this)">Mouvements</button>
    <button onclick="showPanel('suppliers',this)">Fournisseurs</button>
    <button onclick="showPanel('families',this)">Familles</button>
    <button onclick="showPanel('settings',this)">Paramètres</button>
  </div>
  <div class="notice"><b>Marché intégré :</b> Fourniture et livraison de matériel d’arrosage — <b>M25_021</b> · Fournisseur principal : <b>Bergon SAS</b> · Contact irrigation : <b>Alexandre BERGON</b> · Port. <b>06.29.91.04.63</b> · Email : <b>alexandre@bergon.pro</b>. Début marché : <b>25/03/2025</b> · Fin prévisionnelle 4 ans : <b>24/03/2029</b>. Liste Produits limitée aux 2 références de base demandées : Turbine HUNTER I-25 et Turbine RAIN-BIRD 8005. Ajout possible de nouveaux produits et familles depuis les formulaires.</div>

  <section id="dashboard" class="panel active">
    <div class="grid">
      <div class="kpi blue"><div class="label">Produits référencés</div><div id="kpiTotal" class="value">0</div></div>
      <div class="kpi green"><div class="label">Stock suffisant</div><div id="kpiOk" class="value">0</div></div>
      <div class="kpi orange"><div class="label">Stock proche du seuil</div><div id="kpiNear" class="value">0</div></div>
      <div class="kpi red"><div class="label">Rupture / à commander</div><div id="kpiLow" class="value">0</div></div>
    </div>
    <div class="card">
      <h2>Alertes automatiques</h2>
      <div id="alerts"></div>
    </div>
    <div class="card">
      <h2>Vue rapide des stocks</h2>
      <div class="filters">
        <input id="dashSearch" placeholder="Recherche rapide : nom, référence, description..." oninput="renderAll()">
        <select id="dashFamily" onchange="renderAll()"></select>
        <select id="dashSupplier" onchange="renderAll()"></select>
        <select id="dashStatus" onchange="renderAll()">
          <option value="">Tous les états</option><option value="ok">Stock suffisant</option><option value="near">Proche du seuil</option><option value="low">À commander / rupture</option>
        </select>
      </div>
      <div id="dashboardTable"></div><div id="dashboardCards" class="mobile-card"></div>
    </div>
  </section>

  <section id="products" class="panel">
    <div class="card">
      <h2>Créer / modifier une fiche produit</h2>
      <div class="formgrid">
        <input id="pId" type="hidden">
        <input id="pName" placeholder="Nom du produit">
        <input id="pRef" placeholder="Référence">
        <select id="pFamily"></select>
        <select id="pSupplier"></select>
        <input id="pQty" type="number" step="0.01" placeholder="Quantité en stock">
        <input id="pUnit" placeholder="Unité : pièce, mètre, litre...">
        <input id="pLocation" placeholder="Emplacement de stockage">
        <input id="pMin" type="number" step="0.01" placeholder="Seuil minimum">
        <textarea id="pDesc" class="wide" placeholder="Description"></textarea>
        <textarea id="pObs" class="wide" placeholder="Observations éventuelles"></textarea>
        <div class="full actions"><button class="btn green" onclick="saveProduct()">Enregistrer le produit</button><button class="btn light" onclick="resetProductForm()">Nouveau / effacer</button></div>
      </div>
    </div>
    <div class="card"><h2>Liste des produits</h2><div class="notice"><b>Filtre appliqué :</b> cette liste contient uniquement les 2 produits de base demandés. Vous pouvez ajouter d’autres produits avec le formulaire ci-dessus.</div><div id="productsTable"></div><div id="productsCards" class="mobile-card"></div></div>
  </section>

  <section id="movements" class="panel">
    <div class="two">
      <div class="card"><h2>Ajouter ou retirer du stock</h2>
        <div class="formgrid" style="grid-template-columns:1fr">
          <select id="mProduct"></select>
          <select id="mType"><option value="in">Entrée stock / livraison</option><option value="out">Sortie stock / utilisation</option></select>
          <input id="mQty" type="number" step="0.01" placeholder="Quantité">
          <input id="mUser" placeholder="Utilisateur / agent">
          <textarea id="mComment" placeholder="Commentaire : chantier, livraison, utilisation..."></textarea>
          <button class="btn green" onclick="saveMovement()">Valider le mouvement</button>
        </div>
      </div>
      <div class="card"><h2>Principe</h2><div class="notice">Chaque mouvement met automatiquement à jour le stock du produit et conserve une trace avec la date, la quantité, l’utilisateur et le commentaire.</div></div>
    </div>
    <div class="card"><h2>Historique des mouvements</h2><div id="movementsTable"></div><div id="movementsCards" class="mobile-card"></div></div>
  </section>

  <section id="suppliers" class="panel">
    <div class="card"><h2>Gestion des fournisseurs</h2>
      <div class="formgrid">
        <input id="sId" type="hidden"><input id="sName" placeholder="Nom du fournisseur"><input id="sContact" placeholder="Contact"><input id="sPhone" placeholder="Téléphone"><input id="sEmail" placeholder="Email"><input id="sMarket" placeholder="N° marché"><input id="sStart" placeholder="Date début marché"><input id="sEnd" placeholder="Date fin marché"><textarea id="sObs" class="wide" placeholder="Observations"></textarea>
        <div class="full actions"><button class="btn green" onclick="saveSupplier()">Enregistrer fournisseur</button><button class="btn light" onclick="resetSupplierForm()">Nouveau / effacer</button></div>
      </div>
    </div><div class="card"><h2>Liste fournisseurs</h2><div id="suppliersTable"></div></div>
  </section>

  <section id="families" class="panel">
    <div class="card"><h2>Familles de produits personnalisables</h2>
      <div class="notice">Les familles sont évolutives : arrosage, plomberie, quincaillerie, outillage, électricité, puis bâtiments, voirie, mécanique, sports...</div>
      <div class="formgrid"><input id="fName" placeholder="Nom de la famille"><button class="btn green" onclick="saveFamily()">Ajouter famille</button></div>
    </div><div class="card"><h2>Liste familles</h2><div id="familiesList"></div></div>
  </section>

  <section id="settings" class="panel">
    <div class="card"><h2>Paramètres et sauvegarde</h2>
      <div class="actions">
        <button class="btn secondary" onclick="exportData()">Exporter les données JSON</button>
        <label class="btn light">Importer JSON<input type="file" id="importFile" accept="application/json" onchange="importData(event)" style="display:none"></label>
        <button class="btn orange" onclick="loadDemo()">Recharger données exemple</button>
        <button class="btn red" onclick="clearData()">Réinitialiser</button>
      </div>
      <p class="muted">Cette version fonctionne en local dans le navigateur grâce au stockage interne. Pour un usage multi-utilisateur en temps réel, elle pourra ensuite être reliée à Google Sheets, Excel Online, SharePoint ou une base de données.</p>
    </div>
  </section>
</div>
<script>
const KEY='stock_dpva_v6_m25021_deux_turbines';
let state={families:[],suppliers:[],products:[],movements:[]};
function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2,7)}
function today(){return new Date().toLocaleString('fr-FR')}
function enrichSuppliers(){
 const bergonData={id:'bergon_m25021',name:'Bergon SAS - Marché M25_021',contact:'Alexandre BERGON - responsable commercial/technique irrigation',phone:'06.29.91.04.63',email:'alexandre@bergon.pro',market:'M25_021',start:'25/03/2025',end:'24/03/2029',obs:'Fournisseur arrosage. Dépôt Fréjus : 313 chemin St Joseph, 83600 Fréjus. Standard/ADV Fréjus : 04.94.40.10.63. Responsable stock : Anne GIACCAI 04.94.40.10.09. Commandes : indiquer n° BC, référence marché, date et lieu de livraison. Marché à suivre sur 4 ans.'};
 if(!Array.isArray(state.suppliers))state.suppliers=[];
 let i=state.suppliers.findIndex(s=>(s.id==='bergon_m25021')||((s.name||'').toLowerCase().includes('bergon')));
 if(i>=0){state.suppliers[i]={...state.suppliers[i],...bergonData};}
 else state.suppliers.unshift(bergonData);
 const racine=state.suppliers.find(s=>(s.name||'').toLowerCase().includes('racine'));
 if(racine){racine.contact=racine.contact||'À compléter'; racine.phone=racine.phone||'À compléter'; racine.email=racine.email||'À compléter'; racine.market=racine.market||'Hors M25_021'; racine.start=racine.start||''; racine.end=racine.end||''; racine.obs=racine.obs||'Consommables espaces verts';}
 const local=state.suppliers.find(s=>(s.name||'').toLowerCase().includes('local'));
 if(local){local.contact=local.contact||'À compléter'; local.phone=local.phone||'À compléter'; local.email=local.email||'À compléter'; local.market=local.market||'Selon besoin'; local.obs=local.obs||'Fournisseur local à compléter';}
}
function isArroseurTurbine(p){return true;}
function keepOnlyArroseursTurbines(){return;}
function load(){const raw=localStorage.getItem(KEY); if(raw){state=JSON.parse(raw); enrichSuppliers();} else {loadDemo(false); return;} renderAll()}
function save(){localStorage.setItem(KEY,JSON.stringify(state)); renderAll()}
function loadDemo(ask=true){ if(ask && !confirm('Recharger les données intégrées du marché arrosage M25_021 ?'))return; state={
 families:["Arrosage - Turbines"],
 suppliers:[{"id": "bergon_m25021", "name": "Bergon SAS - Marché M25_021", "contact": "Alexandre BERGON - responsable commercial/technique irrigation", "phone": "06.29.91.04.63", "email": "alexandre@bergon.pro", "market": "M25_021", "start": "25/03/2025", "end": "24/03/2029", "obs": "Fournisseur arrosage. Dépôt Fréjus : 313 chemin St Joseph, 83600 Fréjus. Standard/ADV Fréjus : 04.94.40.10.63. Responsable stock : Anne GIACCAI 04.94.40.10.09. Commandes : indiquer n° BC, référence marché, date et lieu de livraison. Marché à suivre sur 4 ans."}],
 products:[
  {"id":"CAT_A004HI2504SS_5","name":"Turbine HUNTER I-25","ref":"A004HI2504SS","family":"Arrosage - Turbines","supplier":"bergon_m25021","qty":0,"unit":"pièce","location":"Magasin arrosage - stock marché M25_021","min":2,"desc":"Catalogue Bergon Tarif public HT 2024 · page 5","obs":"Turbine HUNTER I 25 04SS-B INOX · Prix public HT catalogue : 113,48 € · Marché M25_021"},
  {"id":"CAT_A099B8120018_62","name":"Turbine RAIN-BIRD 8005","ref":"A099B8120018","family":"Arrosage - Turbines","supplier":"bergon_m25021","qty":0,"unit":"pièce","location":"Magasin arrosage - stock marché M25_021","min":2,"desc":"Catalogue Bergon Tarif public HT 2024 · page 62","obs":"8005 cercle et secteur 1'' · Prix public HT catalogue : 156,17 € · Marché M25_021"}
 ],
 movements:[]
}; save();}
function supplierName(id){return (state.suppliers.find(s=>s.id===id)||{}).name||'Non renseigné'}
function status(p){ const q=Number(p.qty), m=Number(p.min); if(m<=0) return q<0?'low':'ok'; if(q<=0 || q<m) return 'low'; if(q<=m*1.25) return 'near'; return 'ok'}
function statusLabel(s){return s==='ok'?'Stock suffisant':s==='near'?'Proche du seuil':'À commander'}
function badge(s){return `<span class="badge ${s==='ok'?'ok':s==='near'?'near':'low'}">${statusLabel(s)}</span>`}
function showPanel(id,btn){document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));document.getElementById(id).classList.add('active');document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));btn.classList.add('active');renderAll()}
function fillSelects(){
 const famOpts='<option value="">Toutes les familles</option>'+state.families.map(f=>`<option>${f}</option>`).join('');
 const famOnly=state.families.map(f=>`<option>${f}</option>`).join('');
 ['dashFamily'].forEach(id=>document.getElementById(id).innerHTML=famOpts); document.getElementById('pFamily').innerHTML=famOnly;
 const supOpts='<option value="">Tous les fournisseurs</option>'+state.suppliers.map(s=>`<option value="${s.id}">${s.name}</option>`).join('');
 const supOnly='<option value="">Fournisseur associé</option>'+state.suppliers.map(s=>`<option value="${s.id}">${s.name}</option>`).join('');
 document.getElementById('dashSupplier').innerHTML=supOpts; document.getElementById('pSupplier').innerHTML=supOnly;
 document.getElementById('mProduct').innerHTML='<option value="">Choisir un produit</option>'+state.products.map(p=>`<option value="${p.id}">${p.name} — stock : ${p.qty} ${p.unit}</option>`).join('');
}
function filteredProducts(){let q=(document.getElementById('dashSearch')?.value||'').toLowerCase();let fam=document.getElementById('dashFamily')?.value||'';let sup=document.getElementById('dashSupplier')?.value||'';let st=document.getElementById('dashStatus')?.value||'';return state.products.filter(p=>(!q||[p.name,p.ref,p.desc,p.location,p.obs].join(' ').toLowerCase().includes(q))&&(!fam||p.family===fam)&&(!sup||p.supplier===sup)&&(!st||status(p)===st))}
function productTable(products,target,cardsTarget,editable=false){
 let html='<div class="tablewrap"><table><thead><tr><th>État</th><th>Famille</th><th>Produit</th><th>Référence</th><th>Stock</th><th>Seuil mini</th><th>Fournisseur</th><th>Emplacement</th><th>Description / observations</th><th>Actions</th></tr></thead><tbody>';
 products.forEach(p=>{let s=status(p);html+=`<tr><td>${badge(s)}</td><td>${p.family}</td><td><b>${p.name}</b></td><td>${p.ref}</td><td>${p.qty} ${p.unit}</td><td>${p.min} ${p.unit}</td><td>${supplierName(p.supplier)}</td><td>${p.location}</td><td>${p.desc}<br><span class="muted">${p.obs||''}</span></td><td class="actions"><button class="btn small orange" onclick="quickMove('${p.id}','in')">+ Stock</button><button class="btn small secondary" onclick="quickMove('${p.id}','out')">- Stock</button>${editable?`<button class="btn small" onclick="editProduct('${p.id}')">Modifier</button><button class="btn small red" onclick="deleteProduct('${p.id}')">Supprimer</button>`:''}</td></tr>`}); html+='</tbody></table></div>';document.getElementById(target).innerHTML=html;
 let ch='';products.forEach(p=>{let s=status(p);ch+=`<div class="mitem"><h4>${p.name}</h4><div>${badge(s)}</div><div class="mrow"><b>Famille :</b> ${p.family}</div><div class="mrow"><b>Stock :</b> ${p.qty} ${p.unit} / seuil ${p.min}</div><div class="mrow"><b>Fournisseur :</b> ${supplierName(p.supplier)}</div><div class="mrow"><b>Emplacement :</b> ${p.location}</div><div class="actions"><button class="btn small orange" onclick="quickMove('${p.id}','in')">+ Stock</button><button class="btn small secondary" onclick="quickMove('${p.id}','out')">- Stock</button></div></div>`}); if(cardsTarget)document.getElementById(cardsTarget).innerHTML=ch;
}
function renderAll(){fillSelects(); const products=filteredProducts(); document.getElementById('kpiTotal').textContent=state.products.length; document.getElementById('kpiOk').textContent=state.products.filter(p=>status(p)==='ok').length; document.getElementById('kpiNear').textContent=state.products.filter(p=>status(p)==='near').length; document.getElementById('kpiLow').textContent=state.products.filter(p=>status(p)==='low').length; renderAlerts(); productTable(products,'dashboardTable','dashboardCards',false); productTable(state.products,'productsTable','productsCards',true); renderSuppliers(); renderFamilies(); renderMovements();}
function renderAlerts(){let lows=state.products.filter(p=>status(p)==='low');let nears=state.products.filter(p=>status(p)==='near');let box=document.getElementById('alerts'); if(!lows.length&&!nears.length){box.innerHTML='<div class="notice">Aucune alerte : les stocks sont suffisants.</div>';return} let html='';lows.forEach(p=>html+=`<div class="alert"><b>Attention :</b> le stock de <b>${p.name}</b> est inférieur au seuil minimum. Stock actuel : <b>${p.qty} ${p.unit}</b>, seuil : <b>${p.min} ${p.unit}</b>. Merci de contacter <b>${supplierName(p.supplier)}</b> afin de passer commande.</div>`);nears.forEach(p=>html+=`<div class="alert orange"><b>Pré-alerte :</b> le stock de <b>${p.name}</b> approche du seuil minimum. Stock actuel : <b>${p.qty} ${p.unit}</b>, seuil : <b>${p.min} ${p.unit}</b>. Fournisseur : <b>${supplierName(p.supplier)}</b>.</div>`);box.innerHTML=html}
function saveProduct(){let id=document.getElementById('pId').value||uid();let p={id,name:pName.value.trim(),ref:pRef.value.trim(),family:pFamily.value,supplier:pSupplier.value,qty:Number(pQty.value||0),unit:pUnit.value.trim()||'pièce',location:pLocation.value.trim(),min:Number(pMin.value||0),desc:pDesc.value.trim(),obs:pObs.value.trim()}; if(!p.name){alert('Nom du produit obligatoire');return} let i=state.products.findIndex(x=>x.id===id); if(i>=0)state.products[i]=p; else state.products.push(p); resetProductForm(); save()}
function editProduct(id){let p=state.products.find(x=>x.id===id); if(!p)return; pId.value=p.id;pName.value=p.name;pRef.value=p.ref;pFamily.value=p.family;pSupplier.value=p.supplier;pQty.value=p.qty;pUnit.value=p.unit;pLocation.value=p.location;pMin.value=p.min;pDesc.value=p.desc;pObs.value=p.obs; window.scrollTo({top:0,behavior:'smooth'})}
function deleteProduct(id){if(confirm('Supprimer ce produit ?')){state.products=state.products.filter(p=>p.id!==id);save()}}
function resetProductForm(){['pId','pName','pRef','pQty','pUnit','pLocation','pMin','pDesc','pObs'].forEach(id=>document.getElementById(id).value=''); if(state.families[0])pFamily.value=state.families[0]; pSupplier.value=''}
function quickMove(id,type){showPanel('movements',document.querySelectorAll('.nav button')[2]);mProduct.value=id;mType.value=type;mQty.focus()}
function saveMovement(){let pid=mProduct.value;let p=state.products.find(x=>x.id===pid); if(!p){alert('Choisir un produit');return} let q=Number(mQty.value||0); if(q<=0){alert('Indiquer une quantité positive');return} if(mType.value==='out' && q>Number(p.qty)){ if(!confirm('La sortie est supérieure au stock actuel. Continuer ?'))return } p.qty=Number(p.qty)+(mType.value==='in'?q:-q); state.movements.unshift({id:uid(),date:today(),productId:pid,product:p.name,type:mType.value,qty:q,unit:p.unit,user:mUser.value.trim(),comment:mComment.value.trim(),stockAfter:p.qty}); mQty.value='';mComment.value='';save()}
function renderMovements(){let html='<div class="tablewrap"><table><thead><tr><th>Date</th><th>Produit</th><th>Type</th><th>Quantité</th><th>Utilisateur</th><th>Commentaire</th><th>Stock après mouvement</th></tr></thead><tbody>';state.movements.forEach(m=>html+=`<tr><td>${m.date}</td><td>${m.product}</td><td>${m.type==='in'?'Entrée stock':'Sortie stock'}</td><td>${m.qty} ${m.unit}</td><td>${m.user||''}</td><td>${m.comment||''}</td><td>${m.stockAfter} ${m.unit}</td></tr>`);html+='</tbody></table></div>';movementsTable.innerHTML=html;movementsCards.innerHTML=state.movements.map(m=>`<div class="mitem"><h4>${m.product}</h4><div class="mrow"><b>${m.type==='in'?'Entrée':'Sortie'} :</b> ${m.qty} ${m.unit}</div><div class="mrow"><b>Date :</b> ${m.date}</div><div class="mrow"><b>Utilisateur :</b> ${m.user||''}</div><div class="mrow">${m.comment||''}</div></div>`).join('')}
function saveSupplier(){let id=sId.value||uid();let s={id,name:sName.value.trim(),contact:sContact.value.trim(),phone:sPhone.value.trim(),email:sEmail.value.trim(),market:sMarket.value.trim(),start:sStart.value.trim(),end:sEnd.value.trim(),obs:sObs.value.trim()}; if(!s.name){alert('Nom fournisseur obligatoire');return} let i=state.suppliers.findIndex(x=>x.id===id); if(i>=0)state.suppliers[i]=s; else state.suppliers.push(s); resetSupplierForm(); save()}
function resetSupplierForm(){['sId','sName','sContact','sPhone','sEmail','sMarket','sStart','sEnd','sObs'].forEach(id=>document.getElementById(id).value='')}
function editSupplier(id){let s=state.suppliers.find(x=>x.id===id); if(!s)return; sId.value=s.id;sName.value=s.name;sContact.value=s.contact||'';sPhone.value=s.phone||'';sEmail.value=s.email||'';sMarket.value=s.market||'';sStart.value=s.start||'';sEnd.value=s.end||'';sObs.value=s.obs||''}
function deleteSupplier(id){if(confirm('Supprimer ce fournisseur ?')){state.suppliers=state.suppliers.filter(s=>s.id!==id);save()}}
function renderSuppliers(){suppliersTable.innerHTML='<div class="tablewrap"><table><thead><tr><th>Fournisseur</th><th>Contact</th><th>Téléphone</th><th>Email</th><th>N° marché</th><th>Début</th><th>Fin</th><th>Observations</th><th>Actions</th></tr></thead><tbody>'+state.suppliers.map(s=>`<tr><td><b>${s.name||''}</b></td><td>${s.contact||''}</td><td>${s.phone||''}</td><td>${s.email||''}</td><td><b>${s.market||''}</b></td><td>${s.start||''}</td><td>${s.end||''}</td><td>${s.obs||''}</td><td class="actions"><button class="btn small" onclick="editSupplier('${s.id}')">Modifier</button><button class="btn small red" onclick="deleteSupplier('${s.id}')">Supprimer</button></td></tr>`).join('')+'</tbody></table></div>'}
function saveFamily(){let f=fName.value.trim(); if(!f)return; if(!state.families.includes(f))state.families.push(f); fName.value='';save()}
function deleteFamily(f){if(confirm('Supprimer cette famille ? Les produits existants ne seront pas supprimés.')){state.families=state.families.filter(x=>x!==f);save()}}
function renderFamilies(){familiesList.innerHTML=state.families.map(f=>`<div class="mitem" style="display:flex;justify-content:space-between;align-items:center"><b>${f}</b><button class="btn small red" onclick="deleteFamily('${f.replace(/'/g,"\\'")}')">Supprimer</button></div>`).join('')}
function exportData(){const blob=new Blob([JSON.stringify(state,null,2)],{type:'application/json'});const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='stock_dpva_export.json';a.click()}
function importData(e){let file=e.target.files[0]; if(!file)return; let r=new FileReader(); r.onload=()=>{try{state=JSON.parse(r.result);save()}catch(err){alert('Fichier JSON invalide')}}; r.readAsText(file)}
function clearData(){if(confirm('Tout réinitialiser ?')){localStorage.removeItem(KEY);loadDemo(false)}}
load();
</script>
</body>
</html>
