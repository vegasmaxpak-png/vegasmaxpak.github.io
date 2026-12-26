[index.html](https://github.com/user-attachments/files/36856342/index.html)
[wintersatellitemap.html](https://github.com/user-attachments/files/36855979/wintersatellitemap.html)
# vegasmaxpak.github.io<!doctype html>
<html lang="en"><head><meta charset="utf-8"><!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Winter 2027 satellite class map</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Roboto+Slab:wght@400;700&display=swap" rel="stylesheet">
<style>
html,body{height:100%;margin:0;font:15px system-ui,sans-serif}
body{display:flex;flex-direction:column}
nav{padding:8px;background:#154733}
button{font:inherit;margin-right:4px;padding:5px 12px;border:0;border-radius:16px;background:#fff;color:#10251b}
button.on{background:#fee123}
#map{flex:1}
.pin{background:#fee123;border:3px solid #154733;border-radius:50%;color:#10251b;font-weight:700;text-align:center;line-height:28px}
#plan{padding:8px 14px;max-height:35%;overflow:auto;background:#fff;color:#10251b;line-height:1.6}
*,.leaflet-container,.leaflet-tooltip,.leaflet-popup-content{font-family:"Roboto Slab",Rockwell,serif!important}
:root{color-scheme:dark}
body,#plan{background:#1e1f22;color:#e4e6e3}
nav{background:#26282b;border-bottom:2px solid #5fae7f}
button{background:#34373b;color:#e4e6e3}
button.on{background:#5fae7f;color:#14161a}
#plan{border-top:2px solid #5fae7f}
.pin{background:#26282b;color:#e4e6e3;border:2px solid #5fae7f}
.leaflet-tooltip,.leaflet-popup-content-wrapper,.leaflet-popup-tip,.leaflet-bar a,.leaflet-container .leaflet-control-attribution{background:#26282b;color:#e4e6e3;border-color:#44484d}
.leaflet-tooltip:before{display:none}
.leaflet-container a{color:#8fd3a8}
main{flex:1;display:flex;min-height:0}
#map{flex:3;min-width:0;min-height:0}
#plan{flex:1;min-width:0;max-height:none;overflow:auto;box-sizing:border-box;border-top:0;border-left:2px solid #5fae7f;font-size:13px}
button{font-size:19px}
#plan .day{display:block;font-size:26px;font-weight:700;color:#8fd3a8;margin-top:8px}
#plan .t{display:block;font-size:19px;font-weight:700;margin-top:10px;line-height:1.3}
@media(max-width:700px){main{flex-direction:column}#plan{border-left:0;border-top:2px solid #5fae7f}}
#side{flex:1;min-width:0;display:flex;flex-direction:column;border-left:2px solid #5fae7f}
.tabs{padding:8px}.tabs button{font-size:15px;margin-bottom:6px}
#plan,#todo{flex:1;overflow:auto;border:0;padding:8px 14px}
#todo[hidden],#plan[hidden]{display:none}
input,select{font:inherit;background:#34373b;color:#e4e6e3;border:1px solid #5fae7f;border-radius:6px;padding:5px;margin:0 0 6px;max-width:100%}
#tasks{list-style:none;padding:0}#tasks li{margin-bottom:8px}
summary{cursor:pointer;font-weight:700;font-size:16px;color:#8fd3a8;margin-top:10px}
@media(max-width:700px){#side{border-left:0;border-top:2px solid #5fae7f}}
.item{margin:12px 0}.item b{display:block;font-size:19px}small{display:block;opacity:.7;font-size:11px}
details{background:#26282b;border-radius:8px;padding:6px 10px;margin:10px 0}summary{margin:0}
input[type=range]{width:100%;padding:0}
#bar{flex:0 0 10px;background:#5fae7f;cursor:col-resize;touch-action:none}
#side{border:0}
@media(max-width:700px){#bar{cursor:row-resize}}
#editor{background:#26282b;border-radius:8px;padding:10px;margin:0 8px;overflow:auto;max-height:60%}
#editor[hidden]{display:none}#editor input:not([type=checkbox]){width:100%;box-sizing:border-box}
.item button{font-size:12px;padding:2px 8px;margin-top:4px}
.row{display:flex;align-items:flex-start;gap:8px}.row>.item{flex:1;min-width:0}
details.menu{background:none;padding:0;margin:8px 0;text-align:right}.menu summary{list-style:none;font-size:24px;padding:0 6px}.menu summary::-webkit-details-marker{display:none}
.menu button{display:block;font-size:13px;margin:4px 0 0 auto}
#long{flex:1;overflow:auto;padding:8px 14px}#long[hidden]{display:none}#long input{width:100%;box-sizing:border-box}
#set{flex:1;overflow:auto;padding:8px 14px}#set[hidden]{display:none}#set input{width:56px;height:34px;padding:2px;vertical-align:middle}
body,#plan,#side{background:var(--bg,#1e1f22)}
nav,#bar{border-color:var(--accent,#5fae7f)}
#bar,button.on{background:var(--accent,#5fae7f)}
#plan .day,summary,.leaflet-container a{color:var(--accent,#8fd3a8)}
input,select{border-color:var(--accent,#5fae7f)}
.pin{background:var(--icon,#26282b);border-color:var(--accent,#5fae7f)}
details:not(.menu),#editor{color:#e4e6e3}
#gList input:not([type=color]){width:45%}.grp{border-left:5px solid var(--g);padding-left:8px}.grp b{color:var(--g)}
.dot{width:28px;height:28px;border-radius:50%;border:2px solid #fff;color:#fff;font-weight:700;text-align:center;line-height:28px;text-shadow:0 0 3px #000}
</style></head><body>
<nav></nav><main><div id="map"></div><div id="bar" role="separator" tabindex="0" aria-label="Drag to resize map" title="Drag to resize"></div><aside id="side">
<div class="tabs"><button id="tabS" class="on">Schedule</button> <button id="tabT">To do</button> <button id="tabL">Long term</button> <button id="tabG" aria-label="Settings" title="Settings">⚙️</button>
<select id="week" aria-label="Week"></select>
</div>
<div id="editor" hidden>
<input id="eName" placeholder="Name (class, work, errand)"><input id="ePlace" placeholder="Building and room">
<label>Group <select id="eGroup"></select></label><div id="eDays"></div>
<label>Start <input type="time" id="eStart"></label><label>End <input type="time" id="eEnd"></label>
<input id="eNote" placeholder="Small note, e.g. Leave home 9:20">
<p id="ePin"></p><button id="ePick">Place pin on map</button> <button id="eSave">Save</button> <button id="eCancel">Cancel</button></div>
<section id="plan"></section>
<section id="set" hidden>
<p><label>Background <input type="color" data-k="bg"></label></p>
<p><b>Groups</b><br><small>A group’s color applies to its map pins and schedule items. Click a route line on the map to recolor it.</small></p>
<div id="gList"></div><input id="gName" placeholder="New group name"> <input type="color" id="gColor" value="#a855f7" aria-label="New group color"> <button id="gAdd">Add group</button><p></p>
<button id="sReset">Reset background and route colors</button></section>
<section id="todo" hidden><input id="text" placeholder="What needs doing?">
<select id="kind"><option>Homework</option><option>Errands</option><option>Other</option></select>
<select id="due"><option>Mon</option><option>Tue</option><option>Wed</option><option>Thu</option><option>Fri</option><option>Sat</option><option>Sun</option></select>
<button id="add">Add task</button><p id="saveNote"></p><ul id="tasks"></ul></section>
<section id="long" hidden><input id="lText" placeholder="Long term task or goal"><label>Target date <input type="date" id="lDate"></label><input id="lNote" placeholder="Notes">
<button id="lSave">Add task</button> <button id="lCancel" hidden>Cancel</button><div id="lList"></div></section></aside></main>
<script>
const DEFAULTS=[
{name:"EC 313 Macro Theory",place:"Jaqua 101",days:["Mon","Wed"],start:"10:00",end:"11:50",note:"Leave home 9:20",at:[44.04590,-123.06857]},
{name:"LAW 102 Criminal Law",place:"Law 175",days:["Mon","Wed"],start:"18:00",end:"19:50",note:"Leave for class 5:45",at:[44.04290,-123.06929]},
{name:"EC 333 Resource & Env. Econ",place:"Straub 245",days:["Tue","Thu"],start:"12:00",end:"13:20",note:"Leave home 11:30",at:[44.04387,-123.07300]},
{name:"EC 320 Econometrics I",place:"Knight Library 101",days:["Tue","Thu"],start:"14:00",end:"15:20",note:"Leave Straub by 1:50",at:[44.04319,-123.07773]}];
const map=L.map("map");
L.tileLayer("https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",{maxZoom:19,attribution:"Imagery: Esri, Maxar, Earthstar Geographics | Routes: FOSSGIS OSRM, © OpenStreetMap contributors"}).addTo(map);
const layer=L.layerGroup().addTo(map),nav=document.querySelector("nav");
const home=[44.03909,-123.05380],car=[44.03919,-123.07520];
const cache={};
const COLORS=["#ff2d2d","#ff8c00","#ffe600","#22c55e","#2f7bff","#a855f7"];
const NAMES=["Red","Orange","Yellow","Green","Blue","Violet"];
async function route(server,mode,p,color,weight,key){
const run=current;
const url=`https://routing.openstreetmap.de/${server}/route/v1/${mode}/${p.map(q=>q[1]+","+q[0]).join(";")}?overview=full&geometries=geojson`;
const line=L.polyline(p,{color,weight,opacity:.95,lineJoin:"round",lineCap:"round",dashArray:"4 10"}).addTo(layer);
const hit=L.polyline(p,{weight:16,opacity:0}).addTo(layer),box=document.createElement("label"),pick=document.createElement("input");
pick.type="color";pick.value=color;box.append("Line color ",pick);
pick.oninput=()=>{legs[key]=pick.value;line.setStyle({color:pick.value});try{localStorage.setItem("uoLegs",JSON.stringify(legs))}catch(e){}};
hit.bindPopup(box);
try{
if(!cache[url]){const d=await (await fetch(url)).json();cache[url]=d.routes[0].geometry.coordinates.map(q=>[q[1],q[0]]);}
if(run==current){line.setLatLngs(cache[url]);hit.setLatLngs(cache[url]);line.setStyle({dashArray:null});}
}catch(e){if(run==current&&!document.getElementById("warn"))document.getElementById("plan").insertAdjacentHTML("afterbegin","<b id='warn'>Street routing didn’t load, so dotted lines are straight.</b><br>");}
}

let current=0,day="All",tasks=[],colors={};
let legs={},groups=[{id:"class",name:"Class",color:"#2e8b57"},{id:"work",name:"Work",color:"#2f7bff"},{id:"errand",name:"Errand",color:"#d9730d"}];
try{legs=JSON.parse(localStorage.getItem("uoLegs"))||{};groups=JSON.parse(localStorage.getItem("uoGroups"))||groups}catch(e){}
const group=e=>groups.find(g=>g.id==e.group)||groups[0];
try{colors=JSON.parse(localStorage.getItem("uoColors"))||{}}catch(e){}
const $=i=>document.getElementById(i);
const WEEKS=[1,2,3,4,5,6,7,8,9,10].map(n=>"Week "+n).concat("Finals week");
$("week").innerHTML=WEEKS.map(w=>`<option>${w}</option>`).join("");
try{tasks=JSON.parse(localStorage.getItem("uoTasks"))||[]}catch(e){}
tasks.forEach(t=>t.week=t.week||"Week 1");
const esc=t=>t.replace(/[&<>]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;"}[c]));
const item=(time,name,leave)=>`<div class="item"><b>${time}</b>${name}${leave?`<small>${leave}</small>`:""}</div>`;
const menu=i=>`<details class="menu"><summary aria-label="Options">⋮</summary><button data-edit="${i}">Edit</button><button data-remove="${i}">Delete</button></details>`;
const DAYS=["Mon","Tue","Wed","Thu","Fri"];
let events=DEFAULTS;
try{events=JSON.parse(localStorage.getItem("uoEvents"))||DEFAULTS}catch(e){}
const mins=t=>+t.slice(0,2)*60+ +t.slice(3);
const clock=m=>`${(Math.floor(m/60)+11)%12+1}:${String(m%60).padStart(2,"0")} ${m<720?"AM":"PM"}`;
const on=d=>events.map((e,i)=>({...e,i})).filter(e=>e.days.includes(d)).sort((a,b)=>mins(a.start)-mins(b.start));
function free(label,days){
const mine=tasks.filter(t=>!t.done&&t.week==$("week").value&&days.includes(t.due));
const body=["Homework","Errands","Other"].map(k=>{const l=mine.filter(t=>t.kind==k);return l.length?`<p><strong>${k}</strong><br>${l.map(t=>t.due+": "+esc(t.text)).join("<br>")}</p>`:""}).join("");
return `<details><summary>${label}</summary>${body||"<p>No tasks yet.</p>"}</details>`;
}
function renderPlan(){
if($("week").value=="Finals week"){$("plan").innerHTML="<p>Finals times differ from class times. Check the registrar’s final exam schedule.</p>"+free("Finals week tasks",[...DAYS,"Sat","Sun"]);return;}
const groups={};
(day=="All"?DAYS:[day]).forEach(d=>{const k=on(d).map(e=>e.i).join();(groups[k]=groups[k]||[]).push(d)});
$("plan").innerHTML='<button id="new">+ Add to schedule</button>'+Object.values(groups).map(ds=>{
const l=on(ds[0]);let h=`<b class="day">${ds.join(" / ")}</b>`,gap=false,end=0;
l.forEach(e=>{const s=mins(e.start);if(end&&s-end>=90){h+=free(`Free ${clock(end)} to ${clock(s)}`,ds);gap=true}end=Math.max(end,mins(e.end));
h+=`<div class="row grp" style="--g:${group(e).color}">`+item(`${clock(s)} to ${clock(mins(e.end))}`,`${esc(e.name)}, ${esc(e.place)}`,esc(e.note))+menu(e.i)+`</div>`});
return gap?h:h+free("Tasks",ds)}).join("");
}
function render(){
$("tasks").innerHTML=tasks.map((t,i)=>t.week!=$("week").value?"":`<li><input type="checkbox" data-i="${i}" ${t.done?"checked":""}> ${t.done?"<s>":""}${esc(t.text)}${t.done?"</s>":""} (${t.kind}, ${t.due}) <button data-del="${i}" aria-label="Delete task">×</button></li>`).join("");
renderPlan();
}
function save(){try{localStorage.setItem("uoTasks",JSON.stringify(tasks))}catch(e){$("saveNote").textContent="This browser isn’t saving tasks."}render()}
function show(d){
day=d;current++;layer.clearLayers();
const list=d=="All"?events:on(d);
list.filter(e=>e.at).forEach((e,i)=>L.marker(e.at,{icon:L.divIcon({className:"",html:`<div class="dot" style="background:${group(e).color}">${i+1}</div>`,iconSize:[32,32]})})
.bindTooltip(esc(e.name.split(" ").slice(0,2).join(" ")),{permanent:true,direction:"bottom",offset:[0,14]})
.bindPopup(`<b>${esc(e.name)}</b><br>${esc(e.place)}`).addTo(layer));
[[home,"Home"],[car,"Parking"]].forEach(p=>L.circleMarker(p[0],{radius:8,color:"#fff",fillColor:"#5fae7f",fillOpacity:1}).bindTooltip(p[1],{permanent:true,direction:"top"}).addTo(layer));
const pts=list.filter(e=>e.at).map(e=>e.at);
map.invalidateSize();map.fitBounds([home,car,...pts],{padding:[50,50],maxZoom:18});
if(d!="All"&&pts.length){const stops=[home,car,...pts,car];stops.slice(1).forEach((p,i)=>route(i?"routed-foot":"routed-car",i?"foot":"driving",[stops[i],p],legs[day+i]||COLORS[i%6],Math.max(3,7-i),day+i));}
[...nav.children].forEach(b=>b.className=b.textContent==d?"on":"");
render();
}
["All",...DAYS].forEach(d=>{const b=document.createElement("button");b.textContent=d;b.onclick=()=>show(d);nav.append(b)});
let editing=-1,pin=null,picking=false,temp=null;
$("eDays").innerHTML=DAYS.map(d=>`<label><input type="checkbox" value="${d}">${d} </label>`).join("");
const boxes=()=>[...$("eDays").querySelectorAll("input")];
function setPin(at){pin=at;if(temp)temp.remove();temp=at?L.circleMarker(at,{radius:10,color:"#a855f7"}).addTo(map):null;$("ePin").textContent=at?"Pin set.":"No pin yet (optional)."}
function open(i){editing=i;const e=events[i]||{name:"",place:"",days:day=="All"?[]:[day],start:"",end:"",note:""};
$("eName").value=e.name;$("ePlace").value=e.place;$("eStart").value=e.start;$("eEnd").value=e.end;$("eNote").value=e.note;
$("eGroup").innerHTML=groups.map(g=>`<option value="${g.id}">${esc(g.name).replace(/"/g,"&quot;")}</option>`).join("");$("eGroup").value=group(e).id;
boxes().forEach(b=>b.checked=e.days.includes(b.value));setPin(e.at||null);$("editor").hidden=false}
function close(){$("editor").hidden=true;picking=false;if(temp)temp.remove();temp=null}
function keep(){close();show(day);try{localStorage.setItem("uoEvents",JSON.stringify(events))}catch(e){alert("This browser isn’t saving your changes.")}}
$("plan").onclick=e=>{const t=e.target;if(t.id=="new")open(-1);else if(t.dataset.edit!==undefined)open(+t.dataset.edit);else if(t.dataset.remove!==undefined&&sure(t)){events=events.filter((x,i)=>i!=+t.dataset.remove);keep()}};
$("ePick").onclick=()=>{picking=true;$("ePin").textContent="Now click the spot on the map."};
map.on("click",e=>{if(picking){picking=false;setPin([e.latlng.lat,e.latlng.lng])}});
$("eCancel").onclick=close;
$("eSave").onclick=()=>{const n={name:$("eName").value.trim(),place:$("ePlace").value.trim(),days:boxes().filter(b=>b.checked).map(b=>b.value),start:$("eStart").value,end:$("eEnd").value,note:$("eNote").value.trim(),at:pin,group:$("eGroup").value};
if(!n.name||!n.days.length||!n.start||!n.end||n.end<=n.start){$("ePin").textContent="Add a name, a day, and an end time after the start.";return}
events=editing<0?[...events,n]:events.map((x,i)=>i==editing?n:x);keep()};
function resize(v){$("map").style.flex=v;$("side").style.flex=100-v;try{localStorage.setItem("uoLayout",v)}catch(e){}map.invalidateSize()}
const bar=$("bar"),clamp=v=>Math.min(85,Math.max(25,v));
bar.onpointerdown=e=>{e.preventDefault();bar.setPointerCapture(e.pointerId)};
bar.onpointermove=e=>{if(!bar.hasPointerCapture(e.pointerId))return;const r=bar.parentElement.getBoundingClientRect();
const tall=matchMedia("(max-width:700px)").matches;
resize(clamp(100*(tall?(e.clientY-r.top)/r.height:(e.clientX-r.left)/r.width)))};
bar.onkeydown=e=>{const step={ArrowLeft:-5,ArrowUp:-5,ArrowRight:5,ArrowDown:5}[e.key];if(step)resize(clamp((parseFloat($("map").style.flexGrow)||75)+step))};
$("week").onchange=render;
$("add").onclick=()=>{const v=$("text").value.trim();if(!v)return;tasks.push({text:v,kind:$("kind").value,due:$("due").value,week:$("week").value});$("text").value="";save()};
$("tasks").onclick=e=>{const d=e.target.dataset;if(d.del!==undefined)tasks.splice(+d.del,1);else if(d.i!==undefined)tasks[+d.i].done=e.target.checked;else return;save()};
function tab(n){[["plan","tabS"],["todo","tabT"],["long","tabL"],["set","tabG"]].forEach(([p,b],k)=>{$(p).hidden=k!=n;$(b).className=k==n?"on":""});if(n)close()}
["tabS","tabT","tabL","tabG"].forEach((b,n)=>$(b).onclick=()=>tab(n));
function sure(b){if(b.dataset.sure)return true;b.dataset.sure=1;b.textContent="Tap again to delete";return false}
let longs=[],li=-1;
try{longs=JSON.parse(localStorage.getItem("uoLong"))||[]}catch(e){}
function reset(){li=-1;$("lText").value=$("lDate").value=$("lNote").value="";$("lSave").textContent="Add task";$("lCancel").hidden=true}
function drawLong(){$("lList").innerHTML=longs.map((t,i)=>`<div class="row"><div class="item"><b>${esc(t.text)}</b>${t.date?"By "+t.date:""}<small>${esc(t.note)}</small></div>${menu(i)}</div>`).join("")}
function keepLong(){reset();drawLong();try{localStorage.setItem("uoLong",JSON.stringify(longs))}catch(e){alert("This browser isn’t saving your changes.")}}
$("lSave").onclick=()=>{const t={text:$("lText").value.trim(),date:$("lDate").value,note:$("lNote").value.trim()};if(!t.text)return;if(li<0)longs.push(t);else longs[li]=t;keepLong()};
$("lCancel").onclick=reset;
$("lList").onclick=e=>{const d=e.target.dataset;if(d.edit!==undefined){li=+d.edit;const t=longs[li];$("lText").value=t.text;$("lDate").value=t.date;$("lNote").value=t.note;$("lSave").textContent="Save";$("lCancel").hidden=false;e.target.closest("details").open=false}
else if(d.remove!==undefined&&sure(e.target)){longs.splice(+d.remove,1);keepLong()}};
drawLong();
const BASE={bg:"#1e1f22",accent:"#5fae7f",icon:"#26282b",route:"#ff8c00"};
const picks=[...document.querySelectorAll("#set [data-k]")];
function light(hex){const n=parseInt(hex.slice(1),16);return (n>>16)*.3+(n>>8&255)*.59+(n&255)*.11>140}
function paint(){const r=document.documentElement.style;
["bg"].forEach(k=>colors[k]?r.setProperty("--"+k,colors[k]):r.removeProperty("--"+k));
const ink=light(colors.bg||BASE.bg)?"#14161a":"#e4e6e3";
[$("side"),$("plan")].forEach(el=>el.style.color=ink);
picks.forEach(p=>p.value=colors[p.dataset.k]||BASE[p.dataset.k])}
function keepColors(){paint();try{localStorage.setItem("uoColors",JSON.stringify(colors))}catch(e){}}
picks.forEach(p=>p.onchange=()=>{colors[p.dataset.k]=p.value;keepColors();show(day)});
$("sReset").onclick=()=>{colors={};legs={};try{localStorage.removeItem("uoLegs")}catch(e){}keepColors();show(day)};
const attr=t=>esc(t).replace(/"/g,"&quot;");
function drawGroups(){$("gList").innerHTML=groups.map((g,i)=>`<p><input data-n="${i}" value="${attr(g.name)}" aria-label="Group name"> <input type="color" data-c="${i}" value="${g.color}" aria-label="Group color"> ${groups.length>1?`<button data-x="${i}">×</button>`:""}</p>`).join("")}
function keepGroups(){try{localStorage.setItem("uoGroups",JSON.stringify(groups))}catch(e){}drawGroups();show(day)}
$("gList").onchange=e=>{const d=e.target.dataset;if(d.n!==undefined)groups[d.n].name=e.target.value.trim()||groups[d.n].name;if(d.c!==undefined)groups[d.c].color=e.target.value;keepGroups()};
$("gList").onclick=e=>{const x=e.target.dataset.x;if(x!==undefined&&sure(e.target)){groups.splice(+x,1);keepGroups()}};
$("gAdd").onclick=()=>{const name=$("gName").value.trim();if(!name)return;groups.push({id:"g"+Date.now(),name,color:$("gColor").value});$("gName").value="";keepGroups()};
drawGroups();
paint();
show("All");
let v=75;try{v=+localStorage.getItem("uoLayout")||75}catch(e){}
resize(Math.min(85,Math.max(25,v)));
</script></body></html>

<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Winter 2027 satellite class map</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Roboto+Slab:wght@400;700&display=swap" rel="stylesheet">
<style>
html,body{height:100%;margin:0;font:15px system-ui,sans-serif}
body{display:flex;flex-direction:column}
nav{padding:8px;background:#154733}
button{font:inherit;margin-right:4px;padding:5px 12px;border:0;border-radius:16px;background:#fff;color:#10251b}
button.on{background:#fee123}
#map{flex:1}
.pin{background:#fee123;border:3px solid #154733;border-radius:50%;color:#10251b;font-weight:700;text-align:center;line-height:28px}
#plan{padding:8px 14px;max-height:35%;overflow:auto;background:#fff;color:#10251b;line-height:1.6}
*,.leaflet-container,.leaflet-tooltip,.leaflet-popup-content{font-family:"Roboto Slab",Rockwell,serif!important}
:root{color-scheme:dark}
body,#plan{background:#1e1f22;color:#e4e6e3}
nav{background:#26282b;border-bottom:2px solid #5fae7f}
button{background:#34373b;color:#e4e6e3}
button.on{background:#5fae7f;color:#14161a}
#plan{border-top:2px solid #5fae7f}
.pin{background:#26282b;color:#e4e6e3;border:2px solid #5fae7f}
.leaflet-tooltip,.leaflet-popup-content-wrapper,.leaflet-popup-tip,.leaflet-bar a,.leaflet-container .leaflet-control-attribution{background:#26282b;color:#e4e6e3;border-color:#44484d}
.leaflet-tooltip:before{display:none}
.leaflet-container a{color:#8fd3a8}
main{flex:1;display:flex;min-height:0}
#map{flex:3;min-width:0;min-height:0}
#plan{flex:1;min-width:0;max-height:none;overflow:auto;box-sizing:border-box;border-top:0;border-left:2px solid #5fae7f;font-size:13px}
button{font-size:19px}
#plan .day{display:block;font-size:26px;font-weight:700;color:#8fd3a8;margin-top:8px}
#plan .t{display:block;font-size:19px;font-weight:700;margin-top:10px;line-height:1.3}
@media(max-width:700px){main{flex-direction:column}#plan{border-left:0;border-top:2px solid #5fae7f}}
#side{flex:1;min-width:0;display:flex;flex-direction:column;border-left:2px solid #5fae7f}
.tabs{padding:8px}.tabs button{font-size:15px;margin-bottom:6px}
#plan,#todo{flex:1;overflow:auto;border:0;padding:8px 14px}
#todo[hidden],#plan[hidden]{display:none}
input,select{font:inherit;background:#34373b;color:#e4e6e3;border:1px solid #5fae7f;border-radius:6px;padding:5px;margin:0 0 6px;max-width:100%}
#tasks{list-style:none;padding:0}#tasks li{margin-bottom:8px}
summary{cursor:pointer;font-weight:700;font-size:16px;color:#8fd3a8;margin-top:10px}
@media(max-width:700px){#side{border-left:0;border-top:2px solid #5fae7f}}
.item{margin:12px 0}.item b{display:block;font-size:19px}small{display:block;opacity:.7;font-size:11px}
details{background:#26282b;border-radius:8px;padding:6px 10px;margin:10px 0}summary{margin:0}
input[type=range]{width:100%;padding:0}
#bar{flex:0 0 10px;background:#5fae7f;cursor:col-resize;touch-action:none}
#side{border:0}
@media(max-width:700px){#bar{cursor:row-resize}}
</style></head><body>
<nav></nav><main><div id="map"></div><div id="bar" role="separator" tabindex="0" aria-label="Drag to resize map" title="Drag to resize"></div><aside id="side">
<div class="tabs"><button id="tabS" class="on">Schedule</button> <button id="tabT">To do</button>
<select id="week" aria-label="Week"></select>
</div>
<section id="plan"></section>
<section id="todo" hidden><input id="text" placeholder="What needs doing?">
<select id="kind"><option>Homework</option><option>Errands</option><option>Other</option></select>
<select id="due"><option>Mon</option><option>Tue</option><option>Wed</option><option>Thu</option><option>Fri</option><option>Sat</option><option>Sun</option></select>
<button id="add">Add task</button><p id="saveNote"></p><ul id="tasks"></ul></section></aside></main>
<script>
const C=[
["EC 313 Macro Theory",["Mon","Wed"],"10:00–11:50 AM","Jaqua Academic Center 101",44.04590,-123.06857,10],
["LAW 102 Criminal Law",["Mon","Wed"],"6:00–7:50 PM","Knight Law Center 175",44.04290,-123.06929,18],
["EC 333 Resource & Env. Econ",["Tue","Thu"],"12:00–1:20 PM","Straub 245",44.04387,-123.07300,12],
["EC 320 Econometrics I",["Tue","Thu"],"2:00–3:20 PM","Knight Library 101",44.04319,-123.07773,14],
["Rec Center workout",["Mon","Wed"],"12:15–1:45 PM","Student Rec Center",44.04309,-123.07342,12],
["Rec Center workout",["Tue","Thu"],"3:35–5:05 PM","Student Rec Center",44.04309,-123.07342,15.5]];
const map=L.map("map");
L.tileLayer("https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",{maxZoom:19,attribution:"Imagery: Esri, Maxar, Earthstar Geographics | Routes: FOSSGIS OSRM, © OpenStreetMap contributors"}).addTo(map);
const layer=L.layerGroup().addTo(map),nav=document.querySelector("nav");
const home=[44.03909,-123.05380],car=[44.03919,-123.07520];
const cache={};
const COLORS=["#ff2d2d","#ff8c00","#ffe600","#22c55e","#2f7bff","#a855f7"];
const NAMES=["Red","Orange","Yellow","Green","Blue","Violet"];
async function route(server,mode,p,color,weight){
const run=current;
const url=`https://routing.openstreetmap.de/${server}/route/v1/${mode}/${p.map(q=>q[1]+","+q[0]).join(";")}?overview=full&geometries=geojson`;
const line=L.polyline(p,{color,weight,opacity:.95,lineJoin:"round",lineCap:"round",dashArray:"4 10"}).addTo(layer);
try{
if(!cache[url]){const d=await (await fetch(url)).json();cache[url]=d.routes[0].geometry.coordinates.map(q=>[q[1],q[0]]);}
if(run==current){line.setLatLngs(cache[url]);line.setStyle({dashArray:null});}
}catch(e){if(run==current&&!document.getElementById("warn"))document.getElementById("plan").insertAdjacentHTML("afterbegin","<b id='warn'>Street routing didn’t load, so dotted lines are straight.</b><br>");}
}

let current=0,day="All",tasks=[];
const $=i=>document.getElementById(i);
const WEEKS=[1,2,3,4,5,6,7,8,9,10].map(n=>"Week "+n).concat("Finals week");
$("week").innerHTML=WEEKS.map(w=>`<option>${w}</option>`).join("");
try{tasks=JSON.parse(localStorage.getItem("uoTasks"))||[]}catch(e){}
tasks.forEach(t=>t.week=t.week||"Week 1");
const esc=t=>t.replace(/[&<>]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;"}[c]));
const item=(time,name,leave)=>`<div class="item"><b>${time}</b>${name}${leave?`<small>${leave}</small>`:""}</div>`;
function free(label,days){
const mine=tasks.filter(t=>!t.done&&t.week==$("week").value&&days.includes(t.due));
const body=["Homework","Errands","Other"].map(k=>{const l=mine.filter(t=>t.kind==k);return l.length?`<p><strong>${k}</strong><br>${l.map(t=>t.due+": "+esc(t.text)).join("<br>")}</p>`:""}).join("");
return `<details><summary>${label}</summary>${body||"<p>No tasks yet.</p>"}</details>`;
}
function renderPlan(){
if($("week").value=="Finals week"){$("plan").innerHTML="<p>Finals times differ from class times. Check the registrar’s final exam schedule.</p>"+free("Finals week tasks",["Mon","Tue","Wed","Thu","Fri","Sat","Sun"]);return;}
const mw='<b class="day">Mon / Wed</b>'+item("10:00–11:50 AM","EC 313, Jaqua 101","Leave home 9:20")+item("12:15–1:45 PM","Gym, Rec Center")+free("Free 1:45–5:45",["Mon","Wed"])+item("6:00–7:50 PM","LAW 102, Law 175","Leave for class 5:45");
const tt='<b class="day">Tue / Thu</b>'+free("Free before 11:30",["Tue","Thu"])+item("12:00–1:20 PM","EC 333, Straub 245","Leave home 11:30")+item("2:00–3:20 PM","EC 320, Library 101","Leave Straub by 1:50")+item("3:35–5:05 PM","Gym, Rec Center");
$("plan").innerHTML=day=="All"?mw+tt:(day=="Mon"||day=="Wed")?mw:tt;
}
function render(){
$("tasks").innerHTML=tasks.map((t,i)=>t.week!=$("week").value?"":`<li><input type="checkbox" data-i="${i}" ${t.done?"checked":""}> ${t.done?"<s>":""}${esc(t.text)}${t.done?"</s>":""} (${t.kind}, ${t.due}) <button data-del="${i}" aria-label="Delete task">×</button></li>`).join("");
renderPlan();
}
function save(){try{localStorage.setItem("uoTasks",JSON.stringify(tasks))}catch(e){$("saveNote").textContent="This browser isn’t saving tasks."}render()}
function show(d){
day=d;current++;layer.clearLayers();
const list=C.filter(c=>d=="All"||c[1].includes(d)).sort((a,b)=>a[6]-b[6]);
list.forEach(c=>{const gym=c[0].startsWith("Rec");L.marker([c[4],c[5]],{icon:L.divIcon({className:"pin",html:gym?"G":C.indexOf(c)+1,iconSize:[32,32]})})
.bindTooltip(gym?"Rec":c[0].split(" ").slice(0,2).join(" "),{permanent:true,direction:"bottom",offset:[0,14]})
.bindPopup(`<b>${c[0]}</b><br>${c[1].join("/")} ${c[2]}<br>${c[3]}`).addTo(layer)});
[[home,"Home"],[car,"Parking"]].forEach(p=>L.circleMarker(p[0],{radius:8,color:"#fff",fillColor:"#5fae7f",fillOpacity:1}).bindTooltip(p[1],{permanent:true,direction:"top"}).addTo(layer));
const pts=list.map(c=>[c[4],c[5]]);
map.invalidateSize();map.fitBounds([home,car,...pts],{padding:[50,50],maxZoom:18});
if(d!="All"){const stops=[home,car,...pts,car];stops.slice(1).forEach((p,i)=>route(i?"routed-foot":"routed-car",i?"foot":"driving",[stops[i],p],COLORS[i],7-i));}
[...nav.children].forEach(b=>b.className=b.textContent==d?"on":"");
render();
}
["All","Mon","Tue","Wed","Thu"].forEach(d=>{const b=document.createElement("button");b.textContent=d;b.onclick=()=>show(d);nav.append(b)});
function resize(v){$("map").style.flex=v;$("side").style.flex=100-v;try{localStorage.setItem("uoLayout",v)}catch(e){}map.invalidateSize()}
const bar=$("bar"),clamp=v=>Math.min(85,Math.max(25,v));
bar.onpointerdown=e=>{e.preventDefault();bar.setPointerCapture(e.pointerId)};
bar.onpointermove=e=>{if(!bar.hasPointerCapture(e.pointerId))return;const r=bar.parentElement.getBoundingClientRect();
const tall=matchMedia("(max-width:700px)").matches;
resize(clamp(100*(tall?(e.clientY-r.top)/r.height:(e.clientX-r.left)/r.width)))};
bar.onkeydown=e=>{const step={ArrowLeft:-5,ArrowUp:-5,ArrowRight:5,ArrowDown:5}[e.key];if(step)resize(clamp((parseFloat($("map").style.flexGrow)||75)+step))};
$("week").onchange=render;
$("add").onclick=()=>{const v=$("text").value.trim();if(!v)return;tasks.push({text:v,kind:$("kind").value,due:$("due").value,week:$("week").value});$("text").value="";save()};
$("tasks").onclick=e=>{const d=e.target.dataset;if(d.del!==undefined)tasks.splice(+d.del,1);else if(d.i!==undefined)tasks[+d.i].done=e.target.checked;else return;save()};
function tab(t){$("plan").hidden=t;$("todo").hidden=!t;$("tabT").className=t?"on":"";$("tabS").className=t?"":"on"}
$("tabS").onclick=()=>tab(false);$("tabT").onclick=()=>tab(true);
show("All");
let v=75;try{v=+localStorage.getItem("uoLayout")||75}catch(e){}
resize(Math.min(85,Math.max(25,v)));
</script></body></html>
