# Glass HUD look: working code (3 pages)

Plain CSS and JavaScript, no outside code. Put every css block in one style tag, the html block in the body, and every js block, in order, in one script tag at the end of the body: it runs as it stands. Read it to understand the method, then write your own. Where this code and a line of pack.md disagree, pack.md wins.

## CODE PAGE 1 of 3: VALUES, ROOM, SHEET, WORDS

R1. Values and the room (pack A3, A4). The room is only soft gradients, so nothing in it is readable.

```css
:root{--edge:#bfe6f2;--gold:#f0b858;--copy:rgba(29,37,51,.8)}
body{margin:0;height:100vh;overflow:hidden;background:#0a0b0d;
 color:#fff;
 font:400 16px "Noto Sans",
 "Segoe UI",sans-serif}
.room{position:fixed;inset:0;perspective:1400px;transition:filter .4s;
 background:linear-gradient(#232323,#483f3a 18%,#685d61 34%,#6d6d82 48%,
 #433d41 58%,
 #4e4e56 68%,
 #d9d8d6 75%)}
.beam{position:absolute;left:50%;bottom:0;width:40vw;height:75vh;
 transform:translateX(-50%);
 filter:blur(20px);
 background:radial-gradient(ellipse at 50% 100%,rgba(255,255,255,.6),
 transparent 62%)}
.dark .room{filter:brightness(.08)} .soft .room{filter:blur(4px) brightness(.7)}
```

R2. One sheet of glass (A5 to A8). The dark copy is a shadow with no blur; the glass body and the edge are two layers.

```css
.sheet{position:absolute;width:25vw;height:30vh;padding:2.2vh;
 box-sizing:border-box;
 cursor:pointer;
 transform:rotateY(var(--ry)) rotateZ(var(--rz));
 box-shadow:-43px 25px 0 transparent;
 transition:box-shadow .6s}
.sheet::before,.sheet::after{content:"";position:absolute;inset:0;
 z-index:-1}
.sheet::before{background:linear-gradient(90deg,rgba(104,137,164,.5),
 transparent 8%,
 transparent 92%,
 rgba(173,214,242,.5)),
 linear-gradient(rgba(68,85,101,.5),rgba(42,49,59,.55) 18%,rgba(38,39,
 44,.55) 62%,
 rgba(149,170,191,
 .7) 88%,rgba(204,221,226,.85))}
.sheet::after{border:2px solid var(--edge);border-bottom-color:#fff;
 box-shadow:inset 0 0 3px var(--edge),0 0 14px rgba(191,230,242,.3);
 background:linear-gradient(#fff,#fff) 0 0/6px 6px no-repeat,
 linear-gradient(#fff,
 #fff) 100% 0/6px 6px no-repeat,
 linear-gradient(#fff,#fff) 0 100%/6px 6px no-repeat,
 linear-gradient(#fff,
 #fff) 100% 100%/6px 6px no-repeat}
.sheet:hover::after{box-shadow:inset 0 0 6px #fff,0 0 26px rgba(191,230,
 242,.7)}
.sheet:hover .obj span{animation-duration:9s}
```

R3. Title with its ghost word and fading chevrons, and machine text (B1 to B5).

```css
.title{position:relative;margin:0;font-size:3.2vh;font-weight:500;
 letter-spacing:.02em;
 white-space:nowrap}
.title::before{content:attr(data-t);position:absolute;left:-15px;
 top:12px;opacity:.2}
.title i{font-style:normal;
 margin-left:.25em} .title i:nth-child(2){opacity:.6} .title i:nth-child(3){opacity:.3}
.mono{font:11px "Share Tech Mono",Consolas,monospace;
 letter-spacing:.2em;margin:.8em 0}
```

```html
<div class="room" id="room"><div class="beam"></div></div>
<div class="place" id="place"><h1></h1><div class="count" id="count">0</div></div>
<div class="wheel" id="wheel"></div>
```

