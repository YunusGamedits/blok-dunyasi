<!DOCTYPE html>
<html lang="tr"><head><meta charset="utf-8"><title>Blok Dünyası</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap">
<style>
:root{--ui:rgba(0,0,0,.55);--tx:#fff;--on:#fff}
@media (prefers-color-scheme:dark){:root{--ui:rgba(0,0,0,.65)}}
html,body{margin:0;height:100%;overflow:hidden;background:#87ceeb;touch-action:none;user-select:none;-webkit-user-select:none;font:10px 'Press Start 2P',monospace;color:var(--tx)}
canvas{display:block;width:100%;height:100%}
#ui{position:fixed;inset:0;pointer-events:none}
#ui>*{position:absolute}
button{font:inherit;cursor:pointer}
.btn{pointer-events:auto;background:#7a7a7a;border:2px solid #000;box-shadow:inset 2px 2px #bbb,inset -2px -2px #444;color:#fff;text-shadow:2px 2px #333;padding:10px 12px}
#top{top:calc(env(safe-area-inset-top,0px) + 8px);right:8px;display:flex;gap:6px}
#cross:before,#cross:after{content:"";position:absolute;background:#fff;mix-blend-mode:difference}
#cross{left:50%;top:50%;width:0;height:0}
#cross:before{left:-10px;top:-1px;width:20px;height:2px}#cross:after{top:-10px;left:-1px;height:20px;width:2px}
#hp{bottom:calc(env(safe-area-inset-bottom,0px) + 62px);left:50%;transform:translateX(-50%);color:#e33;font-size:12px;letter-spacing:1px;white-space:nowrap}
#hb{bottom:calc(env(safe-area-inset-bottom,0px) + 10px);left:50%;transform:translateX(-50%);display:flex;gap:2px;pointer-events:auto;background:var(--ui);padding:3px}
.sl{position:relative;width:36px;height:36px;box-sizing:border-box;background:#8b8b8b;box-shadow:inset 2px 2px #373737,inset -2px -2px #fff}
#hb .sl{background:#0006;box-shadow:none;border:3px solid #555}
.sl.on{border:3px solid var(--on);box-shadow:0 0 0 2px #000}
.ic{position:absolute;inset:2px;background-size:100% 100%;image-rendering:pixelated}
.sl b{position:absolute;right:2px;bottom:0;font-size:9px;text-shadow:2px 2px #000}
#jump,#down{pointer-events:auto;right:14px;width:64px;height:64px;border-radius:50%;border:0;background:var(--ui);color:var(--tx);font-size:16px}
#jump{bottom:calc(env(safe-area-inset-bottom,0px) + 84px)}
#down{bottom:calc(env(safe-area-inset-bottom,0px) + 158px);display:none}
#stick{display:none;width:100px;height:100px;margin:-50px;border-radius:50%;background:var(--ui)}
#knob{position:absolute;left:30px;top:30px;width:40px;height:40px;border-radius:50%;background:#fff8}
#inv{display:none;position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);background:#c6c6c6;border:3px solid #000;box-shadow:inset 3px 3px #fff,inset -3px -3px #555;padding:14px;color:#333;max-width:96vw;box-sizing:border-box;text-align:center}
#inv h2{font-size:11px;margin:0 0 10px}
.g{display:grid;grid-template-columns:repeat(9,36px);gap:2px;justify-content:center;margin-bottom:10px}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;text-align:center;line-height:1.7;padding:16px}
#menu h1{font-size:22px;margin:0 0 14px;text-shadow:4px 4px #000}
#menu .btn{width:min(300px,86vw);padding:14px}
#menu p{font-size:8px;max-width:300px;text-shadow:2px 2px #000}
</style></head><body>
<canvas id="cv"></canvas>
<div id="ui"><div id="cross"></div><div id="hp"></div><div id="top"><button class="btn" id="bm">⛏ Kır</button><button class="btn" id="bi">Çanta</button><button class="btn" id="bn">☰</button></div>
<button id="jump">▲</button><button id="down">▼</button><div id="stick"><div id="knob"></div></div><div id="hb"></div></div>
<div id="inv"></div>
<div id="menu"><h1>Blok Dünyası</h1><button class="btn" data-m="0">Hayatta Kalma</button><button class="btn" data-m="1">Yaratıcı</button>
<p>Sol yarı: yürü · Sağ yarı: sürükle, bak · Dokun: kır/koy · Yaratıcıda Zıpla’ya iki kez bas: uç</p></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const CS=16,HT=48,R=3,ch=new Map(),key=(a,b)=>a+','+b,S0=Math.random()*500;
const hs=(a,b,c)=>{let h=Math.sin(a*12.9898+b*78.233+c*37.719)*43758.5453;return h-Math.floor(h)};
const n2=(x,z)=>{const xi=Math.floor(x),zi=Math.floor(z),fx=x-xi,fz=z-zi,u=fx*fx*(3-2*fx),v=fz*fz*(3-2*fz),
 a=hs(xi,zi,S0),b=hs(xi+1,zi,S0),c=hs(xi,zi+1,S0),d=hs(xi+1,zi+1,S0);return a+(b-a)*u+(c-a)*v+(a-b-c+d)*u*v};
const hgt=(x,z)=>15+n2(x/48,z/48)*16+n2(x/14,z/14)*6;
// 32x32 piksel dokular
const sh=(c,r,a=.25)=>c.map(v=>Math.max(0,Math.min(255,v*(1-a+2*a*r))));
const G=[88,160,52],D_=[134,96,67];
const TF=[(x,y,r)=>sh(G,r),(x,y,r)=>y<5+hs(x,1,9)*4?sh(G,r):sh(D_,r,.3),(x,y,r)=>sh(D_,r,.3),
 (x,y,r)=>sh([125,125,125],r,hs(x>>2,y>>2,3)>.75?.5:.2),
 (x,y,r)=>sh([102,76,42],r,x%8<1||hs(x>>1,0,5)>.8?.5:.2),
 (x,y,r)=>{const d=Math.max(Math.abs(x-15.5),Math.abs(y-15.5));return d>14?sh([102,76,42],r):sh(d%6<2?[165,128,76]:[132,100,60],r,.15)},
 (x,y,r)=>sh([56,130,44],r,.45),(x,y,r)=>y%8==0?sh([120,90,50],r,.15):sh([190,152,92],r,.15),
 (x,y,r)=>sh([219,207,142],r,.12),
 (x,y,r)=>x%8==0||y%8==0?sh([60,60,60],r,.1):sh([125,125,125],hs(x>>3,y>>3,2),.35)];
const A=document.createElement('canvas');A.width=A.height=128;const X=A.getContext('2d');
TF.forEach((f,t)=>{const im=X.createImageData(32,32);for(let y=0;y<32;y++)for(let x=0;x<32;x++){const c=f(x,y,hs(x,y,t+.5)),i=(y*32+x)*4;im.data[i]=c[0];im.data[i+1]=c[1];im.data[i+2]=c[2];im.data[i+3]=255}X.putImageData(im,(t&3)*32,(t>>2)*32)});
const tex=new THREE.CanvasTexture(A);tex.magFilter=tex.minFilter=THREE.NearestFilter;
const TU=[],tu=t=>TU[t]||(TU[t]=(()=>{const c=document.createElement('canvas');c.width=c.height=32;c.getContext('2d').drawImage(A,(t&3)*32,(t>>2)*32,32,32,0,0,32,32);return c.toDataURL()})());
const TILE=[0,[0,1,2],[2,2,2],[3,3,3],[5,4,5],[6,6,6],[7,7,7],[8,8,8],[9,9,9]],DROP={1:2,3:8};
const icon=id=>`<i class="ic" style="background-image:url(${tu(TILE[id][1])})"></i>`;
const F=[{d:[1,0,0],c:[[1,0,1],[1,0,0],[1,1,0],[1,1,1]],s:.8},{d:[-1,0,0],c:[[0,0,0],[0,0,1],[0,1,1],[0,1,0]],s:.8},
 {d:[0,1,0],c:[[0,1,1],[1,1,1],[1,1,0],[0,1,0]],s:1},{d:[0,-1,0],c:[[0,0,0],[1,0,0],[1,0,1],[0,0,1]],s:.5},
 {d:[0,0,1],c:[[0,0,1],[1,0,1],[1,1,1],[0,1,1]],s:.7},{d:[0,0,-1],c:[[1,0,0],[0,0,0],[0,1,0],[1,1,0]],s:.7}];
const UV=[[0,0],[1,0],[1,1],[0,1]];
// dünya
const get=(x,y,z)=>{if(y<0||y>=HT)return 0;const c=ch.get(key(x>>4,z>>4));return c?c.d[(y*CS+(z&15))*CS+(x&15)]:0};
function setb(x,y,z,v){if(y<0||y>=HT)return;const c=ch.get(key(x>>4,z>>4));if(!c)return;c.d[(y*CS+(z&15))*CS+(x&15)]=v;c.dirty=true;
 for(const[dx,dz,e]of[[-1,0,(x&15)==0],[1,0,(x&15)==15],[0,-1,(z&15)==0],[0,1,(z&15)==15]])if(e){const n=ch.get(key((x>>4)+dx,(z>>4)+dz));if(n)n.dirty=true}}
function gen(cx,cz){
  const d=new Uint8Array(CS*HT*CS),c={d,cx,cz,m:null,dirty:true};ch.set(key(cx,cz),c);
  for(let x=0;x<CS;x++)for(let z=0;z<CS;z++){
    const wx=cx*CS+x,wz=cz*CS+z,h=Math.floor(hgt(wx,wz));
    for(let y=0;y<=h;y++)d[(y*CS+z)*CS+x]=y==h?(h<19?7:1):y>h-4?2:3;
    if(h>=19&&x>1&&x<14&&z>1&&z<14&&hs(wx,wz,S0+7)>.985){
      for(let j=1;j<=5;j++)d[((h+j)*CS+z)*CS+x]=4;
      for(let yy=h+4;yy<=h+6;yy++){const r=yy==h+6?1:2;
        for(let a=-r;a<=r;a++)for(let b=-r;b<=r;b++){const i=(yy*CS+z+b)*CS+x+a;if(!d[i]&&!(r==2&&Math.abs(a)==2&&Math.abs(b)==2))d[i]=5}}
    }
  }
}
const cv=document.getElementById('cv'),Rn=new THREE.WebGLRenderer({canvas:cv});Rn.setPixelRatio(Math.min(devicePixelRatio,2));
const scene=new THREE.Scene();scene.background=new THREE.Color();scene.fog=new THREE.Fog(0x87ceeb,18,R*16+4);
const cam=new THREE.PerspectiveCamera(72,1,.05,120);cam.rotation.order='YXZ';
const mat=new THREE.MeshBasicMaterial({map:tex,vertexColors:true});
const box=new THREE.LineSegments(new THREE.EdgesGeometry(new THREE.BoxGeometry(1.01,1.01,1.01)),new THREE.LineBasicMaterial({color:0}));scene.add(box);
function build(c){
  const p=[],k=[],u=[],ind=[];let n=0;const ox=c.cx*CS,oz=c.cz*CS;
  for(let y=0;y<HT;y++)for(let z=0;z<CS;z++)for(let x=0;x<CS;x++){
    const t=c.d[(y*CS+z)*CS+x];if(!t)continue;const wx=ox+x,wz=oz+z;
    F.forEach((f,i)=>{
      if(get(wx+f.d[0],y+f.d[1],wz+f.d[2]))return;
      const tl=TILE[t][i==2?0:i==3?2:1],cu=(tl&3)/4,cw=1-((tl>>2)+1)/4;
      f.c.forEach((q,j)=>{p.push(wx+q[0],y+q[1],wz+q[2]);k.push(f.s,f.s,f.s);u.push(cu+UV[j][0]*.25,cw+UV[j][1]*.25)});
      ind.push(n,n+1,n+2,n,n+2,n+3);n+=4;
    });
  }
  const g=new THREE.BufferGeometry();
  g.setAttribute('position',new THREE.Float32BufferAttribute(p,3));g.setAttribute('color',new THREE.Float32BufferAttribute(k,3));
  g.setAttribute('uv',new THREE.Float32BufferAttribute(u,2));g.setIndex(ind);
  if(c.m){c.m.geometry.dispose();c.m.geometry=g}else{c.m=new THREE.Mesh(g,mat);scene.add(c.m)}
  c.dirty=false;
}
const OFF=[];for(let a=-R-1;a<=R+1;a++)for(let b=-R-1;b<=R+1;b++)OFF.push([a,b]);OFF.sort((p,q)=>p[0]**2+p[1]**2-q[0]**2-q[1]**2);
const P={x:8.5,y:40,z:8.5,vy:0,yaw:0,pitch:-.25,on:false};
function stream(){
  const pc=Math.floor(P.x)>>4,pz=Math.floor(P.z)>>4;let g=0;
  for(const[a,b]of OFF)if(!ch.has(key(pc+a,pz+b))){gen(pc+a,pz+b);if(++g>=2)break}
  for(const[a,b]of OFF){if(a*a+b*b>R*R+2)continue;const c=ch.get(key(pc+a,pz+b));
    if(c&&c.dirty&&[[1,0],[-1,0],[0,1],[0,-1]].every(([i,j])=>ch.has(key(c.cx+i,c.cz+j)))){build(c);break}}
  for(const c of ch.values())if(c.m){const dx=c.cx-pc,dz=c.cz-pz,d2=dx*dx+dz*dz;
    if(d2>(R+2)**2){scene.remove(c.m);c.m.geometry.dispose();c.m=null;c.dirty=true}else c.m.visible=d2<=R*R+2}
}
// oyuncu
const solid=(x,y,z)=>{x=Math.floor(x);y=Math.floor(y);z=Math.floor(z);return !ch.has(key(x>>4,z>>4))||get(x,y,z)>0};
const hit=(x,y,z)=>{for(const a of[-.3,.3])for(const b of[-.3,.3])for(const h of[0,.9,1.7])if(solid(x+a,y+h,z+b))return true;return false};
const ground=(x,z)=>{let y=HT-1;while(y>0&&!get(x,y,z))y--;return y};
let topY=0;function respawn(){P.x=8.5;P.z=8.5;P.y=ground(8,8)+1.01;P.vy=0;topY=P.y}
for(let i=0;i<40;i++)stream();respawn();
// envanter ve arayüz
const $=id=>document.getElementById(id),hb=$('hb'),inv=$('inv'),menu=$('menu'),hpEl=$('hp');
const S=Array(36).fill(null);let sel=0,held=-1,gm=-1,hp=10,fly=false,pm=0,jump=false,dn=false,lj=0,regen=0;
const slot=(s,on,a)=>`<div class="sl${on?' on':''}" ${a}>${s?icon(s.id)+(gm==0&&s.n>1?`<b>${s.n}</b>`:''):''}</div>`;
function ui(){
  hb.innerHTML=S.slice(0,9).map((s,i)=>slot(s,i==sel,`data-i="${i}"`)).join('');
  hpEl.innerHTML=gm==0?'♥'.repeat(hp)+'<span style="opacity:.3">'+'♥'.repeat(10-hp)+'</span>':'';
  if(inv.style.display=='block')ri();
}
function ri(){
  let h='<h2>Envanter</h2>';
  if(gm==1)h+='<div class="g">'+[1,2,3,4,5,6,7,8].map(id=>`<div class="sl" data-p="${id}">${icon(id)}</div>`).join('')+'</div>';
  h+='<div class="g">'+[...Array(36).keys()].map(i=>(i+9)%36).map(i=>slot(S[i],i==held,`data-s="${i}"`)).join('')+'</div><button class="btn" id="ic">Kapat</button>';
  inv.innerHTML=h;
}
function add(id){const s=S.find(s=>s&&s.id==id&&s.n<64);if(s)s.n++;else{const i=S.indexOf(null);if(i>=0)S[i]={id,n:1}}ui()}
hb.onpointerdown=e=>{const t=e.target.closest('[data-i]');if(t){sel=+t.dataset.i;ui()}};
inv.onpointerdown=e=>{const t=e.target.closest('[data-p],[data-s],#ic');if(!t)return;
  if(t.id=='ic'){inv.style.display='none';return}
  if(t.dataset.p)S[sel]={id:+t.dataset.p,n:64};
  else{const i=+t.dataset.s;if(held<0)held=i;else{[S[held],S[i]]=[S[i],S[held]];held=-1}}
  ui()};
$('bi').onclick=()=>{held=-1;inv.style.display='block';ri()};
$('bm').onclick=()=>{pm=1-pm;$('bm').textContent=pm?'🧱 Koy':'⛏ Kır'};
$('bn').onclick=()=>{menu.style.display='flex'};
menu.onclick=e=>{const m=e.target.dataset.m;if(m===undefined)return;start(+m)};
function start(m){
  if(m!=gm){gm=m;S.fill(null);hp=10;fly=false;sel=0;if(m==1)for(let i=0;i<8;i++)S[i]={id:i+1,n:64}}
  menu.style.display='none';ui();
}
function hurt(n){hp-=n;if(hp<=0){hp=10;respawn()}ui()}
// ışın ve eylem
function ray(){
  const d=new THREE.Vector3(0,0,-1).applyEuler(cam.rotation),o=cam.position;let l=null;
  for(let t=0;t<5.5;t+=.04){
    const x=Math.floor(o.x+d.x*t),y=Math.floor(o.y+d.y*t),z=Math.floor(o.z+d.z*t);
    if(get(x,y,z))return{x,y,z,p:l};
    if(!l||l[0]!=x||l[1]!=y||l[2]!=z)l=[x,y,z];
  }
  return null;
}
function act(m){
  const r=ray();if(!r)return;
  if(m==0){if(r.y==0)return;const id=get(r.x,r.y,r.z);setb(r.x,r.y,r.z,0);if(gm==0)add(DROP[id]||id)}
  else if(r.p){const s=S[sel];if(!s)return;const[a,b,c]=r.p;setb(a,b,c,s.id);
    if(hit(P.x,P.y,P.z)){setb(a,b,c,0);return}
    if(gm==0&&--s.n<=0)S[sel]=null;ui()}
}
// kontroller
const J={x:0,y:0},K={},stick=$('stick'),knob=$('knob'),pts={};
function tapJump(){const n=performance.now();if(gm==1&&n-lj<300)fly=!fly;lj=n;jump=true}
const jb=$('jump'),db=$('down');
jb.onpointerdown=tapJump;jb.onpointerup=jb.onpointerleave=()=>jump=false;
db.onpointerdown=()=>dn=true;db.onpointerup=db.onpointerleave=()=>dn=false;
cv.addEventListener('contextmenu',e=>e.preventDefault());
cv.addEventListener('pointerdown',e=>{
  cv.setPointerCapture(e.pointerId);const j=e.pointerType!='mouse'&&e.clientX<innerWidth*.4;
  pts[e.pointerId]={j,x:e.clientX,y:e.clientY,sx:e.clientX,sy:e.clientY,t:performance.now()};
  if(j){stick.style.display='block';stick.style.left=e.clientX+'px';stick.style.top=e.clientY+'px';knob.style.transform='none'}
});
cv.addEventListener('pointermove',e=>{
  const p=pts[e.pointerId];if(!p)return;
  if(p.j){let dx=e.clientX-p.sx,dy=e.clientY-p.sy;const l=Math.hypot(dx,dy),m=50;if(l>m){dx*=m/l;dy*=m/l}J.x=dx/m;J.y=dy/m;knob.style.transform=`translate(${dx}px,${dy}px)`}
  else{P.yaw-=(e.clientX-p.x)*.006;P.pitch=Math.max(-1.5,Math.min(1.5,P.pitch-(e.clientY-p.y)*.006));p.x=e.clientX;p.y=e.clientY}
});
const up=e=>{const p=pts[e.pointerId];if(!p)return;delete pts[e.pointerId];
  if(p.j){J.x=J.y=0;stick.style.display='none'}
  else if(Math.hypot(e.clientX-p.sx,e.clientY-p.sy)<10&&performance.now()-p.t<300)act(e.button===2?1-pm:pm)};
cv.addEventListener('pointerup',up);cv.addEventListener('pointercancel',up);
addEventListener('keydown',e=>{K[e.code]=1;if(e.code=='Space'&&!e.repeat)tapJump();if(/^Digit[1-9]$/.test(e.code)){sel=+e.key-1;ui()}if(e.code=='KeyE')$('bi').onclick()});
addEventListener('keyup',e=>{K[e.code]=0;if(e.code=='Space')jump=false});
function resize(){Rn.setSize(innerWidth,innerHeight,false);cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix()}
addEventListener('resize',resize);resize();ui();
let last=performance.now(),tm=.25;
function loop(now){
  requestAnimationFrame(loop);
  const dt=Math.min((now-last)/1000,.05);last=now;
  tm+=dt/240;const l=Math.max(.25,Math.min(1,Math.sin(tm*6.2832)*1.5+.5));
  scene.background.setRGB(.53*l,.81*l,.92*l);scene.fog.color.copy(scene.background);mat.color.setScalar(l);
  stream();
  if(menu.style.display!='flex'&&gm>=0){
    let mx=J.x+(K.KeyD||0)-(K.KeyA||0),mz=-J.y+(K.KeyW||0)-(K.KeyS||0);
    const n=Math.hypot(mx,mz);if(n>1){mx/=n;mz/=n}
    const s=Math.sin(P.yaw),c=Math.cos(P.yaw),v=fly?9:5;
    const nx=P.x+(c*mx-s*mz)*v*dt;if(!hit(nx,P.y,P.z))P.x=nx;
    const nz=P.z+(-s*mx-c*mz)*v*dt;if(!hit(P.x,P.y,nz))P.z=nz;
    if(fly)P.vy=(jump?8:0)-(dn||K.ShiftLeft?8:0);else{P.vy-=22*dt;if(jump&&P.on)P.vy=8}
    const ny=P.y+P.vy*dt;P.on=false;
    if(hit(P.x,ny,P.z)){if(P.vy<0)P.on=true;P.vy=0}else P.y=ny;
    if(P.on||fly){const d=topY-P.y-3;if(d>0&&gm==0&&!fly)hurt(d|0);topY=P.y}else topY=Math.max(topY,P.y);
    if(gm==0&&hp<10&&(regen+=dt)>4){regen=0;hp++;ui()}
    db.style.display=gm==1&&fly?'block':'none';
  }
  cam.position.set(P.x,P.y+1.6,P.z);cam.rotation.set(P.pitch,P.yaw,0);
  const r=ray();box.visible=!!r;if(r)box.position.set(r.x+.5,r.y+.5,r.z+.5);
  Rn.render(scene,cam);
}
requestAnimationFrame(loop);
</script></body></html>
