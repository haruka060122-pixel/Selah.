
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#eef1e9">
<title>Selah.｜靈修手札</title>
<style>
:root{--bg:#f5f5ef;--paper:#fffefa;--sage:#e7ece3;--olive:#65765e;--deep:#354334;--muted:#81897d;--line:#e5e7df;--soft:#f8faf6;--danger:#a65d55}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--deep);font-family:-apple-system,BlinkMacSystemFont,"Noto Sans TC","PingFang TC",sans-serif}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
.shell{max-width:1080px;margin:auto;padding:22px 20px 60px}
.top{display:flex;justify-content:space-between;align-items:center;padding:8px 0 25px}
.brand{font-family:Georgia,serif;font-size:30px;color:var(--olive)}
.brand small{display:block;font:10px sans-serif;letter-spacing:.22em;color:var(--muted);margin-top:3px}
.pill{border:1px solid var(--line);border-radius:30px;padding:9px 14px;background:white;color:var(--deep)}
.hero{background:linear-gradient(120deg,#e8ede4,#f3f3ec);border-radius:26px;padding:30px 32px;margin-bottom:22px}
.eyebrow{font-size:10px;letter-spacing:.2em;color:var(--olive)}
.hero h1{font-size:clamp(27px,5vw,36px);font-weight:500;margin:12px 0}
.hero p{color:#788273;line-height:1.8;margin:0}
.tabs{display:flex;gap:9px;margin:0 0 20px;flex-wrap:wrap}
.tab{border:1px solid var(--line);border-radius:30px;padding:10px 16px;background:#fff;color:var(--muted)}
.tab.active{background:var(--olive);border-color:var(--olive);color:white}
.layout{display:grid;grid-template-columns:minmax(0,1.25fr) minmax(280px,.75fr);gap:20px}
.panel{background:var(--paper);border:1px solid var(--line);border-radius:22px;padding:23px;min-width:0}
h2{font-size:19px;margin:0 0 5px;font-weight:600}
.sub{font-size:12px;color:var(--muted);margin:0 0 20px;line-height:1.7}
.field{margin-bottom:16px;min-width:0}
.field label,.label{display:block;font-size:12px;color:#687563;margin-bottom:8px}
.field input,.field textarea,.field select,.search{width:100%;min-width:0;border:1px solid #e2e6dc;background:white;border-radius:12px;padding:12px 13px;color:var(--deep);font-size:14px}
.field input,.field select{height:47px}
.field textarea{min-height:94px;resize:vertical;line-height:1.75}
.field input:focus,.field textarea:focus,.field select:focus,.search:focus{outline:none;border-color:var(--olive);box-shadow:0 0 0 3px rgba(101,118,94,.10)}
.twocol{display:grid;grid-template-columns:1fr 1fr;gap:13px;align-items:end}
.section-head{display:flex;justify-content:space-between;align-items:center;gap:10px;margin:24px 0 13px}
.section-head strong{font-size:14px}
.num{color:var(--olive);margin-right:8px}
.segment{border:1px solid var(--line);border-radius:16px;padding:14px;margin-bottom:11px;background:white}
.segment-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;font-size:13px}
.remove{border:0;background:transparent;color:#a1a99b;padding:5px}
.add{border:1px dashed #aebba7;background:var(--soft);color:var(--olive);border-radius:13px;width:100%;padding:12px}
.primary{background:var(--olive);border:0;border-radius:13px;padding:13px 18px;color:white;font-weight:600;width:100%;margin-top:8px}
.secondary{background:#f0f3ed;border:1px solid var(--line);border-radius:11px;padding:9px 12px;color:var(--olive)}
.entry{border:1px solid var(--line);border-radius:15px;padding:15px;margin-top:11px;background:white}
.entry-date{font-size:11px;color:var(--muted)}
.entry h3{font-size:15px;margin:8px 0}
.entry p{font-size:12px;color:var(--muted);margin:0}
.entry-actions{display:flex;gap:7px;margin-top:12px;flex-wrap:wrap}
.entry-actions button{border:0;background:#f0f3ed;color:var(--olive);padding:7px 10px;border-radius:9px;font-size:12px}
.empty{color:var(--muted);font-size:13px;line-height:1.8;padding:22px 8px;text-align:center}
.notice{font-size:11px;color:#879080;line-height:1.7;margin-top:16px}
.hidden{display:none!important}
.status{font-size:12px;color:var(--muted);line-height:1.7;margin:0 0 16px}
.status.error{color:var(--danger)}
.status.ok{color:var(--olive)}
.plan-row{display:grid;grid-template-columns:135px 1fr auto auto;gap:9px;align-items:center;padding:11px 0;border-bottom:1px solid var(--line)}
.plan-row:last-child{border-bottom:0}
.plan-row input[type=date],.plan-row input[type=text]{width:100%;min-width:0;border:1px solid var(--line);border-radius:10px;padding:10px;background:white;color:var(--deep);font-size:13px}
.plan-row label{font-size:12px;color:var(--muted);display:flex;align-items:center;gap:6px;white-space:nowrap}
.plan-row button{border:0;background:transparent;color:#a1a99b}
.plan-head{display:grid;grid-template-columns:135px 1fr 65px 30px;gap:9px;color:var(--muted);font-size:11px;padding:8px 0}
.modal{position:fixed;inset:0;background:#1f2a1f66;display:flex;align-items:center;justify-content:center;padding:18px;z-index:10}
.modal-card{background:var(--paper);border-radius:20px;max-width:620px;width:100%;max-height:85vh;overflow:auto;padding:24px}
.modal-card h2{margin-bottom:15px}
.modal-content{white-space:pre-wrap;line-height:1.85;font-size:14px}
.close{float:right;border:0;background:#f0f3ed;border-radius:50%;width:32px;height:32px;color:var(--olive)}
@media(max-width:760px){.layout{grid-template-columns:1fr}.panel{padding:19px}.shell{padding:16px 14px 45px}.hero{padding:25px 22px}}
@media(max-width:430px){.twocol{grid-template-columns:1fr;gap:0}.plan-row{grid-template-columns:1fr 1.3fr auto;gap:7px}.plan-row label{grid-column:1/-1}.plan-head{display:none}.plan-row input{font-size:12px;padding:9px}}
</style>
</head>
<body>
<div class="shell">
<header class="top">
<div class="brand">Selah.<small>A MOMENT WITH GOD</small></div>
<button class="pill" id="authBtn" type="button">Google 登入</button>
</header>

<section class="hero">
<div class="eyebrow">DEVOTIONAL JOURNAL</div>
<h1>在安靜中，遇見神。</h1>
<p>讓每一天的讀經與領受，<br>都成為生命成長的記號。</p>
</section>

<div id="status" class="status">尚未登入。請先設定 Firebase，再使用 Google 登入與雲端同步。</div>

<nav class="tabs">
<button class="tab active" data-tab="journal">靈修手札</button>
<button class="tab" data-tab="plan">讀經計畫</button>
</nav>

<section id="journalView">
<div class="layout">
<main class="panel">
<h2 id="formHeading">新增靈修紀錄</h2>
<p class="sub">把今天讀到的話語，慢慢整理收藏。</p>

<form id="devForm">
<div class="twocol">
<div class="field">
<label for="date">日期</label>
<input id="date" type="date" required>
</div>
<div class="field">
<label for="reading">讀經範圍</label>
<input id="reading" type="text" placeholder="例如：約翰福音 3:1-21" required>
</div>
</div>

<div class="field">
<label for="version">聖經版本</label>
<select id="version">
<option>和合本</option>
<option>新譯本</option>
<option>現代中文譯本</option>
<option>環球聖經譯本</option>
<option>ESV</option>
<option>NIV</option>
<option>其他／自行指定</option>
</select>
</div>

<div class="section-head"><strong><span class="num">01</span>總標題</strong></div>
<div class="field">
<input id="title" placeholder="為今天的查經下一個總標題" required>
</div>

<div class="section-head">
<strong><span class="num">02</span>次標題</strong>
<span class="sub" style="margin:0">依感動自由分段</span>
</div>
<div id="segments"></div>
<button class="add" type="button" id="addSegment">＋ 新增次標題</button>

<div class="section-head"><strong><span class="num">03</span>所領受的話語</strong></div>
<div class="field">
<label for="verseRef">經文節數</label>
<input id="verseRef" placeholder="例如：約翰福音 3:8">
</div>
<div class="field">
<label for="verseText">經文內容（手動貼上）</label>
<textarea id="verseText" placeholder="在這裡貼上或輸入經文……"></textarea>
</div>

<div class="section-head"><strong><span class="num">04</span>運用</strong></div>
<div class="field">
<label for="application">在生活中的實踐</label>
<textarea id="application" placeholder="這段經文可以如何應用在我的生活中？"></textarea>
</div>

<button class="primary" type="submit">儲存靈修紀錄</button>
<button class="secondary hidden" type="button" id="cancelEdit" style="width:100%;margin-top:9px">取消編輯</button>
<p class="notice">登入後，紀錄會儲存在你的 Firebase Firestore 雲端資料庫。</p>
</form>
</main>

<aside class="panel">
<h2>靈修手札</h2>
<p class="sub">過去的讀經與領受</p>
<input class="search" id="search" placeholder="搜尋書卷或總標題…">
<div id="entries"><div class="empty">登入後載入你的靈修紀錄。</div></div>
</aside>
</div>
</section>

<section id="planView" class="hidden">
<div class="panel">
<h2>讀經計畫</h2>
<p class="sub">安排每天的讀經範圍，並記下完成進度。</p>
<div class="twocol">
<div class="field">
<label for="planDate">日期</label>
<input id="planDate" type="date">
</div>
<div class="field">
<label for="planReading">讀經範圍</label>
<input id="planReading" placeholder="例如：創世記 1–3 章">
</div>
</div>
<button class="add" id="addPlan" type="button">＋ 新增讀經項目</button>
<div class="section-head">
<strong>我的讀經進度</strong>
<span class="sub" id="progressText" style="margin:0">0 / 0 已完成</span>
</div>
<div class="plan-head"><span>日期</span><span>讀經範圍</span><span>完成</span><span></span></div>
<div id="plans"><div class="empty">登入後即可建立讀經計畫。</div></div>
</div>
</section>
</div>

<div id="viewModal" class="modal hidden">
<div class="modal-card">
<button class="close" id="closeModal">×</button>
<h2 id="modalTitle">靈修紀錄</h2>
<div id="modalContent" class="modal-content"></div>
</div>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import { getAuth, GoogleAuthProvider, signInWithPopup, signOut, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
import { getFirestore, collection, addDoc, getDocs, doc, updateDoc, deleteDoc, query, orderBy, serverTimestamp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

/* 請將下方設定換成自己的 Firebase Web App 設定 */
const firebaseConfig = {
apiKey: "YOUR_API_KEY",
authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
projectId: "YOUR_PROJECT_ID",
storageBucket: "YOUR_PROJECT_ID.appspot.com",
messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
appId: "YOUR_APP_ID"
};

const $ = id => document.getElementById(id);
const statusEl = $("status");

let auth, db, currentUser = null;
let records = [], plans = [], editing = null;
let firebaseReady = false;

function setStatus(message,type=""){
statusEl.textContent = message;
statusEl.className = "status " + type;
}

function esc(s){
return String(s??"").replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
}[c]));
}

function today(){
const d = new Date();
return new Date(d.getTime()-d.getTimezoneOffset()*60000).toISOString().slice(0,10);
}

$("date").value = today();
$("planDate").value = today();

function addSegment(data={}){
const box = document.createElement("div");
box.className = "segment";

box.innerHTML = `
<div class="segment-top">
<b>次標題</b>
<button type="button" class="remove">移除此段</button>
</div>
<div class="field" style="margin:0">
<label>次標題／經文範圍</label>
<input class="seg-title" placeholder="例如：V1-9 尼哥德慕請教耶穌" value="${esc(data.title||"")}">
</div>`;

box.querySelector(".remove").onclick = ()=>box.remove();
$("segments").appendChild(box);
}

$("addSegment").onclick = ()=>addSegment();
addSegment();

function resetForm(){
$("devForm").reset();
$("date").value = today();
$("segments").innerHTML = "";
addSegment();
editing = null;
$("formHeading").textContent = "新增靈修紀錄";
$("cancelEdit").classList.add("hidden");
}

$("cancelEdit").onclick = resetForm;

function requireLogin(){
if(!currentUser){
setStatus("請先使用 Google 登入，才能讀取或儲存雲端資料。","error");
return false;
}
return true;
}

async function loadData(){
if(!currentUser)return;

try{
const rq = query(
collection(db,"users",currentUser.uid,"records"),
orderBy("date","desc")
);
const pq = query(
collection(db,"users",currentUser.uid,"plans"),
orderBy("date","asc")
);

const [rs,ps] = await Promise.all([getDocs(rq),getDocs(pq)]);

records = rs.docs.map(d=>({id:d.id,...d.data()}));
plans = ps.docs.map(d=>({id:d.id,...d.data()}));

renderEntries();
renderPlans();

setStatus("已登入："+(currentUser.displayName||currentUser.email)+"｜雲端同步已連線","ok");
}catch(err){
console.error(err);
setStatus("讀取雲端資料失敗："+err.message,"error");
}
}

function renderEntries(){
const q = $("search").value.toLowerCase();

const list = records.filter(r=>
(r.title+" "+r.reading+" "+r.date).toLowerCase().includes(q)
);

$("entries").innerHTML = list.length
? list.map(r=>`
<article class="entry">
<div class="entry-date">${esc(r.date)} · ${esc(r.reading)}</div>
<h3>${esc(r.title)}</h3>
<p>${(r.segments||[]).length} 個查經段落 · ${esc(r.version)}</p>
<div class="entry-actions">
<button data-action="view" data-id="${esc(r.id)}">閱讀</button>
<button data-action="edit" data-id="${esc(r.id)}">編輯</button>
<button data-action="delete" data-id="${esc(r.id)}">刪除</button>
</div>
</article>`).join("")
: '<div class="empty">目前沒有靈修紀錄。</div>';
}

$("search").addEventListener("input",renderEntries);

$("devForm").addEventListener("submit",async e=>{
e.preventDefault();
if(!requireLogin())return;

const data = {
date:$("date").value,
reading:$("reading").value.trim(),
version:$("version").value,
title:$("title").value.trim(),
segments:[...document.querySelectorAll(".seg-title")]
.map(x=>x.value.trim()).filter(Boolean),
verseRef:$("verseRef").value.trim(),
verseText:$("verseText").value.trim(),
application:$("application").value.trim(),
updatedAt:serverTimestamp()
};

if(!data.segments.length){
alert("請至少新增一個次標題");
return;
}

try{
if(editing){
await updateDoc(doc(db,"users",currentUser.uid,"records",editing),data);
}else{
data.createdAt = serverTimestamp();
await addDoc(collection(db,"users",currentUser.uid,"records"),data);
}

await loadData();
resetForm();
alert("靈修紀錄已儲存至雲端！");
}catch(err){
console.error(err);
setStatus("儲存失敗："+err.message,"error");
}
});

$("entries").addEventListener("click",async e=>{
const b = e.target.closest("button[data-action]");
if(!b||!requireLogin())return;

const r = records.find(x=>x.id===b.dataset.id);
if(!r)return;

if(b.dataset.action==="view"){
$("modalTitle").textContent = r.title;
$("modalContent").textContent =
`日期：${r.date}
讀經範圍：${r.reading}
聖經版本：${r.version}

次標題
${(r.segments||[]).join("\n")}

經文節數：${r.verseRef||""}
${r.verseText||""}

生活中的實踐
${r.application||""}`;

$("viewModal").classList.remove("hidden");

}else if(b.dataset.action==="edit"){
editing = r.id;
$("date").value = r.date||today();
$("reading").value = r.reading||"";
$("version").value = r.version||"和合本";
$("title").value = r.title||"";
$("verseRef").value = r.verseRef||"";
$("verseText").value = r.verseText||"";
$("application").value = r.application||"";

$("segments").innerHTML = "";
(r.segments||[]).forEach(s=>addSegment({title:s}));

$("formHeading").textContent = "編輯靈修紀錄";
$("cancelEdit").classList.remove("hidden");
window.scrollTo({top:0,behavior:"smooth"});

}else if(b.dataset.action==="delete"&&confirm("確定刪除這篇靈修紀錄嗎？")){
try{
await deleteDoc(doc(db,"users",currentUser.uid,"records",r.id));
await loadData();
}catch(err){
setStatus("刪除失敗："+err.message,"error");
}
}
});

$("closeModal").onclick = ()=>$("viewModal").classList.add("hidden");

$("viewModal").addEventListener("click",e=>{
if(e.target===$("viewModal"))$("viewModal").classList.add("hidden");
});

function renderPlans(){
const done = plans.filter(p=>p.done).length;
$("progressText").textContent = `${done} / ${plans.length} 已完成`;

$("plans").innerHTML = plans.length
? plans.map(p=>`
<div class="plan-row" data-id="${esc(p.id)}">
<input type="date" class="p-date" value="${esc(p.date||"")}">
<input type="text" class="p-reading" value="${esc(p.reading||"")}" placeholder="讀經範圍">
<label><input type="checkbox" class="p-done" ${p.done?"checked":""}> 完成</label>
<button type="button" class="p-delete" aria-label="刪除">×</button>
</div>`).join("")
: '<div class="empty">尚未新增讀經項目。</div>';
}

$("addPlan").onclick = async()=>{
if(!requireLogin())return;

const date = $("planDate").value;
const reading = $("planReading").value.trim();

if(!date||!reading){
alert("請先填寫日期和讀經範圍。");
return;
}

try{
await addDoc(collection(db,"users",currentUser.uid,"plans"),{
date,reading,done:false,createdAt:serverTimestamp()
});
$("planReading").value = "";
await loadData();
}catch(err){
setStatus("新增讀經計畫失敗："+err.message,"error");
}
};

$("plans").addEventListener("change",async e=>{
const row = e.target.closest(".plan-row");
if(!row||!requireLogin())return;

const p = plans.find(x=>x.id===row.dataset.id);
if(!p)return;

const update = {};

if(e.target.classList.contains("p-done"))update.done = e.target.checked;
if(e.target.classList.contains("p-date"))update.date = e.target.value;
if(e.target.classList.contains("p-reading"))update.reading = e.target.value;

try{
await updateDoc(doc(db,"users",currentUser.uid,"plans",p.id),update);
await loadData();
}catch(err){
setStatus("更新讀經計畫失敗："+err.message,"error");
}
});

$("plans").addEventListener("click",async e=>{
if(!e.target.classList.contains("p-delete"))return;
if(!requireLogin())return;

const row = e.target.closest(".plan-row");
if(!row)return;

if(confirm("確定刪除這個讀經項目嗎？")){
try{
await deleteDoc(doc(db,"users",currentUser.uid,"plans",row.dataset.id));
await loadData();
}catch(err){
setStatus("刪除失敗："+err.message,"error");
}
}
});

document.querySelectorAll(".tab").forEach(btn=>{
btn.onclick = ()=>{
document.querySelectorAll(".tab").forEach(x=>
x.classList.toggle("active",x===btn)
);
$("journalView").classList.toggle("hidden",btn.dataset.tab!=="journal");
$("planView").classList.toggle("hidden",btn.dataset.tab!=="plan");
};
});

$("authBtn").onclick = async()=>{
if(!firebaseReady){
setStatus("尚未設定 Firebase，請先填入自己的 firebaseConfig。","error");
return;
}

try{
if(currentUser){
await signOut(auth);
}else{
await signInWithPopup(auth,new GoogleAuthProvider());
}
}catch(err){
console.error(err);
setStatus("Google 登入失敗："+err.message,"error");
}
};

const configured =
firebaseConfig.apiKey!=="YOUR_API_KEY" &&
firebaseConfig.projectId!=="YOUR_PROJECT_ID" &&
firebaseConfig.appId!=="YOUR_APP_ID";

if(configured){
try{
const app = initializeApp(firebaseConfig);
auth = getAuth(app);
db = getFirestore(app);
firebaseReady = true;

onAuthStateChanged(auth,async user=>{
currentUser = user;
$("authBtn").textContent = user?"登出":"Google 登入";

if(user){
await loadData();
}else{
records = [];
plans = [];
renderEntries();
renderPlans();
setStatus("尚未登入。請使用 Google 登入以存取你的雲端資料。");
}
});

}catch(err){
setStatus("Firebase 初始化失敗："+err.message,"error");
}
}else{
setStatus("程式已備妥 Google 登入與 Firestore 雲端功能，但尚未填入 Firebase 專案設定。","error");
}

function renderPlansInitial(){
$("plans").innerHTML = '<div class="empty">登入後即可建立讀經計畫。</div>';
$("progressText").textContent = "0 / 0 已完成";
}
renderPlansInitial();
</script>
</body>
</html>