```js
const $=id=>document.getElementById(id),room=$('room'),place=$('place'),
 wheel=$('wheel'),
 count=$('count');
[['STUDIO',7,10,14,2],['LEDGER',37.5,7,0,1],['SIGNAL',68,10,-14,-2],
 ['ATLAS',7,50,14,
 -2],['VAULT',37.5,
 53,0,-1],
 ['RELAY',68,50,-14,2]].forEach(([n,x,y,ry,
 rz])=>room.insertAdjacentHTML('beforeend',
 `<div class="sheet" data-place="${n}"
  style="left:${x}vw;top:${y}vh;--ry:${ry}deg;--rz:${rz}deg">
 <h3 class="title" data-t="${n}">${n}<i>&gt;</i><i>&gt;</i><i>&gt;
 </i></h3><p class="mono">DATA HAS BEEN LOADED</p>
 <div class="obj"><span></span><span></span></div><div class="bar"></div></div>`));
const sheets=[...document.querySelectorAll('.sheet')];
```

**CODE CHECK 1:** R1 to R3; 5 code blocks; 70 rows of code.

## CODE PAGE 2 of 3: IDLE LIFE, WAKE AND SLEEP, CHANGE OF SCREEN

R4. Idle life (C2, C3): two rings against each other at 10 and 15 degrees a second, and one bright segment on a bar.

```css
.obj{position:absolute;right:10%;bottom:14%;width:9vh;height:9vh}
.obj span{position:absolute;inset:0;border-radius:50%;
 border:2px solid var(--edge);
 border-left-color:transparent;
 animation:spin 36s linear infinite}
.obj span+span{inset:18%;border-color:#fff;
 border-right-color:transparent;
 animation:spin 24s linear infinite reverse}
@keyframes spin{to{transform:rotate(360deg)}}
.bar{position:absolute;left:2.2vh;right:45%;bottom:2vh;height:2px;
 background:rgba(255,
 255,255,.2);
 overflow:hidden}
.bar::after{content:"";position:absolute;width:14%;height:100%;
 background:#fff;
 animation:slide 7s ease-in-out infinite}
@keyframes slide{from{left:-14%}to{left:100%}}
```

R5. Wake and sleep (C4, C5): ring, then lines, then glass, then words; sleep runs the other way.

```css
.obj,.sheet::before,.sheet::after,.title,.mono,.bar{opacity:0;
 transition:opacity .6s,
 box-shadow .2s}
.w1 .obj,.w2 .sheet::after,.w3 .sheet::before,.w4 .title,
 .w4 .bar{opacity:1} .w4 .mono{opacity:.6}
.w3 .sheet{box-shadow:-43px 25px 0 var(--copy)}
```

```js
const wake=()=>[0,500,900,1700].forEach((ms,
 i)=>setTimeout(()=>document.body.classList.add('w'+(i+1)),
 ms));
const sleep=()=>[4,3,2,1].forEach((n,
 i)=>setTimeout(()=>document.body.classList.remove('w'+n),i*250));
```

R6. Change of screen (C7): the clicked object leaves its sheet and stays lit, the room sinks dark in 0.4 s, and 0.2 s later the new place opens out of the object. Going back is the same move reversed and shorter.

```css
.place{position:fixed;inset:0;z-index:4;clip-path:circle(0 at 50% 50%);
 transition:clip-path .9s;
 background:radial-gradient(circle,#142437,
 #041018 70%)} .place.on{clip-path:circle(75% at 50% 50%)}
.place h1{position:absolute;left:8vw;top:8vh;margin:0;
 font:300 5vh Michroma,"Segoe UI",
 sans-serif;
 letter-spacing:.3em}
```

```js
let trav=null;
function enter(sheet){const o=sheet.querySelector('.obj'),
 r=o.getBoundingClientRect();
 trav=o.cloneNode(true);
 Object.assign(trav.style,{position:'fixed',left:r.left+'px',
 top:r.top+'px',
 width:r.width+'px',
 height:r.height+'px',
  right:'auto',bottom:'auto',zIndex:5});document.body.append(trav);
 o.style.visibility='hidden';
 document.body.classList.add('dark');
 const dx=innerWidth/2-r.left-r.width/2,
 dy=innerHeight/2-r.top-r.height/2;
 trav.animate({transform:`translate(${dx}px,${dy}px) scale(3)`},
 {duration:600,
 easing:'cubic-bezier(.2,.7,.2,1)',fill:'forwards'});
 setTimeout(()=>{place.querySelector('h1').textContent=sheet.dataset.place;
 place.classList.add('on');
 load(count)},600)}
function back(){if(!trav)return;place.classList.remove('on');
 const t=trav;
 t.animate({transform:'none'},{duration:350,
 fill:'forwards'}).onfinish=()=>{t.remove();
 trav=null;
  sheets.forEach(s=>s.querySelector('.obj').style.visibility='');
 document.body.classList.remove('dark')}}
```

