<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Campo de soluciones: ecuaciones diferenciales</title>
<meta name="claude:search" content="Solucionador de ecuaciones diferenciales de primer y segundo orden en español. Escribes la ecuación y obtienes la solución paso a paso y su gráfica con campo de pendientes. Tiene un tutor con IA y avatar de muñeco para resolver dudas, también con fotos. Incluye un formulario de EDO: separables, lineales, exactas, Bernoulli, Laplace y más.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;800&family=Source+Sans+3:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef4f3;--card:#fff;--ink:#14213d;--soft:#56657f;--grid:#d5e3e2;--field:#4f8f95;--curve:#c2185b;--acc:#1d4ed8;--on:#fff;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1a2a;--card:#17253a;--ink:#e6eefb;--soft:#9fb0c9;--grid:#2a3b54;--field:#6fb3b8;--curve:#ff6b9d;--acc:#8ab0ff;--on:#0f1a2a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1a2a;--card:#17253a;--ink:#e6eefb;--soft:#9fb0c9;--grid:#2a3b54;--field:#6fb3b8;--curve:#ff6b9d;--acc:#8ab0ff;--on:#0f1a2a;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.55 "Source Sans 3",system-ui,sans-serif}
.wrap{max-width:1120px;margin:auto;padding:16px}
h1,h2,h3{font-family:"Bricolage Grotesque",system-ui,sans-serif;line-height:1.15;margin:0}
h1{font-size:1.7rem;margin-right:auto}h2{font-size:1.25rem}h3{font-size:1.05rem}
claude-header{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
button,input,select{font:inherit;color:inherit}
button{border:1.5px solid var(--grid);background:var(--card);border-radius:8px;padding:7px 14px;cursor:pointer}
button.main,button[aria-pressed="true"]{background:var(--acc);border-color:var(--acc);color:var(--on);font-weight:600}
button:disabled{opacity:.5}
:focus-visible{outline:3px solid var(--curve);outline-offset:2px}
input,select{background:var(--bg);border:1.5px solid var(--grid);border-radius:8px;padding:8px 10px;min-width:0;width:100%}
.layout{display:grid;gap:16px;margin-top:16px;grid-template-areas:"f" "g" "s";grid-template-columns:minmax(0,1fr)}
@media(min-width:860px){.layout{grid-template-areas:"f g" "s g";grid-template-columns:minmax(0,1fr) minmax(0,1fr);grid-template-rows:auto 1fr}.graph{position:sticky;top:12px;align-self:start}}
.box{background:var(--card);border-radius:14px;padding:16px}
.form{grid-area:f}.graph{grid-area:g}.steps{grid-area:s}
.eq{display:flex;align-items:center;gap:10px;margin:10px 0}
.eq b{font:800 1.6rem "Bricolage Grotesque",serif;white-space:nowrap}
.eq input{font-size:1.25rem}
.row{display:flex;gap:8px;margin:8px 0;flex-wrap:wrap}
.row label{flex:1;min-width:80px;font-size:.9rem;color:var(--soft)}
small{color:var(--soft)}
canvas{width:100%;height:420px;display:block;border-radius:8px;touch-action:manipulation;cursor:crosshair}
ol{list-style:none;padding:0;margin:0}
li{border-left:3px solid var(--field);padding:2px 0 2px 14px;margin:16px 0}
li p{white-space:pre-line;margin:6px 0;overflow-x:auto}
li.fin{border-color:var(--curve)}
mjx-container[display="true"]{overflow-x:auto;overflow-y:hidden;max-width:100%}
details{background:var(--card);border-radius:12px;padding:12px 16px;margin:10px 0}
summary{cursor:pointer;font:600 1.1rem "Bricolage Grotesque",sans-serif}
#formulas{margin-top:16px}
[hidden]{display:none!important}
.wrap{padding-bottom:96px}
.av{display:block;width:44px;height:44px;flex:none;border-radius:50%;background:#fff url(data:image/jpeg;base64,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) center/cover;border:2px solid var(--acc)}
#fab{position:fixed;right:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));display:flex;align-items:center;gap:8px;padding:6px 16px 6px 6px;border-radius:40px;box-shadow:0 6px 20px #0004;font-weight:600;z-index:20}
#chat{position:fixed;right:12px;bottom:calc(12px + env(safe-area-inset-bottom,0px));width:min(400px,calc(100% - 24px));height:min(600px,calc(100% - 24px - env(safe-area-inset-top,0px) - env(safe-area-inset-bottom,0px)));display:flex;flex-direction:column;background:var(--card);border:1.5px solid var(--grid);border-radius:16px;box-shadow:0 10px 40px #0006;z-index:30}
#chat .row{padding:0 12px;flex-wrap:nowrap;align-items:center}
#msgs{flex:1;overflow-y:auto;padding:0 12px}
.m{display:flex;gap:8px;align-items:flex-start;margin:10px 0}
.m p{margin:0;padding:8px 12px;border-radius:12px;background:var(--bg);white-space:pre-wrap;overflow-x:auto;min-width:0}
.m.yo{justify-content:flex-end}.m.yo p{background:var(--acc);color:var(--on)}
.m .av{width:34px;height:34px}
.pensando .av{animation:bote .7s infinite alternate}@keyframes bote{to{transform:translateY(-5px)}}
@media(prefers-reduced-motion:reduce){.pensando .av{animation:none}}
#sug{display:flex;gap:6px;overflow-x:auto;padding:4px 12px;flex:none}
#sug button,#keys button{white-space:nowrap;font-size:.9rem;padding:4px 10px}
#pv{overflow-x:auto;min-height:1.6em}
</style>
</head>
<body>
<div class="wrap">
<claude-header>
<h1>Campo de soluciones</h1>
<button id="tr" aria-pressed="true">Resolver</button>
<button id="tf" aria-pressed="false">Fórmulas</button>
</claude-header>

<main id="resolver" class="layout">
<section class="box form">
<h2>Escribe tu ecuación</h2>
<div class="row"><select id="ord" aria-label="Orden"><option value="1">Primer orden</option><option value="2">Segundo orden</option></select></div>
<div class="eq"><b id="lhs">y′ =</b><input id="f" value="x - y" aria-label="Lado derecho de la ecuación" autocapitalize="off" spellcheck="false"></div>
<div id="pv" aria-label="Así se interpreta tu ecuación"></div><div class="row" id="keys"></div>
<small>Usa * para multiplicar, ^ para potencias, sen, cos, ln, e^x y y' para la derivada. Si tienes M dx + N dy = 0, escribe −(M)/(N).</small>
<div class="row">
<label>x₀<input id="x0" type="number" step="any" value="0"></label>
<label>y(x₀)<input id="y0" type="number" step="any" value="1"></label>
<label id="lv" hidden>y′(x₀)<input id="v0" type="number" step="any" value="0"></label>
</div>
<div class="row"><input id="met" placeholder="Método deseado (opcional), ej. Laplace" aria-label="Método deseado"></div>
<div class="row"><button class="main" id="go">Resolver paso a paso</button><button id="stop" hidden>Detener</button></div>
<div class="row" id="ejs"><small>Ejemplos:</small></div>
</section>

<section class="box graph">
<h2>Gráfica</h2>
<div class="row"><label>x mínimo<input id="a" type="number" value="-5"></label><label>x máximo<input id="b" type="number" value="5"></label></div>
<div class="row"><button id="zi">Acercar</button><button id="zo">Alejar</button></div>
<canvas id="cv" role="img" aria-label="Gráfica de la solución"></canvas>
<small id="nota"></small>
</section>

<section class="box steps" aria-live="polite">
<h2>Paso a paso</h2>
<p id="estado">Pulsa «Resolver paso a paso» para ver el desarrollo completo. La gráfica se actualiza mientras escribes.</p>
<button id="vf" hidden>Ver fórmulas de este tema</button>
<ol id="pasos"></ol>
</section>
</main>

<main id="formulas" hidden></main>
</div>
<button id="fab" aria-label="Abrir el tutor"><span class="av"></span>¿Dudas?</button>
<aside id="chat" hidden aria-label="Tutor de ecuaciones">
<div class="row"><span class="av"></span><h3 style="flex:1">Tu tutor</h3><button id="nuevo">Borrar</button><button id="cx" aria-label="Cerrar">✕</button></div>
<div id="msgs" aria-live="polite"></div>
<div id="sug"></div>
<small id="adj" style="padding:0 12px"></small>
<div class="row"><button id="foto" aria-label="Adjuntar foto">📷</button><input type="file" id="file" accept="image/*" hidden><input id="txt" placeholder="Escribe tu duda…" aria-label="Tu duda"><button class="main" id="env">Enviar</button></div>
</aside>

<script>
window.MathJax={tex:{inlineMath:[['\\(','\\)']],displayMath:[['\\[','\\]']],packages:{'[-]':['autoload','require']}},svg:{fontCache:'global'},options:{enableMenu:false}};
</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/11.8.0/math.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-svg.js"></script>
<script>
const $=id=>document.getElementById(id);
let cola=Promise.resolve();
function tex(el){if(window.MathJax&&MathJax.startup)cola=cola.then(()=>MathJax.startup.promise).then(()=>MathJax.typesetPromise([el])).catch(()=>{})}

/* id, título, cuándo se usa, LaTeX, ejemplo [orden, f, x0, y0, y'0] */
const F=[
['separable','Variables separables','Cuando puedes dejar todo lo de y a un lado y lo de x al otro.',String.raw`\[\frac{dy}{dx}=g(x)\,h(y)\;\Rightarrow\;\int\frac{dy}{h(y)}=\int g(x)\,dx+C\]`,[1,'x*y',0,1]],
['lineal','Lineales de primer orden','Forma y′ + P(x)y = Q(x).',String.raw`\[\mu(x)=e^{\int P(x)\,dx}\]\[y=\frac{1}{\mu(x)}\left(\int\mu(x)\,Q(x)\,dx+C\right)\]`,[1,'x - y',0,1]],
['homogenea','Homogéneas','Cuando y′ depende solo de y/x.',String.raw`\[y=ux,\quad y'=u+xu'\]\[\int\frac{du}{F(u)-u}=\ln|x|+C\]`,[1,'(x+y)/x',1,1]],
['exacta','Exactas y factor integrante','Forma M dx + N dy = 0.',String.raw`\[\text{Exacta si }\frac{\partial M}{\partial y}=\frac{\partial N}{\partial x}\]\[F=\int M\,dx+g(y)=C,\quad \frac{\partial F}{\partial y}=N\]\[\mu(x)=e^{\int\frac{M_y-N_x}{N}dx}\qquad\mu(y)=e^{\int\frac{N_x-M_y}{M}dy}\]`,[1,'-(2*x*y)/(x^2+1)',0,2]],
['bernoulli','Bernoulli','Forma y′ + P(x)y = Q(x)yⁿ, con n distinto de 0 y 1.',String.raw`\[v=y^{1-n}\]\[v'+(1-n)P(x)\,v=(1-n)\,Q(x)\]`,[1,'y - y^2',0,0.2]],
['segundo','Segundo orden homogéneas','Coeficientes constantes: ay″ + by′ + cy = 0.',String.raw`\[ar^2+br+c=0\]\[r_1\ne r_2:\;y=C_1e^{r_1x}+C_2e^{r_2x}\]\[r_1=r_2=r:\;y=(C_1+C_2x)e^{rx}\]\[r=\alpha\pm i\beta:\;y=e^{\alpha x}(C_1\cos\beta x+C_2\sin\beta x)\]`,[2,"-2*y' - 5*y",0,1,0]],
['indeterminados','Coeficientes indeterminados','No homogéneas con g(x) polinomio, exponencial, seno o coseno. Si la propuesta repite la solución homogénea, multiplica por x.',String.raw`\[y=y_h+y_p\]\[g=P_n(x)\Rightarrow y_p=A_nx^n+\dots+A_0\]\[g=ke^{ax}\Rightarrow y_p=Ae^{ax}\]\[g=k\sin bx\text{ o }k\cos bx\Rightarrow y_p=A\cos bx+B\sin bx\]`,[2,"3*y' - 2*y + e^(3x)",0,1,0]],
['variacion','Variación de parámetros','Para y″ + p y′ + q y = g(x), con y₁, y₂ soluciones homogéneas.',String.raw`\[W=y_1y_2'-y_2y_1'\]\[y_p=-y_1\int\frac{y_2\,g}{W}dx+y_2\int\frac{y_1\,g}{W}dx\]`,[2,'-y + 1/cos(x)',0,1,0]],
['euler','Cauchy-Euler','Forma ax²y″ + bxy′ + cy = 0.',String.raw`\[y=x^m\Rightarrow am(m-1)+bm+c=0\]\[m_1\ne m_2:\;y=C_1x^{m_1}+C_2x^{m_2}\]\[m_1=m_2:\;y=(C_1+C_2\ln x)\,x^{m}\]\[m=\alpha\pm i\beta:\;y=x^{\alpha}\big(C_1\cos(\beta\ln x)+C_2\sin(\beta\ln x)\big)\]`,[2,"(2*x*y' - 2*y)/x^2",1,1,0]],
['laplace','Transformada de Laplace','Útil con condiciones iniciales en x = 0.',String.raw`\[\mathcal L\{y'\}=sY-y(0)\qquad\mathcal L\{y''\}=s^2Y-s\,y(0)-y'(0)\]\[\mathcal L\{1\}=\tfrac1s\quad\mathcal L\{t^n\}=\tfrac{n!}{s^{n+1}}\quad\mathcal L\{e^{at}\}=\tfrac1{s-a}\]\[\mathcal L\{\sin bt\}=\tfrac{b}{s^2+b^2}\quad\mathcal L\{\cos bt\}=\tfrac{s}{s^2+b^2}\]\[\mathcal L\{e^{at}f(t)\}=F(s-a)\]`,[2,'-4*y',0,1,2]],
['integrales','Integrales que más usarás','Para resolver los pasos de integración.',String.raw`\[\int x^n dx=\frac{x^{n+1}}{n+1}+C\;(n\ne-1)\qquad\int\frac{dx}{x}=\ln|x|+C\]\[\int e^{ax}dx=\frac{e^{ax}}{a}+C\qquad\int\frac{dx}{1+x^2}=\arctan x+C\]\[\int\sin x\,dx=-\cos x+C\qquad\int\cos x\,dx=\sin x+C\]\[\int u\,dv=uv-\int v\,du\]`]
];

function carga(e){$('ord').value=e[0];$('f').value=e[1];$('x0').value=e[2];$('y0').value=e[3];$('v0').value=e[4]||0;$('met').value='';orden();dibuja()}
F.forEach(([id,t,d,l,e])=>{
 const n=document.createElement('details');n.id='d-'+id;
 const s=document.createElement('summary');s.textContent=t;
 const p=document.createElement('p');p.textContent=d;
 const m=document.createElement('div');m.textContent=l;n.append(s,p,m);
 if(e){const b=document.createElement('button');b.textContent='Probar un ejemplo';b.onclick=()=>{carga(e);if(id==='laplace')$('met').value='Laplace';ve('resolver')};n.append(b)}
 $('formulas').append(n)});
tex($('formulas'));
[0,1,4,5].forEach(i=>{const b=document.createElement('button');b.textContent=['Separable','Lineal','','','Bernoulli','2.º orden'][i];b.onclick=()=>carga(F[i][4]);$('ejs').append(b)});

function ve(v,sin){const f=v==='formulas';$('formulas').hidden=!f;$('resolver').hidden=f;$('tf').setAttribute('aria-pressed',f);$('tr').setAttribute('aria-pressed',!f);if(!sin)location.hash=v;if(!f)dibuja()}
$('tr').onclick=()=>ve('resolver');$('tf').onclick=()=>ve('formulas');
addEventListener('hashchange',()=>ve(location.hash==='#formulas'?'formulas':'resolver',1));

function orden(){const d=$('ord').value==='2';$('lhs').textContent=d?'y″ =':'y′ =';$('lv').hidden=!d}
function norm(){return $('f').value.toLowerCase().replace(/[’′]/g,"'").replace(/−/g,'-').replace(/y\s*'/g,' v ').replace(/arc ?(sen|sin)/g,'asin').replace(/arc ?cos/g,'acos').replace(/arc ?(tan|tg)/g,'atan').replace(/sen/g,'sin').replace(/tg/g,'tan').replace(/ln/g,'log')}
function compila(){const s=norm();
 if($('ord').value==='1'&&/\bv\b/.test(s))throw Error('En primer orden no uses y’ a la derecha.');
 const c=math.compile(s);c.evaluate({x:1.234,y:.567,v:.89});
 return(x,y,v)=>{const r=c.evaluate({x,y,v});return typeof r==='number'?r:NaN}}

const cv=$('cv');let M;
const paso=r=>{const p=10**Math.floor(Math.log10(r/6));return[1,2,5,10].map(k=>k*p).find(k=>r/k<=8)};
function dibuja(){
 const w=cv.clientWidth,h=cv.clientHeight;if(!w)return;
 const r=devicePixelRatio||1;cv.width=w*r;cv.height=h*r;const g=cv.getContext('2d');g.scale(r,r);
 const css=n=>getComputedStyle(document.documentElement).getPropertyValue(n).trim();
 let f;try{f=compila();previa();$('nota').textContent=''}catch(e){$('nota').textContent='Revisa la ecuación: '+e.message;return}
 const n=+$('ord').value,a=+$('a').value,b=+$('b').value,x0=+$('x0').value,y0=+$('y0').value;
 if(!(b>a)){$('nota').textContent='x máximo debe ser mayor que x mínimo.';return}
 const D=(x,s)=>n===1?[f(x,s[0])]:[s[1],f(x,s[0],s[1])],sum=(s,k,c)=>s.map((v,i)=>v+c*k[i]);
 const lado=fin=>{let x=x0,s=n===1?[y0]:[y0,+$('v0').value];const H=(fin-x0)/900,p=[[x,y0]];if(!H)return p;
  for(let i=0;i<900;i++){const k1=D(x,s),k2=D(x+H/2,sum(s,k1,H/2)),k3=D(x+H/2,sum(s,k2,H/2)),k4=D(x+H,sum(s,k3,H));
   const t=s.map((v,j)=>v+H/6*(k1[j]+2*k2[j]+2*k3[j]+k4[j]));
   if(!t.every(Number.isFinite)||Math.abs(t[0])>1e5||Math.abs(t[0]-s[0])>50)break;s=t;x+=H;p.push([x,s[0]])}
  return p};
 const pts=[...lado(a).reverse(),...lado(b)].filter(p=>p[0]>=a&&p[0]<=b);
 const ys=pts.map(p=>p[1]).filter(y=>Math.abs(y-y0)<=30).concat(y0);
 let lo=Math.min(...ys),hi=Math.max(...ys);const m=Math.max((hi-lo)*.2,2);lo-=m;hi+=m;
 const X=x=>(x-a)/(b-a)*w,Y=y=>h-(y-lo)/(hi-lo)*h;M={a,b,lo,hi,w,h};
 const linea=(x1,y1,x2,y2,c,t)=>{g.strokeStyle=c;g.lineWidth=t;g.beginPath();g.moveTo(x1,y1);g.lineTo(x2,y2);g.stroke()};
 g.font='12px sans-serif';
 for(let s=paso(b-a),x=Math.ceil(a/s)*s;x<=b;x+=s){linea(X(x),0,X(x),h,css('--grid'),1);g.fillStyle=css('--soft');g.fillText(+x.toFixed(6),X(x)+3,h-4)}
 for(let s=paso(hi-lo),y=Math.ceil(lo/s)*s;y<=hi;y+=s){linea(0,Y(y),w,Y(y),css('--grid'),1);g.fillStyle=css('--soft');g.fillText(+y.toFixed(6),3,Y(y)-3)}
 linea(X(0),0,X(0),h,css('--soft'),1.5);linea(0,Y(0),w,Y(0),css('--soft'),1.5);
 if(n===1)for(let i=.5;i<20;i++)for(let j=.5;j<18;j++){const x=a+(b-a)*i/20,y=lo+(hi-lo)*j/18,q=f(x,y);if(!Number.isFinite(q))continue;
  const dx=w/(b-a),dy=-q*h/(hi-lo),L=Math.hypot(dx,dy),u=dx/L*6,v=dy/L*6;linea(X(x)-u,Y(y)-v,X(x)+u,Y(y)+v,css('--field'),1.3)}
 g.strokeStyle=css('--curve');g.lineWidth=3;g.beginPath();pts.forEach((p,i)=>g[i?'lineTo':'moveTo'](X(p[0]),Y(p[1])));g.stroke();
 g.fillStyle=css('--curve');g.beginPath();g.arc(X(x0),Y(y0),5,0,7);g.fill();
 $('nota').textContent=n===1?'Las rayas son el campo de pendientes. Toca la gráfica para elegir otra condición inicial.':'La curva es la solución con tus condiciones iniciales.'}
cv.onclick=e=>{if($('ord').value!=='1'||!M)return;const r=cv.getBoundingClientRect();
 $('x0').value=(M.a+(e.clientX-r.left)/M.w*(M.b-M.a)).toFixed(2);$('y0').value=(M.hi-(e.clientY-r.top)/M.h*(M.hi-M.lo)).toFixed(2);dibuja();
 $('nota').textContent='Nueva condición inicial. Pulsa «Resolver paso a paso» para actualizar el desarrollo.'};
['f','x0','y0','v0','a','b'].forEach(i=>$(i).oninput=dibuja);
$('ord').onchange=()=>{orden();dibuja()};
new ResizeObserver(dibuja).observe(cv);
new MutationObserver(dibuja).observe(document.documentElement,{attributes:true,attributeFilter:['data-theme']});
matchMedia('(prefers-color-scheme: dark)').addEventListener('change',dibuja);

const IA=window.claude&&window.claude.use?window.claude.use('sample'):Promise.resolve(null);
let ctl,tema;
$('stop').onclick=()=>ctl&&ctl.abort();
$('vf').onclick=()=>{ve('formulas');const d=$('d-'+tema);d.open=true;d.scrollIntoView()};
$('go').onclick=async()=>{
 const est=$('estado');
 try{compila()}catch(e){est.textContent='Revisa la ecuación antes de resolver: '+e.message;return}
 $('go').disabled=true;$('pasos').textContent='';ultima='';$('vf').hidden=true;est.textContent='Preparando la solución…';
 let hechos=0;
 const pinta=(t,fin)=>{const S=t.split(/^##[ \t]*/m).slice(1);
  for(;hechos<S.length-(fin?0:1);hechos++){const i=S[hechos].indexOf('\n'),tit=S[hechos].slice(0,i<0?undefined:i).trim(),txt=i<0?'':S[hechos].slice(i+1).trim();
   if(tit==='Tema'){tema=txt.toLowerCase();$('vf').hidden=!$('d-'+tema);continue}
   const li=document.createElement('li'),h=document.createElement('h3'),p=document.createElement('p');h.textContent=tit;p.textContent=txt;if(/^Soluci/.test(tit))li.className='fin';li.append(h,p,duda(tit));$('pasos').append(li);tex(li)}};
 try{
  const sample=await IA;
  if(!sample){est.textContent='El paso a paso no está disponible en esta vista. Abre la página en claude.ai con tu sesión iniciada. La gráfica y las fórmulas sí funcionan.';return}
  ctl=new AbortController();$('stop').hidden=false;
  const n=$('ord').value,ci=`y(${$('x0').value})=${$('y0').value}`+(n==='2'?`, y'(${$('x0').value})=${$('v0').value}`:'');
  const q=`Eres profesor de ecuaciones diferenciales. Resuelve en español, con rigor y paso a paso para un estudiante:
${n==='2'?"y''":"y'"} = ${$('f').value}
Condiciones iniciales: ${ci}
Método pedido: ${$('met').value||'el más adecuado'} (si no aplica, explícalo y usa otro).
ln y log son logaritmo natural; sen es seno.
Responde exactamente con este formato, sin texto fuera de él, sin markdown salvo los encabezados ##, y con las matemáticas en LaTeX entre \\( \\) o \\[ \\]:
## Tema
una sola palabra: separable, lineal, homogenea, exacta, bernoulli, segundo, indeterminados, variacion, euler o laplace
## Paso 1: título corto
explicación breve y desarrollo (añade los pasos necesarios, indicando qué fórmula usas)
## Solución
solución general y particular
## Comprobación
verifica en la ecuación y las condiciones
## Cómo queda la gráfica
comportamiento, dominio, asíntotas y puntos notables
Si no hay solución elemental, dilo y explica cómo aproximarla.`;
  est.textContent='Resolviendo… los pasos irán apareciendo.';
  const res=await sample(q,{signal:ctl.signal,onText:({text})=>pinta(text)});
  ultima=q.split('Método')[0]+res.text;pinta(res.text,true);
  if(!$('pasos').children.length){const li=document.createElement('li');li.textContent=res.text;$('pasos').append(li);tex(li)}
  est.textContent=res.truncated?'La respuesta quedó incompleta. Vuelve a resolver o pide un método más corto.':'Solución lista.';
 }catch(e){
  if(e.text)pinta(e.text,true);
  est.textContent=ctl&&ctl.signal.aborted?'Detenido.':e.code==='not_granted'?'Sin permiso para usar Claude no se puede generar el paso a paso.':e.code==='rate_limited'?'Llegaste al límite de uso. Espera un momento y vuelve a intentarlo.':'No se pudo completar. Pulsa «Resolver paso a paso» para reintentar.';
 }finally{$('go').disabled=false;$('stop').hidden=true}
};
let ultima='',hist=[],foto=null,chatCtl=null,antes='';
function previa(){const k=$('ord').value+norm();if(k===antes)return;antes=k;
 $('pv').textContent='\\['+($('ord').value==='2'?"y''":"y'")+'='+math.parse(norm()).toTex().replace(/\bv\b/g,"y'")+'\\]';tex($('pv'))}
['x','y',"y'",'^','*','/','(',')','sen(','cos(','ln(','e^'].forEach(t=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>{const i=$('f');i.setRangeText(t,i.selectionStart,i.selectionEnd,'end');i.focus();dibuja()};$('keys').append(b)});
const zoom=k=>{const a=+$('a').value,b=+$('b').value,c=(a+b)/2,m=(b-a)/2*k;$('a').value=+(c-m).toFixed(2);$('b').value=+(c+m).toFixed(2);dibuja()};
$('zi').onclick=()=>zoom(.5);$('zo').onclick=()=>zoom(2);
function burbuja(rol,t){const d=document.createElement('div'),p=document.createElement('p');d.className='m'+(rol==='user'?' yo':'');
 if(rol!=='user'){const a=document.createElement('span');a.className='av';d.append(a)}p.textContent=t;d.append(p);$('msgs').append(d);$('msgs').scrollTop=1e9;return d}
function abre(){$('chat').hidden=false;$('fab').hidden=true;if(!$('msgs').children.length)burbuja('assistant','¡Hola! Soy tu tutor. Pregúntame cualquier duda o envíame una foto del ejercicio.')}
function duda(tit){const b=document.createElement('button');b.textContent='No entendí esto';b.onclick=()=>{abre();envia('No entendí la parte «'+tit+'». Explícamela más despacio.')};return b}
async function envia(t){
 t=t.trim();if((!t&&!foto)||chatCtl)return;t=t||'Ayúdame con el ejercicio de la foto.';
 abre();const img=foto;foto=null;$('adj').textContent='';$('txt').value='';
 burbuja('user',t+(img?' 📷':''));const d=burbuja('assistant','Pensando…'),p=d.lastChild;
 hist.push({role:'user',content:t});const c=chatCtl=new AbortController();d.classList.add('pensando');$('env').disabled=true;
 try{
  const s=await IA;if(!s)throw{code:'sin'};
  const ctx=`Eres un tutor paciente de ecuaciones diferenciales. Responde en el idioma del estudiante (normalmente español), breve y claro, con las matemáticas en LaTeX entre \\( \\) o \\[ \\] y sin markdown. Ecuación en pantalla: ${$('ord').value==='2'?"y''":"y'"} = ${$('f').value}, con x0=${$('x0').value}, y0=${$('y0').value}${$('ord').value==='2'?", y'0="+$('v0').value:''}.${ultima?' Solución que se le mostró:\n'+ultima.slice(0,5000):''}`;
  const o={signal:c.signal,cache:false,onText:({text})=>{p.textContent=text;$('msgs').scrollTop=1e9}};if(img)o.images=[img];
  const res=await s([{role:'user',content:ctx},{role:'assistant',content:'Entendido.'},...hist.slice(-7)],o);
  p.textContent=res.text;hist.push({role:'assistant',content:res.text});tex(p);
 }catch(e){hist.pop();p.textContent=e.code==='sin'?'El tutor no está disponible en esta vista. Abre la página en claude.ai con tu sesión iniciada.':e.code==='not_granted'?'Sin tu permiso para usar Claude no puedo responder.':e.code==='rate_limited'?'Llegaste al límite de uso. Espera un momento.':'No pude responder. Envía tu duda otra vez.';if(img){foto=img;$('adj').textContent='La foto sigue adjunta.'}}
 finally{d.classList.remove('pensando');chatCtl=null;$('env').disabled=false}
}
$('fab').onclick=()=>{abre();$('txt').focus()};$('cx').onclick=()=>{$('chat').hidden=true;$('fab').hidden=false};
$('nuevo').onclick=()=>{if(chatCtl)chatCtl.abort();hist=[];$('msgs').textContent='';abre()};
$('env').onclick=()=>envia($('txt').value);$('txt').onkeydown=e=>{if(e.key==='Enter'&&!e.isComposing)envia($('txt').value)};
$('foto').onclick=()=>$('file').click();$('file').onchange=()=>{foto=$('file').files[0]||null;$('adj').textContent=foto?'Foto lista: '+foto.name:'';$('file').value=''};
IA.then(async s=>{const l=s&&await s.limits();if(!l||!l.images)$('foto').hidden=true}).catch(()=>{});
['¿Por qué este método?','Explícame la gráfica','Dame un ejercicio parecido'].forEach(t=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>envia(t);$('sug').append(b)});
orden();ve(location.hash==='#formulas'?'formulas':'resolver',1);
</script>
</body>
</html>
