<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>حاسبة تكاليف إكساء منزل</title>
<style>
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  body{font-family:'Segoe UI',Tahoma,Arial,sans-serif;background:#0f172a;color:#e2e8f0;margin:0;padding:10px;min-height:100vh}
  .container{max-width:520px;margin:0 auto}
  h1{font-size:1.25rem;text-align:center;color:#38bdf8;margin:8px 0 4px}
  .sub{text-align:center;color:#94a3b8;font-size:.8rem;margin-bottom:12px}
  .card{background:#1e293b;border:1px solid #334155;border-radius:14px;padding:12px;margin-bottom:14px}
  .card h2{font-size:1rem;color:#fbbf24;margin:0 0 10px;display:flex;justify-content:space-between;align-items:center}
  .addbtn{background:#065f46;color:#d1fae5;border:1px solid #10b981;border-radius:8px;font-size:.75rem;padding:4px 10px;cursor:pointer}
  .addbtn:active{background:#10b981}
  table{width:100%;border-collapse:collapse;font-size:.8rem}
  th{background:#0f172a;color:#7dd3fc;padding:6px 4px;font-weight:600;border-radius:6px}
  th,td{padding:6px 3px;text-align:center;border-bottom:1px solid #334155}
  input{width:100%;background:#0b1220;border:1px solid #475569;border-radius:8px;color:#e2e8f0;padding:8px 6px;font-size:.85rem;text-align:center}
  input:focus{outline:none;border-color:#38bdf8}
  input[type=text]{text-align:right}
  .rowtotal{font-weight:700;color:#34d399;white-space:nowrap}
  .del{background:#7f1d1d;color:#fca5a5;border:none;border-radius:6px;padding:6px 8px;cursor:pointer;font-size:.75rem}
  .tot-row{background:#14532d;color:#bbf7d0;font-weight:700}
  .grand{background:#0c4a6e;border:2px solid #0ea5e9;border-radius:14px;padding:14px;text-align:center;margin:16px 0}
  .grand .lbl{font-size:.9rem;color:#bae6fd}
  .grand .val{font-size:1.7rem;font-weight:800;color:#22d3ee;margin-top:4px}
  .btn{display:block;width:100%;padding:14px;border:none;border-radius:12px;font-size:1rem;font-weight:700;cursor:pointer;margin-bottom:10px}
  .btn-send{background:linear-gradient(135deg,#0ea5e9,#2563eb);color:#fff}
  .btn-copy{background:#334155;color:#e2e8f0}
  .btn:active{transform:scale(.98)}
  .status{text-align:center;font-size:.85rem;min-height:22px;margin-bottom:8px}
  .ok{color:#34d399}.err{color:#f87171}
  #report{width:100%;height:160px;background:#0b1220;border:1px solid #475569;border-radius:10px;color:#a5f3fc;font-size:.75rem;padding:8px;font-family:monospace;direction:ltr;text-align:left}
  .datebox{text-align:center;color:#fbbf24;font-size:.85rem;margin-bottom:10px}
  @media(max-width:380px){th,td,input{font-size:.72rem;padding:5px 2px}}
</style>
<base target="_blank">
</head>
<body>
<div class="container">
  <h1>🏠 حاسبة تكاليف إكساء منزل</h1>
  <div class="sub">مواد البناء • كهرباء • صحية • عمار • بواب • خشب • ألمنيوم • بلاط • طينة • دهان • أخرى</div>
  <div class="datebox" id="dateBox"></div>

  <div id="categories"></div>

  <div class="grand">
    <div class="lbl">💰 التكلفة الإجمالية لجميع الأعمال</div>
    <div class="val" id="grandTotal">0 دينار</div>
  </div>

  <button class="btn btn-send" onclick="sendReport()">📤 إرسال التقرير إلى تلغرام</button>
  <button class="btn btn-copy" onclick="copyReport()">📋 نسخ التقرير (احتياطي)</button>
  <div class="status" id="status"></div>
  <textarea id="report" readonly placeholder="التقرير يُولّد هنا تلقائياً..."></textarea>
</div>

<script>
const BOT_TOKEN = "9254319157:AAFKUt9d9N8bFCWNkP2Hn2EA2x4YI3Rey9s";
const CHAT_ID   = "910021564";

const CATS = [
  ["بناء","مواد البناء"],["كهرباء","الأعمال الكهربائية"],["صحية","الأعمال الصحية"],
  ["عمار","الأعمال العمار/الإنشائية"],["بواب","الأبواب"],["خشب","الأخشاب والنجارة"],
  ["المنيوم","الألمنيوم والشبابيك"],["بلاط","البلاط والسيراميك"],["طينة","الطينة والمحارة"],
  ["دهان","الدهانات"],["اخرى","بنود أخرى"]
];

let idx = 0;
function addRow(cat){
  const tb = document.getElementById('tb-'+cat);
  const tr = document.createElement('tr');
  tr.innerHTML = `<td><input type="text" placeholder="اسم المادة / البند" oninput="update()"></td>
    <td><input type="number" min="0" step="any" placeholder="0" oninput="update()"></td>
    <td><input type="number" min="0" step="any" placeholder="0" oninput="update()"></td>
    <td class="rowtotal">0</td>
    <td><button class="del" onclick="this.closest('tr').remove();update()">✖</button></td>`;
  tb.appendChild(tr);
}

function build(){
  const c = document.getElementById('categories');
  CATS.forEach(([id,name])=>{
    const div = document.createElement('div');
    div.className='card';
    div.innerHTML = `<h2>📦 ${name} <button class="addbtn" onclick="addRow('${id}')">+ إضافة</button></h2>
      <table><thead><tr><th>المادة / البند</th><th>الكمية</th><th>سعر الوحدة</th><th>الإجمالي</th><th></th></tr></thead>
      <tbody id="tb-${id}"></tbody>
      <tfoot><tr class="tot-row"><td colspan="3">مجموع ${name}</td><td id="sum-${id}">0</td><td></td></tr></tfoot></table>`;
    c.appendChild(div);
    addRow(id); addRow(id);
  });
}

function fmt(n){ return (Math.round(n*100)/100).toLocaleString('en-US'); }

function update(){
  let grand = 0;
  CATS.forEach(([id])=>{
    let sum = 0;
    document.querySelectorAll('#tb-'+id+' tr').forEach(tr=>{
      const inp = tr.querySelectorAll('input');
      const q = parseFloat(inp[1].value)||0, p = parseFloat(inp[2].value)||0;
      const t = q*p; sum += t;
      tr.cells[3].textContent = fmt(t);
    });
    document.getElementById('sum-'+id).textContent = fmt(sum);
    grand += sum;
  });
  document.getElementById('grandTotal').textContent = fmt(grand)+' دينار';
  document.getElementById('report').value = makeReport();
}

function makeReport(){
  const now = new Date();
  const d = now.toLocaleDateString('ar-IQ')+' - '+now.toLocaleTimeString('ar-IQ');
  let txt = '🏠 *تقرير تكاليف إكساء منزل*\n📅 التاريخ: '+d+'\n━━━━━━━━━━━━━━\n';
  let grand = 0;
  CATS.forEach(([id,name])=>{
    let sum = 0, has = false;
    document.querySelectorAll('#tb-'+id+' tr').forEach(tr=>{
      const inp = tr.querySelectorAll('input');
      const n = inp[0].value.trim(), q = parseFloat(inp[1].value)||0, p = parseFloat(inp[2].value)||0;
      if(n || q>0 || p>0){ has = true; sum += q*p;
        txt += '▫️ '+n+' | كمية: '+q+' | سعر: '+fmt(p)+' | إجمالي: '+fmt(q*p)+'\n'; }
    });
    if(has) txt += '💠 مجموع '+name+': *'+fmt(sum)+'*\n━━━━━━━━━━━━━━\n';
    grand += sum;
  });
  txt += '💰 *الإجمالي الكلي: '+fmt(grand)+' دينار*';
  return txt;
}

function setStatus(msg, cls){ const s=document.getElementById('status'); s.textContent=msg; s.className='status '+cls; }

async function sendReport(){
  const text = document.getElementById('report').value;
  if(!text.includes('▫️') && !text.includes('مجموع')){ setStatus('⚠️ أدخل بيانات أولاً','err'); return; }
  setStatus('⏳ جارٍ الإرسال...','');
  const url = 'https://api.telegram.org/bot'+BOT_TOKEN+'/sendMessage';
  const payload = {chat_id:CHAT_ID, text:text, parse_mode:'Markdown'};
  try{
    const res = await fetch(url,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(payload)});
    const j = await res.json();
    if(j.ok){ setStatus('✅ تم إرسال التقرير بنجاح','ok'); return; }
    setStatus('❌ رد تلغرام: '+(j.description||'خطأ غير معروف'),'err');
  }catch(e){
    setStatus('⚠️ تعذّر الإرسال المباشر من المتصفح (CORS). انسخ التقرير والصقه في المحادثة.','err');
    copyReport(true);
  }
}

async function copyReport(silent){
  const r = document.getElementById('report');
  r.select(); r.setSelectionRange(0,999999);
  try{ await navigator.clipboard.writeText(r.value); if(!silent) setStatus('📋 تم نسخ التقرير','ok'); }
  catch(e){ document.execCommand('copy'); if(!silent) setStatus('📋 تم نسخ التقرير (طريقة بديلة)','ok'); }
}

document.getElementById('dateBox').textContent = '📅 '+new Date().toLocaleDateString('ar-IQ',{weekday:'long',year:'numeric',month:'long',day:'numeric'});
build();
update();
</script>
</body>
</html>