**CODE CHECK 2:** R4 to R6; 5 code blocks; 62 rows of code.

## CODE PAGE 3 of 3: THE WHEEL, THE COUNT, LESS MOTION, START

R7. The wheel (D6): hold Q and eight wedges open round the pointer in 0.25 s; the pointer's direction lights a wedge; let go to open it.

```css
.wheel{position:fixed;z-index:6;width:300px;height:300px;margin:-150px;
 border-radius:50%;
 transform:scale(0);transition:transform .25s}
.wheel.on{transform:scale(1)}
.wheel b{position:absolute;inset:0;border-radius:50%;
 clip-path:polygon(50% 50%,30% 0,
 70% 0);
 transform:rotate(calc(var(--i)*45deg));
 background:radial-gradient(circle,transparent 30%,rgba(191,230,242,
 .25) 31%,rgba(191,
 230,242,.35) 69%,
 transparent 70%)}
.wheel b.lit{background:radial-gradient(circle,transparent 30%,rgba(255,
 255,255,
 .85) 31%,rgba(191,230,
 242,.7) 69%,transparent 70%)}
```

```js
let mx=innerWidth/2,my=innerHeight/2,pick=-1;
for(let i=0;i<8;i++){const b=document.createElement('b');
 b.style.setProperty('--i',i);
 wheel.append(b)}
addEventListener('pointermove',
 e=>{if(!wheel.classList.contains('on')){mx=e.clientX;
 my=e.clientY;return}
 const a=Math.atan2(e.clientX-mx,my-e.clientY)*180/Math.PI;
 pick=Math.round(((a+360)%360)/45)%8;
 [...wheel.children].forEach((b,i)=>b.classList.toggle('lit',
 i===pick))});
addEventListener('keydown',e=>{if(e.key==='Escape')back();
 if(e.key!=='q'||e.repeat||trav)return;
 wheel.style.left=mx+'px';wheel.style.top=my+'px';
 wheel.classList.add('on');
 document.body.classList.add('soft')});
addEventListener('keyup',
 e=>{if(e.key!=='q'||!wheel.classList.contains('on'))return;
 wheel.classList.remove('on');document.body.classList.remove('soft');
 if(pick>=0)enter(sheets[pick%sheets.length]);pick=-1;
 [...wheel.children].forEach(b=>b.classList.remove('lit'))});
```

R8. The uneven count and its ring (C10, B8). Gold is used on the number only.

```css
.count{position:absolute;right:14vw;top:42vh;width:16vh;height:16vh;
 border-radius:50%;
 display:grid;
 place-items:center;
 color:var(--gold);font:4vh "Share Tech Mono",Consolas,monospace;
 background:radial-gradient(#0a1926 62%,transparent 64%),
 conic-gradient(var(--edge) calc(var(--p,0)*1%),
 rgba(255,255,255,.15) 0)}
```

```js
const LOAD=[0,1,2,5,6,7,8,9,12,13,16,17,21,23,28,30,36,39,46,49,56,60,
 66,69,75,77,82,84,
 87,88,91,92,94,
 95,96,97,98,99,100];
function load(el,ms=2100){LOAD.forEach((n,
 i)=>setTimeout(()=>{el.textContent=n;
 el.style.setProperty('--p',n)},i*ms/LOAD.length))}
```

R9. Less motion when the person has asked their device for it, then start.

```css
@media (prefers-reduced-motion:reduce){*{animation:none!important;
 transition-duration:.01s!important}}
```

```js
sheets.forEach(s=>s.addEventListener('click',()=>{if(!trav)enter(s)}));
wake();
```

**CODE CHECK 3:** R7 to R9; 6 code blocks; 56 rows of code.
