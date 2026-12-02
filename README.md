# exitgame-dipole
<!DOCTYPE html>
<html lang="de"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Exit-Game: Die verschwundenen Polarlichter</title>
<style>
body{margin:0;font-family:system-ui,sans-serif;color:#e8f4ff;background:linear-gradient(#050a1e,#0b2a3a 70%,#14384a);min-height:100vh}
#aur{position:fixed;left:0;right:0;top:0;height:40vh;pointer-events:none;opacity:0;transition:opacity 2s;background:linear-gradient(90deg,#00ff9c55,#00b3ff55,#a06bff55,#00ff9c55);background-size:300% 100%;animation:fl 8s linear infinite;filter:blur(30px)}
@keyframes fl{to{background-position:300% 0}}
.wrap{max-width:900px;margin:auto;padding:16px;position:relative}
h1{font-size:1.4em;text-align:center;margin:6px}
.card{background:#0d1f3acc;border:1px solid #5fa8d3;border-radius:14px;padding:14px;margin:12px 0}
button{font:inherit;background:#1b4965;color:#fff;border:1px solid #8ecae6;border-radius:8px;padding:8px 14px;margin:4px;cursor:pointer}
button:hover{background:#2a6f97}button.sel{background:#e9c46a;color:#222}
.big{font-size:1.1em;padding:12px 22px;background:#2a6f97}
.stars button{font-size:1.6em;padding:10px 18px}.stars button.done{background:#e9c46a}
input{font:inherit;width:90px;padding:6px;border-radius:6px;border:1px solid #8ecae6}
.fb{margin-top:8px;padding:8px;border-radius:8px;background:#ffffff14;min-height:1.2em}
.ok{color:#9ef0b0}.bad{color:#ffd29e}
.row{display:flex;flex-wrap:wrap;gap:12px}.row>div{flex:1;min-width:260px}
#timer{text-align:center;font-size:1.3em;font-variant-numeric:tabular-nums}
.role{display:inline-block;background:#e9c46a;color:#222;border-radius:8px;padding:2px 10px;font-weight:bold}
.cover{text-align:center;padding:30px 10px}
.slot{display:inline-block;min-width:70px;padding:10px;margin:4px;border:2px dashed #8ecae6;border-radius:10px;text-align:center}
svg text{font-family:system-ui}
</style></head><body><div id="aur"></div>
<div class="wrap">
<h1>❄️ Eingeschlossen im Observatorium 🎄</h1>
<div id="timer"></div>
<p style="text-align:center;opacity:.85">Die Polarlichter sind verschwunden, die Tür ist verschlossen. Jedes Schloss gehört zu einem Stern. Jede:r von euch kennt nur die Hälfte der Informationen – sprecht miteinander!</p>
<div class="card"><details><summary>📜 Erinnerungskarte (Vorschlag – fachlich prüfen)</summary>
<p>In einem Dipol sind die Elektronen so verteilt, dass Teilladungen (δ+ und δ−) entstehen – wie beim Wasserstrahl, den ein aufgeladener Ballon ablenkt.</p>
<p><b>Eure Regel:</b> EN-Differenz zwischen 0,5 und 1,7 → polare Bindung. Kleiner als 0,5 → unpolare Bindung.</p>
<p>Ob das ganze Molekül ein Dipol ist, hängt zusätzlich von der Struktur ab: Heben sich die Wirkungen der Bindungen auf?</p></details></div>
<div class="card stars" id="stars" style="text-align:center"></div>
<div id="game"></div>
<div style="text-align:center"><button onclick="resetAll()">Neu beginnen</button></div>
</div>
<script>
const EN={H:2.2,O:3.44,C:2.55,Cl:3.16};
const T=900;
const MOL=[
{name:"HCl",sym:"❄️",a:"Cl",b:"H",bondsTxt:"Eine Bindung: H – Cl",struct:"single",polar:true,dipol:true,
 at:[["H",80,90],["Cl",220,90]],bonds:[[0,1]],
 h1:{diff:"Messer:in: Größerer EN-Wert minus kleinerer EN-Wert.",polar:"Vergleicht die Differenz mit eurer Grenze von 0,5 bis 1,7.",struct:"Struktur-Wächter:in: Wie viele Bindungen gibt es? Kann etwas die Wirkung aufheben?",verdict:"Passt euer Urteil zu Einordnung und Struktur?"},
 h2:{diff:"Rechnet 3,16 − 2,2 und achtet auf das Komma.",polar:"Liegt die Differenz zwischen 0,5 und 1,7?",struct:"Bei nur einer Bindung bleibt die Teilladung bestehen.",verdict:"Eine polare Bindung, nichts hebt sie auf."},
 why:"Eine einzige polare Bindung: Die Teilladungen bleiben bestehen, das Molekül ist ein Dipol."},
{name:"H₂O",sym:"🔔",a:"O",b:"H",bondsTxt:"Zwei gleiche Bindungen: O – H und O – H",struct:"asym",polar:true,dipol:true,
 at:[["O",150,50],["H",80,130],["H",220,130]],bonds:[[0,1],[0,2]],
 h1:{diff:"Messer:in: Beide O–H-Bindungen haben dieselbe Differenz. Größerer Wert minus kleinerer.",polar:"Vergleicht die Differenz mit eurer Grenze von 0,5 bis 1,7.",struct:"Struktur-Wächter:in: Ist das Molekül gestreckt oder gewinkelt?",verdict:"Passt euer Urteil zu Einordnung und Struktur?"},
 h2:{diff:"Rechnet 3,44 − 2,2 und achtet auf das Komma.",polar:"Die Differenz liegt zwischen 0,5 und 1,7.",struct:"Das Molekül ist gewinkelt. Können sich die Wirkungen dann aufheben?",verdict:"Polare Bindungen und gewinkelte Form: Teilladungen bleiben."},
 why:"Polare Bindungen und gewinkelte Form: Die Wirkungen heben sich nicht auf – ein Dipol."},
{name:"CO₂",sym:"🎄",a:"O",b:"C",bondsTxt:"Zwei gleiche Bindungen: O – C und C – O",struct:"sym",polar:true,dipol:false,
 at:[["O",40,90],["C",150,90],["O",260,90]],bonds:[[0,1],[1,2]],
 h1:{diff:"Messer:in: Größerer EN-Wert minus kleinerer EN-Wert einer C–O-Bindung.",polar:"Vergleicht die Differenz mit eurer Grenze von 0,5 bis 1,7.",struct:"Struktur-Wächter:in: Liegen die Atome auf einer Linie? In welche Richtungen könnten die Wirkungen zeigen?",verdict:"Was passiert mit den Wirkungen der beiden Bindungen?"},
 h2:{diff:"Rechnet 3,44 − 2,55 und achtet auf das Komma.",polar:"Die Differenz liegt zwischen 0,5 und 1,7: Die Bindung ist polar.",struct:"Das Molekül ist gestreckt und symmetrisch. Die beiden O-Atome ziehen in entgegengesetzte Richtungen.",verdict:"Polare Bindungen, aber die Wirkungen heben sich auf."},
 why:"Die Bindungen sind polar, aber die Anordnung ist symmetrisch gestreckt: Die Wirkungen heben sich auf – kein Dipol."},
{name:"CH₄",sym:"⭐",a:"C",b:"H",bondsTxt:"Vier gleiche Bindungen: C – H",struct:"none",polar:false,dipol:false,
 at:[["C",150,90],["H",150,22],["H",60,125],["H",240,125],["H",150,165]],bonds:[[0,1],[0,2],[0,3],[0,4]],
 h1:{diff:"Messer:in: Größerer EN-Wert minus kleinerer EN-Wert einer C–H-Bindung.",polar:"Vergleicht die Differenz mit eurer Grenze von 0,5.",struct:"Struktur-Wächter:in: Gibt es überhaupt Teilladungen, die sich aufheben müssten?",verdict:"Passt euer Urteil zu Einordnung und Struktur?"},
 h2:{diff:"Rechnet 2,55 − 2,2 und achtet auf das Komma.",polar:"Die Differenz liegt unter 0,5: Die Bindung ist unpolar.",struct:"Ohne polare Bindungen gibt es keine Teilladungen.",verdict:"Keine polaren Bindungen, also kein Dipol."},
 why:"Die Differenz liegt unter 0,5: unpolare Bindungen, keine Teilladungen – kein Dipol."}];
const STRUCT=[["single","Nur eine Bindung: die Teilladung bleibt bestehen"],["asym","Unsymmetrisch (gewinkelt): die Wirkungen heben sich nicht auf"],["sym","Symmetrisch: die Wirkungen heben sich auf"],["none","Keine polaren Bindungen, also keine Teilladungen"]];
let st=load();
function load(){let o=null;try{o=JSON.parse(localStorage.getItem("polar_exit_v4")||"null")}catch(e){}
 if(!o)o={done:[false,false,false,false],left:T,door:false};
 while(o.done.length<4)o.done.push(false);if(typeof o.left!="number")o.left=T;o.door=!!o.door;return o}
let cur=null,phase="",err=0,inp={},seq=[],derr=0;
function save(){localStorage.setItem("polar_exit_v4",JSON.stringify(st))}
function resetAll(){st={done:[false,false,false,false],left:T,door:false};save();cur=null;seq=[];derr=0;render()}
function nDone(){return st.done.filter(x=>x).length}
function messer(){return nDone()%2==0?"Person 1":"Person 2"}
function waechter(){return nDone()%2==0?"Person 2":"Person 1"}
function diff(m){return Math.abs(EN[m.a]-EN[m.b])}
function fmt(x){return String(x).replace(".",",")}
setInterval(()=>{if(st.left>0){st.left--;if(st.left%5==0)save()}showT()},1000);
function showT(){const e=document.getElementById("timer");if(st.left>0){const m=Math.floor(st.left/60),s=st.left%60;e.textContent="⏳ "+m+":"+String(s).padStart(2,"0")}else e.textContent="⏰ Die Zeit ist um – für den Test dürft ihr weiterspielen."}
function atomSvg(m,withEN,shape){let o='<svg viewBox="0 0 300 190" width="100%" style="max-width:320px;background:#00000040;border-radius:10px">';
 const col={H:"#dde",O:"#e63946",Cl:"#52b788",C:"#666"};
 if(shape)m.bonds.forEach(b=>{const p=m.at[b[0]],q=m.at[b[1]];o+=`<line x1="${p[1]}" y1="${p[2]}" x2="${q[1]}" y2="${q[2]}" stroke="#bde0fe" stroke-width="4"/>`});
 m.at.forEach(a=>{o+=`<circle cx="${a[1]}" cy="${a[2]}" r="20" fill="${col[a[0]]}" stroke="#fff"/><text x="${a[1]}" y="${a[2]+5}" text-anchor="middle" fill="${a[0]=="H"?"#000":"#fff"}" font-weight="bold">${a[0]}</text>`;
  if(withEN)o+=`<text x="${a[1]}" y="${Math.min(a[2]+38,186)}" text-anchor="middle" fill="#e9c46a" font-size="12">EN ${fmt(EN[a[0]])}</text>`});
 return o+'</svg>'}
function render(){
 document.getElementById("stars").innerHTML="<div>Wählt einen Stern:</div>"+MOL.map((m,i)=>`<button class="${st.done[i]?"done":""}" onclick="pick(${i})">${st.done[i]?m.sym:"🔒"}</button>`).join("");
 document.getElementById("aur").style.opacity=st.door?1:nDone()/5;showT();
 const g=document.getElementById("game");
 if(cur===null){
  if(st.door){g.innerHTML=`<div class="card"><h3>🌌 Die Tür springt auf – die Polarlichter kehren zurück!</h3><p>Euer Geheimnis: Eine polare Bindung macht noch nicht jedes Molekül zum Dipol. Entscheidend sind die EN-Differenz <i>und</i> die Struktur. Bei CO₂ heben sich die Wirkungen auf, bei Wasser nicht. Und CH₄ hat gar keine polaren Bindungen. 🎄 (Text: Vorschlag, fachlich prüfen)</p><p>Eure Symbole: ${MOL.map(m=>m.sym).join(" ")}</p></div>`;return}
  if(nDone()==4){doorView(g);return}
  g.innerHTML=`<div class="card">Tippt auf einen Stern. Jetzt: <span class="role">${messer()}</span> ist Messer:in, <span class="role">${waechter()}</span> ist Struktur-Wächter:in.</div>`;return}
 const m=MOL[cur];
 if(phase=="msg"){g.innerHTML=`<div class="card cover"><h3>Stern ${cur+1}</h3><p>Gebt das Gerät an <span class="role">${messer()}</span> (Messer:in). <b>${waechter()}</b> schaut weg.</p><button class="big" onclick="phase='msgv';render()">Ich bin ${messer()} – anzeigen</button></div>`;return}
 if(phase=="msgv"){g.innerHTML=`<div class="card"><h3>🔬 Messer:in – nur du siehst die Zahlen</h3><div class="row"><div>${atomSvg(m,true,false)}</div><div><p>${m.bondsTxt}</p><p>Berechne die EN-Differenz einer Bindung. Entscheide, ob sie nach eurer Regel polar ist. <b>Sag es danach deinem Team – ohne den Bildschirm zu zeigen.</b></p></div></div><button class="big" onclick="phase='wae';render()">Weitergeben</button></div>`;return}
 if(phase=="wae"){g.innerHTML=`<div class="card cover"><p>Gebt das Gerät an <span class="role">${waechter()}</span> (Struktur-Wächter:in). <b>${messer()}</b> schaut weg.</p><button class="big" onclick="phase='waev';render()">Ich bin ${waechter()} – anzeigen</button></div>`;return}
 if(phase=="waev"){g.innerHTML=`<div class="card"><h3>🔭 Struktur-Wächter:in – nur du siehst die Form</h3><div class="row"><div>${atomSvg(m,false,true)}</div><div><p>Du kennst keine Zahlen. Schau auf die Anordnung: Könnten sich Wirkungen aufheben? <b>Sag es deinem Team.</b></p></div></div><button class="big" onclick="phase='lock';render()">Zum Schloss</button></div>`;return}
 if(phase=="done"){g.innerHTML=`<div class="card"><h3>🔓 Schloss offen!</h3><p class="ok">Euer Symbol: <b style="font-size:1.5em">${m.sym}</b> – notiert es und auch die EN-Differenz <b>${fmt(Math.round(diff(m)*100)/100)}</b>!</p><p class="ok">${m.why}</p><button class="big" onclick="cur=null;render()">Weiter</button></div>`;return}
 g.innerHTML=`<div class="card"><h3>🔒 Schloss ${cur+1}: ${m.name}</h3><p>Setzt eure Informationen gemeinsam ein.</p>
 <p><b>1.</b> EN-Differenz (Messer:in): <input id="d" inputmode="decimal" placeholder="z. B. 1,5" value="${inp.d||""}"></p>
 <p><b>2.</b> Ist die Bindung polar?<br>${btn("polar",true,"polar")}${btn("polar",false,"unpolar")}</p>
 <p><b>3.</b> Struktur (Wächter:in):<br>${STRUCT.map(x=>btn("struct",x[0],x[1],1)).join("")}</p>
 <p><b>4.</b> Euer Urteil:<br>${btn("verdict",true,"Dipol")}${btn("verdict",false,"kein Dipol")}</p>
 <button class="big" onclick="tryLock()">Schloss prüfen</button>
 <div class="fb" id="fb"></div>
 <p><button onclick="phase='msgv';render()">Messer-Ansicht nochmal</button><button onclick="phase='waev';render()">Wächter-Ansicht nochmal</button></p></div>`}
function doorView(g){
 const left=MOL.map((m,i)=>i).filter(i=>!seq.includes(i));
 g.innerHTML=`<div class="card"><h3>🚪 Die Tür</h3><p>Ordnet die vier Moleküle nach der EN-Differenz ihrer Bindung – von <b>klein</b> nach <b>groß</b>. Die Differenzen kennt ihr aus den Schlössern.</p>
 <p style="color:#e9c46a">EN-Werte: H ${fmt(EN.H)} · C ${fmt(EN.C)} · Cl ${fmt(EN.Cl)} · O ${fmt(EN.O)}</p>
 <div>${[0,1,2,3].map(p=>`<span class="slot">${p+1}.<br>${seq[p]!==undefined?MOL[seq[p]].sym+" "+MOL[seq[p]].name:"—"}</span>`).join("")}</div>
 <p>${left.map(i=>`<button onclick="seq.push(${i});render()">${MOL[i].sym} ${MOL[i].name}</button>`).join("")}</p>
 <button onclick="seq=[];render()">Zurücksetzen</button> ${seq.length==4?'<button class="big" onclick="tryDoor()">Tür öffnen</button>':""}
 <div class="fb" id="fb"></div></div>`}
function tryDoor(){const ok=[0,1,2,3].sort((a,b)=>diff(MOL[a])-diff(MOL[b]));
 let c=0;seq.forEach((v,p)=>{if(v===ok[p])c++});
 if(c==4){st.door=true;save();render();return}
 derr++;const e=document.getElementById("fb");e.className="fb bad";
 e.textContent="Die Tür bleibt zu. "+c+" von 4 Plätzen stimmen."+(derr>=2?" Hinweis: Vergleicht eure notierten Differenzen Zahl für Zahl.":"")}
function btn(k,v,t,blk){return `<button class="${inp[k]===v?"sel":""}" ${blk?'style="display:block;text-align:left"':""} onclick="setI('${k}',${typeof v=="string"?"'"+v+"'":v})">${t}</button>`}
function setI(k,v){inp.d=document.getElementById("d").value;inp[k]=v;render()}
function pick(i){if(st.done[i])return;cur=i;phase="msg";err=0;inp={};render()}
function tryLock(){const m=MOL[cur];inp.d=document.getElementById("d").value;
 const x=parseFloat(inp.d.replace(",","."));let bad=null;
 if(isNaN(x)||Math.abs(x-diff(m))>=0.015)bad="diff";
 else if(inp.polar!==m.polar)bad="polar";
 else if(inp.struct!==m.struct)bad="struct";
 else if(inp.verdict!==m.dipol)bad="verdict";
 const e=document.getElementById("fb");
 if(bad){err++;e.className="fb bad";e.textContent="Das Schloss bleibt zu. "+(err>=2?m.h2[bad]:m.h1[bad]);return}
 st.done[cur]=true;save();phase="done";render()}
render();
</script></body></html>
