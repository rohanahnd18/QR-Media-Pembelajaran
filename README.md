<!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Lab Geometri Seru: Rahasia Volume Prisma &amp; Limas</title>
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{--ink:#2b3a55;--mint:#7fe3d0;--honey:#ffd75e;--coral:#ff8a65;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}
body{margin:0;font-family:'Fredoka','Nunito','Quicksand',sans-serif;color:var(--ink);background:linear-gradient(180deg,#d8f0ff,#fff3d6);min-height:100vh}
.wrap{max-width:1000px;margin:auto;padding:12px}
header{display:flex;align-items:center;gap:12px;flex-wrap:wrap;background:#fff;border:3px solid var(--ink);border-radius:28px;padding:10px 14px;box-shadow:0 6px 0 var(--ink)}
h1{font-size:clamp(1.1rem,3.6vw,1.9rem);margin:0;line-height:1.15}
header p{margin:3px 0 0;font-size:clamp(.82rem,2.4vw,1rem)}
.hd{flex:1;min-width:200px}
.mas{width:64px;height:64px;flex:none;animation:bob 2.4s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(-5px) rotate(3deg)}}
.btn{font:inherit;font-weight:600;font-size:1rem;border:3px solid var(--ink);border-radius:18px;padding:10px 16px;background:var(--honey);color:var(--ink);cursor:pointer;box-shadow:0 5px 0 var(--ink);transition:transform .08s,box-shadow .08s;touch-action:manipulation}
.btn:active{transform:translateY(5px);box-shadow:0 0 0 var(--ink)}
.btn.bounce{animation:bn .4s}
@keyframes bn{30%{transform:scale(1.12,.9)}60%{transform:scale(.95,1.06)}}
.btn:disabled{opacity:.5;cursor:not-allowed}
.btn:focus-visible,select:focus-visible,input:focus-visible{outline:4px solid #3b82f6;outline-offset:2px}
.mint{background:var(--mint)}.coral{background:var(--coral)}.btn.on{background:#fff2a0;box-shadow:0 5px 0 var(--ink),0 0 0 4px var(--honey)}
.tabs{display:flex;gap:10px;margin-top:16px;flex-wrap:wrap}
.tab{flex:1;min-width:160px}
.card{background:#fff;border:3px solid var(--ink);border-radius:28px;padding:12px;box-shadow:0 6px 0 var(--ink);margin-top:14px}
canvas{display:block;width:100%;border-radius:20px;background:linear-gradient(#f2fbff,#fff7e2);border:3px solid var(--ink);touch-action:pan-y}
.ctrl{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-top:12px}
input[type=range]{flex:1;min-width:180px;accent-color:var(--coral);height:30px}
.say{display:flex;gap:10px;align-items:center;background:#fffbe6;border:3px dashed var(--ink);border-radius:20px;padding:10px;margin-top:12px}
.say svg{width:44px;height:44px;flex:none}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.chip{background:#e6fbf6;border:3px solid var(--ink);border-radius:16px;padding:6px 12px;font-weight:600}
.chip.hl{background:var(--honey);animation:pp .5s}
@keyframes pp{0%{transform:scale(.6)}70%{transform:scale(1.1)}}
table{width:100%;border-collapse:separate;border-spacing:0;border:3px solid var(--ink);border-radius:16px;overflow:hidden;margin-top:12px;text-align:center}
th,td{padding:8px;border-bottom:2px solid var(--ink)}th{background:var(--mint)}tr:last-child td{border-bottom:0}
td.f{background:#fff2a0;font-weight:700;animation:pp .5s}
select{font:inherit;font-weight:600;border:3px solid var(--ink);border-radius:16px;padding:9px 12px;background:#fff;color:var(--ink)}
[hidden]{display:none!important}
@media(prefers-reduced-motion:reduce){.mas{animation:none}}
</style></head><body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><symbol id="m" viewBox="0 0 64 64"><path d="M32 12V5" stroke="#2b3a55" stroke-width="3" stroke-linecap="round"/><circle cx="32" cy="5" r="3.5" fill="#ff8a65" stroke="#2b3a55" stroke-width="2"/><circle cx="32" cy="37" r="25" fill="#7fe3d0" stroke="#2b3a55" stroke-width="3"/><circle cx="23" cy="33" r="5" fill="#fff" stroke="#2b3a55" stroke-width="2"/><circle cx="41" cy="33" r="5" fill="#fff" stroke="#2b3a55" stroke-width="2"/><circle cx="24" cy="34" r="2.4" fill="#2b3a55"/><circle cx="42" cy="34" r="2.4" fill="#2b3a55"/><ellipse cx="16" cy="43" rx="4" ry="2.6" fill="#ff8a65" opacity=".7"/><ellipse cx="48" cy="43" rx="4" ry="2.6" fill="#ff8a65" opacity=".7"/><path d="M26 45q6 7 12 0" fill="none" stroke="#2b3a55" stroke-width="3" stroke-linecap="round"/></symbol></svg>
<div class="wrap">
<header>
<svg class="mas"><use href="#m"/></svg>
<div class="hd"><h1>Lab Geometri Seru: Rahasia Volume Prisma &amp; Limas</h1><p>Geser, tekan, dan amati! Catat temuanmu di LKPD ya.</p></div>
<button class="btn mint" id="snd" data-s="1" aria-pressed="true">🔊 Suara: ON</button>
</header>
<div class="tabs" role="tablist">
<button class="btn mint tab on" data-s="1" data-t="1" role="tab">Aktivitas 1 — Belah Balok Jadi Prisma</button>
<button class="btn mint tab" data-s="1" data-t="2" role="tab">Aktivitas 2 — Eksperimen Tuang Limas &amp; Prisma</button>
</div>

<section id="s1" class="card">
<canvas id="c1" role="img" aria-label="Balok isometrik yang bisa dibelah menjadi dua prisma segitiga"></canvas>
<div class="ctrl"><label for="sl" style="font-weight:600">Geser untuk membelah balok: <b id="pct">0%</b></label><input type="range" id="sl" min="0" max="100" value="0"></div>
<div class="ctrl">
<button class="btn" id="auto" data-s="1">▶ Putar Animasi Belah</button>
<button class="btn mint" id="hl" data-s="1" aria-pressed="false">✨ Sorot Luas Alas Segitiga</button>
<button class="btn coral" id="rs1" data-s="1">↺ Reset</button>
<button class="btn" id="rl">⟲ Putar Kiri</button><button class="btn" id="rr">Putar Kanan ⟳</button>
</div>
<div class="chips"><span class="chip">Volume Balok = p × l × t</span><span class="chip hl" id="ch1" hidden>Luas Alas Segitiga = ½ × p × l</span><span class="chip" id="ch2" hidden>Volume Prisma = Luas Alas × t</span></div>
<div class="say"><svg><use href="#m"/></svg><span id="obs1"></span></div>
</section>

<section id="s2" class="card" hidden>
<div class="ctrl"><label for="shp" style="font-weight:600">Pilih bentuk alas:</label>
<select id="shp"><option value="0">Alas Segiempat (Persegi)</option><option value="1">Alas Segitiga</option><option value="2">Alas Segilima</option></select>
<button class="btn coral" id="pour" data-s="1">Tuang Isi Limas ke Prisma!</button></div>
<canvas id="c2" style="margin-top:12px" role="img" aria-label="Limas berisi cairan dituang ke prisma bertanda skala sepertiga"></canvas>
<div class="chips"><span class="chip">Luas Alas (L) dan Tinggi (t) kedua wadah sama</span></div>
<div class="say"><svg><use href="#m"/></svg><span id="obs2"></span></div>
<table><thead><tr><th>Tuangan ke-</th><th>Prisma terisi</th></tr></thead>
<tbody><tr><td>Tuangan 1</td><td id="r1">–</td></tr><tr><td>Tuangan 2</td><td id="r2">–</td></tr><tr><td>Tuangan 3</td><td id="r3">–</td></tr></tbody></table>
<div class="chips"><span class="chip hl" id="ch3" hidden>Volume Limas = ⅓ × Volume Prisma = ⅓ × L × t</span></div>
</section>
</div>
<script>
const $=s=>document.querySelector(s),clamp=(v,a,b)=>Math.max(a,Math.min(b,v)),lerp=(a,b,t)=>a+(b-a)*t;
const ease=t=>t<.5?2*t*t:1-Math.pow(-2*t+2,2)/2,sm=q=>q*q*(3-2*q),backO=t=>1+2.70158*Math.pow(t-1,3)+1.70158*Math.pow(t-1,2);
const INK='#2b3a55';
/* ===== AUDIO (Web Audio API, tanpa file eksternal) ===== */
const A={x:null,on:true,
init(){if(!this.x){const C=window.AudioContext||window.webkitAudioContext;if(!C)return;const x=this.x=new C(),cp=x.createDynamicsCompressor();
this.m=x.createGain();this.m.gain.value=this.on?.5:0;this.m.connect(cp);cp.connect(x.destination);
const n=x.sampleRate*2,b=this.nb=x.createBuffer(1,n,x.sampleRate),d=b.getChannelData(0);let b0=0,b1=0,b2=0;
for(let i=0;i<n;i++){const w=Math.random()*2-1;b0=.99765*b0+w*.099046;b1=.963*b1+w*.2965164;b2=.57*b2+w*1.0526913;d[i]=(b0+b1+b2+w*.1848)*.2}
const s=this.src();this.wf=x.createBiquadFilter();this.wf.type='bandpass';this.wf.Q.value=2;this.wg=x.createGain();this.wg.gain.value=0;s.connect(this.wf);this.wf.connect(this.wg);this.wg.connect(this.m);s.start()}
if(this.x.state==='suspended')this.x.resume()},
src(){const s=this.x.createBufferSource();s.buffer=this.nb;s.loop=true;return s},
ok(){return this.x&&this.on},
tone(f,d,ty='sine',v=.2,to,dl=0){if(!this.ok())return;const x=this.x,t=x.currentTime+dl,o=x.createOscillator(),g=x.createGain();o.type=ty;o.frequency.setValueAtTime(f,t);if(to)o.frequency.exponentialRampToValueAtTime(to,t+d);
g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(v,t+.012);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);g.connect(this.m);o.start(t);o.stop(t+d+.05)},
sweep(f0,f1,d,v,q=1.5){if(!this.ok())return;const x=this.x,t=x.currentTime,s=this.src(),f=x.createBiquadFilter(),g=x.createGain();f.type='bandpass';f.Q.value=q;f.frequency.setValueAtTime(f0,t);f.frequency.exponentialRampToValueAtTime(f1,t+d);
g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(v,t+d*.2);g.gain.exponentialRampToValueAtTime(.0001,t+d);s.connect(f);f.connect(g);g.connect(this.m);s.start(t);s.stop(t+d+.05)},
pop(){this.tone(480,.1,'sine',.2,820)},
bloop(){this.tone(300,.14,'sine',.22,620);this.tone(620,.12,'sine',.12,900,.07)},
ting(){this.tone(1318,.7,'sine',.18);this.tone(1976,.5,'sine',.08)},
shimmer(){[784,988,1175,1568,1976].forEach((f,i)=>this.tone(f,.4,'triangle',.09,undefined,i*.07))},
plop(f){this.tone(f,.18,'sine',.25,f*1.6);this.tone(f*2,.3,'triangle',.08,undefined,.03)},
fan(){[523.25,659.25,783.99,1046.5].forEach((f,i)=>{const d=i==3?.8:.16;this.tone(f,d,'triangle',.22,undefined,i*.15);this.tone(f/2,d,'square',.035,undefined,i*.15)})},
swoosh(){this.sweep(2200,200,.45,.3,1);this.tone(520,.35,'sine',.1,140)},
pour(d){if(!this.ok())return;const x=this.x,t=x.currentTime,s=this.src(),f=x.createBiquadFilter(),g=x.createGain(),o=x.createOscillator(),og=x.createGain();
f.type='bandpass';f.Q.value=1.2;f.frequency.setValueAtTime(700,t);f.frequency.linearRampToValueAtTime(1500,t+d);
g.gain.setValueAtTime(.0001,t);g.gain.linearRampToValueAtTime(.3,t+.3);g.gain.setValueAtTime(.3,t+d-.4);g.gain.linearRampToValueAtTime(.0001,t+d);
o.frequency.value=11;og.gain.value=.07;o.connect(og);og.connect(g.gain);s.connect(f);f.connect(g);g.connect(this.m);s.start(t);o.start(t);s.stop(t+d+.05);o.stop(t+d+.05)},
whoosh(l,p){if(!this.x)return;const t=this.x.currentTime;this.wg.gain.setTargetAtTime(this.on?l*.22:0,t,.04);this.wf.frequency.setTargetAtTime(p,t,.04)},
mute(on){this.on=on;if(this.m)this.m.gain.setTargetAtTime(on?.5:0,this.x.currentTime,.02);if(!on&&this.x)this.whoosh(0,400)}};

/* ===== Kanvas responsif ===== */
function Cv(el){this.el=el;this.x=el.getContext('2d');this.fit=()=>{const w=el.parentElement.clientWidth-30;if(w<50)return;const n=w<640;this.W=n?560:900;this.H=n?540:500;const d=Math.min(devicePixelRatio||1,2);el.width=w*d;el.height=w*this.H/this.W*d;el.style.height=(w*this.H/this.W+6)+'px';this.k=el.width/this.W;this.n=n};this.fit()}
const c1=new Cv($('#c1')),c2=new Cv($('#c2'));
function rr(x,a,b,w,h,r){x.beginPath();x.roundRect?x.roundRect(a,b,w,h,r):x.rect(a,b,w,h)}
function tag(x,px,py,t,fs,al){x.font=`600 ${fs}px Fredoka,sans-serif`;const w=x.measureText(t).width+14,l=al=='l'?px:px-w/2;rr(x,l,py-fs*.9,w,fs*1.8,fs*.6);x.fillStyle='#fff';x.fill();x.lineWidth=2.5;x.strokeStyle=INK;x.stroke();x.fillStyle=INK;x.textAlign='left';x.textBaseline='middle';x.fillText(t,l+7,py+1)}
function poly(x,p,f,s,lw=3){x.beginPath();p.forEach((q,i)=>i?x.lineTo(q[0],q[1]):x.moveTo(q[0],q[1]));x.closePath();if(f){x.fillStyle=f;x.fill()}if(s!==0){x.lineWidth=lw;x.strokeStyle=INK;x.lineJoin='round';x.stroke()}}
function hull(p){p=p.slice().sort((a,b)=>a[0]-b[0]||a[1]-b[1]);const cr=(o,a,b)=>(a[0]-o[0])*(b[1]-o[1])-(a[1]-o[1])*(b[0]-o[0]),L=[],U=[];for(const q of p){while(L.length>1&&cr(L[L.length-2],L[L.length-1],q)<=0)L.pop();L.push(q)}for(const q of p.slice().reverse()){while(U.length>1&&cr(U[U.length-2],U[U.length-1],q)<=0)U.pop();U.push(q)}U.pop();L.pop();return L.concat(U)}

/* ===== TAB 1 ===== */
const T1={cur:0,vel:0,tg:0,done:false,hl:false,yaw:0,yawT:0,drag:0,time:0,q:false,k:''};
const sl=$('#sl');
function draw1(dt){
const T=T1,{x,W,H}=c1;T.time+=dt;
T.vel+=(70*(T.tg-T.cur)-10*T.vel)*dt;T.cur+=T.vel*dt;
if(T.tg==0&&Math.abs(T.cur)<.05&&Math.abs(T.vel)<.5){T.cur=0;T.vel=0}
if(T.q&&T.cur<3){T.tg=100;T.q=false}
A.whoosh(clamp(Math.abs(T.vel)/80,0,1),300+clamp(T.cur,0,100)*12);
if(T.tg>=100&&T.cur>=99.5&&!T.done){T.done=true;A.ting()}if(T.tg<95)T.done=false;
T.yaw+=(T.yawT-T.yaw)*Math.min(1,dt*8);
x.setTransform(c1.k,0,0,c1.k,0,0);x.clearRect(0,0,W,H);
const pp=4,ll=3,tt=2.5,s=Math.min(W/12.5,H/8.2),co=Math.cos(T.yaw),si=Math.sin(T.yaw),ox=W/2,oy=H/2+.9*s;
const sep=Math.max(0,(T.cur-25)/75)*2.6*s,fl=Math.sin(T.time*1.8)*H*.012;
const P=(a,b,z,dx)=>{const u=a-pp/2,v=b-ll/2,xr=u*co-v*si,yr=u*si+v*co;return[ox+dx+(xr-yr)*.866*s,oy+fl+(xr+yr)*.5*s-z*s,xr+yr]};
const pcs=[{pts:[[0,0],[0,ll],[pp,ll]],dx:-sep},{pts:[[0,0],[pp,0],[pp,ll]],dx:sep}];
pcs.forEach(p=>{p.d=P((p.pts[0][0]+p.pts[1][0]+p.pts[2][0])/3,(p.pts[0][1]+p.pts[1][1]+p.pts[2][1])/3,0,0)[2];
x.fillStyle='rgba(43,58,85,.14)';x.beginPath();x.ellipse(ox+p.dx,oy+1.75*s,2.5*s*(1-fl/H*2),.8*s,0,0,7);x.fill()});
pcs.sort((a,b)=>a.d-b.d);
for(const p of pcs){const q=p.pts,cx=(q[0][0]+q[1][0]+q[2][0])/3,cy=(q[0][1]+q[1][1]+q[2][1])/3;
for(let i=0;i<3;i++){const a=q[i],b=q[(i+1)%3],cut=i==2;let nx=b[1]-a[1],ny=a[0]-b[0];if(nx*((a[0]+b[0])/2-cx)+ny*((a[1]+b[1])/2-cy)<0){nx=-nx;ny=-ny}
const n=Math.hypot(nx,ny),rx=(nx*co-ny*si)/n,ry=(nx*si+ny*co)/n;if(rx+ry<=.02||(cut&&sep<2))continue;
poly(x,[P(a[0],a[1],0,p.dx),P(b[0],b[1],0,p.dx),P(b[0],b[1],tt,p.dx),P(a[0],a[1],tt,p.dx)],cut?'#fff0c2':rx>ry?'#4fc3ae':'#6fdcc7',1)}
const top=q.map(v=>P(v[0],v[1],tt,p.dx));poly(x,top,'#b6f3e6',1);
if(T.hl){x.globalAlpha=.55+.4*Math.sin(T.time*6);poly(x,top,'#ffd000',0);x.globalAlpha=1;poly(x,top,null,1)}
p.top=top}
if(T.hl)for(const p of pcs){const c=p.top.reduce((a,b)=>[a[0]+b[0]/3,a[1]+b[1]/3],[0,0]);tag(x,c[0],c[1],'½ × p × l',Math.max(11,s*.3))}
if(sep<2&&T.cur>1){const a=P(0,0,tt,0),b=P(pp,ll,tt,0),f=clamp(T.cur/25,0,1),e=[lerp(a[0],b[0],f),lerp(a[1],b[1],f)];
x.lineCap='round';x.strokeStyle='rgba(255,215,0,.5)';x.lineWidth=11;x.beginPath();x.moveTo(a[0],a[1]);x.lineTo(e[0],e[1]);x.stroke();x.strokeStyle='#fff';x.lineWidth=3;x.stroke();
x.save();x.translate(e[0],e[1]);x.rotate(T.time*4);x.fillStyle='#fff';x.strokeStyle=INK;x.lineWidth=2;x.beginPath();for(let i=0;i<8;i++){const r=i%2?4:11,an=i*Math.PI/4;x.lineTo(r*Math.cos(an),r*Math.sin(an))}x.closePath();x.fill();x.stroke();x.restore()}
const fs=Math.max(13,s*.36),a1=P(pp/2,ll,0,-sep),a2=P(pp,ll/2,0,sep),a3=P(pp,ll,tt/2,sep);
tag(x,a1[0]-s*.45,a1[1]+s*.45,'p',fs);tag(x,a2[0]+s*.45,a2[1]+s*.45,'l',fs);tag(x,a3[0],a3[1],'t',fs);
/* UI */
if(!T.drag)sl.value=clamp(T.cur,0,100);$('#pct').textContent=Math.round(clamp(T.cur,0,100))+'%';
const k=T.cur>=99?3:T.cur>25?2:T.cur>1?1:0;
if(k!=T.k){T.k=k;$('#obs1').textContent=['Ini balok utuh dengan panjang p, lebar l, dan tinggi t. Geser slider untuk membelahnya!','Lihat garis potong berkilau di diagonal alas balok…','Balok sedang terpisah menjadi dua bagian…','Yeay! Balok terbelah menjadi 2 Prisma Segitiga sama besar. Tinggi prisma = t'][k];$('#ch2').hidden=k<3}
}
sl.addEventListener('pointerdown',()=>T1.drag=1);['pointerup','pointercancel','blur'].forEach(e=>sl.addEventListener(e,()=>T1.drag=0));
sl.addEventListener('input',()=>{T1.tg=+sl.value;T1.q=false});
$('#auto').onclick=()=>{if(T1.tg>=100){T1.tg=0;T1.q=true}else T1.tg=100;A.init()};
$('#rs1').onclick=()=>{T1.tg=0;T1.q=false};
$('#hl').onclick=e=>{T1.hl=!T1.hl;e.currentTarget.classList.toggle('on',T1.hl);e.currentTarget.setAttribute('aria-pressed',T1.hl);$('#ch1').hidden=!T1.hl;if(T1.hl)A.shimmer();else A.pop()};
$('#rl').onclick=()=>T1.yawT=clamp(T1.yawT-.22,-.6,.6);$('#rr').onclick=()=>T1.yawT=clamp(T1.yawT+.22,-.6,.6);
let dx0=null;c1.el.addEventListener('pointerdown',e=>{dx0=e.clientX;c1.el.setPointerCapture(e.pointerId)});
c1.el.addEventListener('pointermove',e=>{if(dx0!=null){T1.yawT=clamp(T1.yawT+(e.clientX-dx0)*.008,-.6,.6);dx0=e.clientX}});
['pointerup','pointercancel'].forEach(e=>c1.el.addEventListener(e,()=>dx0=null));

/* ===== TAB 2 ===== */
const SH=[{N:4,a:Math.PI/4,r:1.15},{N:3,a:-Math.PI/2,r:1.3},{N:5,a:-Math.PI/2,r:1.05}];
const S={sh:0,n:0,ph:'idle',t:0,f0:0,f:0,v:1,ang:0,angE:0,mv:0,pop:1,fl:0,dis:null};
const conf=[],spl=[];let now=0;
const MSG0='Limas penuh cairan. Tekan tombol untuk mulai menuang!';
function reset2(snd){S.n=0;S.ph='idle';S.t=0;S.f=S.f0=0;S.v=1;S.ang=S.mv=0;conf.length=spl.length=0;['r1','r2','r3'].forEach(i=>{const e=$('#'+i);e.textContent='–';e.className=''});$('#ch3').hidden=true;$('#obs2').textContent=MSG0;$('#pour').textContent='Tuang Isi Limas ke Prisma!';if(snd)A.swoosh()}
function burst(){const W=c2.W;for(let i=0;i<150;i++)conf.push({x:Math.random()*W,y:-20-Math.random()*220,vx:(Math.random()-.5)*90,vy:90+Math.random()*160,r:Math.random()*6,vr:(Math.random()-.5)*10,c:['#ff8a65','#ffd75e','#7fe3d0','#8ab4ff','#ff9ec4'][i%5],s:6+Math.random()*6})}
function draw2(dt){
const T=S,{x,W,H}=c2;now+=dt;T.t+=dt;T.pop=Math.min(1,T.pop+dt/.6);
const K=.4,R=clamp(W*.095,54,76)*SH[T.sh].r/1.15,HH=Math.min(190,H*.38),cy=H*.76,pcx=W*.25,qcx=W*(c2.n?.66:.7);
const sh=SH[T.sh],pl=[...Array(sh.N)].map((_,k)=>{const a=sh.a+k*2*Math.PI/sh.N;return[R*Math.cos(a),R*Math.sin(a)]}),um=Math.max(...pl.map(p=>p[0])),vm=Math.max(...pl.map(p=>p[1]));
/* state machine */
if(T.ph=='tilt'){const p=clamp(T.t/.9,0,1),e=ease(p);T.mv=e;T.ang=e*1.22;T.v=1;if(p>=1){T.ph='pour';T.t=0;A.pour(2.6)}}
else if(T.ph=='pour'){const q=clamp(T.t/2.6,0,1),e=sm(q);T.v=1-e;T.ang=1.22+.5*e;T.f=T.f0+(1-T.v)/3;T.fl=clamp(Math.min(T.t/.3,(2.6-T.t)/.4),0,1);
if(q>=1){T.n++;T.f=T.n/3;T.v=0;T.fl=0;T.angE=T.ang;T.ph='back';T.t=0;const n=T.n,e=$('#r'+n);e.textContent=n+'/3';e.className='f';
$('#obs2').textContent=n<3?`Tuangan ke-${n} berhasil! Prisma terisi ${n}/3 bagian.`:'Tuangan ke-3 selesai! Prisma terisi penuh (3/3)!';
if(n==1)A.plop(523.25);if(n==2)A.plop(659.25);if(n==3){A.fan();burst();$('#ch3').hidden=false}}}
else if(T.ph=='back'){const e=ease(clamp(T.t/.8,0,1));T.ang=T.angE*(1-e);T.mv=1-e;if(T.t>=.8){T.ang=T.mv=0;if(T.n<3){T.ph='refill';T.t=0}else{T.ph='idle';$('#pour').textContent='↺ Ulangi Percobaan'}}}
else if(T.ph=='refill'){T.v=clamp(T.t/.8,0,1);if(T.t>=.8){T.v=1;T.ph='idle'}}
const dis=T.ph!='idle';if(dis!==T.dis){T.dis=dis;$('#pour').disabled=dis}
x.setTransform(c2.k,0,0,c2.k,0,0);x.clearRect(0,0,W,H);
x.save();if(T.pop<1){const e=backO(T.pop);x.translate(W/2,cy);x.scale(e,e);x.translate(-W/2,-cy)}
/* helper wadah */
function vessel(pj,sc,L){const bot=pl.map(p=>pj(p[0]*sc(0),p[1]*sc(0),0)),top=pl.map(p=>pj(p[0]*sc(HH),p[1]*sc(HH),HH)),hl=hull(bot.concat(top));
x.beginPath();hl.forEach((q,i)=>i?x.lineTo(q[0],q[1]):x.moveTo(q[0],q[1]));x.closePath();x.fillStyle='rgba(255,255,255,.45)';x.fill();
if(L.vol>.01){x.save();x.clip();const y0=L.ys-L.Ks;x.beginPath();x.moveTo(-5,H+5);for(let xx=-5;xx<=W+5;xx+=8)x.lineTo(xx,y0+Math.sin(xx*.09+now*3)*2);x.lineTo(W+5,H+5);x.closePath();x.fillStyle='#ff8e6b';x.fill();
if(L.poly&&L.a>0){x.globalAlpha=L.a;poly(x,L.poly.map((q,i)=>[q[0],q[1]+Math.sin(now*3+i)*1.3]),'#ffb89c',0);x.globalAlpha=1}x.restore()}
x.lineJoin='round';x.strokeStyle='rgba(43,58,85,.75)';x.lineWidth=2.5;x.beginPath();pl.forEach((p,i)=>{const a=bot[i],b=top[i];x.moveTo(a[0],a[1]);x.lineTo(b[0],b[1])});x.stroke();
poly(x,bot,null,1,2.5);poly(x,top,null,1,3.5);
x.strokeStyle='rgba(255,255,255,.9)';x.lineWidth=5;x.lineCap='round';const g0=top[pl.findIndex(p=>p[0]==Math.min(...pl.map(q=>q[0])))]||top[0];x.beginPath();x.moveTo(g0[0]+9,g0[1]+14);x.lineTo(g0[0]+9,g0[1]+HH*.4);x.stroke()}
/* alas ikon + bayangan */
const base=(cx)=>{x.fillStyle='rgba(43,58,85,.14)';x.beginPath();x.ellipse(cx,cy+3,R*1.1,R*K*.9,0,0,7);x.fill();const by=cy+vm*K+36;poly(x,pl.map(p=>[cx+p[0]*.3,by+p[1]*.3]),'#b6f3e6',1,2.5);x.fillStyle=INK;x.font='600 13px Fredoka,sans-serif';x.textAlign='center';x.textBaseline='middle';x.fillText('L',cx,by);x.fillText('alas (L) sama',cx,by+R*.3+16)};
base(pcx);base(qcx);
/* prisma */
vessel((u,v,z)=>[qcx+u,cy+v*K-z],()=>1,{vol:T.f,ys:cy-T.f*HH,Ks:K*vm,a:1,poly:pl.map(p=>[qcx+p[0],cy+p[1]*K-T.f*HH])});
x.setLineDash([7,5]);x.strokeStyle=INK;x.lineWidth=2.5;
['1/3 tinggi','2/3 tinggi','3/3 tinggi (Penuh)'].forEach((t,i)=>{const z=HH*(i+1)/3;x.beginPath();pl.forEach((p,j)=>{if(p[1]>-vm*.2){const q=qcx+p[0];x.lineTo(q,cy+p[1]*K-z)}});x.stroke();x.beginPath()});
x.setLineDash([]);
['1/3 tinggi','2/3 tinggi','3/3 tinggi (Penuh)'].forEach((t,i)=>tag(x,qcx+um+8,cy-HH*(i+1)/3,t,c2.n?12:14,'l'));
/* limas (terbalik, ujung di bawah) */
const lip0=[pcx+um,cy-HH],lip1=[qcx-um*.35,cy-HH-70],pv=[lerp(lip0[0],lip1[0],T.mv),lerp(lip0[1],lip1[1],T.mv)],cs=Math.cos(T.ang),sn=Math.sin(T.ang);
const pj=(u,v,z)=>{const du=u-um,dz=z-HH;return[pv[0]+du*cs+dz*sn,pv[1]+v*K-(-du*sn+dz*cs)]};
const r=Math.cbrt(clamp(T.v,0,1)),ap=pj(0,0,0),rc=pj(0,0,HH),fl=pj(-um,0,HH),ys0=[ap[1],rc[1],pv[1],fl[1]],yM=Math.max(...ys0),ym=Math.min(...ys0);
const ys=Math.max(yM-r*(yM-ym),pv[1]),sa=clamp(1-T.ang/.3,0,1);
if(T.ph=='pour'&&T.fl>.02){const sx=pv[0]+14,ysP=cy-T.f*HH,w=8*T.fl+1.5;x.lineCap='round';
for(const[c,lw]of[[INK,w+5],['#ff8e6b',w]]){x.strokeStyle=c;x.lineWidth=lw;x.beginPath();x.moveTo(pv[0],pv[1]);x.quadraticCurveTo(sx,pv[1]+4,sx,pv[1]+28);x.lineTo(sx,ysP);x.stroke()}
if(T.fl>.2&&Math.random()<.7)spl.push({x:sx,y:ysP,vx:(Math.random()-.5)*90,vy:-(70+Math.random()*110),l:.55})}
vessel(pj,z=>z/HH,{vol:r,ys,Ks:K*vm*r*sa,a:sa,poly:sa>0?pl.map(p=>pj(p[0]*r,p[1]*r,r*HH)):null});
x.restore();
for(let i=spl.length-1;i>=0;i--){const p=spl[i];p.l-=dt;p.vy+=500*dt;p.x+=p.vx*dt;p.y+=p.vy*dt;if(p.l<=0){spl.splice(i,1);continue}x.fillStyle='#ff8e6b';x.beginPath();x.arc(p.x,p.y,3,0,7);x.fill()}
for(let i=conf.length-1;i>=0;i--){const p=conf[i];p.x+=p.vx*dt;p.y+=p.vy*dt;p.r+=p.vr*dt;if(p.y>H+20){conf.splice(i,1);continue}x.save();x.translate(p.x,p.y);x.rotate(p.r);x.fillStyle=p.c;x.fillRect(-p.s/2,-p.s/4,p.s,p.s/2);x.restore()}
}
$('#pour').onclick=()=>{A.init();if(S.n>=3&&S.ph=='idle'){reset2(true)}else if(S.ph=='idle'){S.ph='tilt';S.t=0;S.f0=S.n/3;S.v=1}};
$('#shp').onchange=e=>{S.sh=+e.target.value;reset2(false);S.pop=0;A.pop();$('#obs2').textContent='Bentuk alas diganti! Luas Alas (L) dan Tinggi (t) kedua wadah sama. '+MSG0};

/* ===== Umum ===== */
let tab=1;
function setTab(n){tab=n;$('#s1').hidden=n!=1;$('#s2').hidden=n!=2;document.querySelectorAll('.tab').forEach(b=>{const on=b.dataset.t==n;b.classList.toggle('on',on);b.setAttribute('aria-selected',on)});A.bloop();A.whoosh(0,400);c1.fit();c2.fit()}
document.querySelectorAll('.tab').forEach(b=>b.addEventListener('click',()=>setTab(+b.dataset.t)));
$('#snd').onclick=e=>{A.init();const on=!A.on;A.mute(on);e.currentTarget.textContent=on?'🔊 Suara: ON':'🔇 Suara: OFF';e.currentTarget.setAttribute('aria-pressed',on);if(on)A.pop()};
addEventListener('pointerdown',()=>A.init(),{passive:true});addEventListener('keydown',()=>A.init());
document.addEventListener('click',e=>{const b=e.target.closest('.btn');if(!b)return;A.init();b.classList.remove('bounce');void b.offsetWidth;b.classList.add('bounce');if(!b.dataset.s)A.pop()});
addEventListener('resize',()=>{c1.fit();c2.fit()});
reset2(false);let last=performance.now();
(function loop(t){const dt=Math.min(.05,(t-last)/1000);last=t;try{tab==1?draw1(dt):draw2(dt)}catch(e){console.error(e)}requestAnimationFrame(loop)})(last);
</script></body></html>
