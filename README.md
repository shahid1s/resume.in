<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Resume Builder</title>
<meta name="claude:search" content="A resume builder for students and job seekers. Fill in details, choose one of 15 templates or design your own, preview the resume live and ask for AI suggestions. White, professional layout.">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light;background:#f4f6ff}
*{box-sizing:border-box}
body{margin:0;background:#f4f6ff;color:#1d2340;font:16px/1.5 system-ui,sans-serif}
header,main{max-width:1100px;margin:auto;padding:14px 16px}
h1{margin:0;font-size:1.6rem}h2{font-size:1.1rem;margin:20px 0 8px}
main{display:grid;gap:24px}
@media(min-width:850px){main{grid-template-columns:170px 1fr 1.15fr;align-items:start}#side{position:sticky;top:12px}#picks{flex-direction:column}}
label{display:block;font-size:.9rem;margin-top:8px}
input,textarea,select,button{font:inherit;color:inherit}
input,textarea,select{width:100%;padding:9px;border:1px solid #c7cdea;border-radius:6px;background:#fff}
input[type=color]{height:42px;padding:3px}
button{padding:8px 12px;border:1px solid #c7cdea;border-radius:6px;background:#fff;cursor:pointer}
button[aria-pressed=true],.main{background:#3b4fd8;color:#fff;border-color:#3b4fd8}
#tpls{display:grid;grid-template-columns:repeat(auto-fill,minmax(105px,1fr));gap:6px}
#out{white-space:pre-wrap;background:#eef1ff;border-radius:6px;padding:10px;margin-top:8px}
#cv{border:1px solid #cbd2dc;padding:28px;background:#fff;color:#1c2430;overflow-wrap:anywhere;--c:#1f4e8c}
main>*{min-width:0}#cv h3{color:var(--c);margin:16px 0 4px;font-size:1em;border-bottom:1px solid var(--c)}
#cv .top h2{margin:0;font-size:2em;color:var(--c)}#cv p{margin:0;white-space:pre-wrap}
#cv.center .top{text-align:center}
#cv.band .top{background:var(--c);margin:-28px -28px 0;padding:22px 28px;color:#fff}#cv.band .top h2{color:#fff}
body:not([data-step="1"]) [data-p="1"]{display:none}body:not([data-step="2"]) [data-p="2"]{display:none}body:not([data-step="3"]) [data-p="3"]{display:none}body:not([data-step="4"]) [data-p="4"]{display:none}body:not([data-step="5"]) [data-p="5"]{display:none}body:not([data-step="1"]) #fields>[data-s="1"],body:not([data-step="2"]) #fields>[data-s="2"]{display:none}
@media(min-width:850px){body:not([data-step="2"]) main{grid-template-columns:1fr 1.15fr}}
@media print{:root,body{background:#fff}header,form,.tools{display:none}main{display:block}#cv{border:0;-webkit-print-color-adjust:exact;print-color-adjust:exact}}
@page{size:A4;margin:0}
@media print{.gap{display:none}}
@media print{main{padding:0;max-width:none}#cv{zoom:1!important}}
body::after{content:"";position:fixed;inset:0;z-index:-1;pointer-events:none;background:radial-gradient(circle at 10% 0%,#cfe0ff 0,transparent 45%),radial-gradient(circle at 100% 20%,#ffdcec 0,transparent 40%),radial-gradient(circle at 40% 100%,#cdf5ea 0,transparent 45%),#f4f6ff}
#side,#f{background:#ffffffd9;border:1px solid #dfe3f7;border-radius:14px;padding:12px}
h1{background:linear-gradient(90deg,#3b4fd8,#b0337f);-webkit-background-clip:text;background-clip:text;color:transparent}
@media print{body::after{display:none}#f,#side{display:none}h1{color:#000}}
</style>
</head>
<body data-step="1">
<header><h1>Resume Builder</h1>Fill in your details, pick a design and download your resume.<p>🔒 Your draft is saved only in your browser.</p><h2 id="st" aria-live="polite"></h2></header>
<main>
<aside id="side" class="tools" data-p="2"><h2>Add options</h2><div id="picks" style="display:flex;flex-wrap:wrap;gap:6px"></div></aside>
<form id="f">
<div data-p="1"><label>Start from an example<select id="ex"><option value="">Choose a resume type</option></select></label><p><button type="button" id="undo" hidden>Undo example</button> <span>Replace the sample details with your own.</span></p></div>
<div data-p="1"><label>Photo (optional)<input type="file" id="ph" accept="image/*"></label><label>Photo size<input type="range" id="phs" min="60" max="240" value="110"></label><p><button type="button" id="phx">Remove photo</button> <span id="phm" role="status"></span></p></div>
<div id="fields"></div>
<div data-p="2"><label>Add an option<input id="new" placeholder="e.g. Certifications, Languages"></label>
<p><button type="button" id="add">Add</button></p>
</div>
<div data-p="3"><h2>Templates</h2>
<div id="tpls"></div>
<h2>Create your own</h2>
<label>Layout<select id="layout"><option value="left">Classic</option><option value="center">Centered</option><option value="band">Colour header</option><option value="cols">Two columns</option><option value="side">Sidebar column</option></select></label>
<label>Colour<input type="color" id="color" value="#1f4e8c"></label>
<label>Font<select id="font"><option value="system-ui,sans-serif">Modern</option><option value="Georgia,serif">Traditional</option><option value="Verdana,sans-serif">Wide</option></select></label>
</div>
<div data-p="4"><h2>Review</h2><p>Check spelling, dates and contact details. Match your skills to the job, and remove anything that isn’t true.</p></div>
<p data-p="5">Check the preview, then download it, or print it and choose Save as PDF.</p>
</form>
<section><div class="tools"><h2>Preview</h2></div><div id="cv"></div><p class="tools"><button type="button" id="pa">Add page</button> <button type="button" id="pr">Remove page</button> <span id="pm" role="status"></span></p><p class="tools">Tap any text on the sheet to edit it, or a section to adjust its layout.</p><div id="adj" class="tools" hidden><h2 id="adjt"></h2><label>Paragraph<select id="sa"><option value="left">Left</option><option value="center">Center</option><option value="justify">Justified</option></select></label><label>Line spacing<select id="sg"><option value="1.3">Tight</option><option value="1.5" selected>Normal</option><option value="1.8">Relaxed</option></select></label><label>Column<select id="sw"><option value="full">Full width</option><option value="half">Half width</option></select></label><p><button type="button" id="su">Move up</button> <button type="button" id="sd">Move down</button></p></div><p class="tools" data-p="5"><button type="button" class="main" id="dl" >Download as image</button> <button type="button" onclick="print()">Print or save PDF</button> <span id="note" role="status"></span></p></section>
</main>
<p class="tools" style="max-width:1100px;margin:auto;padding:16px;display:flex;justify-content:space-between"><button type="button" id="back">Back</button><button type="button" class="main" id="next">Next</button></p>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script>
const $=id=>document.getElementById(id);
const F=[["name","Full name",1],["role","Headline",1],["phone","Phone",1],["email","Email",1],["city","City",1],["summary","Summary"],["education","Education"],["experience","Experience or internships"],["projects","Projects"],["skills","Skills"]];
const BASE=F.slice();
let saved={};try{saved=JSON.parse(localStorage.getItem("cv")||"{}")||{}}catch(e){}
if(Array.isArray(saved.F))F.splice(0,F.length,...saved.F);
function field([k,l,s]){
const w=document.createElement("div"),t=document.createElement("label"),i=document.createElement(s?"input":"textarea");
t.textContent=l;i.id=k;if(!s)i.rows=3;t.append(i);w.append(t);w.dataset.s=["name","role","phone","email","city"].includes(k)?1:2;
if(k!=="name"){const r=document.createElement("button");r.type="button";r.textContent="Remove";r.setAttribute("aria-label","Remove "+l);
r.onclick=()=>{F.splice(F.findIndex(f=>f[0]===k),1);w.remove();draw()};w.append(r)}
const btn=(x,fn)=>{const b=document.createElement("button");b.type="button";b.textContent=x;b.onclick=()=>fn(b);w.append(b);return b};
const contact=["name","phone","email","city"];
if(!["role",...contact].includes(k)){const move=d=>{const sec=F.filter(f=>!["role",...contact].includes(f[0])),a=F.findIndex(f=>f[0]===k),other=sec[sec.findIndex(f=>f[0]===k)+d];if(!other)return;const j=F.indexOf(other);[F[a],F[j]]=[F[j],F[a]];F.forEach(f=>$("fields").append($(f[0]).parentNode.parentNode));draw()};
btn("Move up",()=>move(-1));btn("Move down",()=>move(1))}

$("fields").append(w)}
F.forEach(field);
$("add").onclick=()=>{const l=$("new").value.trim();if(!l)return;
const base=BASE.find(f=>f[1].toLowerCase()===l.toLowerCase()),f=base||["c"+Date.now(),l];
if(!F.some(x=>x[0]===f[0])){F.push(f);field(f);draw()}$("new").value=""};
const L=["left","center","band"],C=["#1f4e8c","#0f6e5c","#8a2846","#4b3a8f","#2b2f36"];
const N=["Harbor","Summit","Banner","Meadow","Grove","Canopy","Ruby","Rosewood","Crimson","Iris","Violet","Plum","Slate","Graphite","Charcoal"];
function draw(){
const cv=$("cv");cv.className=$("layout").value;cv.style.setProperty("--c",$("color").value);cv.style.fontFamily=$("font").value;cv.textContent="";
const add=(p,t,x)=>{const e=document.createElement(t);e.textContent=x;p.append(e);return e};
const top=add(cv,"div","");top.className="top";top.style.display="flow-root";
if(S._p){const im=add(top,"img","");im.src=S._p;im.alt="Profile photo";im.style.cssText="float:right;width:110px;height:135px;object-fit:cover;border-radius:6px;margin-left:16px;cursor:move;touch-action:none";im.draggable=false;im.style.width=(S._w||110)+"px";im.style.height=(S._w||110)*135/110+"px";if(S._x!=null){cv.style.position="relative";Object.assign(im.style,{position:"absolute",left:S._x+"px",top:S._y+"px",margin:0})}}
ed(add(top,"h2",$("name").value||"Your name"),"name");if($("role")?.value)ed(add(top,"p",$("role").value),"role");const c=add(top,"p","");["phone","email","city"].filter(k=>$(k)?.value).forEach((k,n)=>{if(n)c.append(" | ");ed(add(c,"span",$(k).value),k)});
const body=add(cv,"div","");body.style.cssText="display:grid;grid-template-columns:1fr 1fr;column-gap:24px;align-items:start";
F.filter(f=>!f[2]).forEach(([k,l])=>{if($(k).value){const o=S[k]||{},d=add(body,"div","");d.className="sec";d.dataset.k=k;d.style.cssText=`cursor:pointer;min-width:0;grid-column:${o.w==="half"?"auto":"1/-1"};text-align:${o.a||"left"};line-height:${o.g||1.5}`;ed(add(d,"h3",l),k,true);ed(add(d,"p",$(k).value),k)}});
const lay=$("layout").value;if(lay==="cols"||lay==="side"){const secs=[...body.children],a=add(body,"div",""),b=add(body,"div","");body.style.display="flex";a.style.cssText="min-width:0;flex:"+(lay==="side"?"0 0 32%":"1");b.style.cssText="min-width:0;flex:1";secs.forEach((d,n)=>(lay==="side"?!["summary","experience","projects"].includes(d.dataset.k):n%2===0)?a.append(d):b.append(d))}
fit();
save();
}
function fit(){
const cv=$("cv"),st=cv.style;st.zoom=1;st.width="794px";st.minHeight="0";
const heads=[...cv.querySelectorAll("h3")];
const pages=S._n||1,H=1123*pages,secs=[...cv.querySelectorAll(".sec")];secs.forEach(d=>d.style.marginTop="");
for(let z=pages>1?14:22;z>=11;z-=.5){st.fontSize=z+"px";if(cv.offsetHeight<=H)break}
const extra=pages>1?0:Math.max(0,1123-cv.offsetHeight)/(heads.length||1);
heads.forEach(h=>h.style.marginTop=16+Math.floor(Math.min(extra,90))+"px");
if(pages>1)secs.forEach(d=>{const top=d.getBoundingClientRect().top-cv.getBoundingClientRect().top,end=(Math.floor(top/1123)+1)*1123;if(top+d.offsetHeight>end-20&&d.offsetHeight<1000)d.style.marginTop=end-top+30+"px"});
const need=Math.ceil((cv.offsetHeight-2)/1123);const total=Math.max(pages,need);st.minHeight=1123*total+"px";
cv.querySelectorAll(".gap").forEach(g=>g.remove());st.position="relative";
for(let i=1;i<total;i++){const g=document.createElement("div");g.className="gap";g.contentEditable="false";g.setAttribute("data-html2canvas-ignore","");g.style.cssText=`position:absolute;left:-2px;right:-2px;top:${1123*i-18}px;height:36px;background:#f4f6ff;border-block:2px solid #cbd2dc`;cv.append(g)}
$("pm").textContent=need>pages?"Your details need more space. Tap Add page.":"Pages: "+pages;st.zoom=Math.min(1,cv.parentNode.clientWidth/794)}
addEventListener("resize",fit);
$("pa").onclick=()=>{S._n=Math.min(3,(S._n||1)+1);draw()};$("pr").onclick=()=>{S._n=Math.max(1,(S._n||1)-1);draw()};
const S=saved.S||{};let sel=null;
$("cv").onclick=e=>{const d=e.target.closest(".sec");if(!d)return;sel=d.dataset.k;const o=S[sel]||{};$("sa").value=o.a||"left";$("sg").value=o.g||"1.5";$("sw").value=o.w||"full";$("adjt").textContent="Adjust: "+d.firstChild.textContent;$("adj").hidden=false};
["sa","sg","sw"].forEach(id=>$(id).onchange=()=>{S[sel]={a:$("sa").value,g:$("sg").value,w:$("sw").value};draw()});
const shift=t=>{const i=$(sel);if(i)[...i.parentNode.parentNode.querySelectorAll("button")].find(b=>b.textContent===t)?.click()};
$("su").onclick=()=>shift("Move up");$("sd").onclick=()=>shift("Move down");
function save(){try{const d={F,S};[...F.map(f=>f[0]),"layout","color","font","job"].forEach(k=>d[k]=$(k).value);localStorage.setItem("cv",JSON.stringify(d))}catch(e){}}
function ed(e,k,head){e.contentEditable="plaintext-only";e.dataset[head?"h":"f"]=k}
$("cv").oninput=e=>{const t=e.target,v=t.innerText.replace(/\n$/,"");
if(t.dataset.f)$(t.dataset.f).value=v;
else if(t.dataset.h){const f=F.find(x=>x[0]===t.dataset.h);f[1]=v;$(f[0]).parentNode.firstChild.textContent=v}
save()};
$("cv").addEventListener("focusout",()=>setTimeout(()=>{if(!$("cv").contains(document.activeElement))draw()},200));
$("ph").onchange=async()=>{const file=$("ph").files[0];if(!file)return;$("phm").textContent="";
try{const im=await createImageBitmap(file),c=document.createElement("canvas");c.width=330;c.height=405;const r=Math.max(330/im.width,405/im.height);c.getContext("2d").drawImage(im,(330-im.width*r)/2,(405-im.height*r)/2,im.width*r,im.height*r);S._p=c.toDataURL("image/jpeg",.85);draw()}
catch(e){$("phm").textContent="That photo couldn’t be read. Try a JPG or PNG."}};
$("phx").onclick=()=>{delete S._p;delete S._x;$("ph").value="";draw()};
$("cv").onpointerdown=e=>{const im=e.target;if(im.alt!=="Profile photo")return;e.preventDefault();
const cv=$("cv"),box=cv.getBoundingClientRect(),k=box.width/cv.offsetWidth,r=im.getBoundingClientRect(),dx=e.clientX-r.left,dy=e.clientY-r.top;
im.setPointerCapture(e.pointerId);
im.onpointermove=m=>{S._x=Math.max(0,Math.min(cv.offsetWidth-im.offsetWidth,(m.clientX-dx-box.left)/k));S._y=Math.max(0,Math.min(cv.offsetHeight-im.offsetHeight,(m.clientY-dy-box.top)/k));cv.style.position="relative";Object.assign(im.style,{position:"absolute",left:S._x+"px",top:S._y+"px",margin:0})};
im.onpointerup=im.onpointercancel=()=>{im.onpointermove=null;draw()}};
const size=w=>{S._w=Math.round(Math.max(60,Math.min(240,w)));$("phs").value=S._w;const im=$("cv").querySelector("img");if(im){im.style.width=S._w+"px";im.style.height=S._w*135/110+"px"}};
$("phs").value=S._w||110;$("phs").oninput=e=>size(+e.target.value);$("phs").onchange=()=>draw();
let pinch=null;const gap=t=>Math.hypot(t[0].clientX-t[1].clientX,t[0].clientY-t[1].clientY);
$("cv").addEventListener("touchstart",e=>{if(e.touches.length===2&&[...e.touches].some(t=>t.target.alt==="Profile photo")){e.preventDefault();const im=$("cv").querySelector("img");im.onpointermove=null;pinch={d:gap(e.touches)||1,w:S._w||110}}},{passive:false});
$("cv").addEventListener("touchmove",e=>{if(pinch&&e.touches.length===2){e.preventDefault();size(pinch.w*gap(e.touches)/pinch.d)}},{passive:false});
$("cv").addEventListener("touchend",e=>{if(pinch&&e.touches.length<2){pinch=null;draw()}});
function mark(i){[...$("tpls").children].forEach((b,j)=>b.setAttribute("aria-pressed",i===j))}
N.forEach((n,i)=>{const b=document.createElement("button");b.type="button";b.textContent=n;b.style.borderBottom="4px solid "+C[i/3|0];
b.onclick=()=>{$("layout").value=L[i%3];$("color").value=C[i/3|0];$("font").value=$("font").options[(i/3|0)%2].value;mark(i);draw()};$("tpls").append(b)});
for(const k in saved)if(k!=="F"&&$(k))$(k).value=saved[k];
$("f").oninput=e=>{if(["layout","color","font"].includes(e.target.id))mark(-1);draw()};
$("f").onsubmit=e=>e.preventDefault();
["Certifications","Languages","Achievements","Internships","Volunteering","Hobbies","LinkedIn","Portfolio",...BASE.slice(1).map(f=>f[1])].forEach(l=>{const b=document.createElement("button");b.type="button";b.textContent="+ "+l;b.onclick=()=>{$("new").value=l;$("add").click();const f=F.find(x=>x[1]===l);if(f){go(["role","phone","email","city"].includes(f[0])?1:2);$(f[0]).focus()}};$("picks").append(b)});
$("new").onkeydown=e=>{if(e.key==="Enter"){e.preventDefault();$("add").click()}};
draw();
const STEPS=["Your details","Resume sections","Design","Review","Download"];
let step=1;
function go(n){step=n;document.body.dataset.step=n;$("st").textContent=`Step ${n} of 5: ${STEPS[n-1]}`;$("back").style.visibility=n>1?"visible":"hidden";$("next").style.visibility=n<5?"visible":"hidden";scrollTo(0,0)}
$("back").onclick=()=>go(step-1);$("next").onclick=()=>go(step+1);go(1);
const EX={
"Fresher (detailed)":[0,"B.Com graduate seeking an accounts role","Commerce graduate with internship experience in bookkeeping. Comfortable with Excel and eager to learn.","B.Com, Example College, Bengaluru (2026), 78%\n12th Commerce, Example PU College (2023), 82%","Accounts intern, Example Traders (3 months)\n- Entered daily invoices\n- Helped match bank statements","Budget tracker in Excel for a college club","Excel, Tally, attention to detail, English, Kannada, Hindi","Asha (sample)"],
"Experienced employee":[12,"Senior customer support executive","Support professional with 5 years of experience handling customer queries and training new staff.","BBA, Example University (2021)","Senior executive, Example Services (2024 to present)\n- Lead a team of 6\n- Train new joiners\n\nSupport executive, Example Telecom (2021 to 2024)\n- Handled about 50 calls a day","Wrote a help guide that new staff use for common issues","Communication, problem solving, CRM tools, team leadership","Rahul (sample)"],
"Student or fresher":[0,"Computer Science student","Final-year student looking for an entry-level role where I can learn and contribute.","B.Sc. Computer Science, Example College (2027)","Summer intern, Example Company: helped test a web app.","Library management system built with Python.","Python, SQL, teamwork"],
"Software developer":[12,"Junior software developer","Developer who enjoys building clear, reliable web apps.","B.Tech Information Technology, Example University","Developer, Example Tech: built and fixed web features.","Online food ordering site with a shopping cart.","JavaScript, React, Git"],
"Sales and marketing":[6,"Marketing executive","Friendly communicator interested in campaigns and customer growth.","BBA Marketing, Example College","Sales associate, Example Store: advised customers on products.","Social media plan for a college event.","Communication, Canva, Excel"],
"Teacher":[3,"School teacher","Patient teacher who makes lessons simple and engaging.","B.Ed., Example Institute","Teaching intern, Example School: taught middle school maths.","Activity-based fraction lessons.","Lesson planning, classroom management"]};
Object.keys(EX).forEach(k=>$("ex").add(new Option(k)));
const COLS={"Layout: two columns":"cols","Layout: sidebar column":"side"};Object.keys(COLS).forEach(k=>$("ex").add(new Option(k)));
let before=null;
const put=v=>BASE.forEach(f=>{if(!F.some(x=>x[0]===f[0])){F.push(f);field(f)}$(f[0]).value=v[f[0]]||""});
$("ex").onchange=()=>{const c=COLS[$("ex").value];if(c){$("layout").value=c;mark(-1);draw();return}const e=EX[$("ex").value];if(!e)return;if(!before)before=Object.fromEntries(F.map(f=>[f[0],$(f[0]).value]));
put({name:e[7]||"Your Name",role:e[1],phone:"Your phone",email:"you@example.com",city:"Your city",summary:e[2],education:e[3],experience:e[4],projects:e[5],skills:e[6]});
F.filter(f=>!BASE.some(b=>b[0]===f[0])).forEach(f=>$(f[0]).value="");$("tpls").children[e[0]].click();$("undo").hidden=false};
$("undo").onclick=()=>{put(before);for(const k in before)if($(k))$(k).value=before[k];before=null;$("ex").value="";$("undo").hidden=true;draw()};
$("dl").onclick=async()=>{
const n=$("note"),b=$("dl");b.disabled=true;n.textContent="Preparing…";
const z=$("cv").style.zoom;$("cv").style.zoom=1;
try{const c=await html2canvas($("cv"),{scale:2,backgroundColor:"#ffffff"});
const count=Math.max(1,Math.round($("cv").offsetHeight/1123));
for(let i=0;i<count;i++){const part=document.createElement("canvas");part.width=c.width;part.height=2246;const g=part.getContext("2d");g.fillStyle="#fff";g.fillRect(0,0,part.width,part.height);g.drawImage(c,0,-2246*i);
const data=await new Promise(r=>part.toBlob(r,"image/png")),name=count>1?`resume-page-${i+1}.png`:"resume.png";
const u=URL.createObjectURL(data),l=document.createElement("a");l.href=u;l.download=name;l.click();setTimeout(()=>URL.revokeObjectURL(u),10000);}
n.textContent="Image saved. Check your Downloads or gallery."}
catch(e){n.textContent="The image wasn’t saved. Please try again."}
$("cv").style.zoom=z;b.disabled=false};
</script>
</body>
</html>
