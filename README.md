<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Chit Picker – 10 Groups of 4</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f6f3ec;--card:#fffdf8;--ink:#2a2620;--muted:#7a7366;--line:#e2dccd;--accent:#c4552d;--accent2:#2d6a5a;--chit:#f3e3b3;--chit-ln:#d9c27c;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1c1a17;--card:#26231f;--ink:#f1ece2;--muted:#a39b8c;--line:#3a352e;--accent:#ee8a5f;--accent2:#6cc3ab;--chit:#4a4128;--chit-ln:#7a6a3a}}
:root[data-theme="dark"]{--bg:#1c1a17;--card:#26231f;--ink:#f1ece2;--muted:#a39b8c;--line:#3a352e;--accent:#ee8a5f;--accent2:#6cc3ab;--chit:#4a4128;--chit-ln:#7a6a3a}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:Georgia,"Times New Roman",serif;line-height:1.4}
main{max-width:1100px;margin:0 auto;padding:20px 16px 40px}
h1{font-size:clamp(1.6rem,4vw,2.3rem);margin:0 0 4px}
.sub{color:var(--muted);margin:0 0 18px;font-family:system-ui,sans-serif;font-size:.95rem}
.bar{display:flex;gap:10px;flex-wrap:wrap;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px;margin-bottom:16px}
.bar input{flex:1 1 200px;min-width:0;padding:12px 14px;font-size:1rem;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink);font-family:system-ui,sans-serif}
button{font-family:system-ui,sans-serif;font-size:.95rem;border:0;border-radius:10px;padding:12px 16px;cursor:pointer;background:var(--accent);color:#fff;font-weight:600}
button.ghost{background:transparent;color:var(--muted);border:1px solid var(--line)}
.stat{font-family:system-ui,sans-serif;font-size:.9rem;color:var(--muted);margin-left:auto}
.layout{display:grid;grid-template-columns:1fr;gap:18px}
@media(min-width:900px){.layout{grid-template-columns:1.1fr 1fr}}
h2{font-size:1.1rem;margin:0 0 10px}
.chits{display:grid;grid-template-columns:repeat(auto-fill,minmax(64px,1fr));gap:10px}
.chit{aspect-ratio:1;border-radius:8px;background:var(--chit);border:1px solid var(--chit-ln);color:var(--ink);font-family:Georgia,serif;font-size:1.1rem;display:flex;align-items:center;justify-content:center;position:relative;padding:0;font-weight:400;transition:transform .15s}
.chit:hover:not(:disabled){transform:translateY(-3px) rotate(-2deg)}
.chit::before{content:"";position:absolute;inset:0;border-radius:8px;background:linear-gradient(135deg,transparent 50%,rgba(0,0,0,.08) 50%);clip-path:polygon(100% 0,100% 100%,0 100%)}
.chit:disabled{opacity:.25;cursor:default;background:transparent;border-style:dashed}
.groups{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px}
.g{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:10px}
.g.full{border-color:var(--accent2)}
.g h3{margin:0 0 6px;font-size:.95rem;display:flex;justify-content:space-between;font-family:system-ui,sans-serif}
.g h3 span{color:var(--muted);font-weight:400}
.g.full h3 span{color:var(--accent2);font-weight:600}
.g ul{list-style:none;margin:0;padding:0;font-family:system-ui,sans-serif;font-size:.9rem}
.g li{padding:3px 0;border-top:1px dashed var(--line);min-height:24px}
.g li.empty{color:var(--line)}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.55);display:none;align-items:center;justify-content:center;z-index:20;padding:16px}
.modal.on{display:flex}
.pop{background:var(--card);border-radius:20px;padding:28px 36px;text-align:center;max-width:340px;width:100%;animation:pop .35s}
@keyframes pop{from{transform:scale(.6) rotate(-6deg);opacity:0}to{transform:none;opacity:1}}
.pop .who{font-family:system-ui,sans-serif;color:var(--muted)}
.pop .num{font-size:5.5rem;font-weight:700;color:var(--accent);line-height:1.1}
.pop .lab{margin-bottom:16px}
.msg{font-family:system-ui,sans-serif;font-size:.9rem;color:var(--accent);min-height:1.2em;width:100%}
</style>
</head>
<body>
<main>
<h1>Chit Picker</h1>
<p class="sub">40 chits · groups 1 to 10 · four chits for each number. Enter your name, then tap any chit.</p>

