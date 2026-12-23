<!doctype html><html lang="ko"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>꼬물꼬물 종이접기</title>
<style>
body{margin:0;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);background:#fff4f7;color:#5b4350;font-family:Jua,"Apple SD Gothic Neo",sans-serif;text-align:center}
main{max-width:600px;margin:auto;padding:12px}
#s{width:100%;background:#e3f2ec;border-radius:24px;touch-action:none;display:block;user-select:none;-webkit-user-select:none}
.row{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:10px 0}
button{font:inherit;font-size:16px;color:#5b4350;background:#fff;border:3px solid #fff;border-radius:16px;padding:8px 14px}
.sw{padding:0;width:52px;height:52px;overflow:hidden}.sw svg{width:100%;height:100%;display:block}
button[aria-pressed=true]{border-color:#ff6f91}
</style></head><body><main>
<h2>🌷 꼬물꼬물 종이접기</h2>
<svg width="0" height="0" style="position:absolute"><defs id="d"></defs></svg>
<svg id="s" viewBox="-25 -25 150 150"></svg>
<p id="msg" aria-live="polite"></p>
<div class="row"><button id="undo">되돌리기</button><button id="flip">뒤집기</button><button id="reset">새 종이</button></div>
<div class="row" id="papers"></div>
</main><script>
var $=function(i){return document.getElementById(i)};
function star(x,y,r,c){var p=[];for(var k=0;k<10;k++){var a=k*Math.PI/5-Math.PI/2,q=k%2?r*.48:r;p.push((x+q*Math.cos(a)).toFixed(1)+','+(y+q*Math.sin(a)).toFixed(1))}return '<polygon points="'+p.join(' ')+'" fill="'+c+'"/>'}
function rect(x,y,w,h,c,o){return '<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" fill="'+c+'" opacity="'+(o||1)+'"/>'}
function dot(x,y,r,c,s){return '<circle cx="'+x+'" cy="'+y+'" r="'+r+'" fill="'+c+'"'+(s?' stroke="'+s+'" stroke-width="1.2"':'')+'/>'}
function pat(id,size,body){$('d').innerHTML+='<pattern id="'+id+'" width="'+size+'" height="'+size+'" patternUnits="userSpaceOnUse">'+body+'</pattern>'}
var st=rect(0,0,50,50,'#fdfcee');[0,20,40].forEach(function(x){st+=rect(x,0,5,50,'#fce8ef')});
[[6,7,'#ecb0d0'],[19,4,'#f8e3a0'],[33,10,'#8bbbe0'],[44,5,'#b9a6d6'],[11,21,'#b4dca8'],[27,19,'#eab4c0'],[41,24,'#eceda0'],[5,35,'#b9a6d6'],[20,33,'#8bbbe0'],[34,37,'#ecb0d0'],[13,45,'#f8e3a0'],[45,42,'#b4dca8']].forEach(function(s){st+=star(s[0],s[1],3,s[2])});
pat('star',50,st);
pat('mint',20,rect(0,0,20,20,'#cdf8e7')+dot(5,5,3,'#fddde8')+dot(15,15,3,'#fddde8'));
var pl=rect(0,0,30,30,'#bd333b')+rect(0,3,30,6,'#a80010',.7)+rect(3,0,6,30,'#a80010',.7)+rect(0,9,30,.7,'#63652a')+rect(9,0,.7,30,'#63652a')+rect(0,14,30,.4,'#f4b8b8')+rect(14,0,.4,30,'#f4b8b8')+star(9.3,9.3,3,'#f2cc70');
pat('plaid',30,pl);
var bub=rect(0,0,42,42,'#fff'),C=['#f7cde1','#ceecf9','#fbf7cd','#d9e8c6','#e3cbe4','#fdedcb'];
[[7,7],[21,7],[35,7],[0,21],[14,21],[28,21],[42,21],[7,35],[21,35],[35,35]].forEach(function(p,k){var n=p[0]==42?3:k;bub+=dot(p[0],p[1],5,C[n%6],C[(n+1)%6])});
pat('bub',42,bub);
var P=[['별무늬','url(#star)'],['민트 땡땡이','url(#mint)'],['빨강 체크','url(#plaid)'],['파스텔 동그라미','url(#bub)'],['분홍','#ffafc4'],['노랑','#ffe08a'],['연두','#b7e3a1'],['하늘','#a9d8f5'],['보라','#c9b3ee'],['빨강','#e5525f'],['검정','#46414a']];
var paper=P[0][1],L,line=null,hist=[],start=null,busy=false;
function ap(m,p){return[m[0]*p[0]+m[2]*p[1]+m[4],m[1]*p[0]+m[3]*p[1]+m[5]]}
function mul(r,m){var t=ap(r,[m[4],m[5]]);return[r[0]*m[0]+r[2]*m[1],r[1]*m[0]+r[3]*m[1],r[0]*m[2]+r[2]*m[3],r[1]*m[2]+r[3]*m[3],t[0],t[1]]}
function side(p){var a=line[0],b=line[1];return((b[0]-a[0])*(p[1]-a[1])-(b[1]-a[1])*(p[0]-a[0]))/Math.hypot(b[0]-a[0],b[1]-a[1])}
function clip(l,s){var o=[],P0=l.p;P0.forEach(function(p,k){var q=P0[(k+1)%P0.length],u=side(ap(l.m,p))*s,v=side(ap(l.m,q))*s;if(u>=0)o.push(p);if(u*v<0){var t=u/(u-v);o.push([p[0]+(q[0]-p[0])*t,p[1]+(q[1]-p[1])*t])}});return{p:o,m:l.m}}
function big(l){var a=0;l.p.forEach(function(p,k){var q=l.p[(k+1)%l.p.length];a+=p[0]*q[1]-q[0]*p[1]});return Math.abs(a)>1}
function draw(list){var h=(list||L).map(function(l){var m=l.m,front=m[0]*m[3]-m[1]*m[2]>0;return '<g transform="matrix('+m.join(' ')+')"><polygon points="'+l.p.join(' ')+'" fill="'+(front?paper:'#fffdf8')+'" stroke="#5b4350" stroke-opacity=".5" stroke-width=".5"/></g>'}).join('');
if(line){var a=line[0],b=line[1],dx=b[0]-a[0],dy=b[1]-a[1],n=300/Math.hypot(dx,dy);h+='<path d="M'+(a[0]-dx*n)+' '+(a[1]-dy*n)+'L'+(a[0]+dx*n)+' '+(a[1]+dy*n)+'" stroke="#e8175d" stroke-width="1" stroke-dasharray="4 3"/>'}
$('s').innerHTML=h}
function say(t){$('msg').textContent=t}
var HELP='손가락으로 쓱 그어서 접을 선을 만들어요';
function reset(){if(busy)return;L=[{p:[[0,0],[100,0],[100,100],[0,100]],m:[1,0,0,1,0,0]}];hist=[];line=null;say(HELP);draw()}
function fold(s){var keep=[],move=[];L.forEach(function(l){var k=clip(l,-s),v=clip(l,s);if(big(k))keep.push(k);if(big(v))move.push(v)});
if(!keep.length||!move.length){line=null;say('선이 종이를 지나가게 다시 그어 주세요');draw();return}
var a=line[0],dx=line[1][0]-a[0],dy=line[1][1]-a[1],h=Math.hypot(dx,dy),x=-dy/h,y=dx/h,d=x*a[0]+y*a[1];
line=null;busy=true;var t0=null;
function at(c){var k=c-1,r=[1+k*x*x,k*x*y,k*x*y,1+k*y*y,-k*d*x,-k*d*y];var out=move.map(function(l){return{p:l.p,m:mul(r,l.m)}});return keep.concat(c<0?out.reverse():out)}
requestAnimationFrame(function step(now){if(t0===null)t0=now;var t=Math.min((now-t0)/500,1);draw(at(Math.cos(Math.PI*t)));if(t<1)requestAnimationFrame(step);else{hist.push(L);L=at(-1);busy=false;say(HELP);draw()}})}
function pos(e){var p=$('s').createSVGPoint();p.x=e.clientX;p.y=e.clientY;p=p.matrixTransform($('s').getScreenCTM().inverse());return[p.x,p.y]}
function far(a,b){return Math.hypot(a[0]-b[0],a[1]-b[1])>5}
var s=$('s'),old=null;
s.onpointerdown=function(e){if(busy)return;start=pos(e);old=line;s.setPointerCapture(e.pointerId)};
s.onpointermove=function(e){if(!start)return;var p=pos(e);if(far(start,p)){line=[start,p];draw()}};
s.onpointerup=function(e){if(!start)return;var p=pos(e);if(far(start,p)){line=[start,p];say('이제 접고 싶은 쪽을 콕 눌러요')}else{line=old;if(line&&Math.abs(side(p))>1)fold(side(p)>0?1:-1)}start=null;if(!busy)draw()};
s.onpointercancel=function(){start=null};
$('undo').onclick=function(){if(busy)return;if(line)line=null;else if(hist.length)L=hist.pop();say(HELP);draw()};
$('flip').onclick=function(){if(busy)return;hist.push(L);line=null;L=L.map(function(l){return{p:l.p,m:mul([-1,0,0,1,100,0],l.m)}}).reverse();draw()};
$('reset').onclick=reset;
P.forEach(function(v,k){var b=document.createElement('button');b.className='sw';b.setAttribute('aria-label',v[0]+' 색종이');b.setAttribute('aria-pressed',k==0);b.innerHTML='<svg viewBox="0 0 40 40"><rect width="40" height="40" fill="'+v[1]+'"/></svg>';b.onclick=function(){if(busy)return;paper=v[1];[].forEach.call($('papers').children,function(c){c.setAttribute('aria-pressed',c===b)});draw()};$('papers').appendChild(b)});
reset();
</script></body></html>
