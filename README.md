# formudy
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#05060f">
<meta name="robots" content="noindex, nofollow">
<meta property="og:title" content="Something was made for you">
<meta property="og:description" content="A small secret corner of the internet.">
<title>A little secret</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400;1,500&family=Inter:wght@300;400;500&family=Amiri:wght@400;700&display=swap" rel="stylesheet">

<style>
/* ==========================================================
   1. TOKENS & BASE
   ========================================================== */
:root{
  --bg0:#03040a; --bg1:#070b1f;
  --purple:#2b1458; --burgundy:#4d1028;
  --gold:#e8cc93; --gold2:#b58a45;
  --text:#ece9f7; --muted:#9a96b8;
  --line:rgba(232,204,147,.2);
  --ease:cubic-bezier(.22,.8,.24,1);
  --serif:'Cormorant Garamond',Georgia,'Times New Roman',serif;
  --sans:'Inter',system-ui,-apple-system,'Segoe UI',sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{height:100%;overflow:hidden;background:var(--bg0);color:var(--text);font-family:var(--sans);-webkit-font-smoothing:antialiased}
body{background:radial-gradient(120% 90% at 50% 0%,#0d1236 0%,#070a1d 45%,#030308 100%)}
button{font:inherit;color:inherit}
:focus-visible{outline:2px solid var(--gold);outline-offset:3px}

/* ==========================================================
   2. ATMOSPHERE LAYERS
   ========================================================== */
.nebula{position:fixed;inset:0;overflow:hidden;z-index:0;pointer-events:none}
.nebula i{position:absolute;border-radius:50%;filter:blur(90px);opacity:.55;animation:drift 28s ease-in-out infinite alternate}
.nebula i:nth-child(1){width:60vmax;height:60vmax;left:-20vmax;top:-15vmax;background:radial-gradient(circle,#3a1a7a,transparent 65%)}
.nebula i:nth-child(2){width:55vmax;height:55vmax;right:-20vmax;bottom:-20vmax;background:radial-gradient(circle,#6a1633,transparent 65%);animation-delay:-9s}
.nebula i:nth-child(3){width:45vmax;height:45vmax;left:30%;top:35%;background:radial-gradient(circle,#10265f,transparent 65%);animation-delay:-16s;opacity:.4}
@keyframes drift{to{transform:translate3d(6vmax,4vmax,0) scale(1.15)}}

#sky,#fx{position:fixed;inset:0;pointer-events:none}
#sky{z-index:1}
#fx{z-index:40}
.vignette{position:fixed;inset:0;z-index:30;pointer-events:none;background:radial-gradient(ellipse at center,transparent 55%,rgba(0,0,0,.55) 100%)}
.grain{position:fixed;inset:0;z-index:31;pointer-events:none;opacity:.07;mix-blend-mode:overlay;
  background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 1  0 0 0 0 1  0 0 0 0 1  0 0 0 .6 0'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>")}

/* corner controls */
.corner{position:fixed;z-index:60;top:max(16px,env(safe-area-inset-top));border:0;cursor:pointer;background:none}
#moon{left:16px;width:38px;height:38px;border-radius:50%;
  background:radial-gradient(circle at 35% 32%,#fffbe8,#d9d3ee 55%,#8f88b8);
  box-shadow:0 0 22px rgba(220,215,255,.4),inset -6px -4px 8px rgba(40,30,80,.45);
  transition:transform .4s var(--ease),box-shadow .4s}
#moon::before,#moon::after{content:"";position:absolute;border-radius:50%;background:rgba(80,70,120,.28)}
#moon::before{width:9px;height:9px;left:9px;top:11px}
#moon::after{width:6px;height:6px;left:21px;top:20px}
#moon:hover{box-shadow:0 0 30px rgba(220,215,255,.6),inset -6px -4px 8px rgba(40,30,80,.45)}
#moon.pulse{animation:moonPulse .5s var(--ease)}
@keyframes moonPulse{50%{transform:scale(1.25)}}
#sound{right:16px;width:38px;height:38px;border-radius:50%;border:1px solid var(--line);background:rgba(10,10,30,.45);backdrop-filter:blur(8px);color:var(--gold);display:grid;place-items:center;transition:border-color .3s,opacity .3s}
#sound svg{width:18px;height:18px}
#sound .waves{transition:opacity .3s}
#sound:not(.on) .waves{opacity:0}
#sound:not(.on) .mute{opacity:1}
#sound .mute{opacity:0;transition:opacity .3s}
#sound.on .mute{opacity:0}

#toast{position:fixed;z-index:70;left:50%;bottom:max(28px,env(safe-area-inset-bottom));transform:translate(-50%,20px);width:min(440px,calc(100% - 40px));
  padding:.95rem 1.2rem;border-radius:16px;border:1px solid var(--line);background:rgba(14,10,30,.88);backdrop-filter:blur(14px);
  font:italic 400 1.1rem/1.45 var(--serif);text-align:center;color:var(--text);opacity:0;pointer-events:none;transition:opacity .5s var(--ease),transform .5s var(--ease)}
#toast.show{opacity:1;transform:translate(-50%,0)}

/* ==========================================================
   3. SCENES
   ========================================================== */
.scene{position:fixed;inset:0;z-index:10;display:flex;overflow-y:auto;overflow-x:hidden;
  padding:max(76px,calc(env(safe-area-inset-top) + 60px)) 22px max(44px,env(safe-area-inset-bottom));
  opacity:0;visibility:hidden;pointer-events:none;transform:translateY(14px) scale(.985);filter:blur(6px);
  transition:opacity .6s var(--ease),transform .6s var(--ease),filter .6s var(--ease),visibility 0s .6s;
  -webkit-overflow-scrolling:touch}
.scene.active{opacity:1;visibility:visible;pointer-events:auto;transform:none;filter:none;
  transition:opacity .9s var(--ease) .15s,transform .9s var(--ease) .15s,filter .9s var(--ease) .15s,visibility 0s}
.inner{margin:auto;width:min(560px,100%);text-align:center}

/* entrance helpers */
.fade{opacity:0;transform:translateY(14px)}
.scene.active .fade{animation:fadeUp 1s var(--ease) forwards;animation-delay:var(--d,0s)}
@keyframes fadeUp{to{opacity:1;transform:none}}
.word{display:inline-block;white-space:nowrap}
.ch{display:inline-block;opacity:0;transform:translateY(.6em) rotateX(-60deg);filter:blur(8px)}
.scene.active .ch{animation:chIn 1.1s var(--ease) forwards;animation-delay:calc(var(--delay,0s) + var(--i) * var(--step,.045s))}
@keyframes chIn{to{opacity:1;transform:none;filter:none}}
.reveal{opacity:0;pointer-events:none;transform:translateY(10px);transition:opacity .8s var(--ease),transform .8s var(--ease)}
.reveal.shown{opacity:1;pointer-events:auto;transform:none}

/* typography */
.eyebrow{font:400 .68rem/1 var(--sans);letter-spacing:.34em;text-transform:uppercase;color:var(--gold);margin-bottom:1.4rem}
.display{font:300 clamp(2.5rem,10vw,4.4rem)/1.06 var(--serif);margin-bottom:2.6rem;letter-spacing:-.005em}
.mega{font:300 clamp(3.2rem,16vw,7rem)/.98 var(--serif);letter-spacing:-.01em}
.mega .word{display:block}
.mega.xl{font-size:clamp(3.4rem,18vw,7.6rem)}
.name{font:italic 400 clamp(1.9rem,9vw,3.2rem)/1.15 var(--serif);margin-top:1.3rem}
.gold .ch{background:linear-gradient(180deg,#fff3d0,#e8cc93 55%,#b58a45);-webkit-background-clip:text;background-clip:text;color:transparent}
.gold{filter:drop-shadow(0 0 16px rgba(232,204,147,.28))}
.title{font:300 clamp(2rem,8vw,3rem)/1.1 var(--serif);margin-bottom:.8rem}
.lede{font:italic 300 1.3rem/1.6 var(--serif);color:#d9d3ee;max-width:30ch;margin:0 auto 2.4rem}
.rule{width:56px;height:1px;margin:2rem auto 1.6rem;background:linear-gradient(90deg,transparent,var(--gold),transparent)}
.tiny{font:400 .66rem/1.6 var(--sans);letter-spacing:.22em;text-transform:uppercase;color:var(--muted)}
.hint{margin-top:1.4rem}

/* buttons */
.btn{position:relative;appearance:none;border:1px solid var(--line);cursor:pointer;overflow:hidden;
  background:linear-gradient(180deg,rgba(255,255,255,.07),rgba(255,255,255,.02));
  font:500 .76rem/1 var(--sans);letter-spacing:.24em;text-transform:uppercase;padding:1.15rem 2rem;border-radius:999px;
  transition:border-color .4s,box-shadow .4s,transform .3s var(--ease)}
.btn::before{content:"";position:absolute;inset:0;background:linear-gradient(110deg,transparent 30%,rgba(232,204,147,.22) 50%,transparent 70%);transform:translateX(-120%);transition:transform .9s var(--ease)}
.btn:hover{border-color:rgba(232,204,147,.65);box-shadow:0 0 34px rgba(232,204,147,.16)}
.btn:hover::before{transform:translateX(120%)}
.btn:active{transform:scale(.97)}
.btn.ghost{background:none;padding:1rem 1.5rem}
.row{display:flex;gap:12px;justify-content:center;flex-wrap:wrap}
.back{display:inline-flex;align-items:center;gap:.5rem;border:0;background:none;cursor:pointer;color:var(--muted);
  font:400 .68rem/1 var(--sans);letter-spacing:.24em;text-transform:uppercase;padding:.6rem 0;margin-bottom:1.6rem;transition:color .3s}
.back:hover{color:var(--gold)}
.top-left{text-align:left}

/* ---------- loader ---------- */
.orb{position:relative;width:96px;height:96px;margin:0 auto 2.4rem}
.orb i{position:absolute;inset:0;border-radius:50%;border:1px solid rgba(232,204,147,.3);border-top-color:var(--gold);animation:spin 2.2s linear infinite}
.orb i:nth-child(2){inset:12px;border-color:rgba(160,130,255,.25);border-bottom-color:#a98bff;animation-duration:3.4s;animation-direction:reverse}
.orb b{position:absolute;inset:34px;border-radius:50%;background:radial-gradient(circle,#fff6dc,#e8cc93 40%,transparent 72%);animation:breathe 2.4s ease-in-out infinite}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes breathe{50%{transform:scale(1.5);opacity:.6}}
.mono{font:300 .9rem/1.6 var(--sans);letter-spacing:.16em;min-height:1.6em}
.caret{display:inline-block;width:2px;height:1.05em;margin-left:3px;vertical-align:-.15em;background:var(--gold);animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.bar{height:1px;width:min(260px,70%);margin:1.8rem auto .9rem;background:rgba(255,255,255,.1);overflow:hidden;border-radius:2px}
.bar span{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--burgundy),var(--gold));box-shadow:0 0 12px var(--gold)}
.loadmeta{display:flex;justify-content:space-between;width:min(260px,70%);margin:0 auto;font:400 .62rem/1 var(--sans);letter-spacing:.2em;text-transform:uppercase;color:var(--muted)}

/* ---------- hub ---------- */
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:2rem}
.card{--mx:50%;--my:50%;position:relative;display:flex;flex-direction:column;align-items:flex-start;gap:.9rem;text-align:left;
  min-height:172px;padding:1.2rem 1.05rem 1.15rem;border-radius:20px;border:1px solid rgba(255,255,255,.08);cursor:pointer;overflow:hidden;
  background:linear-gradient(160deg,rgba(43,20,88,.5),rgba(10,9,28,.7));backdrop-filter:blur(10px);
  transition:border-color .4s,box-shadow .5s,opacity .4s;opacity:0}
.scene.active .card{animation:fadeUp .9s var(--ease) forwards;animation-delay:calc(.45s + var(--n) * .12s)}
.card::before{content:"";position:absolute;inset:0;background:radial-gradient(240px circle at var(--mx) var(--my),rgba(232,204,147,.16),transparent 60%);opacity:0;transition:opacity .4s;pointer-events:none}
.card:hover{border-color:rgba(232,204,147,.4)}
.card:hover::before{opacity:1}
.card .ico{width:36px;height:36px;color:var(--gold)}
.card h3{font:500 1.3rem/1.12 var(--serif)}
.card .st{margin-top:auto;font:400 .6rem/1.4 var(--sans);letter-spacing:.2em;text-transform:uppercase;color:var(--muted)}
.card.done .st{color:var(--gold)}
.card.wide{grid-column:1/-1;min-height:120px;flex-direction:row;align-items:center;gap:1.1rem;background:linear-gradient(160deg,rgba(77,16,40,.55),rgba(10,9,28,.75))}
.card.wide .txt{display:flex;flex-direction:column;gap:.5rem;align-items:flex-start}
.card.wide .st{margin-top:0}
.card.locked{filter:saturate(.6)}
.card.locked h3{color:#bdb6d6}
.card .ico-lock{display:none}
.card.locked .ico-lock{display:block}
.card.locked .ico-gift{display:none}
.card.unlock-pop{animation:unlockPop 1.8s var(--ease) 1}
@keyframes unlockPop{0%{box-shadow:0 0 0 rgba(232,204,147,0)}30%{box-shadow:0 0 60px rgba(232,204,147,.5);border-color:var(--gold)}100%{box-shadow:0 0 0 rgba(232,204,147,0)}}
.dots{display:flex;gap:8px;justify-content:center;margin-top:1.6rem}
.dots i{width:6px;height:6px;border-radius:50%;background:rgba(255,255,255,.14);transition:background .6s,box-shadow .6s}
.dots i.on{background:var(--gold);box-shadow:0 0 10px var(--gold)}

/* ---------- glass panel ---------- */
.glass{margin-top:1.6rem;text-align:left;padding:1.7rem 1.5rem;border-radius:22px;border:1px solid rgba(255,255,255,.08);
  background:linear-gradient(160deg,rgba(30,16,64,.55),rgba(8,8,24,.7));backdrop-filter:blur(12px);box-shadow:0 30px 80px rgba(0,0,0,.45)}
.glass p{font:400 1.24rem/1.7 var(--serif);margin-bottom:1.05em}
.glass p:last-child{margin-bottom:0}
.typed{min-height:12rem;cursor:pointer}

/* ---------- constellation ---------- */
.skymap{position:relative;width:100%;height:min(50vh,370px);margin-top:1.2rem;border-radius:22px;overflow:hidden;border:1px solid rgba(255,255,255,.07);
  background:radial-gradient(120% 100% at 50% 100%,rgba(77,16,40,.38),transparent 60%),rgba(5,7,22,.55)}
.skymap svg{position:absolute;inset:0;width:100%;height:100%}
.skymap line{stroke:rgba(232,204,147,.6);stroke-width:1.2;vector-effect:non-scaling-stroke;opacity:0;transition:opacity 1.2s var(--ease)}
.skymap line.on{opacity:1}
.star{position:absolute;width:48px;height:48px;transform:translate(-50%,-50%);border:0;background:none;cursor:pointer}
.star::before{content:"";position:absolute;left:50%;top:50%;width:9px;height:9px;margin:-4.5px;border-radius:50%;background:#cfd6ff;box-shadow:0 0 12px 3px rgba(150,170,255,.55);animation:pulseStar 2.4s ease-in-out infinite}
.star::after{content:"";position:absolute;left:50%;top:50%;width:28px;height:28px;margin:-14px;border-radius:50%;border:1px solid rgba(160,180,255,.5);animation:ring 2.4s ease-out infinite}
.star.found::before{width:12px;height:12px;margin:-6px;background:#ffe7ae;box-shadow:0 0 18px 6px rgba(232,204,147,.6);animation:none}
.star.found::after{animation:none;border-color:rgba(232,204,147,.35)}
.star.active::after{border-color:var(--gold);box-shadow:0 0 14px rgba(232,204,147,.5)}
@keyframes pulseStar{50%{transform:scale(1.35);opacity:.7}}
@keyframes ring{from{transform:scale(.4);opacity:.9}to{transform:scale(1.5);opacity:0}}
.fact{min-height:9.2rem;margin-top:1.3rem;text-align:left}
.fact.swap{animation:fadeUp .7s var(--ease)}
.fact h4{font:500 1.5rem/1.2 var(--serif);color:var(--gold);margin-bottom:.5rem}
.fact p{font:400 1.2rem/1.6 var(--serif);color:#e2deef}
#factsStatus{margin-top:1.1rem;transition:color .6s,text-shadow .6s}
#factsStatus.complete{color:var(--gold);text-shadow:0 0 16px rgba(232,204,147,.5)}

/* ---------- candle ---------- */
.candle{position:relative;display:block;width:140px;height:230px;margin:1.2rem auto .6rem;border:0;background:none;cursor:pointer}
.halo{position:absolute;left:50%;top:-20px;width:280px;height:280px;margin-left:-140px;border-radius:50%;pointer-events:none;
  background:radial-gradient(circle,rgba(255,170,80,.26),transparent 62%);animation:halo 3s ease-in-out infinite;transition:opacity 1.2s}
@keyframes halo{50%{transform:scale(1.12);opacity:.8}}
.flame{position:absolute;left:50%;top:44px;width:22px;height:54px;margin-left:-11px;border-radius:50% 50% 50% 50%/60% 60% 40% 40%;
  background:radial-gradient(ellipse at 50% 78%,#fff7d6 0,#ffd27a 30%,#ff8a3d 66%,rgba(255,80,40,0) 100%);
  transform-origin:50% 92%;animation:flicker .18s infinite alternate;transition:transform .5s,opacity .5s}
@keyframes flicker{0%{transform:scale(1,1) rotate(-1.5deg)}100%{transform:scale(.93,1.07) rotate(1.8deg)}}
.wick{position:absolute;left:50%;top:96px;width:3px;height:14px;margin-left:-1.5px;border-radius:2px;background:#2a2230}
.wax{position:absolute;left:50%;top:108px;width:46px;height:122px;margin-left:-23px;border-radius:6px 6px 10px 10px;
  background:linear-gradient(90deg,#5a1530,#8a2447 40%,#6a1a38 70%,#3d0e22);box-shadow:inset 0 6px 8px rgba(255,255,255,.1),0 0 40px rgba(138,36,71,.35)}
.wax::after{content:"";position:absolute;left:8px;top:-2px;width:9px;height:30px;border-radius:0 0 9px 9px;background:#a42b55;opacity:.6}
.candle.out .flame{opacity:0;transform:scale(.2)}
.candle.out .halo{opacity:0;animation:none}
.smoke i{position:absolute;left:50%;top:92px;width:12px;height:12px;margin-left:-6px;border-radius:50%;background:rgba(210,210,235,.35);filter:blur(6px);opacity:0}
.candle.out .smoke i{animation:smoke 2.8s ease-out forwards;animation-delay:calc(var(--k) * .35s)}
@keyframes smoke{0%{opacity:0;transform:translate(0,0) scale(.6)}20%{opacity:.7}100%{opacity:0;transform:translate(var(--dx),-120px) scale(3)}}
.wishes{list-style:none;display:grid;gap:12px;margin-top:1.3rem;text-align:left}
.wishes li{display:flex;gap:1rem;align-items:flex-start;padding:1.05rem 1.15rem;border-radius:18px;border:1px solid rgba(255,255,255,.08);cursor:pointer;
  background:linear-gradient(160deg,rgba(43,20,88,.45),rgba(10,9,28,.65));opacity:0;transform:translateY(18px);transition:opacity .9s var(--ease),transform .9s var(--ease),border-color .4s}
.wishes li.show{opacity:1;transform:none}
.wishes li:hover{border-color:rgba(232,204,147,.35)}
.wishes li b{font:400 .8rem/1.9 var(--sans);color:var(--gold);letter-spacing:.1em;min-width:1.6rem}
.wishes li span{font:400 1.2rem/1.5 var(--serif)}
#wishPrompt{transition:opacity .5s}

/* ---------- envelope ---------- */
.stage{transition:opacity .8s var(--ease),transform .8s var(--ease)}
.stage.out{opacity:0;transform:scale(.96)}
.env-wrap{perspective:1000px;padding-top:20px}
.envelope{position:relative;width:min(320px,84vw);height:210px;margin:124px auto 0;cursor:pointer;isolation:isolate}
.envelope>*{position:absolute}
.env-back{inset:0;border-radius:6px;background:linear-gradient(180deg,#2c0b1b,#3a0f22);box-shadow:0 30px 70px rgba(0,0,0,.65),0 0 60px rgba(120,20,60,.25)}
.env-letter{left:6%;right:6%;top:8%;bottom:6%;z-index:2;border-radius:3px;padding:1.1rem .9rem;transition:transform 1.3s var(--ease) .75s;
  background:repeating-linear-gradient(180deg,transparent 0 21px,rgba(60,40,40,.12) 21px 22px),linear-gradient(180deg,#f3ead6,#e6d9bb)}
.env-letter p{font:italic 500 1.05rem/1.3 var(--serif);color:#4a2a36;text-align:center}
.env-front{inset:0;z-index:3;border-radius:6px;background:linear-gradient(180deg,#5a1632,#3d0e22);clip-path:polygon(0 0,50% 58%,100% 0,100% 100%,0 100%)}
.env-flap{left:0;right:0;top:0;height:58%;z-index:4;transform-origin:50% 0;background:linear-gradient(180deg,#6e1c3c,#4d1028);clip-path:polygon(0 0,100% 0,50% 100%);
  transition:transform .9s var(--ease),z-index 0s .35s,filter .9s}
.seal{left:50%;top:58%;width:56px;height:56px;margin:-28px 0 0 -28px;z-index:6;border-radius:50%;border:0;cursor:pointer;
  background:radial-gradient(circle at 35% 30%,#d34a6b,#8c1d3f 55%,#5a1029);box-shadow:0 6px 18px rgba(0,0,0,.5),inset 0 -3px 6px rgba(0,0,0,.3);
  color:var(--gold);font-size:1.3rem;display:grid;place-items:center;animation:sealPulse 2.4s ease-in-out infinite}
@keyframes sealPulse{50%{box-shadow:0 6px 18px rgba(0,0,0,.5),0 0 34px rgba(211,74,107,.65)}}
.envelope.open .env-flap{transform:rotateX(180deg);z-index:1;filter:brightness(.7)}
.envelope.open .env-letter{transform:translateY(-64%)}
.envelope.open .seal{animation:sealBreak .6s var(--ease) forwards}
@keyframes sealBreak{to{transform:scale(1.7);opacity:0}}
#letterStage{display:none}
#letterStage.show{display:block;animation:fadeUp 1s var(--ease)}
.paper{position:relative;margin-top:1.4rem;text-align:left;padding:2.1rem 1.6rem 2rem;border-radius:6px;color:#2a2230;cursor:pointer;
  background:linear-gradient(180deg,#f3ead6,#e8dcc0);box-shadow:0 30px 80px rgba(0,0,0,.65),inset 0 0 60px rgba(150,110,60,.18)}
.paper p{font:400 1.24rem/1.65 var(--serif);margin-bottom:1em}
.paper p.sig{font-style:italic;font-size:1.6rem;margin-top:1.4rem;color:#6e1c3c}
.paper .caret{background:#6e1c3c}
.paper::after{content:"✦";position:absolute;left:1.1rem;top:.8rem;color:#b8905a;opacity:.7}
.paper p.ar{direction:rtl;text-align:right;font-family:'Amiri','Cormorant Garamond',serif;font-size:1.42rem;line-height:1.95}
.paper p.sig.ar{font-style:normal;font-weight:700;font-size:1.6rem}

/* ---------- finale ---------- */
.finale-sub{font:italic 300 clamp(1.35rem,5.4vw,2rem)/1.35 var(--serif);color:#e0dbf2;margin-top:1.8rem}
.sigline{font:italic 400 1.2rem/1 var(--serif);color:var(--gold);margin:1.6rem 0 2.2rem}

@media (min-width:700px){
  .glass{padding:2.2rem 2.2rem}
  .grid{gap:18px}
}
@media (prefers-reduced-motion:reduce){
  *{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}
}
</style>
</head>

<body>
<noscript><p style="padding:2rem;text-align:center">This little corner of the internet needs JavaScript to wake up.</p></noscript>

<!-- atmosphere -->
<div class="nebula" aria-hidden="true"><i></i><i></i><i></i></div>
<canvas id="sky" aria-hidden="true"></canvas>
<canvas id="fx" aria-hidden="true"></canvas>
<div class="vignette" aria-hidden="true"></div>
<div class="grain" aria-hidden="true"></div>

<button class="corner" id="moon" aria-label="The moon (it might be hiding something)"></button>
<button class="corner" id="sound" aria-label="Toggle sound" aria-pressed="false">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round">
    <path d="M4 9.500v5h3.500L12 18.500v-13L7.500 9.500z"/>
    <g class="waves"><path d="M15.500 9a4 4 0 0 1 0 6"/><path d="M18 6.500a8 8 0 0 1 0 11"/></g>
    <path class="mute" d="M16 9.500l5 5M21 9.500l-5 5"/>
  </svg>
</button>
<div id="toast" role="status" aria-live="polite"></div>

<main id="app">

  <!-- 1 · LOADER -->
  <section class="scene" id="loader">
    <div class="inner">
      <div class="orb" aria-hidden="true"><i></i><i></i><b></b></div>
      <p class="mono"><span id="loadText"></span><span class="caret"></span></p>
      <div class="bar"><span id="barFill"></span></div>
      <div class="loadmeta"><span id="loadStatus">Aligning the stars</span><span id="loadPct">0%</span></div>
    </div>
  </section>

  <!-- 2 · WELCOME -->
  <section class="scene" id="welcome">
    <div class="inner">
      <p class="eyebrow fade" style="--d:.2s">Incoming transmission</p>
      <h1 class="display" data-split="words" style="--delay:.6s;--step:.16s">Well, look who has a birthday today.</h1>
      <div class="fade" style="--d:3s"><button class="btn" id="startBtn">Discover your surprise</button></div>
    </div>
  </section>

  <!-- 3 · INTRO -->
  <section class="scene" id="intro">
    <div class="inner">
      <p class="eyebrow fade" style="--d:.3s" id="introEyebrow">Today is yours</p>
      <h1 class="mega" data-split="chars" style="--delay:.8s;--step:.055s">Happy Birthday</h1>
      <h2 class="name gold" id="introName" data-split="chars" style="--delay:2.2s;--step:.07s"></h2>
      <div class="rule fade" style="--d:3.4s"></div>
      <p class="lede fade" id="introText" style="--d:3.8s"></p>
      <div class="fade" style="--d:5s"><button class="btn" data-go="hub">Continue</button></div>
    </div>
  </section>

  <!-- 4 · HUB -->
  <section class="scene" id="hub">
    <div class="inner">
      <p class="eyebrow fade" style="--d:.1s">Four little doors</p>
      <h2 class="title fade" style="--d:.25s">Pick one.</h2>
      <p class="lede fade" style="--d:.4s;margin-bottom:0" id="hubSub">Open them in any order. Well, almost any.</p>
      <div class="grid">
        <button class="card" data-sec="message" style="--n:0">
          <svg class="ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" stroke-linejoin="round"><path d="M4 5h16v11H9l-5 4z"/><path d="M8 9h8M8 12h5"/></svg>
          <h3>A little message for you</h3><span class="st">Tap to open</span>
        </button>
        <button class="card" data-sec="facts" style="--n:1">
          <svg class="ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" stroke-linejoin="round"><circle cx="5" cy="17" r="1.3"/><circle cx="10" cy="8" r="1.3"/><circle cx="16" cy="13" r="1.3"/><circle cx="20" cy="5" r="1.3"/><path d="M5 17l5-9 6 5 4-8"/></svg>
          <h3>Things you should know about yourself</h3><span class="st">Tap to open</span>
        </button>
        <button class="card" data-sec="wishes" style="--n:2">
          <svg class="ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3c1 3 5 5 5 10a5 5 0 0 1-10 0c0-2 1-3 2-4 .2 1 .8 1.700 1.500 2C10.500 8 11 5 12 3z"/></svg>
          <h3>Your birthday wishes</h3><span class="st">Tap to open</span>
        </button>
        <button class="card wide locked" data-sec="surprise" id="surpriseCard" style="--n:3">
          <svg class="ico ico-lock" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V8a4 4 0 0 1 8 0v3"/></svg>
          <svg class="ico ico-gift" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="9" width="16" height="11" rx="1.500"/><path d="M12 9v11M3 9h18"/><path d="M12 9C10 4 6 5 7.500 7.500 8.500 9 12 9 12 9zM12 9c2-5 6-4 4.500-1.500C15.500 9 12 9 12 9z"/></svg>
          <span class="txt"><h3>A little surprise</h3><span class="st">Locked · open the others first</span></span>
        </button>
      </div>
      <div class="dots" aria-hidden="true"><i></i><i></i><i></i><i></i></div>
    </div>
  </section>

  <!-- 5a · MESSAGE -->
  <section class="scene" id="message">
    <div class="inner top-left">
      <button class="back" data-go="hub">← The doors</button>
      <p class="eyebrow">A little message for you</p>
      <div class="glass typed" id="msgBody"></div>
      <p class="tiny hint" style="text-align:center">Tap the text to skip ahead</p>
      <div class="row reveal" id="msgDone" style="margin-top:1.6rem"><button class="btn" data-go="hub">Back to the doors</button></div>
    </div>
  </section>

  <!-- 5b · FACTS / CONSTELLATION -->
  <section class="scene" id="facts">
    <div class="inner">
      <div class="top-left"><button class="back" data-go="hub">← The doors</button></div>
      <p class="eyebrow">Things you should know about yourself</p>
      <h2 class="title">Find your stars.</h2>
      <p class="tiny" id="factsStatus">0 / 6 stars found</p>
      <div class="skymap" id="skymap"><svg id="skyLines" viewBox="0 0 100 100" preserveAspectRatio="none"></svg></div>
      <div class="fact" id="factBox"><h4 id="factTitle">Tap a star</h4><p id="factText">Each one is something true about you.</p></div>
      <div class="row reveal" id="factsDone"><button class="btn" data-go="hub">Back to the doors</button></div>
    </div>
  </section>

  <!-- 5c · WISHES -->
  <section class="scene" id="wishes">
    <div class="inner">
      <div class="top-left"><button class="back" data-go="hub">← The doors</button></div>
      <p class="eyebrow">Your birthday wishes</p>
      <h2 class="title" id="wishPrompt">Make a wish.<br>Then tap the flame.</h2>
      <button class="candle" id="candle" aria-label="Blow out the candle">
        <span class="halo"></span><span class="flame"></span><span class="wick"></span><span class="wax"></span>
        <span class="smoke"><i style="--k:0;--dx:-14px"></i><i style="--k:1;--dx:10px"></i><i style="--k:2;--dx:-4px"></i><i style="--k:3;--dx:16px"></i></span>
      </button>
      <ol class="wishes" id="wishList"></ol>
      <div class="row reveal" id="wishesDone" style="margin-top:1.6rem"><button class="btn" data-go="hub">Back to the doors</button></div>
    </div>
  </section>

  <!-- 5d · SURPRISE / ENVELOPE -->
  <section class="scene" id="surprise">
    <div class="inner">
      <div class="top-left"><button class="back" data-go="hub">← The doors</button></div>
      <p class="eyebrow">A little surprise</p>
      <div class="stage" id="envStage">
        <h2 class="title">Something arrived for you.</h2>
        <div class="env-wrap">
          <div class="envelope" id="envelope" role="button" tabindex="0" aria-label="Open the envelope">
            <div class="env-back"></div>
            <div class="env-letter"><p id="envFor">For you</p></div>
            <div class="env-front"></div>
            <div class="env-flap"></div>
            <button class="seal" id="seal" aria-label="Break the seal">✦</button>
          </div>
        </div>
        <p class="tiny hint" id="envHint">Tap the seal</p>
      </div>
      <div id="letterStage">
        <h2 class="title">Take your time.</h2>
        <div class="paper" id="letterBody"></div>
        <p class="tiny hint">Tap the letter to skip ahead</p>
        <div class="row reveal" id="letterDone" style="margin-top:1.6rem"><button class="btn" id="toFinale">One last thing</button></div>
      </div>
    </div>
  </section>

  <!-- 6 · FINALE -->
  <section class="scene" id="finale">
    <div class="inner">
      <p class="eyebrow fade" style="--d:.4s">The end of the beginning</p>
      <h1 class="mega xl gold" data-split="chars" style="--delay:1s;--step:.06s">Happy Birthday.</h1>
      <p class="finale-sub fade" style="--d:3.4s">I hope this new chapter treats you well.</p>
      <p class="sigline fade" style="--d:4.6s" id="finaleFrom"></p>
      <div class="row fade" style="--d:5.8s">
        <button class="btn ghost" data-go="hub">The doors</button>
        <button class="btn ghost" id="replay">Replay</button>
      </div>
      <p class="tiny hint fade" style="--d:7s">Tap anywhere to light up the sky</p>
    </div>
  </section>
</main>

<script>
/* ==========================================================
   ✎ EDIT THIS PART — everything personal lives here
   Use {name} and {from} anywhere; they get replaced automatically.
   ========================================================== */
const CONFIG = {
  name: "Mudy",
  from: "Leena",

  introEyebrow: "Today is yours",
  introText: "Another trip around the sun, and you made it look good. I made this little corner of the internet just for you.",

  message: [
    "Hey {name}.",
    "I wanted to give you something that feels like you, not just a text with a cake emoji. You're someone special, so I made you a tiny secret world, and you're the only one with the key.",
    "You probably don't hear it enough, but you make life better just by being around. You're the kind of person who makes bad days lighter and good days louder.",
    "So take your time in here. Open everything. Smile a little. This whole place is basically one big hug in website form."
  ],

  /* Keep exactly 6 facts (one per star) */
  constellationName: "The Constellation of {name}",
  facts: [
    { title: "You make people feel at home", text: "Around you, people can relax and just be themselves. That's rare, and you do it without even trying." },
    { title: "Your laugh is contagious",     text: "Nobody stays in a bad mood for long when you're around. Honestly, it's a superpower." },
    { title: "There's no one like you", text: "Your way of seeing things, your little habits, your energy. It's all yours, and it's one of a kind." },
    { title: "You're stronger than you think", text: "You've handled more than most people know, and you're still kind. That says a lot about who you are." },
    { title: "You matter more than you know", text: "To your friends, to your family, to me. The world is genuinely better with you in it." },
    { title: "You're a good one, {name}",    text: "Simple as that. A good heart, a good soul, a special person. Never change that." }
  ],

  wishes: [
    "May this year be gentle with you, and may the good things find you without you chasing them.",
    "May you laugh until your stomach hurts, as often as possible.",
    "May the people who love you stay close, and may everyone who doesn't deserve you stay far.",
    "May every dream you've been quietly carrying get a little closer.",
    "And may you always know how deeply you're appreciated."
  ],

  letter: {
    rtl: false,
    greeting: "Dear {name},",
    body: [
      "I tried to find the perfect words for your birthday, w baden fehemt eni lazem a2olha basata: ana far7ana awy eno enta fe 7ayaty.",
      "You make everything feel warmer, a5af, w a7la. Yemken enta mesh wakhed balak, bas ana wakda balli kowayes, w momtana le da aktar mel ely ba3raf a2olo.",
      "Shokran 3ala el da7k, w 3ala el da3m, w 3ala eno enta enta w bas. Nefsy el sana di teddilak kol ely beteddeeh lel nas, w ziyada kaman.",
      "W ana dayman fe dahrak, bashaga3ak 7ata law mesh shayfny. Delwa2ty ro7 e7tefel, eat something delicious, w dala3 nafsak el naharda. Enta testa7a2 kol 7aga 7elwa."
    ],
    signoff: "Kol sana w enta tayeb ya Mudy.",
    signature: "— {from}"
  },

  /* Hidden: tap the moon 5 times */
  secret: "You found the hidden moon, {name}. Told you this place was full of secrets. I'm so glad you're in my life. ✦"
};

/* ==========================================================
   ENGINE — you shouldn't need to touch anything below
   ========================================================== */
(() => {
'use strict';

/* ---------- helpers ---------- */
const $  = (s, r = document) => r.querySelector(s);
const $$ = (s, r = document) => [...r.querySelectorAll(s)];
const sleep = ms => new Promise(r => setTimeout(r, ms));
const rand = (a, b) => a + Math.random() * (b - a);
const pick = arr => arr[(Math.random() * arr.length) | 0];
const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
const fill = s => String(s).replace(/\{name\}/g, CONFIG.name).replace(/\{from\}/g, CONFIG.from);

/* ==========================================================
   SOUND — tiny generated ambience, no audio files needed
   ========================================================== */
const Sound = (() => {
  let ctx, master, bus, on = false, ready = false, bellTimer;
  const scale = [220, 261.63, 293.66, 329.63, 392, 440, 523.25, 587.33, 659.25, 783.99];
  const btn = $('#sound');

  function build() {
    const AC = window.AudioContext || window.webkitAudioContext;
    if (!AC) return false;
    ctx = new AC();
    master = ctx.createGain(); master.gain.value = 0; master.connect(ctx.destination);

    const filt = ctx.createBiquadFilter(); filt.type = 'lowpass'; filt.frequency.value = 700; filt.Q.value = .6; filt.connect(master);
    [110, 164.81, 220, 261.63, 329.63].forEach((f, i) => {
      const o = ctx.createOscillator(); o.type = i % 2 ? 'triangle' : 'sine'; o.frequency.value = f; o.detune.value = rand(-6, 6);
      const g = ctx.createGain(); g.gain.value = .05;
      const lfo = ctx.createOscillator(); lfo.frequency.value = rand(.04, .12);
      const lg = ctx.createGain(); lg.gain.value = .03;
      lfo.connect(lg); lg.connect(g.gain);
      o.connect(g); g.connect(filt); o.start(); lfo.start();
    });
    const sweep = ctx.createOscillator(); sweep.frequency.value = .03;
    const sg = ctx.createGain(); sg.gain.value = 240;
    sweep.connect(sg); sg.connect(filt.frequency); sweep.start();

    /* bells go through a soft echo */
    bus = ctx.createGain(); bus.gain.value = 1;
    const delay = ctx.createDelay(); delay.delayTime.value = .42;
    const fb = ctx.createGain(); fb.gain.value = .38;
    delay.connect(fb); fb.connect(delay);
    bus.connect(master); bus.connect(delay); delay.connect(master);
    return true;
  }

  function bell(freq, vol = .05, dur = 2.6) {
    if (!ctx || !on) return;
    const t = ctx.currentTime;
    [[1, 'sine', 1], [2.01, 'triangle', .25]].forEach(([m, type, v]) => {
      const o = ctx.createOscillator(); o.type = type; o.frequency.value = freq * m;
      const g = ctx.createGain();
      g.gain.setValueAtTime(0, t);
      g.gain.linearRampToValueAtTime(vol * v, t + .012);
      g.gain.exponentialRampToValueAtTime(.0001, t + dur);
      o.connect(g); g.connect(bus); o.start(t); o.stop(t + dur + .1);
    });
  }

  function scheduleBells() {
    clearTimeout(bellTimer);
    bellTimer = setTimeout(() => { if (on) bell(pick(scale), .035, 3.2); scheduleBells(); }, rand(3500, 8000));
  }

  function setOn(v) {
    on = v; btn.classList.toggle('on', on); btn.setAttribute('aria-pressed', String(on));
    if (!ctx) return;
    const t = ctx.currentTime;
    master.gain.cancelScheduledValues(t);
    master.gain.linearRampToValueAtTime(on ? .55 : 0, t + 1.4);
    if (on) { ctx.resume(); scheduleBells(); } else clearTimeout(bellTimer);
  }

  return {
    start() {                       // must be called from a user gesture
      if (!ready) { try { ready = build(); } catch (e) { ready = false; } }
      if (ready && !on) setOn(true);
    },
    toggle() {
      if (!ready) { this.start(); return; }
      setOn(!on);
    },
    bell,
    tap()   { bell(pick([587.33, 659.25, 783.99, 880]), .03, 1.6); },
    note(i) { bell(scale[i % scale.length] * 2, .045, 2.8); },
    pop()   { bell(pick([880, 987.77, 1174.66]), .025, 1.4); },
    pause() { if (ctx && on) ctx.suspend(); },
    resume(){ if (ctx && on) ctx.resume(); }
  };
})();
$('#sound').addEventListener('click', () => Sound.toggle());
document.addEventListener('visibilitychange', () => document.hidden ? Sound.pause() : Sound.resume());

/* ==========================================================
   SKY CANVAS — stars, dust, shooting stars, parallax
   ========================================================== */
const sky = $('#sky'), sctx = sky.getContext('2d');
const fx  = $('#fx'),  fctx = fx.getContext('2d');
let W = 0, H = 0, DPR = 1;

function resize() {
  DPR = Math.min(2, window.devicePixelRatio || 1);
  W = innerWidth; H = innerHeight;
  [sky, fx].forEach(c => { c.width = W * DPR; c.height = H * DPR; c.style.width = W + 'px'; c.style.height = H + 'px'; });
  sctx.setTransform(DPR, 0, 0, DPR, 0, 0);
  fctx.setTransform(DPR, 0, 0, DPR, 0, 0);
}
addEventListener('resize', resize);
resize();

const starTints = ['255,255,255', '200,215,255', '255,235,205', '225,205,255'];
const stars = Array.from({ length: 340 }, () => ({
  x: Math.random(), y: Math.random(),
  r: Math.pow(Math.random(), 3) * 1.5 + .3,
  d: rand(.15, 1), sp: rand(.5, 2.2), ph: rand(0, 6.28), c: pick(starTints)
}));

function sprite(rgb) {
  const c = document.createElement('canvas'); c.width = c.height = 64;
  const g = c.getContext('2d'), gr = g.createRadialGradient(32, 32, 0, 32, 32, 32);
  gr.addColorStop(0, `rgba(${rgb},.55)`); gr.addColorStop(1, `rgba(${rgb},0)`);
  g.fillStyle = gr; g.fillRect(0, 0, 64, 64); return c;
}
const dustSprites = [sprite('120,80,220'), sprite('170,40,90'), sprite('232,204,147'), sprite('60,90,200')];
const dust = Array.from({ length: 16 }, () => ({
  x: rand(0, 1), y: rand(0, 1), r: rand(50, 130), vx: rand(-.00002, .00002), vy: rand(-.00004, -.00001),
  a: rand(.05, .13), s: pick(dustSprites)
}));

let shoots = [], nextShoot = 3000, px = 0, py = 0, tx = 0, ty = 0;
addEventListener('pointermove', e => { tx = (e.clientX / W - .5) * 2; ty = (e.clientY / H - .5) * 2; }, { passive: true });

function skyFrame(t) {
  sctx.clearRect(0, 0, W, H);
  if (!reduce) { px += (tx - px) * .04; py += (ty - py) * .04; }
  const driftX = reduce ? 0 : Math.sin(t / 9000) * .6, driftY = reduce ? 0 : Math.cos(t / 11000) * .4;

  for (const d of dust) {
    d.x += d.vx * 16; d.y += d.vy * 16;
    if (d.y < -.2) { d.y = 1.2; d.x = Math.random(); }
    if (d.x < -.2) d.x = 1.2; if (d.x > 1.2) d.x = -.2;
    sctx.globalAlpha = d.a;
    sctx.drawImage(d.s, d.x * W - d.r, d.y * H - d.r, d.r * 2, d.r * 2);
  }
  sctx.globalAlpha = 1;

  const n = Math.min(stars.length, Math.floor(W * H / 4800));
  for (let i = 0; i < n; i++) {
    const s = stars[i];
    const x = s.x * W + (px + driftX) * s.d * 26, y = s.y * H + (py + driftY) * s.d * 26;
    const a = reduce ? .7 : .3 + .7 * (.5 + .5 * Math.sin(t / 1000 * s.sp + s.ph));
    sctx.fillStyle = `rgba(${s.c},${a})`;
    sctx.beginPath(); sctx.arc(x, y, s.r, 0, 6.2832); sctx.fill();
    if (s.r > 1.25) {
      sctx.fillStyle = `rgba(${s.c},${a * .12})`;
      sctx.beginPath(); sctx.arc(x, y, s.r * 4, 0, 6.2832); sctx.fill();
    }
  }

  if (!reduce && t > nextShoot) {
    const ang = rand(.45, .65);
    shoots.push({ x: rand(W * .05, W * .85), y: rand(0, H * .35), vx: Math.cos(ang) * rand(9, 13), vy: Math.sin(ang) * rand(9, 13), life: 0 });
    nextShoot = t + rand(5000, 11000);
  }
  shoots = shoots.filter(s => s.life < 55);
  for (const s of shoots) {
    s.x += s.vx; s.y += s.vy; s.life++;
    const a = 1 - s.life / 55, len = 11;
    const g = sctx.createLinearGradient(s.x, s.y, s.x - s.vx * len, s.y - s.vy * len);
    g.addColorStop(0, `rgba(255,248,230,${a})`); g.addColorStop(1, 'rgba(255,248,230,0)');
    sctx.strokeStyle = g; sctx.lineWidth = 1.5; sctx.lineCap = 'round';
    sctx.beginPath(); sctx.moveTo(s.x, s.y); sctx.lineTo(s.x - s.vx * len, s.y - s.vy * len); sctx.stroke();
  }
  requestAnimationFrame(skyFrame);
}
requestAnimationFrame(skyFrame);

/* ==========================================================
   FX CANVAS — sparkles, embers, fireworks (runs only when needed)
   ========================================================== */
let parts = [], rockets = [], fxRun = false, lastT = 0;
const PALETTES = [
  ['#ffd98a', '#fff3cf', '#f0b95a'], ['#ff7a9c', '#ffc2d1', '#ff4d6d'],
  ['#b79cff', '#e2d6ff', '#8a6bff'], ['#8fd3ff', '#d6f0ff', '#5fb4ff'],
  ['#ffd98a', '#ff7a9c', '#b79cff']
];

function fxStart() { if (!fxRun) { fxRun = true; lastT = performance.now(); requestAnimationFrame(fxTick); } }

function fxTick(now) {
  const k = Math.min(40, now - lastT) / 16.667; lastT = now;
  fctx.clearRect(0, 0, W, H);
  fctx.globalCompositeOperation = 'lighter';
  fctx.lineCap = 'round';

  for (let i = rockets.length - 1; i >= 0; i--) {
    const r = rockets[i];
    r.px = r.x; r.py = r.y; r.vy += .12 * k; r.x += r.vx * k; r.y += r.vy * k;
    fctx.globalAlpha = .9; fctx.strokeStyle = '#ffe9b8'; fctx.lineWidth = 2;
    fctx.beginPath(); fctx.moveTo(r.px, r.py); fctx.lineTo(r.x - r.vx * 2, r.y - r.vy * 2.4); fctx.stroke();
    if (r.vy > -1.3) { explode(r.x, r.y); rockets.splice(i, 1); }
  }
  for (let i = parts.length - 1; i >= 0; i--) {
    const p = parts[i];
    p.life += k;
    if (p.life >= p.max) { parts.splice(i, 1); continue; }
    p.px = p.x; p.py = p.y;
    p.vy += p.grav * k; const dr = Math.pow(p.drag, k); p.vx *= dr; p.vy *= dr;
    p.x += p.vx * k; p.y += p.vy * k;
    const a = 1 - p.life / p.max;
    fctx.globalAlpha = a * a * (p.flicker ? (.6 + .4 * Math.random()) : 1);
    fctx.strokeStyle = p.color; fctx.lineWidth = p.size;
    fctx.beginPath(); fctx.moveTo(p.px, p.py); fctx.lineTo(p.x, p.y); fctx.stroke();
  }
  fctx.globalAlpha = 1; fctx.globalCompositeOperation = 'source-over';
  if (parts.length || rockets.length) requestAnimationFrame(fxTick); else fxRun = false;
}

function burst(x, y, o = {}) {
  const n = o.n || 16, colors = o.colors || ['#ffe9b8', '#e8cc93', '#fff'];
  for (let i = 0; i < n; i++) {
    const a = rand(0, 6.2832), s = rand(.6, 1) * (o.speed || 3);
    parts.push({ x, y, px: x, py: y, vx: Math.cos(a) * s, vy: Math.sin(a) * s + (o.lift || 0),
      life: 0, max: rand(.6, 1) * (o.life || 50), color: pick(colors), size: rand(1, 2.1),
      grav: o.grav ?? .03, drag: .96, flicker: true });
  }
  fxStart();
}

function embers(x, y) {
  for (let i = 0; i < 26; i++) {
    parts.push({ x: x + rand(-8, 8), y, px: x, py: y, vx: rand(-.5, .5), vy: rand(-2.2, -.6),
      life: 0, max: rand(80, 150), color: pick(['#ffb15a', '#ff8a3d', '#ffe0a0']), size: rand(1.2, 2.6),
      grav: -.006, drag: .985, flicker: true });
  }
  fxStart();
}

function explode(x, y) {
  const n = reduce ? 40 : (rand(80, 120) | 0), ring = Math.random() < .3, pal = pick(PALETTES);
  const sc = Math.max(.7, Math.min(1.25, Math.min(W, H) / 600));
  for (let i = 0; i < n; i++) {
    const a = rand(0, 6.2832), sp = (ring ? 4.2 : rand(.8, 5.2) * (Math.random() < .5 ? 1 : .7)) * sc;
    parts.push({ x, y, px: x, py: y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, life: 0, max: rand(60, 105),
      color: pick(pal), size: rand(1.1, 2.2), grav: .045, drag: .97, flicker: true });
  }
  Sound.pop();
  fxStart();
}

function launchRocket(x, apexY) {
  const startX = x ?? rand(W * .15, W * .85);
  const apex = apexY ?? rand(H * .15, H * .5);
  const h = Math.max(120, H - apex), vy0 = -Math.sqrt(2 * .12 * h);
  rockets.push({ x: startX, y: H + 8, px: startX, py: H + 8, vx: rand(-.4, .4), vy: vy0 });
  fxStart();
}

const Finale = {
  on: false, timer: null,
  start() {
    this.on = true;
    if (reduce) { setTimeout(() => this.on && launchRocket(), 1500); return; }
    [900, 1500, 2100, 2900].forEach(d => setTimeout(() => this.on && launchRocket(), d));
    const loop = () => {
      if (!this.on) return;
      this.timer = setTimeout(() => { launchRocket(); loop(); }, rand(1100, 2400));
    };
    setTimeout(loop, 3200);
  },
  stop() { this.on = false; clearTimeout(this.timer); }
};

/* tap sparkles everywhere */
addEventListener('pointerdown', e => {
  if (current && current.id === 'finale') return;
  burst(e.clientX, e.clientY, { n: 7, speed: 2.2, life: 38, grav: .01 });
}, { passive: true });

/* ==========================================================
   TEXT UTILITIES
   ========================================================== */
function split(el, mode) {
  const text = el.textContent.trim(); if (!text) return;
  el.setAttribute('aria-label', text); el.textContent = '';
  let i = 0; const words = text.split(' ');
  words.forEach((w, wi) => {
    const word = document.createElement('span'); word.className = 'word'; word.setAttribute('aria-hidden', 'true');
    const units = mode === 'chars' ? [...w] : [w];
    units.forEach(u => {
      const s = document.createElement('span'); s.className = 'ch'; s.textContent = u; s.style.setProperty('--i', i++);
      word.appendChild(s);
    });
    el.appendChild(word);
    if (wi < words.length - 1) el.appendChild(document.createTextNode(' '));
  });
}

let typeJob = 0;
function typewrite(container, items, speed = 24, startDelay = 600) {
  const job = ++typeJob; let skipped = false;
  container.innerHTML = '';
  const api = { skip() { skipped = true; } };
  api.done = (async () => {
    await sleep(startDelay);
    for (const item of items) {
      const { text, cls } = typeof item === 'string' ? { text: item, cls: '' } : item;
      if (job !== typeJob) return false;
      const p = document.createElement('p'); if (cls) p.className = cls;
      const tn = document.createTextNode(''), caret = document.createElement('span'); caret.className = 'caret';
      p.append(tn, caret); container.appendChild(p);
      for (const ch of text) {
        if (job !== typeJob) return false;
        if (skipped) { tn.data = text; break; }
        tn.data += ch;
        await sleep(speed + (/[,;،]/.test(ch) ? 110 : /[.!?—؟]/.test(ch) ? 220 : 0));
      }
      caret.remove();
      if (!skipped) await sleep(260);
    }
    return job === typeJob;
  })();
  return api;
}

let toastTimer;
function toast(msg, ms = 3000) {
  const t = $('#toast'); t.textContent = msg; t.classList.add('show');
  clearTimeout(toastTimer); toastTimer = setTimeout(() => t.classList.remove('show'), ms);
}

/* ==========================================================
   STATE & SCENE MANAGER
   ========================================================== */
const visited = new Set();
const REQUIRED = ['message', 'facts', 'wishes'];
let unlockShown = false, current = null, nav = 0;

function go(id) {
  const next = document.getElementById(id); if (!next) return;
  const my = ++nav; typeJob++; Finale.stop();
  if (current) current.classList.remove('active');
  const delay = current ? 450 : 0; current = next;
  setTimeout(() => {
    if (my !== nav) return;
    next.classList.add('active'); next.scrollTop = 0;
    if (hooks[id]) hooks[id]();
  }, delay);
}

document.addEventListener('click', e => {
  const b = e.target.closest('[data-go]');
  if (b) { Sound.tap(); go(b.dataset.go); }
});

/* ==========================================================
   SCENE: LOADER
   ========================================================== */
let loadJob = 0;
async function runLoader() {
  const job = ++loadJob;
  const text = $('#loadText'), fill_ = $('#barFill'), pct = $('#loadPct'), status = $('#loadStatus');
  text.textContent = ''; fill_.style.width = '0%'; pct.textContent = '0%';
  const statuses = ['Aligning the stars', 'Warming up the moon', 'Wrapping something up', 'Almost there'];
  (async () => {
    for (const c of 'Initializing something special...') {
      if (job !== loadJob) return; text.textContent += c; await sleep(46);
    }
  })();
  const dur = reduce ? 1200 : 4200, t0 = performance.now();
  const ease = p => p < .5 ? 4 * p * p * p : 1 - Math.pow(-2 * p + 2, 3) / 2;
  await new Promise(res => {
    (function step(now) {
      if (job !== loadJob) return res();
      const p = Math.min(1, (now - t0) / dur), v = Math.floor(ease(p) * 100);
      fill_.style.width = v + '%'; pct.textContent = v + '%';
      status.textContent = statuses[Math.min(3, Math.floor(v / 26))];
      p < 1 ? requestAnimationFrame(step) : res();
    })(t0);
  });
  if (job !== loadJob) return;
  await sleep(550);
  if (job === loadJob) go('welcome');
}

/* ==========================================================
   SCENE: HUB
   ========================================================== */
const surpriseCard = $('#surpriseCard');
function updateHub() {
  const n = REQUIRED.filter(s => visited.has(s)).length, unlocked = n === REQUIRED.length;
  $$('.card[data-sec]').forEach(c => {
    const s = c.dataset.sec, st = $('.st', c), done = visited.has(s);
    c.classList.toggle('done', done);
    if (s === 'surprise') {
      c.classList.toggle('locked', !unlocked);
      st.textContent = !unlocked ? 'Locked · open the others first' : done ? 'Opened ✓' : 'Ready for you';
    } else st.textContent = done ? 'Opened ✓' : 'Tap to open';
  });
  $$('.dots i').forEach((d, i) => d.classList.toggle('on', i < n + (visited.has('surprise') ? 1 : 0)));
  $('#hubSub').textContent = unlocked
    ? 'Everything is open. Go see what is waiting for you.'
    : `${n} of 3 opened. The last one is patient.`;
  if (unlocked && !unlockShown) {
    unlockShown = true;
    setTimeout(() => {
      surpriseCard.classList.add('unlock-pop'); Sound.note(7); Sound.note(9);
      toast('Something just unlocked ✦', 3200);
      const r = surpriseCard.getBoundingClientRect(); burst(r.left + r.width / 2, r.top + r.height / 2, { n: 30, speed: 4, life: 70 });
      setTimeout(() => surpriseCard.classList.remove('unlock-pop'), 1900);
    }, 1400);
  }
}

$$('.card[data-sec]').forEach(c => {
  c.addEventListener('pointermove', e => {
    const r = c.getBoundingClientRect(); c.style.setProperty('--mx', (e.clientX - r.left) + 'px'); c.style.setProperty('--my', (e.clientY - r.top) + 'px');
  });
  c.addEventListener('click', () => {
    if (c.classList.contains('locked')) {
      c.animate([{ transform: 'translateX(0)' }, { transform: 'translateX(-7px)' }, { transform: 'translateX(7px)' }, { transform: 'translateX(-4px)' }, { transform: 'translateX(0)' }], { duration: 420 });
      toast('Open the other three first. This one is patient.', 2600); return;
    }
    Sound.tap(); go(c.dataset.sec);
  });
});

/* ==========================================================
   SCENE: MESSAGE
   ========================================================== */
function enterMessage() {
  visited.add('message');
  const box = $('#msgBody'), done = $('#msgDone'); done.classList.remove('shown');
  const t = typewrite(box, CONFIG.message.map(fill), 24);
  box.onclick = () => t.skip();
  t.done.then(ok => { if (ok) done.classList.add('shown'); });
}

/* ==========================================================
   SCENE: FACTS (constellation)
   ========================================================== */
const STAR_POS = [[12, 70], [27, 30], [47, 55], [63, 18], [82, 38], [74, 80]];
function enterFacts() {
  visited.add('facts');
  const map = $('#skymap'), svg = $('#skyLines'), facts = CONFIG.facts.slice(0, STAR_POS.length), N = facts.length;
  const status = $('#factsStatus'), done = $('#factsDone'), box = $('#factBox');
  $$('.star', map).forEach(s => s.remove()); svg.innerHTML = ''; done.classList.remove('shown');
  status.classList.remove('complete'); status.textContent = `0 / ${N} stars found`;
  $('#factTitle').textContent = 'Tap a star'; $('#factText').textContent = 'Each one is something true about you.';
  const found = new Set(), lines = [];

  for (let i = 0; i < N - 1; i++) {
    const l = document.createElementNS('http://www.w3.org/2000/svg', 'line');
    l.setAttribute('x1', STAR_POS[i][0]); l.setAttribute('y1', STAR_POS[i][1]);
    l.setAttribute('x2', STAR_POS[i + 1][0]); l.setAttribute('y2', STAR_POS[i + 1][1]);
    svg.appendChild(l); lines.push(l);
  }

  const els = facts.map((f, i) => {
    const b = document.createElement('button'); b.className = 'star';
    b.style.left = STAR_POS[i][0] + '%'; b.style.top = STAR_POS[i][1] + '%';
    b.setAttribute('aria-label', `Star ${i + 1}`);
    b.addEventListener('click', () => {
      els.forEach(e => e.classList.remove('active')); b.classList.add('active', 'found'); found.add(i);
      $('#factTitle').textContent = fill(f.title); $('#factText').textContent = fill(f.text);
      box.classList.remove('swap'); void box.offsetWidth; box.classList.add('swap');
      lines.forEach((l, k) => l.classList.toggle('on', found.has(k) && found.has(k + 1)));
      status.textContent = `${found.size} / ${N} stars found`;
      const r = b.getBoundingClientRect(); burst(r.left + r.width / 2, r.top + r.height / 2, { n: 14, speed: 2.6 });
      Sound.note(i + 2);
      if (found.size === N) complete();
    });
    map.appendChild(b); return b;
  });

  function complete() {
    setTimeout(() => {
      status.textContent = '✦ ' + fill(CONFIG.constellationName) + ' ✦'; status.classList.add('complete');
      const r = map.getBoundingClientRect();
      for (let i = 0; i < 4; i++) setTimeout(() => burst(r.left + rand(.15, .85) * r.width, r.top + rand(.2, .8) * r.height, { n: 26, speed: 3.6, life: 70 }), i * 220);
      [4, 6, 8, 9].forEach((n, i) => setTimeout(() => Sound.note(n), i * 180));
      done.classList.add('shown');
    }, 700);
  }
}

/* ==========================================================
   SCENE: WISHES (candle)
   ========================================================== */
let blown = false;
function enterWishes() {
  visited.add('wishes'); blown = false;
  const candle = $('#candle'), list = $('#wishList'), done = $('#wishesDone');
  candle.classList.remove('out'); candle.style.display = 'block'; list.innerHTML = ''; done.classList.remove('shown');
  $('#wishPrompt').innerHTML = 'Make a wish.<br>Then tap the flame.';
  CONFIG.wishes.forEach((w, i) => {
    const li = document.createElement('li');
    li.innerHTML = `<b>${String(i + 1).padStart(2, '0')}</b><span></span>`; $('span', li).textContent = fill(w);
    li.addEventListener('click', e => { burst(e.clientX, e.clientY, { n: 16, speed: 3 }); Sound.note(i + 3); });
    list.appendChild(li);
  });
}
$('#candle').addEventListener('click', () => {
  if (blown) return; blown = true;
  const candle = $('#candle'), r = $('.flame', candle).getBoundingClientRect();
  candle.classList.add('out'); embers(r.left + r.width / 2, r.top + 10); Sound.note(2); Sound.note(5);
  $('#wishPrompt').style.opacity = 0;
  setTimeout(() => { $('#wishPrompt').innerHTML = 'Wish made.<br>Here is what I wish for you.'; $('#wishPrompt').style.opacity = 1; }, 600);
  const lis = $$('#wishList li');
  lis.forEach((li, i) => setTimeout(() => { li.classList.add('show'); Sound.note(i + 4); }, 1500 + i * 800));
  setTimeout(() => {
    $('#wishesDone').classList.add('shown');
    $('#candle').style.display = 'none';
  }, 1500 + lis.length * 800 + 400);
});

/* ==========================================================
   SCENE: SURPRISE (envelope → letter)
   ========================================================== */
let opened = false;
function enterSurprise() {
  opened = false;
  $('#envelope').classList.remove('open');
  $('#envStage').classList.remove('out'); $('#envStage').style.display = '';
  $('#letterStage').classList.remove('show'); $('#letterDone').classList.remove('shown');
  $('#envFor').textContent = 'For ' + CONFIG.name;
  $('#envHint').textContent = 'Tap the seal';
}
function openEnvelope() {
  if (opened) return; opened = true;
  const env = $('#envelope'), r = $('#seal').getBoundingClientRect();
  env.classList.add('open'); $('#envHint').textContent = '';
  burst(r.left + r.width / 2, r.top + r.height / 2, { n: 34, speed: 4.2, life: 70, colors: ['#d34a6b', '#e8cc93', '#fff3d0'] });
  [0, 4, 7].forEach((n, i) => setTimeout(() => Sound.note(n + 3), i * 160));
  setTimeout(readLetter, 3000);
}
function readLetter() {
  const stage = $('#envStage'), ls = $('#letterStage');
  stage.classList.add('out');
  setTimeout(() => {
    stage.style.display = 'none'; ls.classList.add('show'); $('#surprise').scrollTop = 0;
    const L = CONFIG.letter, box = $('#letterBody');
    const ar = L.rtl ? ' ar' : '';
    const items = [L.greeting, ...L.body].map(t => ({ text: fill(t), cls: ar.trim() }))
      .concat([{ text: fill(L.signoff), cls: ar.trim() }, { text: fill(L.signature), cls: 'sig' + ar }]);
    const t = typewrite(box, items, 21, 800);
    box.onclick = () => t.skip();
    t.done.then(ok => { if (ok) { visited.add('surprise'); $('#letterDone').classList.add('shown'); } });
  }, 800);
}
$('#envelope').addEventListener('click', openEnvelope);
$('#envelope').addEventListener('keydown', e => { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); openEnvelope(); } });
$('#toFinale').addEventListener('click', () => { visited.add('surprise'); Sound.tap(); go('finale'); });

/* ==========================================================
   SCENE: FINALE
   ========================================================== */
$('#finale').addEventListener('pointerdown', e => {
  if (e.target.closest('button')) return;
  launchRocket(e.clientX, e.clientY);
});
$('#replay').addEventListener('click', () => {
  visited.clear(); unlockShown = false; Sound.tap(); go('loader');
});

/* ==========================================================
   EASTER EGG: tap the moon 5 times
   ========================================================== */
let moonTaps = 0, moonTimer;
$('#moon').addEventListener('click', e => {
  const m = e.currentTarget; m.classList.remove('pulse'); void m.offsetWidth; m.classList.add('pulse');
  Sound.note(moonTaps + 4);
  moonTaps++; clearTimeout(moonTimer); moonTimer = setTimeout(() => moonTaps = 0, 3200);
  if (moonTaps >= 5) {
    moonTaps = 0;
    const r = m.getBoundingClientRect();
    burst(r.left + r.width / 2, r.top + r.height / 2, { n: 60, speed: 5, life: 90, colors: ['#fff', '#e8cc93', '#b79cff'] });
    toast(fill(CONFIG.secret), 6000);
  }
});

/* ==========================================================
   START
   ========================================================== */
const hooks = { loader: runLoader, hub: updateHub, message: enterMessage, facts: enterFacts, wishes: enterWishes, surprise: enterSurprise, finale: () => Finale.start() };

$('#startBtn').addEventListener('click', () => { Sound.start(); setTimeout(() => Sound.note(5), 120); go('intro'); });

/* fill in personal text */
document.title = fill(CONFIG.name) + ' — a little secret';
$('#introName').textContent = fill(CONFIG.name);
$('#introEyebrow').textContent = CONFIG.introEyebrow;
$('#introText').textContent = fill(CONFIG.introText);
$('#finaleFrom').textContent = '— ' + fill(CONFIG.from);
$$('[data-split]').forEach(el => split(el, el.dataset.split));

go('loader');
})();
</script>
</body>
</html>