<div class="bar">
  <input id="name" placeholder="Student name" autocomplete="off" maxlength="30">
  <button class="ghost" id="reset">Reset all</button>
  <span class="stat" id="stat"></span>
  <div class="msg" id="msg"></div>
</div>

<div class="layout">
  <section>
    <h2>Chit box</h2>
    <div class="chits" id="chits"></div>
  </section>
  <section>
    <h2>Groups</h2>
    <div class="groups" id="groups"></div>
  </section>
</div>
</main>

<div class="modal" id="modal"><div class="pop">
  <div class="who" id="who"></div>
  <div class="lab">you are in group</div>
  <div class="num" id="num"></div>
  <button id="ok">Done</button>
</div></div>

<script>
var KEY="chitpicker-v1", G=10, PER=4, N=G*PER;
var S=load()||fresh();

function shuffle(a){for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1));var t=a[i];a[i]=a[j];a[j]=t}return a}
function fresh(){var d=[];for(var g=1;g<=G;g++)for(var k=0;k<PER;k++)d.push(g);return{deck:shuffle(d),picked:{}}}
function load(){try{var v=JSON.parse(localStorage.getItem(KEY));if(v&&v.deck&&v.deck.length===N)return v}catch(e){}return null}
function save(){try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}}

var $=function(i){return document.getElementById(i)};

function render(){
  var c=$("chits");c.innerHTML="";
  for(var i=0;i<N;i++){
    var b=document.createElement("button");
    b.className="chit";b.dataset.i=i;
    if(S.picked[i]){b.disabled=true;b.textContent="✓"}else b.textContent=i+1;
    b.setAttribute("aria-label","Chit "+(i+1));
    c.appendChild(b);
  }
  var members={};for(var g=1;g<=G;g++)members[g]=[];
  Object.keys(S.picked).forEach(function(i){members[S.deck[i]].push(S.picked[i])});
  var gr=$("groups");gr.innerHTML="";
  for(g=1;g<=G;g++){
    var m=members[g],d=document.createElement("div");
    d.className="g"+(m.length===PER?" full":"");
    var li="";for(var k=0;k<PER;k++)li+=m[k]?"<li>"+esc(m[k])+"</li>":"<li class='empty'>—</li>";
    d.innerHTML="<h3>Group "+g+"<span>"+m.length+"/"+PER+"</span></h3><ul>"+li+"</ul>";
    gr.appendChild(d);
  }
  var left=N-Object.keys(S.picked).length;
  $("stat").textContent=left+" chits left";
}
function esc(s){return s.replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}

$("chits").addEventListener("click",function(e){
  var b=e.target.closest(".chit");if(!b||b.disabled)return;
  var name=$("name").value.trim();
  if(!name){$("msg").textContent="Please enter your name first.";$("name").focus();return}
  $("msg").textContent="";
  var i=+b.dataset.i;
  S.picked[i]=name;save();
  $("who").textContent=name;$("num").textContent=S.deck[i];
  $("modal").classList.add("on");
  $("name").value="";
  render();
});
$("ok").onclick=function(){$("modal").classList.remove("on");$("name").focus()};
$("reset").onclick=function(){
  if($("reset").dataset.sure){S=fresh();save();render();delete $("reset").dataset.sure;$("reset").textContent="Reset all";return}
  $("reset").dataset.sure=1;$("reset").textContent="Tap again to confirm";
  setTimeout(function(){delete $("reset").dataset.sure;$("reset").textContent="Reset all"},3000);
};
$("name").addEventListener("keydown",function(e){if(e.key==="Enter")$("msg").textContent="Now tap a chit."});
render();
</script>
const firebaseConfig = {
  apiKey: "AIzaSyA3MskeGk4h0wg6xMUJeZyQ8eKfgg8DpfI",
  authDomain: "chit-picker-3b909.firebaseapp.com",
  databaseURL: "https://chit-picker-3b909-default-rtdb.firebaseio.com",
  projectId: "chit-picker-3b909",
  storageBucket: "chit-picker-3b909.firebasestorage.app",
  messagingSenderId: "155323354502",
  appId: "1:155323354502:web:4175bb4062c23887aff007"
};
</body>
</html>
