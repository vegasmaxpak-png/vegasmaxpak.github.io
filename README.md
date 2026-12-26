[wintersatellitemap.html](https://github.com/user-attachments/files/36855979/wintersatellitemap.html)
# vegasmaxpak.github.io<!doctype html>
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
