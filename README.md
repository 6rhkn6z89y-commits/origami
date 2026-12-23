[index.html](https://github.com/user-attachments/files/36770057/index.html)
<!doctype html><html lang="ko"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>꼬물꼬물 종이접기</title>
<meta name="claude:search" content="색종이를 골라 강아지, 고양이, 하트를 한 단계씩 접어 보는 귀여운 종이접기 놀이 페이지.">
<link href="https://fonts.googleapis.com/css2?family=Jua&display=swap" rel="stylesheet">
<style>
:root{box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);--bg:#e4f4ee;--card:#fff;--ink:#5b4350;--pink:#ff8fab;--mat:#bfe3d6;color-scheme:light dark}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#2b2530;--card:#3a3241;--ink:#fbeaf0;--mat:#4a5f5c}}
:root[data-theme=dark]{--bg:#2b2530;--card:#3a3241;--ink:#fbeaf0;--mat:#4a5f5c}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Jua,system-ui,sans-serif;text-align:center}
main{max-width:420px;margin:auto;padding:16px}h1{margin:4px 0 12px;font-size:28px}
.row{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin:10px 0}
button{font:inherit;font-size:17px;color:var(--ink);background:var(--card);border:3px solid transparent;border-radius:99px;padding:8px 16px;cursor:pointer}
button[aria-pressed=true]{border-color:var(--pink)}button:disabled{opacity:.4}button:focus-visible{outline:3px dashed var(--ink)}
.dot{width:36px;height:36px;padding:0}
svg{width:100%;background:var(--mat);border-radius:28px;border:3px dashed #fff8;cursor:pointer;display:block}
p{min-height:48px;font-size:19px;margin:12px 0}#go{background:var(--pink);color:#4a2432}
</style></head><body><main>
<h1>🌷 꼬물꼬물 종이접기</h1>
<div class="row" id="models"></div>
<svg id="s" viewBox="-10 -6 120 112" role="img" aria-label="색종이"></svg>
<p id="msg" aria-live="polite"></p>
<div class="row"><button id="back">한 단계 뒤로</button><button id="go">접기</button><button id="reset">새 종이</button></div>
<div class="row" id="colors"></div>
</main><script>
const L=[25,50],M=[50,100];
const mir=f=>[f[0],f[1].map(p=>[100-p[0],p[1]]),f[2].map((v,i)=>i?v:100-v),f[3].replace('왼','오른')];
const half=['','',0,''];
const top=[[0,50],[100,50],[50,20],'위 꼭짓점을 아래로 반 접어요'];
const dogL=[0,[[28,50],[18,68]],[0,50],'왼쪽 귀를 아래로 접어 내려요'];
const catL=[0,[M,[18,50]],[0,50],'왼쪽 귀를 쫑긋 올려요'];
const hL=[0,[M,[27,50]],[0,50],'왼쪽을 위로 비스듬히 올려요'];
const F=(a,p,t)=>({a:a[0],b:a[1],p,t});
const first=F([[0,50],[100,50]],[50,20],top[3]);
const side=c=>[F(c[1],c[2],c[3]),(m=>F(m[1],m[2],m[3]))(mir(c))];
const eyes=(x,y)=>[x,100-x].map(c=>`<circle cx="${c}" cy="${y}" r="3" fill="#3b2b33"/><circle cx="${c+1}" cy="${y-1}" r="1" fill="#fff"/>`).join('');
const blush=(x,y)=>[x,100-x].map(c=>`<ellipse cx="${c}" cy="${y}" rx="4" ry="2.4" fill="#ff6f91" opacity=".55"/>`).join('');
const mouth=y=>`<path d="M44 ${y}q3 4 6 0q3 4 6 0" fill="none" stroke="#3b2b33" stroke-width="1.3" stroke-linecap="round"/>`;
const models=[
{n:'🐶 강아지',s:[first,...side(dogL),F([[0,88],[100,88]],[50,99],'아래 뾰족한 곳을 살짝 올려요')],face:eyes(43,64)+blush(37,72)+'<ellipse cx="50" cy="74" rx="4" ry="3" fill="#3b2b33"/>'+mouth(79),end:'멍멍! 강아지 완성 🎉'},
{n:'🐱 고양이',s:[first,...side(catL)],face:eyes(41,63)+blush(35,70)+'<path d="M47 70h6l-3 3z" fill="#3b2b33"/>'+mouth(75)+'<path d="M32 74l-13-1M32 78l-12 3M68 74l13-1M68 78l12 3" stroke="#3b2b33" stroke-width=".8"/>',end:'야옹! 고양이 완성 🎉'},
{n:'💗 하트',s:[first,...side(hL),F([[0,37],[100,37]],[50,20],'뾰족한 윗부분을 아래로 접어 동글게!')],face:eyes(42,60)+blush(36,67)+mouth(66),end:'콩닥! 하트 완성 🎉'}];
const colors=['#ff9eb5','#ffd166','#9ad97f','#8ecdf5','#c3a6f2'];
let col=colors[0],m=0,i=0,hist=[],busy=false;
const $=id=>document.getElementById(id);
const start=()=>[{pts:[[50,0],[100,50],[50,100],[0,50]],up:false}];
let layers=start();
const cr=(f,p)=>(f.b[0]-f.a[0])*(p[1]-f.a[1])-(f.b[1]-f.a[1])*(p[0]-f.a[0]);
function clip(P,f,s){let o=[];P.forEach((p,k)=>{const q=P[(k+1)%P.length],u=cr(f,p)*s,v=cr(f,q)*s;if(u>=0)o.push(p);if(u*v<0){const t=u/(u-v);o.push([p[0]+(q[0]-p[0])*t,p[1]+(q[1]-p[1])*t])}});return o}
function foot(f,p){const dx=f.b[0]-f.a[0],dy=f.b[1]-f.a[1],t=((p[0]-f.a[0])*dx+(p[1]-f.a[1])*dy)/(dx*dx+dy*dy);return[f.a[0]+t*dx,f.a[1]+t*dy]}
const poly=(l,up=l.up)=>`<polygon points="${l.pts.join(' ')}" fill="${up?col:'#fffaf4'}" stroke="#5b4350" stroke-width=".7" stroke-linejoin="round" style="filter:drop-shadow(0 .8px .6px #0003)"/>`;
function draw(){const M_=models[m],f=M_.s[i];let h=layers.map(l=>poly(l)).join('');
if(f){const dx=f.b[0]-f.a[0],dy=f.b[1]-f.a[1];const pts=layers.flatMap(l=>clip(clip(l.pts,f,1),f,-1));
if(pts.length){const ts=pts.map(p=>((p[0]-f.a[0])*dx+(p[1]-f.a[1])*dy)/(dx*dx+dy*dy)),at=t=>[f.a[0]+dx*t,f.a[1]+dy*t];const A=at(Math.min(...ts)),B=at(Math.max(...ts));h+=`<path d="M${A}L${B}" stroke="#e8436f" stroke-width="1.3" stroke-dasharray="3 2"/>`}}
else h+=M_.face+'<text x="-4" y="8" font-size="9">✨</text><text x="94" y="96" font-size="9">💕</text>';
$('s').innerHTML=h;$('msg').textContent=f?`${i+1}/${M_.s.length}  ${f.t}`:M_.end;
$('go').disabled=!f;$('back').disabled=!hist.length}
function fold(){const f=models[m].s[i];if(!f||busy)return;busy=true;const s=Math.sign(cr(f,f.p));
const keep=[],move=[];layers.forEach(l=>{const k=clip(l.pts,f,-s),v=clip(l.pts,f,s);if(k.length>2)keep.push({pts:k,up:l.up});if(v.length>2)move.push({pts:v,up:l.up})});
const at=c=>move.map(l=>({up:l.up,pts:l.pts.map(p=>{const q=foot(f,p);return[q[0]+(p[0]-q[0])*c,q[1]+(p[1]-q[1])*c]})}));
const dur=matchMedia('(prefers-reduced-motion:reduce)').matches?1:550;let t0;
requestAnimationFrame(function step(now){if(!t0)t0=now;const t=Math.min((now-t0)/dur,1),c=Math.cos(Math.PI*t);let a=at(c);if(c<0)a=a.reverse().map(l=>({pts:l.pts,up:!l.up}));
$('s').innerHTML=[...keep,...a].map(l=>poly(l)).join('');
if(t<1)requestAnimationFrame(step);else{hist.push(layers);layers=[...keep,...a];i++;busy=false;draw()}})}
function reset(){if(busy)return;layers=start();i=0;hist=[];draw()}
function press(box,k){[...box.children].forEach((b,j)=>b.setAttribute('aria-pressed',j==k))}
models.forEach((x,k)=>{const b=document.createElement('button');b.textContent=x.n;b.onclick=()=>{if(busy)return;m=k;press($('models'),k);reset()};$('models').append(b)});
colors.forEach((c,k)=>{const b=document.createElement('button');b.className='dot';b.style.background=c;b.setAttribute('aria-label',['분홍','노랑','연두','하늘','보라'][k]+' 색종이');b.onclick=()=>{if(busy)return;col=c;press($('colors'),k);draw()};$('colors').append(b)});
$('go').onclick=$('s').onclick=fold;
$('back').onclick=()=>{if(busy||!hist.length)return;layers=hist.pop();i--;draw()};
$('reset').onclick=reset;
press($('models'),0);press($('colors'),0);draw();
</script></body></html>
