

Wortfunke · HTML
<!DOCTYPE html>
<!-- © 2026 Prakash. All rights reserved. Wortfunke Star is the original work of Prakash. Copying, republishing or selling it without written permission is not allowed. -->
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Wortfunke Star – Learn German A1</title>
<style>
:root{--bg:#fbf7ef;--card:#fff;--ink:#1d1b18;--mute:#6d675d;--acc:#e8590c;--ok:#2b8a3e;--bad:#c92a2a;--line:#e6dfd0;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#17150f;--card:#221f17;--ink:#f3eee2;--mute:#a69f8f;--acc:#ff922b;--ok:#69db7c;--bad:#ff8787;--line:#373227}}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Segoe UI",sans-serif;line-height:1.5}
.wrap{max-width:640px;margin:0 auto;padding:16px}
.top{display:flex;justify-content:space-between;align-items:center;gap:8px}
h1{font-size:1.7rem;margin:0}h1 span{color:var(--acc)}
select{padding:8px;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--ink);font-size:.95rem}
nav{display:flex;gap:6px;margin:14px 0;overflow-x:auto}
nav button,.chips button{padding:9px 14px;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:999px;cursor:pointer;white-space:nowrap;font-size:.95rem}
nav button.on,.chips button.on{background:var(--acc);color:#fff;border-color:var(--acc)}
.chips{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:12px}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:18px;margin-bottom:14px}
.card h3{margin:0 0 6px}
table{width:100%;border-collapse:collapse}td{padding:8px 4px;border-bottom:1px solid var(--line);vertical-align:middle}td:first-child{font-weight:600}
.sp{background:none;border:none;font-size:1.1rem;cursor:pointer}
.flash{min-height:170px;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;cursor:pointer;user-select:none}
.de{font-size:2rem;font-weight:700}.tr{font-size:1.5rem;color:var(--ok);font-weight:600}.hint{color:var(--mute);font-size:.85rem}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px}
.btn{padding:10px 18px;border-radius:12px;border:none;background:var(--acc);color:#fff;font-size:1rem;cursor:pointer}.btn.alt{background:var(--card);color:var(--ink);border:1px solid var(--line)}
.opt{display:block;width:100%;text-align:start;margin:8px 0;padding:12px 14px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--ink);font-size:1.05rem;cursor:pointer}
.opt.right{border-color:var(--ok);background:rgba(43,138,62,.15)}.opt.wrong{border-color:var(--bad);background:rgba(201,42,42,.15)}
footer{text-align:center;color:var(--mute);font-size:.8rem;padding:14px}
:root{--glass:rgba(255,255,255,.3)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--glass:rgba(255,255,255,.09)}body{background:linear-gradient(135deg,#1a1033,#2b1055,#0f2a4a,#3a0f4a,#0b3d3a)}}
@keyframes bg{0%{background-position:0 50%}50%{background-position:100% 50%}100%{background-position:0 50%}}
@keyframes fl{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(40px,-60px) scale(1.25)}}
@keyframes up{from{opacity:0;transform:translateY(14px) scale(.98)}to{opacity:1;transform:none}}
@keyframes pop{from{transform:scale(.85);opacity:0}to{transform:none;opacity:1}}
body{background:linear-gradient(135deg,#ff9a9e,#fad0c4,#fbc2eb,#a6c1ee,#84fab0,#8fd3f4);background-size:400% 400%;animation:bg 16s ease infinite;min-height:100vh;overflow-x:hidden}
body::before,body::after{content:"";position:fixed;width:300px;height:300px;border-radius:50%;filter:blur(50px);z-index:-1;animation:fl 12s ease-in-out infinite}
body::before{background:#ff6b9d99;top:10%;left:-60px}body::after{background:#6c5ce799;bottom:5%;right:-60px;animation-delay:-6s}
.card,nav button,.chips button,.opt,select,.btn.alt{background:var(--glass);-webkit-backdrop-filter:blur(20px) saturate(180%);backdrop-filter:blur(20px) saturate(180%);border:1px solid rgba(255,255,255,.55);box-shadow:inset 0 1.5px 0 rgba(255,255,255,.8),inset 0 -8px 16px rgba(255,255,255,.12),0 10px 30px rgba(80,60,160,.2)}
.card{border-radius:28px}.fx .card{animation:up .5s cubic-bezier(.34,1.56,.64,1) both}.fx tr{animation:up .4s both;animation-delay:calc(var(--i,0)*35ms)}
nav button,.chips button,.opt,.btn{transition:transform .2s,box-shadow .2s}
nav button:active,.chips button:active,.opt:active,.btn:active{transform:scale(.95)}
nav button.on,.chips button.on,.btn{background:linear-gradient(135deg,#ff6b6b,#f06595,#845ef7);color:#fff;border-color:rgba(255,255,255,.6)}
.btn.alt{color:var(--ink)}
h1 span{background:linear-gradient(90deg,#ff6b6b,#845ef7,#22b8cf,#ff6b6b);background-size:200% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:bg 5s linear infinite}
.flash>*{animation:pop .35s both}
.card,.opt,nav button,.chips button,.btn,select{position:relative;overflow:hidden;isolation:isolate;-webkit-backdrop-filter:blur(28px) saturate(220%) brightness(1.08);backdrop-filter:blur(28px) saturate(220%) brightness(1.08);box-shadow:inset 0 1px 1px rgba(255,255,255,.9),inset 0 -2px 8px rgba(255,255,255,.25),inset 1px 0 0 rgba(255,255,255,.4),0 14px 40px rgba(60,40,140,.28),0 2px 6px rgba(0,0,0,.08)}
.card::before,.opt::before,nav button::before,.chips button::before,.btn::before{content:"";position:absolute;inset:0;z-index:-1;border-radius:inherit;pointer-events:none;background:radial-gradient(circle at var(--x,25%) var(--y,0%),rgba(255,255,255,.5),transparent 55%),linear-gradient(135deg,rgba(255,255,255,.3),transparent 40%)}
nav button,.chips button,.opt,.btn{transition:transform .35s cubic-bezier(.34,1.56,.64,1)}
nav button:hover,.chips button:hover,.opt:hover,.btn:hover{transform:translateY(-2px) scale(1.03)}
.orbs i{position:fixed;border-radius:50%;filter:blur(45px);z-index:-1;animation:fl 14s ease-in-out infinite}
.orbs i:nth-child(1){width:260px;height:260px;background:#ffd16699;top:55%;left:15%}.orbs i:nth-child(2){width:220px;height:220px;background:#4dabf799;top:5%;right:10%;animation-delay:-4s}.orbs i:nth-child(3){width:200px;height:200px;background:#69db7c99;bottom:-40px;left:50%;animation-delay:-8s}
.chips{flex-wrap:nowrap;overflow-x:auto;scroll-snap-type:x proximity;padding:6px 2px 12px;scrollbar-width:none}.chips::-webkit-scrollbar{display:none}.chips button{flex:none;scroll-snap-align:start}
.tip{font-size:.95rem;border-left:4px solid #845ef7}.wrap{padding-bottom:110px}
.card{border-radius:30px;border:1px solid rgba(255,255,255,.7);-webkit-backdrop-filter:blur(32px) saturate(240%) contrast(1.05);backdrop-filter:blur(32px) saturate(240%) contrast(1.05)}
.wv{position:fixed;left:0;bottom:0;width:200%;height:90px;z-index:-1;pointer-events:none;fill:rgba(255,255,255,.3);animation:wave 9s linear infinite}.wv+.wv{fill:rgba(110,170,255,.28);bottom:-12px;animation-duration:14s;animation-direction:reverse}@keyframes wave{to{transform:translateX(-50%)}}
.rip{position:fixed;width:20px;height:20px;margin:-10px;border-radius:50%;border:2px solid rgba(255,255,255,.9);box-shadow:0 0 20px rgba(255,255,255,.6);pointer-events:none;z-index:9;animation:rip .8s ease-out forwards}@keyframes rip{to{transform:scale(8);opacity:0}}
.orbs::after{content:"";position:fixed;inset:0;z-index:-1;pointer-events:none;background:radial-gradient(circle at 20% 30%,rgba(255,255,255,.28),transparent 25%),radial-gradient(circle at 80% 70%,rgba(255,255,255,.22),transparent 30%);background-size:200% 200%;animation:bg 10s ease infinite}
body{background:#7aa7ff!important;animation:none!important}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) body{background:#18224a!important}}
.orbs i:nth-child(n){background:rgba(255,255,255,.3);animation:none}.orbs::after{animation:none}
h1 span{background:none;-webkit-text-fill-color:#3b5bdb;color:#3b5bdb;animation:none}
.by{font-size:.7rem;font-weight:500;color:var(--mute);letter-spacing:.3px}
nav button.on,.chips button.on,.btn{background:#3b5bdb}
.fx .card{animation:up .5s cubic-bezier(.22,1,.36,1) both}
nav button,.chips button,.opt,.btn{transition:transform .3s cubic-bezier(.22,1,.36,1),background-color .3s ease}
nav button:hover,.chips button:hover,.opt:hover,.btn:hover{transform:translateY(-1px)}
.wv{animation-duration:22s}.wv+.wv{animation-duration:34s}
:root{--glass:rgba(255,255,255,.1)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--glass:rgba(255,255,255,.04)}}
.card,.opt,nav button,.chips button,.btn.alt,select{border:1px solid rgba(255,255,255,.4);-webkit-backdrop-filter:blur(22px) saturate(200%);backdrop-filter:blur(22px) saturate(200%)}
table{font-size:.93rem}td{word-break:break-word}
nav{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(env(safe-area-inset-bottom,0px) + 10px);width:min(94%,520px);z-index:50;margin:0;padding:6px;gap:4px;overflow:hidden;border-radius:30px;background:var(--glass);border:1px solid rgba(255,255,255,.5);-webkit-backdrop-filter:blur(26px) saturate(220%);backdrop-filter:blur(26px) saturate(220%);box-shadow:inset 0 1px 1px rgba(255,255,255,.9),0 12px 36px rgba(30,40,120,.35)}
nav button{flex:1;display:flex;flex-direction:column;align-items:center;gap:2px;padding:8px 2px;border:none;border-radius:24px;background:transparent;box-shadow:none;-webkit-backdrop-filter:none;backdrop-filter:none;font-size:.72rem;transition:background-color .3s ease,color .3s ease}
nav button b{font-size:1.35rem;line-height:1;font-weight:400}
nav button::before{display:none}nav button:hover{transform:none}
.wrap{padding-bottom:130px}
.chat{max-height:48vh;overflow-y:auto;display:flex;flex-direction:column;gap:8px;margin:10px 0;min-height:120px}
.bub{padding:10px 14px;border-radius:18px;max-width:88%;line-height:1.45;word-break:break-word}.bub.u{align-self:flex-end;background:#3b5bdb;color:#fff}.bub.a{align-self:flex-start;background:var(--glass);border:1px solid rgba(255,255,255,.4)}
#q{flex:1;min-width:0;padding:12px 14px;border-radius:16px;border:1px solid rgba(255,255,255,.5);background:var(--glass);color:var(--ink);font-size:1rem;outline:none}
:root:root:root{--ink:#ffffff;--mute:#b9c3dd;--acc:#ffc933;--ok:#ffd75e;--bad:#ff8787;--line:rgba(255,255,255,.2);--glass:rgba(255,255,255,.08);color-scheme:dark}
:root:root:root body{background:#0a1530!important}
nav button.on,.chips button.on,.btn{background:#ffc933;color:#0a1530;border-color:rgba(255,230,150,.7)}
.btn.alt{color:#fff}
h1 span{-webkit-text-fill-color:#ffc933;color:#ffc933}
.bub.u{background:#ffc933;color:#0a1530}.tip{border-left-color:#ffc933}
.orbs i:nth-child(1){background:rgba(255,201,51,.22)}.orbs i:nth-child(2){background:rgba(255,255,255,.12)}.orbs i:nth-child(3){background:rgba(255,201,51,.16)}
.wv{fill:rgba(255,201,51,.25)}.wv+.wv{fill:rgba(255,255,255,.12)}
.rip{border-color:rgba(255,201,51,.9);box-shadow:0 0 20px rgba(255,201,51,.5)}
select option{color:#0a1530;background:#fff}
:root:root:root{--ink:#0a1530;--mute:#4a4f6a;--acc:#0a1530;--ok:#1b2f6b;--bad:#b02a2a;--line:rgba(10,21,48,.2);--glass:rgba(255,255,255,.35);color-scheme:light}
:root:root:root body{background:var(--bgc,#ffc933)!important}
nav button.on,.chips button.on,.btn{background:#0a1530;color:#ffc933;border-color:rgba(255,255,255,.4)}
.btn.alt{color:#0a1530}
h1 span{-webkit-text-fill-color:#fff;color:#fff;text-shadow:0 1px 8px rgba(10,21,48,.45)}
.bub.u{background:#0a1530;color:#ffc933}.tip{border-left-color:#0a1530}
.orbs i:nth-child(n){background:rgba(255,255,255,.35)}
.wv{fill:rgba(255,255,255,.4)}.wv+.wv{fill:rgba(10,21,48,.14)}
.rip{border-color:rgba(255,255,255,.95);box-shadow:0 0 20px rgba(255,255,255,.7)}
body::before{content:"";position:fixed;inset:0;width:100%;height:100%;top:0;left:0;border-radius:0;filter:none;animation:none;z-index:-1;pointer-events:none;background:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='140' height='140'><polygon points='20,4 24,16 36,20 24,24 20,36 16,24 4,20 16,16' fill='white' fill-opacity='.6'/><polygon transform='translate(90 70) scale(.6)' points='20,4 24,16 36,20 24,24 20,36 16,24 4,20 16,16' fill='white' fill-opacity='.5'/></svg>")}
body::after{display:none}
.card h3::before{content:"⭐ "}
footer::before{content:"⭐ "}
body::before{background:repeating-radial-gradient(circle at 0 0,transparent 0 34px,rgba(255,255,255,.28) 34px 36px),repeating-radial-gradient(circle at 100% 100%,transparent 0 34px,rgba(10,21,48,.12) 34px 36px),linear-gradient(135deg,rgba(255,255,255,.4),transparent 45%,rgba(176,112,0,.28))}
.card h3::before,footer::before{content:none}
.st{font-style:normal;font-size:.5em;font-weight:700;letter-spacing:1px;padding:3px 10px;border-radius:999px;background:#0a1530;color:#ffc933;vertical-align:middle;margin-left:4px}
body::before{background:var(--pat)}
nav button.on,.chips button.on,.btn{background:var(--btn,#0a1530);color:var(--btnt,#ffc933)}
.btn.alt{background:var(--glass);color:var(--ink)}
.bub.u{background:var(--btn,#0a1530);color:var(--btnt,#ffc933)}.tip{border-left-color:var(--btn,#0a1530)}.st{background:var(--btn,#0a1530);color:var(--btnt,#ffc933)}
.rt{display:flex;gap:6px;align-items:center}
.pf{width:40px;height:40px;border-radius:50%;border:1px solid rgba(255,255,255,.55);background:var(--glass);font-size:1.3rem;cursor:pointer;padding:0;line-height:1}
.fld{width:100%;padding:12px 14px;border-radius:16px;border:1px solid rgba(255,255,255,.5);background:var(--glass);color:var(--ink);font-size:1rem;margin:10px 0;outline:none}
.bar{height:10px;border-radius:99px;background:rgba(255,255,255,.35);overflow:hidden}.bar i{display:block;height:100%;background:var(--btn);border-radius:99px;transition:width .4s ease}
.sw{width:38px;height:38px;padding:0!important;border-radius:50%!important;border:2px solid rgba(255,255,255,.8)!important}.sw.on{outline:3px solid var(--btn)}
input[type=range]{width:100%;accent-color:var(--btn);margin:6px 0 12px}
.calm *,.calm *::before,.calm *::after{animation:none!important}.calm .wv,.calm .orbs,.calm .rip{display:none}
.pf{position:relative;width:46px;height:46px;border:2px solid transparent;background:linear-gradient(var(--bgc,#ffc933),var(--bgc,#ffc933)) padding-box,conic-gradient(#fff,var(--btn),#fff,var(--btn),#fff) border-box;box-shadow:0 4px 14px rgba(0,0,0,.22),0 0 0 3px rgba(255,255,255,.25);font-size:1.5rem;transition:transform .3s cubic-bezier(.22,1,.36,1)}
.pf:hover{transform:scale(1.08)}.pf:active{transform:scale(.95)}
.pf::after{content:"";position:absolute;right:0;bottom:0;width:11px;height:11px;border-radius:50%;background:#2fb344;border:2px solid #fff}
.hero{display:flex;align-items:center;gap:16px}
.avb{flex:none;width:78px;height:78px;border-radius:50%;display:grid;place-items:center;font-size:2.6rem;border:3px solid transparent;background:linear-gradient(var(--bgc,#ffc933),var(--bgc,#ffc933)) padding-box,conic-gradient(#fff,var(--btn),#fff,var(--btn),#fff) border-box;box-shadow:0 8px 24px rgba(0,0,0,.25)}
.hn{font-size:1.4rem;font-weight:700}
select{max-width:150px}
.ov{position:fixed;inset:0;z-index:100;display:flex;align-items:flex-end;justify-content:center;background:rgba(0,0,0,0);transition:background .28s ease,backdrop-filter .28s ease}
.ov.in{background:rgba(0,0,0,.38);-webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px)}
.sheet{width:min(100%,560px);max-height:78vh;display:flex;flex-direction:column;padding:10px 16px calc(16px + env(safe-area-inset-bottom,0px));border-radius:28px 28px 0 0;background:linear-gradient(var(--glass),var(--glass)),var(--bgc,#ffc933);color:var(--ink);border:1px solid rgba(255,255,255,.55);box-shadow:inset 0 1.5px 0 rgba(255,255,255,.8),0 -12px 40px rgba(0,0,0,.28);transform:translateY(100%);transition:transform .32s cubic-bezier(.22,1,.36,1)}
.ov.in .sheet{transform:none}
.grab{width:42px;height:5px;border-radius:9px;background:rgba(127,127,127,.5);margin:2px auto 8px}
.lgrid{overflow-y:auto;display:grid;grid-template-columns:repeat(2,1fr);gap:8px;padding-bottom:6px}
.li{position:relative;display:flex;flex-direction:column;gap:2px;text-align:start;padding:12px 14px;border-radius:16px;border:1px solid rgba(255,255,255,.45);background:var(--glass);color:var(--ink);cursor:pointer;font-size:1rem;transition:transform .25s cubic-bezier(.22,1,.36,1)}
.li:active{transform:scale(.96)}.li small{color:var(--mute);font-size:.75rem}.li.on{background:var(--btn);color:var(--btnt)}.li.on small{color:var(--btnt);opacity:.8}.li i{position:absolute;top:10px;inset-inline-end:12px;font-style:normal}
.lgb{padding:9px 14px;border-radius:999px;border:1px solid rgba(255,255,255,.55);background:var(--glass);color:var(--ink);font-size:.95rem;cursor:pointer;white-space:nowrap;max-width:170px;overflow:hidden;text-overflow:ellipsis;-webkit-backdrop-filter:blur(20px);backdrop-filter:blur(20px)}
.bub .sp{display:inline;margin-inline-start:6px;vertical-align:middle;padding:0 4px}
.ug .card,.ug .sheet,.ug nav{background:linear-gradient(145deg,rgba(255,255,255,.17),rgba(255,255,255,.05) 45%,rgba(255,255,255,.09));-webkit-backdrop-filter:blur(34px) saturate(190%) brightness(1.06);backdrop-filter:blur(34px) saturate(190%) brightness(1.06);border:1px solid rgba(255,255,255,.1);box-shadow:inset 0 1px 0 rgba(255,255,255,.3),inset 0 -14px 28px rgba(255,255,255,.035),0 22px 50px rgba(0,0,0,.5)}
.ug .sheet{position:relative;background:linear-gradient(145deg,rgba(255,255,255,.17),rgba(255,255,255,.06)),#1d1418}
.ug .card{border-radius:32px}.ug nav{border-radius:36px}
.ug .card::after,.ug nav::after,.ug .sheet::after{content:"";position:absolute;inset:0;border-radius:inherit;padding:1px;pointer-events:none;background:linear-gradient(135deg,rgba(255,255,255,.75),rgba(255,255,255,.04) 28%,rgba(255,255,255,.04) 68%,rgba(255,255,255,.45));-webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);-webkit-mask-composite:xor;mask-composite:exclude}
.ug .card::before{background:radial-gradient(circle at var(--x,25%) var(--y,0%),rgba(255,255,255,.2),transparent 55%),linear-gradient(160deg,rgba(255,255,255,.14),transparent 35%)}
.ug .opt,.ug .chips button,.ug .li,.ug .lgb,.ug .fld,.ug .btn.alt,.ug .bub.a{background:linear-gradient(160deg,rgba(255,255,255,.18),rgba(255,255,255,.05));border:1px solid rgba(255,255,255,.16);box-shadow:inset 0 1px 0 rgba(255,255,255,.3),0 8px 20px rgba(0,0,0,.35)}
.ug nav button{background:transparent;box-shadow:none;border:none;color:#fff}
.ug nav button.on,.ug .chips button.on,.ug .li.on,.ug .btn:not(.alt){background:linear-gradient(180deg,#5b9bff,#2f6df0);color:#fff;border-color:rgba(255,255,255,.45);box-shadow:0 8px 22px rgba(47,109,240,.55),inset 0 1px 0 rgba(255,255,255,.55)}
.ug nav button.on{border:none}.ug .li.on small{color:#fff}
.ug .st,.ug .bub.u{background:linear-gradient(180deg,#5b9bff,#2f6df0);color:#fff}
.ug .wv{fill:rgba(255,255,255,.06)}.ug .wv+.wv{fill:rgba(90,150,255,.14)}
.ug .orbs i:nth-child(n){background:rgba(255,255,255,.08)}
.ug .tip{border-left-color:#5b9bff}.ug .bar{background:rgba(255,255,255,.15)}
.ug .rip{border-color:rgba(255,255,255,.7);box-shadow:0 0 22px rgba(120,170,255,.6)}
.ug ::placeholder{color:rgba(255,255,255,.5)}.ug select option{color:#000}
.toc{display:grid;gap:8px;margin-top:10px}.toc .li{flex-direction:row;align-items:center}
.md h4{margin:16px 0 6px;font-size:1.05rem}.md p{margin:8px 0}.md ul{padding-inline-start:20px;margin:6px 0}.md li{margin:4px 0}.md table{margin:10px 0}.md th{text-align:start;padding:6px 4px;border-bottom:2px solid var(--line)}
.btn[disabled]{opacity:.4;pointer-events:none}
.opt.sel{outline:2px solid var(--btn);outline-offset:-2px;font-weight:700}
.gd{font-size:4.5rem;font-weight:800;line-height:1.1;color:var(--btn)}
.exs{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px}
@media (prefers-reduced-motion:reduce){*,*::before{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="orbs"><i></i><i></i><i></i></div>
<svg class="wv" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M0 60Q150 20 300 60T600 60T900 60T1200 60V120H0Z"/></svg><svg class="wv" viewBox="0 0 1200 120" preserveAspectRatio="none"><path d="M0 60Q150 20 300 60T600 60T900 60T1200 60V120H0Z"/></svg>
<div class="wrap">
<div class="top"><h1>Wort<span>funke</span> <em class="st">STAR</em> <small class="by">by Prakash</small></h1><div class="rt"><button class="pf" id="pf" onclick="tab=5;Q=null;render()"></button><button class="lgb" id="lg" onclick="openLg()"></button></div></div>
<div class="hint" id="stat" style="text-align:center"></div><nav id="nav"></nav><main id="app"></main>
<footer>Wortfunke Star · German A1 · Viel Erfolg!<br>© 2026 Prakash. All rights reserved.</footer>
</div>
<script>
const LG=["en","bn","hi","es","fr","ar","tr","ur","id","zh"],NM=["English","বাংলা","हिन्दी","Español","Français","العربية","Türkçe","اردو","Bahasa Indonesia","中文"];
const UI={
tabs:{en:["📚 Lessons","📖 Grammar","🃏 Cards","🎯 Quiz"],bn:["📚 পাঠ","📖 ব্যাকরণ","🃏 কার্ড","🎯 কুইজ"],hi:["📚 पाठ","📖 व्याकरण","🃏 कार्ड","🎯 क्विज़"],es:["📚 Lecciones","📖 Gramática","🃏 Tarjetas","🎯 Quiz"],fr:["📚 Leçons","📖 Grammaire","🃏 Cartes","🎯 Quiz"],ar:["📚 دروس","📖 قواعد","🃏 بطاقات","🎯 اختبار"]},
tap:{en:"Tap to flip",bn:"উল্টাতে ট্যাপ করো",hi:"पलटने के लिए टैप करें",es:"Toca para voltear",fr:"Touchez pour retourner",ar:"اضغط للقلب"},
start:{en:"Start",bn:"শুরু করো",hi:"शुरू करें",es:"Empezar",fr:"Commencer",ar:"ابدأ"},
next:{en:"Next →",bn:"পরে →",hi:"आगे →",es:"Siguiente →",fr:"Suivant →",ar:"التالي →"},
prev:{en:"← Back",bn:"← আগে",hi:"← पीछे",es:"← Atrás",fr:"← Retour",ar:"← السابق"},
again:{en:"Play again",bn:"আবার খেলো",hi:"फिर खेलें",es:"Jugar otra vez",fr:"Rejouer",ar:"العب مجددا"},
quizIntro:{en:"10 questions: pick the right meaning.",bn:"১০টি প্রশ্ন: সঠিক অর্থ বেছে নাও।",hi:"10 प्रश्न: सही अर्थ चुनें।",es:"10 preguntas: elige el significado correcto.",fr:"10 questions : choisissez le bon sens.",ar:"10 أسئلة: اختر المعنى الصحيح."}};
const X={tr:{tabs:["📚 Dersler","📖 Dilbilgisi","🃏 Kartlar","🎯 Test"],tap:"Çevirmek için dokun",start:"Başla",next:"İleri →",prev:"← Geri",again:"Tekrar oyna",quizIntro:"10 soru: doğru anlamı seç."},ur:{tabs:["📚 اسباق","📖 گرامر","🃏 کارڈز","🎯 کوئز"],tap:"پلٹنے کے لیے ٹیپ کریں",start:"شروع کریں",next:"← اگلا",prev:"پچھلا →",again:"دوبارہ کھیلیں",quizIntro:"10 سوالات: صحیح مطلب چنیں۔"},id:{tabs:["📚 Pelajaran","📖 Tata bahasa","🃏 Kartu","🎯 Kuis"],tap:"Ketuk untuk membalik",start:"Mulai",next:"Lanjut →",prev:"← Kembali",again:"Main lagi",quizIntro:"10 soal: pilih arti yang benar."},zh:{tabs:["📚 课程","📖 语法","🃏 卡片","🎯 测验"],tap:"点击翻转",start:"开始",next:"下一个 →",prev:"← 上一个",again:"再玩一次",quizIntro:"10道题：选择正确的意思。"}};
for(const l in X)for(const k in X[l])UI[k][l]=X[l][k];
const EX={"Hallo":["merhaba","ہیلو","halo","你好"],"Guten Morgen":["günaydın","صبح بخیر","selamat pagi","早上好"],"Tschüss":["hoşça kal","خدا حافظ","dadah","再见"],"Danke":["teşekkürler","شکریہ","terima kasih","谢谢"],"Bitte":["lütfen","براہ کرم","silakan","请"],"Entschuldigung":["affedersiniz","معاف کیجیے","permisi","打扰一下"],"die Mutter":["anne","ماں","ibu","妈妈"],"der Vater":["baba","باپ","ayah","爸爸"],"der Bruder":["erkek kardeş","بھائی","kakak/adik laki-laki","兄弟"],"die Schwester":["kız kardeş","بہن","kakak/adik perempuan","姐妹"],"das Kind":["çocuk","بچہ","anak","孩子"],"das Wasser":["su","پانی","air","水"],"das Brot":["ekmek","روٹی","roti","面包"],"der Apfel":["elma","سیب","apel","苹果"],"der Kaffee":["kahve","کافی","kopi","咖啡"],"die Milch":["süt","دودھ","susu","牛奶"],"der Reis":["pirinç","چاول","nasi","米饭"],"gehen":["gitmek","جانا","pergi","去"],"essen":["yemek","کھانا","makan","吃"],"trinken":["içmek","پینا","minum","喝"],"lernen":["öğrenmek","سیکھنا","belajar","学习"],"sprechen":["konuşmak","بولنا","berbicara","说"],"wohnen":["yaşamak","رہنا","tinggal","住"],"rot":["kırmızı","سرخ","merah","红色"],"blau":["mavi","نیلا","biru","蓝色"],"grün":["yeşil","سبز","hijau","绿色"],"schwarz":["siyah","کالا","hitam","黑色"]};
const EW="Apfel Brot Café Dank Essen Fisch Gans Haus Igel Jacke Kaffee Lampe Mutter Nase Ofen Papa Quark Reis Sonne Tisch Uhr Vater Wasser Xylofon Yoga Zug".split(" "),EN="ah beh tseh deh eh eff geh hah ee yot kah ell emm enn oh peh koo err ess teh oo fow veh iks üpsilon tset".split(" ");
const AZ=[..."ABCDEFGHIJKLMNOPQRSTUVWXYZ"].map((c,i)=>[c+" "+c.toLowerCase(),EN[i]+" · "+EW[i]]).concat([["Ä ä","eh · Äpfel"],["Ö ö","öh (round lips) · Öl"],["Ü ü","üh (round lips) · Übung"],["ß","ess-tset · Straße"]]);
const M={
"A–Z":AZ,
"Hallo!":[["Hallo","hello","হ্যালো","नमस्ते","hola","salut","مرحبا"],["Guten Morgen","good morning","শুভ সকাল","सुप्रभात","buenos días","bonjour","صباح الخير"],["Tschüss","bye","বিদায়","अलविदा","adiós","au revoir","وداعا"],["Danke","thank you","ধন্যবাদ","धन्यवाद","gracias","merci","شكرا"],["Bitte","please / you’re welcome","অনুগ্রহ করে","कृपया","por favor","s’il vous plaît","من فضلك"],["Entschuldigung","excuse me","মাফ করবেন","माफ़ कीजिए","perdón","pardon","المعذرة"]],
"1–10":["eins","zwei","drei","vier","fünf","sechs","sieben","acht","neun","zehn"].map((d,i)=>[d,String(i+1)]),
"Familie":[["die Mutter","mother","মা","माँ","madre","mère","أم"],["der Vater","father","বাবা","पिता","padre","père","أب"],["der Bruder","brother","ভাই","भाई","hermano","frère","أخ"],["die Schwester","sister","বোন","बहन","hermana","sœur","أخت"],["das Kind","child","শিশু","बच्चा","niño","enfant","طفل"]],
"Essen":[["das Wasser","water","পানি","पानी","agua","eau","ماء"],["das Brot","bread","রুটি","रोटी","pan","pain","خبز"],["der Apfel","apple","আপেল","सेब","manzana","pomme","تفاح"],["der Kaffee","coffee","কফি","कॉफ़ी","café","café","قهوة"],["die Milch","milk","দুধ","दूध","leche","lait","حليب"],["der Reis","rice","ভাত","चावल","arroz","riz","أرز"]],
"Verben":[["gehen","to go","যাওয়া","जाना","ir","aller","يذهب"],["essen","to eat","খাওয়া","खाना","comer","manger","يأكل"],["trinken","to drink","পান করা","पीना","beber","boire","يشرب"],["lernen","to learn","শেখা","सीखना","aprender","apprendre","يتعلم"],["sprechen","to speak","বলা","बोलना","hablar","parler","يتكلم"],["wohnen","to live (reside)","থাকা","रहना","vivir","habiter","يسكن"]],
"Farben":[["rot","red","লাল","लाल","rojo","rouge","أحمر"],["blau","blue","নীল","नीला","azul","bleu","أزرق"],["grün","green","সবুজ","हरा","verde","vert","أخضر"],["schwarz","black","কালো","काला","negro","noir","أسود"]]};
const G=[
["Articles: der / die / das","আর্টিকেল: der / die / das","Every noun has a gender: der (m), die (f), das (n). Learn the article with the word. Plural is always die.","প্রতিটি noun-এর লিঙ্গ আছে। শব্দের সাথে article মুখস্থ করো। বহুবচনে সবসময় die।",[["","m","f","n"],["the","der","die","das"],["a","ein","eine","ein"]]],
["sein (to be)","sein (হওয়া)","The most important verb. Irregular.","সবচেয়ে গুরুত্বপূর্ণ verb। নিয়মবহির্ভূত।",[["ich","bin"],["du","bist"],["er/sie/es","ist"],["wir","sind"],["ihr","seid"],["sie/Sie","sind"]]],
["haben (to have)","haben (থাকা/আছে)","Irregular in du and er/sie/es.","du ও er/sie/es-এ নিয়মবহির্ভূত।",[["ich","habe"],["du","hast"],["er/sie/es","hat"],["wir","haben"],["ihr","habt"],["sie/Sie","haben"]]],
["Regular verbs: machen","নিয়মিত verb: machen","Remove -en, add endings: -e, -st, -t, -en, -t, -en.","-en বাদ দিয়ে শেষে যোগ করো: -e, -st, -t, -en, -t, -en।",[["ich","mache"],["du","machst"],["er/sie/es","macht"],["wir","machen"],["ihr","macht"],["sie/Sie","machen"]]],
["Word order","বাক্যের গঠন","The verb is always in position 2. In yes/no questions it comes first.","Verb সবসময় ২য় স্থানে। হ্যাঁ/না প্রশ্নে verb প্রথমে।",[["Ich lerne heute Deutsch."],["Heute lerne ich Deutsch."],["Lernst du Deutsch?"]]],
["Negation","নেতিবাচক","nicht negates verbs/adjectives; kein negates nouns with ein/no article.","nicht verb/adjective-কে, kein noun-কে নেতিবাচক করে।",[["Ich lerne nicht."],["Ich habe kein Auto."]]]];
const P=s=>s.split(";").map(x=>x.split("|"));let lastK;
Object.assign(M,{
"Tage":P("Montag|Monday|সোমবার;Dienstag|Tuesday|মঙ্গলবার;Mittwoch|Wednesday|বুধবার;Donnerstag|Thursday|বৃহস্পতিবার;Freitag|Friday|শুক্রবার;Samstag|Saturday|শনিবার;Sonntag|Sunday|রবিবার;heute|today|আজ;morgen|tomorrow|আগামীকাল"),
"Zeit":P("die Uhr|clock|ঘড়ি;die Stunde|hour|ঘণ্টা;die Minute|minute|মিনিট;jetzt|now|এখন;früh|early|সকাল সকাল;spät|late|দেরি;die Woche|week|সপ্তাহ;das Jahr|year|বছর"),
"Pronomen":P("ich|I|আমি;du|you (informal)|তুমি;er|he|সে (পুরুষ);sie|she|সে (নারী);es|it|এটা;wir|we|আমরা;ihr|you all|তোমরা;Sie|you (formal)|আপনি"),
"Fragen":P("Wer?|Who?|কে?;Was?|What?|কী?;Wo?|Where?|কোথায়?;Wann?|When?|কখন?;Warum?|Why?|কেন?;Wie?|How?|কীভাবে?;Woher?|From where?|কোথা থেকে?;Wohin?|Where to?|কোথায় যাচ্ছ?"),
"Sätze":P("Ich heiße …|My name is …|আমার নাম …;Ich komme aus …|I come from …|আমি … থেকে এসেছি;Ich bin … Jahre alt.|I am … years old.|আমার বয়স … বছর;Ich verstehe nicht.|I don’t understand.|আমি বুঝতে পারছি না;Sprechen Sie Englisch?|Do you speak English?|আপনি কি ইংরেজি বলেন?;Wie bitte?|Pardon?|কী বললেন?;Ich liebe dich.|I love you.|আমি তোমাকে ভালোবাসি;Hilfe!|Help!|সাহায্য করুন!"),
"Körper":P("der Kopf|head|মাথা;das Auge|eye|চোখ;die Nase|nose|নাক;der Mund|mouth|মুখ;das Ohr|ear|কান;die Hand|hand|হাত;der Fuß|foot|পা;das Herz|heart|হৃদয়"),
"Kleidung":P("das Hemd|shirt|শার্ট;die Hose|trousers|প্যান্ট;das Kleid|dress|পোশাক;der Schuh|shoe|জুতা;die Jacke|jacket|জ্যাকেট;die Mütze|cap|টুপি;die Socke|sock|মোজা;der Mantel|coat|কোট"),
"Wetter":P("die Sonne|sun|সূর্য;der Regen|rain|বৃষ্টি;der Schnee|snow|বরফ;der Wind|wind|বাতাস;heiß|hot|গরম;kalt|cold|ঠান্ডা;die Wolke|cloud|মেঘ;das Wetter|weather|আবহাওয়া"),
"Tiere":P("der Hund|dog|কুকুর;die Katze|cat|বিড়াল;der Vogel|bird|পাখি;das Pferd|horse|ঘোড়া;die Kuh|cow|গরু;der Fisch|fish|মাছ;die Maus|mouse|ইঁদুর;der Elefant|elephant|হাতি"),
"Haus":P("die Tür|door|দরজা;das Fenster|window|জানালা;der Tisch|table|টেবিল;der Stuhl|chair|চেয়ার;das Bett|bed|বিছানা;die Küche|kitchen|রান্নাঘর;das Zimmer|room|ঘর;der Garten|garden|বাগান"),
"Stadt":P("die Straße|street|রাস্তা;die Stadt|city|শহর;der Bahnhof|station|স্টেশন;der Bus|bus|বাস;das Auto|car|গাড়ি;die Bank|bank|ব্যাংক;das Krankenhaus|hospital|হাসপাতাল;der Markt|market|বাজার"),
"Einkaufen":P("kaufen|to buy|কেনা;bezahlen|to pay|টাকা দেওয়া;teuer|expensive|দামি;billig|cheap|সস্তা;das Geld|money|টাকা;das Geschäft|shop|দোকান;der Euro|euro|ইউরো;Wie viel kostet das?|How much is it?|এটার দাম কত?"),
"Reisen":P("die Reise|trip|ভ্রমণ;der Zug|train|ট্রেন;das Flugzeug|airplane|বিমান;das Ticket|ticket|টিকিট;das Hotel|hotel|হোটেল;der Pass|passport|পাসপোর্ট;links|left|বামে;rechts|right|ডানে"),
"Beruf":P("der Arzt|doctor|ডাক্তার;der Lehrer|teacher|শিক্ষক;der Student|student|ছাত্র;der Koch|cook|বাবুর্চি;der Fahrer|driver|চালক;der Ingenieur|engineer|প্রকৌশলী;arbeiten|to work|কাজ করা;das Büro|office|অফিস")});
Object.assign(M,{
"Adjektive":P("gut|good|ভালো;schlecht|bad|খারাপ;groß|big|বড়;klein|small|ছোট;neu|new|নতুন;alt|old|পুরনো;schön|beautiful|সুন্দর;schnell|fast|দ্রুত"),
"Präpositionen":P("in|in|মধ্যে;auf|on|উপরে;mit|with|সঙ্গে;ohne|without|ছাড়া;für|for|জন্য;zu|to|দিকে;von|from / of|থেকে;bei|at / near|কাছে"),
"Verben 2":P("kommen|to come|আসা;sehen|to see|দেখা;hören|to hear|শোনা;schlafen|to sleep|ঘুমানো;lesen|to read|পড়া;schreiben|to write|লেখা;spielen|to play|খেলা;helfen|to help|সাহায্য করা"),
"Essen 2":P("der Käse|cheese|পনির;das Fleisch|meat|মাংস;das Ei|egg|ডিম;die Suppe|soup|স্যুপ;der Tee|tea|চা;der Saft|juice|জুস;das Obst|fruit|ফল;das Gemüse|vegetables|সবজি")});
UI.next.ar="← التالي";UI.prev.ar="السابق →";
const TIP=Object.fromEntries(`A–Z>German has 26 letters + ä ö ü ß. Spelling = sound: read every letter.|২৬টি অক্ষর + ä ö ü ß। যেমন লেখা, তেমন উচ্চারণ।
Hallo!>Use Sie (formal) with strangers, du with friends. Guten Tag = hello by day.|অপরিচিতের সাথে Sie, বন্ধুর সাথে du। দিনে Guten Tag।
1–10>11 elf, 12 zwölf, 20 zwanzig. Ich bin zwanzig Jahre alt = I am 20.|১১ elf, ১২ zwölf, ২০ zwanzig। Ich bin zwanzig Jahre alt = আমার বয়স ২০।
Familie>Mein Vater, meine Mutter, mein Kind: mein/meine = my.|mein Vater, meine Mutter, mein Kind: mein/meine = আমার।
Essen>Ich möchte ein Wasser, bitte = I would like a water, please.|Ich möchte ein Wasser, bitte = আমি একটু পানি চাই।
Verben>Ich gehe, du gehst, er geht. essen is irregular: du isst.|Ich gehe, du gehst, er geht। essen ব্যতিক্রম: du isst।
Farben>Das Auto ist rot = The car is red. No ending after sein.|Das Auto ist rot = গাড়িটি লাল।
Tage>am Montag = on Monday. All weekdays are der.|am Montag = সোমবারে। সব বার der।
Zeit>Wie spät ist es? Es ist drei Uhr.|Wie spät ist es? = কয়টা বাজে? Es ist drei Uhr = তিনটা বাজে।
Pronomen>The verb ending follows the pronoun: ich lerne, du lernst, wir lernen.|Pronomen অনুযায়ী verb-এর শেষ বদলায়।
Fragen>W-questions: verb stays in position 2. Wo wohnst du?|W-প্রশ্নে verb ২য় স্থানে। Wo wohnst du? = তুমি কোথায় থাকো?
Sätze>Memorize these 8 sentences: they cover most A1 talk.|এই ৮টি বাক্য মুখস্থ করো, A1 কথোপকথনে কাজে লাগবে।
Körper>Ich habe Kopfschmerzen = I have a headache.|Ich habe Kopfschmerzen = আমার মাথাব্যথা।
Kleidung>Ich trage eine Jacke = I wear a jacket.|Ich trage eine Jacke = আমি জ্যাকেট পরেছি।
Wetter>Es regnet. Es schneit. Es ist kalt. Always use es.|Es regnet = বৃষ্টি হচ্ছে। সবসময় es ব্যবহার করো।
Tiere>Ich habe einen Hund: der becomes einen after haben.|Ich habe einen Hund = আমার একটি কুকুর আছে।
Haus>Der Tisch ist in der Küche = The table is in the kitchen.|Der Tisch ist in der Küche = টেবিলটি রান্নাঘরে।
Stadt>Wo ist der Bahnhof? Geradeaus, dann links.|Geradeaus = সোজা, links = বামে।
Einkaufen>Zahlen, bitte! = The bill, please!|Zahlen, bitte! = বিল দিন।
Reisen>Eine Fahrkarte nach Berlin, bitte.|Eine Fahrkarte nach Berlin, bitte = বার্লিনের একটি টিকিট দিন।
Beruf>Ich bin Arzt: no article for jobs! Ich arbeite im Büro.|Ich bin Arzt = আমি ডাক্তার। পেশায় article লাগে না।
Adjektive>After sein, adjectives take no ending: Das Haus ist groß.|sein-এর পর adjective অপরিবর্তিত: Das Haus ist groß।
Präpositionen>mit + Dativ: mit dem Bus. in der Stadt.|mit dem Bus = বাসে করে। in der Stadt = শহরে।
Verben 2>Separable verbs: aufstehen → Ich stehe um 7 auf.|aufstehen → Ich stehe um 7 auf = আমি ৭টায় উঠি।
Essen 2>Ich esse gern Käse. gern = like doing.|Ich esse gern Käse = আমি পনির খেতে পছন্দ করি।`.split("\n").map(l=>{const[k,v]=l.split(">");return[k,v.split("|")]}));
Object.assign(M,{
"Monate":P("Januar|January|জানুয়ারি;Februar|February|ফেব্রুয়ারি;März|March|মার্চ;April|April|এপ্রিল;Mai|May|মে;Juni|June|জুন;Juli|July|জুলাই;August|August|আগস্ট;September|September|সেপ্টেম্বর;Oktober|October|অক্টোবর;November|November|নভেম্বর;Dezember|December|ডিসেম্বর"),
"Zahlen 11+":P("elf|11;zwölf|12;dreizehn|13;vierzehn|14;fünfzehn|15;zwanzig|20;dreißig|30;vierzig|40;fünfzig|50;hundert|100"),
"Länder":P("Deutschland|Germany|জার্মানি;Bangladesch|Bangladesh|বাংলাদেশ;Indien|India|ভারত;Österreich|Austria|অস্ট্রিয়া;die Schweiz|Switzerland|সুইজারল্যান্ড;England|England|ইংল্যান্ড;Frankreich|France|ফ্রান্স;Spanien|Spain|স্পেন;die Türkei|Turkey|তুরস্ক;China|China|চীন"),
"Gefühle":P("glücklich|happy|খুশি;traurig|sad|দুঃখিত;müde|tired|ক্লান্ত;hungrig|hungry|ক্ষুধার্ত;durstig|thirsty|তৃষ্ণার্ত;krank|sick|অসুস্থ;gesund|healthy|সুস্থ;wütend|angry|রাগান্বিত;froh|glad|আনন্দিত;nervös|nervous|নার্ভাস"),
"Modalverben":P("können|can / to be able|পারা;müssen|must / have to|করতেই হবে;wollen|to want|চাওয়া;möchten|would like|চাই;dürfen|may / allowed|অনুমতি আছে;sollen|should|উচিত;brauchen|to need|দরকার হওয়া;gern|gladly / like to|পছন্দ করে"),
"Verben 3":P("fahren|to drive / travel|চালানো / যাওয়া;nehmen|to take|নেওয়া;geben|to give|দেওয়া;sagen|to say|বলা;fragen|to ask|জিজ্ঞাসা করা;antworten|to answer|উত্তর দেওয়া;heißen|to be called|নাম হওয়া;wissen|to know (fact)|জানা;kennen|to know (person)|চেনা")});
const N=`Personal Pronouns#ব্যক্তিবাচক সর্বনাম#Replace names. sie (she/they) and Sie (you, formal) look alike.#নামের বদলে বসে। sie (সে/তারা) ও Sie (আপনি) দেখতে একই।#ich~I;du~you;er~he;sie~she;es~it;wir~we;ihr~you all;sie~they;Sie~you (formal)
Verb Conjugation (Präsens)#ক্রিয়ার রূপ (Präsens)#Stem + ending. If the stem ends in -t/-d, add -e (du arbeitest).#ধাতু + প্রত্যয়। ধাতু -t/-d শেষে হলে e যোগ হয় (du arbeitest)।#ich~wohn-e;du~wohn-st;er/sie/es~wohn-t;wir~wohn-en;ihr~wohn-t;sie/Sie~wohn-en
Irregular Verbs#অনিয়মিত ক্রিয়া#The vowel changes only in du and er/sie/es.#শুধু du ও er/sie/es-এ স্বর বদলায়।#~ich~du~er;fahren~fahre~fährst~fährt;sprechen~spreche~sprichst~spricht;essen~esse~isst~isst;sehen~sehe~siehst~sieht;lesen~lese~liest~liest;nehmen~nehme~nimmst~nimmt
W-Questions#W-প্রশ্ন#Start with a question word; the verb stays in position 2.#প্রশ্নশব্দ আগে, verb ২য় স্থানে।#Wer ist das?~Who is that?;Was machst du?~What do you do?;Wo wohnst du?~Where do you live?;Wann kommst du?~When do you come?;Warum lernst du?~Why do you learn?;Wie heißt du?~What is your name?
Yes/No Questions#হ্যাঁ/না প্রশ্ন#The verb comes first. Answer with Ja or Nein.#Verb প্রথমে। উত্তর: Ja / Nein।#Lernst du Deutsch?~Do you learn German?;Ja, ich lerne Deutsch.~Yes.;Nein, ich lerne nicht.~No.;Hast du Zeit?~Do you have time?
Nouns & Gender#বিশেষ্য ও লিঙ্গ#All nouns are capitalized. Tips: -ung/-heit/-keit = die; -er = often der; -chen = das.#সব noun বড় হাতের অক্ষরে। -ung/-heit/-keit = die; -er = প্রায়ই der; -chen = das।#der Mann~man;die Frau~woman;das Kind~child;die Zeitung~newspaper;der Lehrer~teacher;das Mädchen~girl
Definite Articles (the)#নির্দিষ্ট আর্টিকেল#Plural is always die. In Akkusativ only masculine changes: der → den.#বহুবচনে সবসময় die। Akkusativ-এ শুধু পুরুষবাচক বদলায়: der → den।#~m~f~n~pl;Nominativ~der~die~das~die;Akkusativ~den~die~das~die
Indefinite Articles (a/an)#অনির্দিষ্ট আর্টিকেল#No plural form. Akkusativ masculine: einen.#বহুবচন নেই। Akkusativ-এ পুরুষবাচক: einen।#~m~f~n;Nominativ~ein~eine~ein;Akkusativ~einen~eine~ein
Nominativ#Nominativ (কর্তা)#The subject of the sentence. Ask: Wer/Was?#বাক্যের কর্তা। প্রশ্ন: Wer/Was?#Der Mann liest.~The man reads.;Die Frau trinkt Tee.~The woman drinks tea.;Ein Kind spielt.~A child plays.
Akkusativ#Akkusativ (কর্ম)#The direct object. Ask: Wen/Was? Only der changes.#সরাসরি কর্ম। প্রশ্ন: Wen/Was? শুধু der বদলায়।#Ich sehe den Mann.~I see the man.;Ich habe einen Hund.~I have a dog.;Er kauft die Jacke.~He buys the jacket.
Possessive Articles#মালিকানাসূচক শব্দ#They take the endings of ein: mein Vater, meine Mutter.#ein-এর মতো প্রত্যয়: mein Vater, meine Mutter।#ich~mein;du~dein;er/es~sein;sie~ihr;wir~unser;ihr~euer;sie/Sie~ihr / Ihr
Modal Verbs#Modalverben#The modal verb is in position 2; the main verb (infinitive) goes to the end.#Modalverb ২য় স্থানে, মূল verb (infinitive) শেষে।#~können~müssen~wollen~möchten;ich~kann~muss~will~möchte;du~kannst~musst~willst~möchtest;er/sie/es~kann~muss~will~möchte;Ich kann gut schwimmen.~I can swim well.
Separable Verbs#বিভাজ্য ক্রিয়া#The prefix goes to the end of the sentence.#উপসর্গ বাক্যের শেষে যায়।#aufstehen~Ich stehe um 7 Uhr auf.;einkaufen~Ich kaufe ein.;anrufen~Er ruft mich an.;mitkommen~Kommst du mit?
Imperative#আদেশসূচক বাক্য#du: stem (no -st). ihr: stem + t. Sie: infinitive + Sie.#du: ধাতু (-st ছাড়া)। ihr: ধাতু + t। Sie: infinitive + Sie।#du~Komm! Lerne!;ihr~Kommt! Lernt!;Sie~Kommen Sie! Lernen Sie!
Prepositions#অব্যয় (Präpositionen)#Akkusativ: für, ohne, durch. Dativ: mit, bei, von, zu, nach, aus. in/auf: Dativ = where, Akkusativ = where to.#Akkusativ: für, ohne, durch। Dativ: mit, bei, von, zu, nach, aus।#für mich~for me;ohne dich~without you;mit dem Bus~by bus;bei Freunden~at friends’;zu Hause~at home;in der Stadt~in the city
Plural Forms#বহুবচন#No fixed rule: learn the plural with each noun. Common endings: -e, -en, -er, -s; many add an umlaut.#নির্দিষ্ট নিয়ম নেই। প্রচলিত: -e, -en, -er, -s; অনেকে umlaut পায়।#der Tag~die Tage;die Frau~die Frauen;das Kind~die Kinder;das Auto~die Autos;der Apfel~die Äpfel;das Buch~die Bücher
Personal Pronouns in Akkusativ#Akkusativ-এ সর্বনাম#Nominativ → Akkusativ.#Nominativ → Akkusativ।#ich~mich;du~dich;er~ihn;sie~sie;es~es;wir~uns;ihr~euch;Sie~Sie
Conjunctions (und, oder, aber)#সংযোজক#und = and, oder = or, aber = but, denn = because. They do not change the word order.#und = এবং, oder = অথবা, aber = কিন্তু, denn = কারণ। শব্দক্রম বদলায় না।#Ich trinke Tee und Kaffee.~tea and coffee;Tee oder Kaffee?~tea or coffee?;Ich bin müde, aber glücklich.~tired but happy;Ich bleibe, denn es regnet.~because it rains
Numbers, Dates & Time#সংখ্যা, তারিখ ও সময়#Dates use ordinals: der 5. Dezember. Time: halb drei = 2:30.#তারিখ: der 5. Dezember। সময়: halb drei = ২:৩০।#Es ist drei Uhr.~It is 3:00.;Es ist halb drei.~It is 2:30.;Heute ist der 5. Dezember.~Today is 5 December.;Ich bin zwanzig.~I am 20.
Introduction to Perfekt#Perfekt (অতীত কাল)#haben/sein (position 2) + Partizip II (end). Regular: ge-…-t. Movement verbs use sein.#haben/sein (২য় স্থানে) + Partizip II (শেষে)। চলাচলের verb-এ sein।#ich habe gelernt~I learned;ich habe gemacht~I did;ich habe gegessen~I ate;ich bin gegangen~I went;ich bin gekommen~I came
Adjectives (basic)#Adjective (মূল ব্যবহার)#After sein there is no ending. Comparison: -er (schneller); gut → besser.#sein-এর পর প্রত্যয় নেই। তুলনা: -er (schneller); gut → besser।#Das Haus ist groß.~big;Er ist schnell.~fast;Mein Auto ist neu.~new;Das ist besser.~better`.split("\n").map(l=>{const[a,b,c,d,e]=l.split("#");return[a,b,c,d,e.split(";").map(r=>r.split("~"))]});
const SH=["sein & haben","sein & haben (হওয়া / থাকা)","Both are irregular. haben changes in du and er/sie/es.","দুটোই অনিয়মিত। haben-এ du ও er/sie/es বদলায়।",[["","sein","haben"],...G[1][4].map((r,i)=>[r[0],r[1],G[2][4][i][1]])]];
G.splice(0,G.length,N[0],N[1],SH,G[3],N[2],N[3],N[4],G[4],...N.slice(5,8),G[5],...N.slice(8));
let L="en",tab=0,cat="A–Z",idx=0,flip=false,Q=null;
try{const s=localStorage.getItem("wf-lang");if(s&&LG.includes(s))L=s}catch(e){}
const $=s=>document.querySelector(s),li=()=>LG.indexOf(L);
const T=o=>o[L]||o.en,m=w=>(li()<6?w[1+li()]:li()<10?(EX[w[0]]||[])[li()-6]:(XW[L]||{})[w[1]])||w[1];
let VO=[];const loadV=()=>{try{VO=speechSynthesis.getVoices()||[]}catch(e){}};try{loadV();speechSynthesis.onvoiceschanged=loadV}catch(e){}
const note=m=>{const s=document.getElementById("stat");if(s){s.textContent=m;clearTimeout(note.t);note.t=setTimeout(()=>{s.textContent=""},9000)}};
const say=t=>{try{if(S.voice===false)return;const ss=window.speechSynthesis;if(!ss||typeof SpeechSynthesisUtterance=="undefined"){note("\u{1F507} This in-app browser can\u2019t speak. Tap \u22EE \u2192 Open in Chrome.");return}
loadV();const v=VO.find(x=>/^de[-_]DE/i.test(x.lang))||VO.find(x=>/^de/i.test(x.lang));
const u=new SpeechSynthesisUtterance(t);u.lang=v?v.lang:"de-DE";if(v)u.voice=v;u.rate=S.rate||.85;u.volume=1;
u.onerror=e=>{if(e.error!="canceled"&&e.error!="interrupted")note("\u{1F507} Voice error: "+e.error)};
if(VO.length&&!v)note("\u{1F507} No German voice found. Install one in your phone\u2019s Text-to-speech settings.");
ss.cancel();setTimeout(()=>{try{ss.resume();ss.speak(u)}catch(e){}},80)}catch(e){note("\u{1F507} Voice is not available here.")}};
const esc=s=>s.replace(/'/g,"\\'");
function setL(v){L=v;try{localStorage.setItem("wf-lang",v)}catch(e){}document.documentElement.lang=v;document.documentElement.dir=["ar","ur","fa"].includes(v)?"rtl":"ltr";Q=null;render();loadLang(v).then(ok=>{if(ok&&L==v)render()})}
const chips=()=>`<div class="chips">${Object.keys(M).map(c=>`<button class="${c==cat?'on':''}" onclick="cat='${c}';idx=0;flip=false;render()">${c}</button>`).join("")}</div>`;
function lessons(){const t=TIP[cat];return chips()+(t?`<div class="card tip">💡 ${L=="bn"?t[1]:t[0]}</div>`:"")+`<div class="card"><table>${M[cat].map((w,k)=>`<tr style="--i:${k}"><td>${w[0]}</td><td dir="auto">${m(w)}</td><td><button class="sp" onclick="say('${esc(w[0])}')">🔊</button></td></tr>`).join("")}</table></div>`}
function grammar(){if(gt!==null)return gview();const bn=L=="bn";return G.map((g,i)=>`<div class="card"><h3>${i+1}. ${bn?g[1]:g[0]}</h3><p>${bn?g[3]:g[2]}</p><table>${g[4].map(r=>`<tr>${r.map(c=>`<td>${c}</td>`).join("")}</tr>`).join("")}</table><p><button class="btn alt" onclick="gOpen(${i})">📘 ${Pl("lesson")} →</button></p></div>`).join("")}
function cards(){const w=M[cat][idx];return chips()+`<div class="card flash" onclick="flip=!flip;say('${esc(w[0])}');render()">${flip?`<div class="tr" dir="auto">${m(w)}</div>`:`<div class="de">${w[0]}</div><div class="hint">${T(UI.tap)}</div>`}</div><div class="row"><button class="btn alt" onclick="st(-1)">${T(UI.prev)}</button><span class="hint">${idx+1}/${M[cat].length}</span><button class="btn" onclick="st(1)">${T(UI.next)}</button></div>`}
function st(d){const dy=new Date().toDateString();if(PR.day!=dy){PR.day=dy;PR.today=0}PR.today=(PR.today||0)+1;PR.seen=(PR.seen||0)+1;save();const n=M[cat].length;idx=(idx+d+n)%n;flip=false;render()}
const sh=a=>a.map(x=>[Math.random(),x]).sort((a,b)=>a[0]-b[0]).map(x=>x[1]);
function startQ(){const all=Object.entries(M).filter(e=>e[0]!="A–Z").flatMap(e=>e[1]);Q={i:0,s:0,p:null,it:sh(all).slice(0,10).map(p=>({p,o:sh([p,...sh(all.filter(x=>x!==p&&m(x)!==m(p))).slice(0,3)])}))};render()}
function quiz(){if(!Q)return `<div class="card" style="text-align:center"><h3>🎯</h3><p>${T(UI.quizIntro)}</p><button class="btn" onclick="startQ()">${T(UI.start)}</button></div>`;
if(Q.i>=10&&Q.s>(PR.best||0)){PR.best=Q.s;save()}if(Q.i>=10)return `<div class="card" style="text-align:center"><div class="de">${Q.s} / 10 ${Q.s>=8?'🏆':'💪'}</div><p><button class="btn" onclick="startQ()">${T(UI.again)}</button></p></div>`;
const x=Q.it[Q.i];return `<div class="card"><div class="hint">${Q.i+1}/10</div><div class="de" style="margin:6px 0 10px">${x.p[0]} <button class="sp" onclick="say('${esc(x.p[0])}')">🔊</button></div>${x.o.map((o,k)=>`<button class="opt ${Q.p!==null?(o===x.p?'right':Q.p===k?'wrong':''):''}" dir="auto" onclick="pk(${k})">${m(o)}</button>`).join("")}${Q.p!==null?`<button class="btn" onclick="Q.i++;Q.p=null;render()">${T(UI.next)}</button>`:""}</div>`}
function pk(k){if(Q.p!==null)return;Q.p=k;if(Q.it[Q.i].o[k]===Q.it[Q.i].p)Q.s++;render()}
let CH=[],busy=false,SAM;
const AIU={hint:{en:"Ask anything about German A1: words, grammar, translations, practice.",bn:"German A1 নিয়ে যেকোনো প্রশ্ন করো: শব্দ, grammar, অনুবাদ, practice।"},ph:{en:"Ask in any language…",bn:"যেকোনো ভাষায় প্রশ্ন করো…"},na:{en:"AI is unavailable here. Open this page in claude.ai and allow access.",bn:"এখানে AI পাওয়া যাচ্ছে না। claude.ai-এ খুলে অনুমতি দাও।"},err:{en:"Something went wrong. Try again in a moment.",bn:"কিছু সমস্যা হয়েছে। কিছুক্ষণ পর আবার চেষ্টা করো।"}};
const NAME={en:"English",bn:"Bengali",hi:"Hindi",es:"Spanish",fr:"French",ar:"Arabic",tr:"Turkish",ur:"Urdu",id:"Indonesian",zh:"Chinese"};
const hx=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c])).replace(/\n/g,"<br>");
const bub=()=>CH.map((m,i)=>`<div class="bub ${m.r}" dir="auto">${hx(m.t)}${m.r=="a"&&!m.e&&m.t!="…"?`<button class="sp" onclick="sayAI(${i})">🔊</button>`:""}</div>`).join("");
function upd(){const c=$("#chat");if(!c)return;c.innerHTML=bub();c.scrollTop=c.scrollHeight}
function ai(){return `<div class="card"><h3>🤖 Wortfunke Star AI</h3><div class="hint">${Pl("hint")}</div><div class="chips" style="margin-top:10px"><button onclick="ask('Quiz me on German A1, one question at a time')">🎯 ${Pl("quiz")}</button><button onclick="ask('Give me a useful German phrase for today with pronunciation')">💬 ${Pl("phrase")}</button><button onclick="ask('Explain der, die, das simply')">📖 der/die/das</button></div><div id="chat" class="chat">${bub()}</div><div class="row"><input id="q" placeholder="${Pl("ph")}" onkeydown="if(event.key=='Enter')ask()"><button class="btn" onclick="ask()">➤</button></div></div>`}
async function ask(txt){if(busy)return;const el=$("#q"),t=(txt||(el&&el.value)||"").trim();if(!t)return;if(el)el.value="";CH.push({r:"u",t});const a={r:"a",t:"…"};CH.push(a);upd();busy=true;
try{SAM=SAM||await claude.use("sample");if(!SAM){a.e=1;a.t=T(AIU.na)}else{const h=CH.slice(0,-1).slice(-10).map(m=>({role:m.r=="u"?"user":"assistant",content:m.t}));while(h.length&&h[0].role!="user")h.shift();
h[0].content=`You are Wortfunke Star AI, a friendly German A1 tutor inside a learning app. Reply mainly in ${NAME[L]}, with German examples and translations. Keep answers under 120 words, use simple A1 German, kindly correct the learner's mistakes, and when quizzing ask one question at a time.\n\n`+h[0].content;
const r=await SAM(h,{cache:false,onText:({text})=>{a.t=text;upd()}});a.t=r.text}}catch(e){a.e=1;a.t=e&&e.code=="not_granted"?T(AIU.na):T(AIU.err)}
busy=false;upd();if((S.ag||"girl")!="off"&&!a.e&&a.t&&a.t!="…")sayAI(CH.indexOf(a))}
let S={},PR={};try{S=JSON.parse(localStorage.getItem("wf-s")||"{}");PR=JSON.parse(localStorage.getItem("wf-p")||"{}")}catch(e){}
const save=()=>{try{localStorage.setItem("wf-s",JSON.stringify(S));localStorage.setItem("wf-p",JSON.stringify(PR))}catch(e){}};
const TH={ultra:{bgc:"#140c10",ink:"#ffffff",mute:"#cdc6cc",btn:"#3b82f6",btnt:"#ffffff",g:.13,line:"rgba(255,255,255,.14)",ultra:true},gold:{bgc:"#ffc933",ink:"#0a1530",mute:"#4a4f6a",btn:"#0a1530",btnt:"#ffc933",g:.35},navy:{line:"rgba(255,255,255,.2)",bgc:"#0a1530",ink:"#ffffff",mute:"#b9c3dd",btn:"#ffc933",btnt:"#0a1530",g:.08},rose:{bgc:"#ff8fab",ink:"#3a0b1f",mute:"#7a3a52",btn:"#3a0b1f",btnt:"#ffd1dc",g:.35},mint:{bgc:"#6ee7b7",ink:"#053b2a",mute:"#2b6a52",btn:"#053b2a",btnt:"#b9ffe0",g:.35},sky:{bgc:"#7dd3fc",ink:"#082f49",mute:"#33627d",btn:"#082f49",btnt:"#bae6fd",g:.35},violet:{bgc:"#a78bfa",ink:"#1e1054",mute:"#4c3b8f",btn:"#1e1054",btnt:"#ddd6fe",g:.3}};
const PT={mesh:"radial-gradient(circle at 12% 8%,rgba(255,92,58,.6),transparent 46%),radial-gradient(circle at 92% 22%,rgba(64,120,255,.55),transparent 44%),radial-gradient(circle at 72% 92%,rgba(190,64,255,.5),transparent 46%),radial-gradient(circle at 8% 88%,rgba(255,170,64,.38),transparent 42%)",rings:"repeating-radial-gradient(circle at 0 0,transparent 0 34px,rgba(255,255,255,.28) 34px 36px),repeating-radial-gradient(circle at 100% 100%,transparent 0 34px,rgba(10,21,48,.12) 34px 36px),linear-gradient(135deg,rgba(255,255,255,.4),transparent 45%,rgba(0,0,0,.18))",dots:"radial-gradient(rgba(255,255,255,.45) 2px,transparent 2.5px) 0 0/22px 22px",lines:"repeating-linear-gradient(45deg,rgba(255,255,255,.22) 0 2px,transparent 2px 18px)",grid:"linear-gradient(rgba(255,255,255,.18) 1px,transparent 1px) 0 0/28px 28px,linear-gradient(90deg,rgba(255,255,255,.18) 1px,transparent 1px) 0 0/28px 28px",none:"none"};
const AV=["🙂","😎","🦊","🐼","🦁","🐯","🚀","🎓"];
function apply(){const t=TH[S.theme||"ultra"],r=document.documentElement;[["--bgc",t.bgc],["--ink",t.ink],["--mute",t.mute],["--ok",t.ink],["--line",t.line||"rgba(10,21,48,.2)"],["--btn",t.btn],["--btnt",t.btnt],["--glass",`rgba(255,255,255,${S.glass??t.g})`],["--pat",PT[S.pat||(t.ultra?"mesh":"rings")]]].forEach(([k,v])=>r.style.setProperty(k,v));r.style.fontSize=({s:"14px",m:"16px",l:"18px"})[S.fs||"m"];r.classList.toggle("calm",S.motion===false);r.classList.toggle("ug",!!t.ultra)}
function sv(k,v){S[k]=v;save();apply();render()}
const ch=(k,v,l,d)=>`<button class="${(S[k]??d)===v?"on":""}" onclick="sv('${k}',${JSON.stringify(v).replace(/"/g,"&quot;")})">${l}</button>`;
const PL={};`profile|Profile|প্রোফাইল|प्रोफ़ाइल|Perfil|Profil|الملف الشخصي|Profil|پروفائل|Profil|个人资料
name|Your name|তোমার নাম|आपका नाम|Tu nombre|Votre nom|اسمك|Adınız|آپ کا نام|Nama kamu|你的名字
goal|Daily goal (cards)|দৈনিক লক্ষ্য (কার্ড)|दैनिक लक्ष्य (कार्ड)|Meta diaria (tarjetas)|Objectif du jour (cartes)|الهدف اليومي (بطاقات)|Günlük hedef (kart)|روزانہ ہدف (کارڈ)|Target harian (kartu)|每日目标（卡片）
today|Today|আজ|आज|Hoy|Aujourd’hui|اليوم|Bugün|آج|Hari ini|今天
total|Total|মোট|कुल|Total|Total|المجموع|Toplam|کل|Total|总计
best|Best quiz|সেরা কুইজ|सर्वश्रेष्ठ क्विज़|Mejor quiz|Meilleur quiz|أفضل اختبار|En iyi test|بہترین کوئز|Kuis terbaik|最佳测验
level|Level|লেভেল|लेवल|Nivel|Niveau|المستوى|Seviye|لیول|Level|等级
decor|Decoration|সাজসজ্জা|सजावट|Decoración|Décoration|الزخرفة|Dekorasyon|سجاوٹ|Dekorasi|装饰
color|Color|রং|रंग|Color|Couleur|اللون|Renk|رنگ|Warna|颜色
pattern|Pattern|নকশা|पैटर्न|Patrón|Motif|النمط|Desen|پیٹرن|Pola|图案
glass|Glass transparency|গ্লাস স্বচ্ছতা|ग्लास पारदर्शिता|Transparencia del vidrio|Transparence du verre|شفافية الزجاج|Cam şeffaflığı|شیشے کی شفافیت|Transparansi kaca|玻璃透明度
settings|Settings|সেটিংস|सेटिंग्स|Ajustes|Réglages|الإعدادات|Ayarlar|ترتیبات|Pengaturan|设置
anim|Animation|অ্যানিমেশন|एनिमेशन|Animación|Animation|الحركة|Animasyon|اینیمیشن|Animasi|动画
voice|German voice|জার্মান উচ্চারণ|जर्मन उच्चारण|Voz alemana|Voix allemande|النطق الألماني|Almanca ses|جرمن آواز|Suara Jerman|德语发音
speed|Voice speed|উচ্চারণের গতি|उच्चारण की गति|Velocidad de voz|Vitesse de la voix|سرعة النطق|Ses hızı|آواز کی رفتار|Kecepatan suara|语速
size|Text size|অক্ষরের সাইজ|अक्षर का आकार|Tamaño del texto|Taille du texte|حجم الخط|Yazı boyutu|متن کا سائز|Ukuran teks|字号
reset|Reset look|রিসেট|रीसेट|Restablecer|Réinitialiser|إعادة ضبط|Sıfırla|ری سیٹ|Atur ulang|重置
saved|Saved only on this device, just for you.|শুধু তোমার এই ডিভাইসে সেভ থাকে।|केवल आपके इस डिवाइस पर सेव रहता है।|Se guarda solo en este dispositivo, solo para ti.|Enregistré uniquement sur cet appareil, rien que pour vous.|يُحفظ على هذا الجهاز فقط، لك وحدك.|Yalnızca bu cihazda, sadece sizin için saklanır.|صرف اسی ڈیوائس پر آپ کے لیے محفوظ ہے۔|Disimpan hanya di perangkat ini, khusus untukmu.|仅保存在此设备上，只属于你。
on|On|চালু|चालू|Sí|Oui|تشغيل|Açık|آن|Aktif|开
off|Off|বন্ধ|बंद|No|Non|إيقاف|Kapalı|آف|Mati|关
quiz|Quiz me|কুইজ নাও|क्विज़ दो|Ponme a prueba|Teste-moi|اختبرني|Beni test et|مجھے آزماؤ|Uji aku|考考我
phrase|Daily phrase|আজকের বাক্য|आज का वाक्य|Frase del día|Phrase du jour|عبارة اليوم|Günün cümlesi|آج کا جملہ|Frasa harian|每日短语
hint|Ask anything about German A1: words, grammar, translations, practice.|German A1 নিয়ে যেকোনো প্রশ্ন করো: শব্দ, grammar, অনুবাদ, practice।|जर्मन A1 के बारे में कुछ भी पूछें: शब्द, व्याकरण, अनुवाद, अभ्यास।|Pregunta lo que quieras sobre alemán A1: palabras, gramática, traducciones, práctica.|Posez toute question sur l’allemand A1 : mots, grammaire, traductions, pratique.|اسأل أي شيء عن الألمانية A1: كلمات وقواعد وترجمة وتدريب.|Almanca A1 hakkında her şeyi sorun: kelime, dilbilgisi, çeviri, pratik.|جرمن A1 کے بارے میں کچھ بھی پوچھیں: الفاظ، گرامر، ترجمہ، مشق۔|Tanyakan apa saja tentang bahasa Jerman A1: kosakata, tata bahasa, terjemahan, latihan.|关于德语A1随便问：单词、语法、翻译、练习。
aivoice|AI voice|AI-এর কণ্ঠ|AI की आवाज़|Voz de la IA|Voix de l’IA|صوت الذكاء الاصطناعي|YZ sesi|اے آئی کی آواز|Suara AI|AI 语音
lesson|Full lesson|পূর্ণ পাঠ|पूरा पाठ|Lección completa|Leçon complète|الدرس الكامل|Tam ders|مکمل سبق|Pelajaran lengkap|完整课程
exam|Exam|পরীক্ষা|परीक्षा|Examen|Examen|امتحان|Sınav|امتحان|Ujian|考试
full|Full marks|পূর্ণমান|पूर्णांक|Puntuación total|Note maximale|الدرجة الكاملة|Tam puan|مکمل نمبر|Nilai penuh|满分
result|Result|ফলাফল|परिणाम|Resultado|Résultat|النتيجة|Sonuç|نتیجہ|Hasil|成绩
marks|Marks|নম্বর|अंक|Puntos|Points|الدرجات|Puan|نمبر|Nilai|分数
grade|Grade|গ্রেড|ग्रेड|Calificación|Note|التقدير|Not|گریڈ|Peringkat|等级
review|Review answers|উত্তর দেখো|उत्तर देखें|Revisar respuestas|Revoir les réponses|مراجعة الإجابات|Cevapları gör|جوابات دیکھیں|Tinjau jawaban|查看答案
finish|Finish exam|পরীক্ষা শেষ|परीक्षा समाप्त|Terminar examen|Terminer l’examen|إنهاء الامتحان|Sınavı bitir|امتحان ختم کریں|Selesai ujian|交卷
correct|Correct|সঠিক|सही|Correcto|Correct|صحيح|Doğru|درست|Benar|正确
wrong|Wrong|ভুল|गलत|Incorrecto|Faux|خطأ|Yanlış|غلط|Salah|错误
ph|Ask in any language…|যেকোনো ভাষায় প্রশ্ন করো…|किसी भी भाषा में पूछें…|Pregunta en cualquier idioma…|Posez votre question…|اسأل بأي لغة…|Herhangi bir dilde sorun…|کسی بھی زبان میں پوچھیں…|Tanya dalam bahasa apa pun…|用任何语言提问…`.split("\n").forEach(l=>{const a=l.split("|");PL[a[0]]=Object.fromEntries(LG.map((c,i)=>[c,a[i+1]]))});
const Pl=k=>PL[k][L]||PL[k].en;
function me(){const g=PR.goal||10,td=PR.day==new Date().toDateString()?PR.today||0:0,gl=Math.round((S.glass??TH[S.theme||"ultra"].g)*100),lv=Math.floor((PR.seen||0)/25)+1,av=PR.av||"🙂";
return `<div class="card hero"><div class="avb">${av}</div><div><div class="hn">Hallo${PR.name?", "+hx(PR.name):""}!</div><div class="hint">${Pl("level")} ${lv} · 🃏 ${PR.seen||0} · 🎯 ${PR.best||0}/10</div></div></div>
<div class="card"><h3>${Pl("profile")}</h3><div class="chips">${AV.map(a=>`<button class="${a==av?"on":""}" onclick="PR.av='${a}';save();render()">${a}</button>`).join("")}</div><input class="fld" placeholder="${Pl("name")}" value="${hx(PR.name||"")}" maxlength="30" onchange="PR.name=this.value.trim();save();render()"><div class="hint">${Pl("goal")}: <b id="gv">${g}</b></div><input type="range" min="5" max="50" step="5" value="${g}" oninput="PR.goal=+this.value;$('#gv').textContent=this.value;save()"><div class="bar"><i style="width:${Math.min(100,td*100/g)}%"></i></div><p class="hint">📅 ${Pl("today")}: ${td}/${g} · ${Pl("total")}: ${PR.seen||0} · ${Pl("best")}: ${PR.best||0}/10</p></div>
<div class="card"><h3>${Pl("decor")}</h3><div class="hint">${Pl("color")}</div><div class="chips">${Object.keys(TH).map(k=>`<button class="sw ${(S.theme||"ultra")==k?"on":""}" style="background:${TH[k].bgc}" onclick="sv('theme','${k}')"></button>`).join("")}</div><div class="hint">${Pl("pattern")}</div><div class="chips">${[["mesh","◍"],["rings","◎"],["dots","⋯"],["lines","╱"],["grid","▦"],["none","∅"]].map(p=>ch("pat",p[0],p[1],TH[S.theme||"ultra"].ultra?"mesh":"rings")).join("")}</div><div class="hint">${Pl("glass")}</div><input type="range" min="2" max="60" value="${gl}" oninput="S.glass=this.value/100;save();apply()"><div class="hint">${Pl("aivoice")}</div><div class="chips">${[["girl","👧"],["boy","👦"],["off","🔇"]].map(p=>`<button class="${(S.ag||"girl")==p[0]?"on":""}" onclick="sv('ag','${p[0]}');spk('Hallo! Ich bin Wortfunke Star.','de','${p[0]}')">${p[1]}</button>`).join("")}</div></div>
<div class="card"><h3>${Pl("settings")}</h3><div class="hint">${Pl("anim")}</div><div class="chips">${ch("motion",true,Pl("on"),true)}${ch("motion",false,Pl("off"),true)}</div><div class="hint">${Pl("voice")}</div><div class="chips">${ch("voice",true,Pl("on"),true)}${ch("voice",false,Pl("off"),true)}</div><div class="hint">${Pl("speed")}</div><input type="range" min="50" max="120" value="${Math.round((S.rate||.85)*100)}" oninput="S.rate=this.value/100;save()"><div class="hint">${Pl("size")}</div><div class="chips">${ch("fs","s","S","m")}${ch("fs","m","M","m")}${ch("fs","l","L","m")}</div><p><button class="btn alt" onclick="S={};save();apply();render()">${Pl("reset")}</button></p><p class="hint">🔒 ${Pl("saved")}</p></div>`}
const L2=["pt","it","ru","ja","ko","vi","th","pl","nl","uk","fa","sw","ta","te","mr","pa","gu","ml","ro","el"],N2=["Português","Italiano","Русский","日本語","한국어","Tiếng Việt","ไทย","Polski","Nederlands","Українська","فارسی","Kiswahili","தமிழ்","తెలుగు","मराठी","ਪੰਜਾਬੀ","ગુજરાતી","മലയാളം","Română","Ελληνικά"];
LG.push(...L2);NM.push(...N2);
Object.assign(NAME,{pt:"Portuguese",it:"Italian",ru:"Russian",ja:"Japanese",ko:"Korean",vi:"Vietnamese",th:"Thai",pl:"Polish",nl:"Dutch",uk:"Ukrainian",fa:"Persian",sw:"Swahili",ta:"Tamil",te:"Telugu",mr:"Marathi",pa:"Punjabi",gu:"Gujarati",ml:"Malayalam",ro:"Romanian",el:"Greek"});
const XW={};
const srcUI=()=>({tabs:UI.tabs.en,tap:UI.tap.en,start:UI.start.en,next:UI.next.en,prev:UI.prev.en,again:UI.again.en,quizIntro:UI.quizIntro.en,pl:Object.fromEntries(Object.keys(PL).map(k=>[k,PL[k].en]))});
function applyT(l,d){const u=d.ui||{};["tap","start","next","prev","again","quizIntro"].forEach(k=>{if(typeof u[k]=="string")UI[k][l]=u[k]});if(Array.isArray(u.tabs)&&u.tabs.length==4)UI.tabs[l]=u.tabs;for(const k in u.pl||{})if(PL[k]&&typeof u.pl[k]=="string")PL[k][l]=u.pl[k];if(d.w)XW[l]=d.w}
const allWords=()=>[...new Set(Object.entries(M).filter(e=>e[0]!="A–Z").flatMap(e=>e[1].map(w=>w[1])).filter(x=>!/^\d+$/.test(x)))];
const jparse=t=>JSON.parse(t.replace(/^```(?:json)?|```$/gm,"").trim());
async function loadLang(l){if(LG.indexOf(l)<10)return false;let c=null;try{c=JSON.parse(localStorage.getItem("wf-t-"+l)||"null")}catch(e){}
if(c&&c.ui&&c.w){applyT(l,c);return true}
try{SAM=SAM||await(window.claude&&claude.use("sample"))}catch(e){}
if(!SAM)return false;const st=$("#stat");st.textContent="⏳ Translating to "+NAME[l]+"…";
try{const sys=`Translate the JSON values into ${NAME[l]}. Keep all keys and the JSON structure exactly. Keep emoji, numbers and the format "emoji label" in tabs. Reply with JSON only, no code fences.\n`;
const ui=jparse((await SAM(sys+JSON.stringify(srcUI()),{cache:false})).text);
const W=allWords(),w={};for(let i=0;i<W.length;i+=130){const part=W.slice(i,i+130);const o=jparse((await SAM(sys+"Translate this array into a JSON array of the same length and order.\n"+JSON.stringify(part),{cache:false})).text);part.forEach((x,j)=>{if(typeof o[j]=="string"&&o[j])w[x]=o[j]})}
const d={ui,w};try{localStorage.setItem("wf-t-"+l,JSON.stringify(d))}catch(e){}applyT(l,d);st.textContent="";return true}
catch(e){st.textContent="⚠ Translation failed. Showing English.";setTimeout(()=>st.textContent="",4000);return false}}
function openLg(){closeLg();const o=document.createElement("div");o.id="lgs";o.className="ov";o.onclick=e=>{if(e.target===o)closeLg()};o.innerHTML=`<div class="sheet"><div class="grab"></div><input class="fld" id="lgq" placeholder="🔍" oninput="fl(this.value)"><div class="lgrid" id="lgl"></div></div>`;document.body.appendChild(o);fl("");requestAnimationFrame(()=>requestAnimationFrame(()=>o.classList.add("in")))}
function closeLg(){const o=document.getElementById("lgs");if(o){o.classList.remove("in");setTimeout(()=>o.remove(),280)}}
function fl(q){q=q.toLowerCase();document.getElementById("lgl").innerHTML=LG.map((c,i)=>[c,i]).filter(([c,i])=>!q||(NM[i]+" "+NAME[c]+" "+c+(c=="bn"?" bangla bengali":"")).toLowerCase().includes(q)).map(([c,i])=>`<button class="li ${c==L?"on":""}" onclick="pickL('${c}')"><b>${NM[i]}</b><small>${NAME[c]}${i>=10?" · 🤖":""}</small>${c==L?"<i>✓</i>":""}</button>`).join("")}
function pickL(c){closeLg();setL(c)}
addEventListener("keydown",e=>{if(e.key=="Escape")closeLg()});
const FH=/female|woman|zira|samantha|karen|victoria|susan|hazel|anna|helena|katja|heera|kalpana|moira|tessa|fiona|amelie|monica|paulina|joana|luciana|alice|sara|kyoko|ting|mei|yuna|zhiyu|xiaoxiao/i,MH=/(^|\W)male|david|mark|daniel|alex|markus|stefan|guy|rishi|ravi|thomas|jorge|diego|luca|yuri|ichiro|hemant/i;
let AIs=-1;
function pickV(lang,g){loadV();const pre=lang.slice(0,2).toLowerCase(),c=VO.filter(v=>v.lang.toLowerCase().replace("_","-").startsWith(pre)),h=g=="boy"?MH:FH;return c.find(v=>h.test(v.name))||c[0]||null}
function spk(text,lang,g){try{const ss=window.speechSynthesis;if(!ss||typeof SpeechSynthesisUtterance=="undefined"){note("\u{1F507} This in-app browser can\u2019t speak. Tap \u22EE \u2192 Open in Chrome.");return}
if(g=="off")return;const v=pickV(lang,g),u=new SpeechSynthesisUtterance(text);u.lang=v?v.lang:lang;if(v)u.voice=v;u.pitch=g=="boy"?.75:1.3;u.rate=S.rate||.9;u.volume=1;
u.onerror=e=>{if(e.error!="canceled"&&e.error!="interrupted")note("\u{1F507} Voice error: "+e.error)};
ss.cancel();setTimeout(()=>{try{ss.resume();ss.speak(u)}catch(e){}},80)}catch(e){note("\u{1F507} Voice is not available here.")}}
const clean=t=>t.replace(/[*_`#>~]/g,"").replace(/\p{Extended_Pictographic}/gu,"").replace(/\s+/g," ").trim().slice(0,700);
function sayAI(i){const m=CH[i];if(!m||m.r!="a")return;const ss=window.speechSynthesis;if(ss&&ss.speaking&&AIs===i){ss.cancel();AIs=-1;return}AIs=i;spk(clean(m.t),L,S.ag||"girl")}
let gt=null,gs=null,gBusy=null;
const BOOK={};
BOOK[0]=[["1. What is a personal pronoun?", "A **personal pronoun** (Personalpronomen) replaces a noun or a name, so you do not have to repeat it.\n- Anna wohnt in Berlin. **Sie** ist Lehrerin. = Anna lives in Berlin. She is a teacher.\n- Der Tisch ist neu. **Er** ist groß. = The table is new. It is big.\n## What a German pronoun tells you\n- **Who:** the speaker (1st person), the listener (2nd), or someone else (3rd).\n- **How many:** one (singular) or more (plural).\n- **Gender:** only in the 3rd person singular: er (he/masculine), sie (she/feminine), es (it/neuter).\n## Spelling rule\nPronouns are written with a small letter, even **ich**. Only **Sie** (formal you) always has a capital S, and any pronoun at the start of a sentence."], ["2. The nine pronouns", "| Person | Singular | Plural |\n|---|---|---|\n| 1st | ich (I) | wir (we) |\n| 2nd | du (you) | ihr (you all) |\n| 3rd | er (he), sie (she), es (it) | sie (they) |\n| Formal | Sie (you) | Sie (you) |\n## Count them\nThere are **nine** words: ich, du, er, sie, es, wir, ihr, sie, Sie. Notice that **sie** appears twice (she / they) and **Sie** once (formal you). Page 6 explains how to tell them apart.\n## Tip\nLearn them as a rhythm: **ich, du, er-sie-es, wir, ihr, sie-Sie**. The same order is used in every verb table you will see in German."], ["3. ich, du, er / sie / es", "## ich (I)\n- Ich bin Prakash. = I am Prakash.\n- Ich lerne Deutsch. = I am learning German.\n## du (you, one person you know well)\nUse du with family, friends, children and classmates.\n- Wie heißt du? = What is your name?\n- Du bist mein Freund. = You are my friend.\n## er / sie / es\n- **er** = a man or a masculine noun: Er ist mein Bruder. = He is my brother.\n- **sie** = a woman or a feminine noun: Sie ist meine Schwester. = She is my sister.\n- **es** = a neuter noun, or a general \"it\": Es ist kalt. = It is cold. Wie geht es dir? = How are you?"], ["4. wir, ihr, sie (plural)", "## wir (we)\n- Wir kommen aus Indien. = We come from India.\n- Mein Freund und ich, wir lernen Deutsch. = My friend and I, we learn German.\n## ihr (you, several people you know well)\n- Ihr seid meine Freunde. = You are my friends.\n- Wo wohnt ihr? = Where do you (all) live?\n## sie (they)\n- Sie spielen Fußball. = They play football.\n- Anna und Ben? Sie sind in der Schule. = Anna and Ben? They are at school.\n## Good to know\nThere is **no gender in the plural**. Men, women and things are all **sie** (they)."], ["5. du or Sie? (informal or formal)", "German has two ways to say \"you\" to **one** person.\n## Use du with\n- family, friends, children, classmates\n- people your age in casual places (a sports club, a party)\n## Use Sie with\n- strangers and older people you do not know\n- shops, offices, banks, doctors, teachers, officials\n- anyone who has not offered you the du\n## Same question, two styles\n- **du:** Wie heißt du? / Woher kommst du? / Bist du neu hier?\n- **Sie:** Wie heißen Sie? / Woher kommen Sie? / Sind Sie neu hier?\n## Safe rule for beginners\nWhen in doubt, use **Sie**. If a German says \"Wir können uns duzen\" (we can use du), you may switch to du. Using du too early can sound rude, while using Sie too long is only a little formal."], ["6. sie, Sie and ihr: three meanings of sie", "The word **sie** can mean three things. The verb and the situation tell you which one.\n| Word | Meaning | Example |\n|---|---|---|\n| sie + er-form verb | she | Sie kommt aus Wien. |\n| sie + plural verb | they | Sie kommen aus Wien. |\n| Sie + plural verb | you (formal) | Sie kommen aus Wien. |\n## How to tell them apart\n- **sie ist / sie kommt / sie hat** (verb ends in -t or is ist/hat): one woman.\n- **sie sind / sie kommen / sie haben**: either \"they\" or the formal \"you\".\n- A capital **Sie** in the middle of a sentence is always the formal \"you\".\n- At the start of a sentence the capital letter is no help: \"Sie kommen aus Wien\" can be \"They come\" or \"You come\". Use the context.\n## Remember\n**ihr** is the informal plural \"you all\". **Sie** is the formal \"you\" for one person **or** many people."], ["7. er, sie, es for things", "In German, objects also have a gender, so you replace them with er, sie or es (not always \"it\").\n| Noun | Gender | Pronoun | Example |\n|---|---|---|---|\n| der Tisch | masculine | er | Der Tisch ist neu. **Er** ist groß. |\n| die Lampe | feminine | sie | Die Lampe ist alt. **Sie** ist schön. |\n| das Buch | neuter | es | Das Buch ist gut. **Es** ist teuer. |\n| die Bücher | plural | sie | Die Bücher sind neu. **Sie** sind gut. |\n## Questions and answers\n- Wo ist der Bahnhof? **Er** ist dort. = Where is the station? It is there.\n- Wie ist die Suppe? **Sie** ist heiß. = How is the soup? It is hot.\n## Careful\nDas Mädchen (the girl) is neuter, so grammar says **es**. In everyday speech many people say **sie**. At A1, learn the rule: the pronoun follows the article of the noun."], ["8. Pronoun + verb", "The verb ending changes with the pronoun.\n| | sein | haben | lernen | wohnen |\n|---|---|---|---|---|\n| ich | bin | habe | lerne | wohne |\n| du | bist | hast | lernst | wohnst |\n| er/sie/es | ist | hat | lernt | wohnt |\n| wir | sind | haben | lernen | wohnen |\n| ihr | seid | habt | lernt | wohnt |\n| sie/Sie | sind | haben | lernen | wohnen |\n## Rules\n- The verb is **always in position 2**: Ich lerne heute Deutsch. Heute lerne ich Deutsch.\n- Regular verb endings: **-e, -st, -t, -en, -t, -en**.\n- **sein** and **haben** are irregular. Learn them by heart.\n## Do not drop the pronoun\nIn Bengali or Hindi you can say only the verb. In German you need the pronoun: **Ich bin müde**, not only \"bin müde\"."], ["9. Dialogues", "## Dialogue 1: friends (du)\n- **Anna:** Hallo, ich bin Anna. Wie heißt du? = Hello, I am Anna. What is your name?\n- **Ben:** Hallo Anna, ich heiße Ben. = Hello Anna, my name is Ben.\n- **Anna:** Woher kommst du? = Where are you from?\n- **Ben:** Ich komme aus Hamburg. Und du? = I come from Hamburg. And you?\n- **Anna:** Ich komme aus Wien. Wir lernen beide Deutsch. = I come from Vienna. We both learn German.\n## Dialogue 2: strangers (Sie)\n- **Herr Keller:** Guten Tag. Wie heißen Sie? = Good day. What is your name?\n- **Frau Rao:** Ich heiße Rao. Und Sie? = My name is Rao. And you?\n- **Herr Keller:** Ich bin Keller. Sind Sie neu hier? = I am Keller. Are you new here?\n- **Frau Rao:** Ja, ich bin neu. = Yes, I am new.\n## Notice\nDialogue 1 uses **du** and **wir**. Dialogue 2 uses **Sie** with the plural verb forms (heißen, sind)."], ["10. Common mistakes", "- **Capital ich in the middle.** ✗ Heute bin Ich müde. ✓ Heute bin ich müde.\n- **Small sie for formal you.** ✗ Wie heißen sie? (to a stranger) ✓ Wie heißen **Sie**?\n- **du with a stranger.** ✗ Wie heißt du? (to a shop assistant) ✓ Wie heißen Sie?\n- **Mixing ihr and du.** ✗ Ihr bist müde. ✓ Ihr **seid** müde.\n- **er for a neuter noun.** ✗ Das Buch ist gut. Er ist neu. ✓ **Es** ist neu.\n- **Dropping the pronoun.** ✗ Bin Student. ✓ **Ich** bin Student.\n- **Wrong verb ending.** ✗ Er lernen. ✓ Er **lernt**. ✗ Wir lernt. ✓ Wir **lernen**.\n- **Thinking es is only \"it\".** Es is also used in Es ist kalt, Es regnet and Wie geht es dir?"], ["11. Exercises (with answers)", "## A. Fill in the pronoun\n1. ___ bin Prakash.\n2. Das ist Anna. ___ wohnt in Berlin.\n3. Mein Bruder und ich: ___ lernen Deutsch.\n4. Herr Müller, wie heißen ___?\n5. Kinder, wo seid ___?\n6. Das Buch ist neu. ___ ist gut.\n## B. Write the correct verb form\n1. Du ___ (sein) müde.\n2. Wir ___ (haben) Zeit.\n3. Ihr ___ (lernen) Deutsch.\n4. Sie ___ (wohnen, they) in Köln.\n5. Er ___ (haben) einen Hund.\n## C. du or Sie?\n1. You talk to your friend. 2. You talk to a bank clerk. 3. You talk to a child. 4. You talk to your teacher. 5. You talk to a taxi driver.\n## Answers\n- **A:** 1 Ich, 2 Sie, 3 wir, 4 Sie, 5 ihr, 6 Es\n- **B:** 1 bist, 2 haben, 3 lernt, 4 wohnen, 5 hat\n- **C:** 1 du, 2 Sie, 3 du, 4 Sie, 5 Sie"], ["12. Summary and self-check", "| Pronoun | English | Verb sein |\n|---|---|---|\n| ich | I | bin |\n| du | you (informal, one) | bist |\n| er / sie / es | he / she / it | ist |\n| wir | we | sind |\n| ihr | you (informal, many) | seid |\n| sie | they | sind |\n| Sie | you (formal) | sind |\n## Check yourself\n- I can say all nine pronouns without looking.\n- I know when to use **du** and when to use **Sie**.\n- I can tell **sie** (she), **sie** (they) and **Sie** (you) apart.\n- I use **er / sie / es** for things, following the noun's gender.\n- I never drop the pronoun and I never capitalize **ich** in the middle of a sentence.\n## Next topic\n**Verb Conjugation (Präsens)** builds directly on this: every pronoun gets its own verb ending."]];
/*BOOKDATA*/
const GSEC=["🌍 Big picture","📏 Core rules","🧩 Forms & tables","✍️ 20 examples","💬 Dialogues","🔊 Pronunciation & rhythm","⚠️ Common mistakes","🔀 Exceptions","🆚 Compare with your language","🧠 Memory tricks","📝 Exercise 1: fill the gaps","🔁 Exercise 2: translate","🛠️ Exercise 3: fix the errors","📖 Reading text","📚 Topic vocabulary (30 words)","❓ Question & answer drills","🗣️ Speaking prompts","✉️ Writing tasks","🎭 Role-plays","🧪 Mini test (10 questions)","📌 Cheat sheet","🔗 Links to other topics","🏁 Review & self-check","🚀 Next steps"];
const gKey=(i,s)=>"wf-g-"+L+"-"+i+"-"+s;
const gEsc=x=>x.replace(/[&<>]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;"}[c]));
function md(t){const ls=String(t).split("\n"),inl=x=>gEsc(x).replace(/\*\*(.+?)\*\*/g,"<b>$1</b>");let h="",inUl=false,rows=[];
const endUl=()=>{if(inUl){h+="</ul>";inUl=false}},endTb=()=>{if(rows.length){h+="<div style='overflow-x:auto'><table>"+rows.map((r,k)=>"<tr>"+r.map(c=>k?"<td>"+inl(c)+"</td>":"<th>"+inl(c)+"</th>").join("")+"</tr>").join("")+"</table></div>";rows=[]}};
for(const ln of ls){const x=ln.trim();
if(/^\|.*\|$/.test(x)){endUl();if(/^\|[\s:|-]+\|$/.test(x))continue;rows.push(x.slice(1,-1).split("|").map(c=>c.trim()));continue}
endTb();if(!x){endUl();continue}
const m=x.match(/^#{1,4}\s+(.*)/);if(m){endUl();h+="<h4>"+inl(m[1])+"</h4>";continue}
const b=x.match(/^[-*•]\s+(.*)/);if(b){if(!inUl){h+="<ul>";inUl=true}h+="<li>"+inl(b[1])+"</li>";continue}
endUl();h+="<p>"+inl(x)+"</p>"}
endUl();endTb();return h}
function gOpen(i){gt=i;gs=null;scrollTo(0,0);render()}
function gSec(s){gs=s;scrollTo(0,0);render()}
function gBack(){if(gs!==null)gs=null;else gt=null;scrollTo(0,0);render()}
function markDone(i,s){PR.gd=PR.gd||{};if(!PR.gd[i+"-"+s]){PR.gd[i+"-"+s]=1;save()}}
function gview(){const g=G[gt],bn=L=="bn",title=hx(bn?g[1]:g[0]),done=PR.gd||{},names=BOOK[gt]?BOOK[gt].map(p=>p[0]):GSEC;
if(gs===null){const n=names.filter((_,s)=>done[gt+"-"+s]).length;
return `<div class="card"><button class="btn alt" onclick="gBack()">←</button><h3 style="margin-top:12px">${gt+1}. ${title}</h3><div class="hint">${bn?g[3]:g[2]}</div><div class="bar" style="margin:12px 0 4px"><i style="width:${n*100/names.length}%"></i></div><div class="hint">${n}/${names.length} · ${BOOK[gt]?"📕 Written pages":"🤖 AI-written pages"}</div><div class="toc">${names.map((x,s)=>`<button class="li ${done[gt+"-"+s]?"on":""}" onclick="gSec(${s})"><b>${s+1}. ${x}</b></button>`).join("")}</div></div>`}
setTimeout(()=>gLoad(false),0);
return `<div class="card"><div class="row"><button class="btn alt" onclick="gBack()">📑</button><span class="hint">${gt+1}. ${title} · ${gs+1}/${names.length}</span><button class="btn alt" onclick="gLoad(true)">↻</button></div><h3 style="margin-top:12px">${names[gs]}</h3><div id="gbody" class="md" dir="auto">⏳</div><div class="row" style="margin-top:16px"><button class="btn alt" ${gs?"":"disabled"} onclick="gSec(${gs-1})">${T(UI.prev)}</button><button class="btn" ${gs<names.length-1?"":"disabled"} onclick="gSec(${gs+1})">${T(UI.next)}</button></div></div>`}
async function gLoad(force){const i=gt,s=gs,key=gKey(i,s),el=()=>document.getElementById("gbody"),live=()=>gt===i&&gs===s&&el();
if(i===null||s===null||!el())return;
if(BOOK[i]&&BOOK[i][s]){el().innerHTML=md(BOOK[i][s][1]);markDone(i,s);return}
if(force){try{localStorage.removeItem(key)}catch(e){}}else{try{const c=localStorage.getItem(key);if(c){el().innerHTML=md(c);markDone(i,s);return}}catch(e){}}
if(gBusy===key)return;
try{SAM=SAM||await(window.claude&&claude.use("sample"))}catch(e){}
if(!live())return;
if(!SAM){el().textContent="AI is unavailable here. Open this page in claude.ai and allow access.";return}
gBusy=key;el().textContent="⏳";
const g=G[i],ref=JSON.stringify({rule:g[2],table:g[4]});
const p=`You are an expert German teacher writing ONE page of a detailed, friendly A1 (CEFR) textbook, written in ${NAME[L]}. Topic: "${g[0]}". Page: "${GSEC[s]}". Reference facts from the app (stay consistent with them): ${ref}\n\nRules: about 600 words; German examples are always simple A1 German with a translation in ${NAME[L]}; use only simple markdown (## headings, - bullets, **bold**, and | tables); exercises must end with an "Answers" section; be accurate and say so when something has exceptions; do not repeat the other pages of this topic; no greeting or closing remarks.`;
try{const r=await SAM([{role:"user",content:p}],{cache:false,onText:({text})=>{if(live())el().innerHTML=md(text)}});
try{localStorage.setItem(key,r.text)}catch(e){}
if(live())el().innerHTML=md(r.text);markDone(i,s)}
catch(e){if(live())el().textContent="⚠ Something went wrong. Tap ↻ to try again."}
gBusy=null}
let XM=null;
const GQ=[["Choose the pronoun: ___ bin Prakash.",["ich","du","er","wir"],0],["___ wohnt in Berlin. (Anna)",["Er","Sie","Es","Ich"],1],["Which word do you use for a stranger (formal you)?",["du","ihr","Sie","er"],2],["Du ___ müde.",["bin","bist","ist","seid"],1],["Wir ___ Zeit.",["habe","hast","haben","hat"],2],["Er ___ einen Hund.",["habe","hat","haben","habt"],1],["Ihr ___ Freunde.",["sind","seid","bist","ist"],1],["In a German statement the verb is in position ___.",["1","2","3","last"],1],["Choose the correct sentence.",["Heute ich lerne Deutsch.","Heute lerne ich Deutsch.","Heute lerne Deutsch ich.","Ich heute lerne Deutsch."],1],["Which one is a yes/no question?",["Wo wohnst du?","Wohnst du in Berlin?","Du wohnst in Berlin.","Wie heißt du?"],1],["Plural of das Kind:",["die Kinde","die Kinder","die Kinds","die Kindes"],1],["Plural of das Auto:",["die Autos","die Auten","die Autoe","die Auter"],0],["Plural of der Apfel:",["die Apfels","die Äpfel","die Apfeln","die Apfelen"],1],["Ich habe ___ Hund. (der Hund, Akkusativ)",["ein","eine","einen","einem"],2],["Ich sehe ___ Mann. (der Mann, Akkusativ)",["der","den","dem","des"],1],["Negate the noun: Ich habe ___ Auto.",["nicht","kein","keine","nichts"],1],["Negate the verb: Ich komme ___.",["kein","nicht","keine","nie"],1],["___ Mutter ist Lehrerin. (my)",["Mein","Meine","Meiner","Meinen"],1],["Ich ___ gut schwimmen. (can)",["kann","kannst","können","könne"],0],["Wir ___ heute lernen. (must)",["muss","musst","müssen","müsst"],2],["Ich stehe um 7 Uhr ___. (aufstehen)",["auf","an","ein","mit"],0],["Imperative (du) of kommen:",["Kommst!","Komm!","Kommt!","Kommen!"],1],["The preposition mit takes which case?",["Nominativ","Akkusativ","Dativ","Genitiv"],2],["The preposition für takes which case?",["Nominativ","Akkusativ","Dativ","Genitiv"],1],["Which word means “but”?",["und","oder","aber","denn"],2],["Perfekt: Ich habe Deutsch ___.",["lerne","gelernt","lernt","lernen"],1],["Perfekt with movement: Ich ___ nach Berlin gefahren.",["habe","bin","hat","ist"],1],["Das Haus ist ___. (big)",["groß","große","großer","großes"],0],["“Es ist halb drei” means:",["2:30","3:30","3:00","2:00"],0],["Heute ist ___ 5. Dezember.",["der","die","das","den"],0],["German nouns are always written with a ___ first letter.",["small","capital","bold","italic"],1],["Wie geht ___ dir?",["er","sie","es","du"],2]];
const IRR=[["essen",["esse","isst","isst","essen","esst","essen"]],["sprechen",["spreche","sprichst","spricht","sprechen","sprecht","sprechen"]],["fahren",["fahre","fährst","fährt","fahren","fahrt","fahren"]],["sehen",["sehe","siehst","sieht","sehen","seht","sehen"]],["lesen",["lese","liest","liest","lesen","lest","lesen"]],["nehmen",["nehme","nimmst","nimmt","nehmen","nehmt","nehmen"]],["sein",["bin","bist","ist","sind","seid","sind"]],["haben",["habe","hast","hat","haben","habt","haben"]],["arbeiten",["arbeite","arbeitest","arbeitet","arbeiten","arbeitet","arbeiten"]]];
const VBX=IRR.concat(["lern","wohn","mach","komm","spiel","trink","koch","hör"].map(t=>[t+"en",["e","st","t","en","t","en"].map(e=>t+e)]));
const PD=["ich","du","er","wir","ihr","sie (they)"];
const rnd=a=>a[Math.floor(Math.random()*a.length)];
const gr=p=>p>=90?["A+","🏆"]:p>=80?["A","🎉"]:p>=70?["B+","👏"]:p>=60?["B","👍"]:p>=50?["C+","🙂"]:p>=40?["C","😐"]:p>=33?["D","😕"]:["F","💪"];
function mkExam(n){const N=n/2,used=new Set(),qs=[],pool=Object.entries(M).filter(e=>e[0]!="A–Z"&&e[0]!="Sätze").flatMap(e=>e[1]).filter(w=>!/^\d+$/.test(w[1]));
const add=(t,q,c,o)=>{if(used.has(q))return;o=sh([...new Set(o)]);if(o.length<2||!o.includes(c))return;used.add(q);qs.push({t,q,o,a:o.indexOf(c)})};
const cnt=t=>qs.filter(x=>x.t==t).length,gq=Math.min(GQ.length,Math.round(N*.2)),vb=Math.round(N*.25),ar=Math.round(N*.15);
sh(GQ).slice(0,gq).forEach(g=>add("grammar",g[0],g[1][g[2]],g[1]));
for(let t=0;cnt("verb")<vb&&t<300;t++){const v=rnd(VBX),k=Math.floor(Math.random()*6);add("verb",PD[k]+" ___ ("+v[0]+")",v[1][k],[v[1][k],...sh(v[1].filter(x=>x!==v[1][k])).slice(0,3)])}
const nouns=pool.filter(w=>/^(der|die|das) /.test(w[0]));
for(let t=0;cnt("article")<ar&&t<300;t++){const p=rnd(nouns);add("article","___ "+p[0].slice(4)+" ("+m(p)+")",p[0].slice(0,3),["der","die","das"])}
for(let t=0;qs.length<N&&t<2000;t++){const p=rnd(pool),oth=sh(pool.filter(w=>w!==p&&m(w)!==m(p)&&w[0]!==p[0])).slice(0,3);
if(Math.random()<.5)add("vocab",p[0],m(p),[m(p),...oth.map(m)]);else add("vocab",m(p),p[0],[p[0],...oth.map(w=>w[0])])}
return sh(qs)}
function exam(){return !XM?exStart():XM.d?exResult():exQ()}
function exStart(){const b=PR.exb||{},h=PR.exh||[];
return `<div class="card"><h3>🎓 ${Pl("exam")}</h3><div class="hint">MCQ · 2 ${Pl("marks")} / Q</div><div class="exs">${[50,100].map(n=>`<button class="li" onclick="exBegin(${n})"><b>${Pl("full")} ${n}</b><small>${n/2} Q${b[n]!=null?" · 🏆 "+b[n]+"/"+n:""}</small></button>`).join("")}</div></div>`+(h.length?`<div class="card"><h3>${Pl("result")}</h3><table>${h.map(r=>`<tr><td>${r.d}</td><td>${r.s}/${r.n}</td><td><b>${r.g}</b></td></tr>`).join("")}</table></div>`:"")}
function exBegin(n){XM={n,qs:mkExam(n),ans:[],i:0,d:false,t0:Date.now(),rev:false};scrollTo(0,0);render()}
function exQ(){const q=XM.qs[XM.i],N=XM.qs.length,sel=XM.ans[XM.i];
return `<div class="card"><div class="row"><span class="hint">Q ${XM.i+1}/${N} · ${XM.n} ${Pl("marks")}</span><span class="hint">${XM.ans.filter(x=>x!=null).length}/${N}</span></div><div class="bar" style="margin:8px 0 14px"><i style="width:${(XM.i+1)*100/N}%"></i></div><div class="de" style="font-size:1.5rem;margin-bottom:10px" dir="auto">${hx(q.q)}</div>${q.o.map((o,k)=>`<button class="opt ${sel===k?"sel":""}" dir="auto" onclick="exPick(${k})">${hx(o)}</button>`).join("")}<div class="row" style="margin-top:14px"><button class="btn alt" ${XM.i?"":"disabled"} onclick="exGo(-1)">${T(UI.prev)}</button>${XM.i<N-1?`<button class="btn" onclick="exGo(1)">${T(UI.next)}</button>`:`<button class="btn" onclick="exFinish()">${Pl("finish")}</button>`}</div></div>`}
function exPick(k){XM.ans[XM.i]=k;render()}
function exGo(d){XM.i=Math.max(0,Math.min(XM.qs.length-1,XM.i+d));scrollTo(0,0);render()}
function exFinish(){XM.d=true;XM.sc=XM.qs.reduce((a,q,i)=>a+(XM.ans[i]===q.a?2:0),0);XM.pct=XM.sc*100/XM.n;XM.g=gr(XM.pct);XM.tm=Math.round((Date.now()-XM.t0)/1000);
PR.exb=PR.exb||{};if(XM.sc>(PR.exb[XM.n]??-1))PR.exb[XM.n]=XM.sc;PR.exh=[{d:new Date().toLocaleDateString(),n:XM.n,s:XM.sc,g:XM.g[0]},...(PR.exh||[])].slice(0,8);save();scrollTo(0,0);render()}
function exResult(){const E=XM,ok=E.pct>=40,by={},NMx={vocab:"📚 Vocabulary",article:"🏷️ Articles",verb:"🔤 Verbs",grammar:"📖 Grammar"};
E.qs.forEach((q,i)=>{const b=by[q.t]=by[q.t]||[0,0];b[1]++;if(E.ans[i]===q.a)b[0]++});
const right=E.qs.filter((q,i)=>E.ans[i]===q.a).length,skip=E.qs.filter((q,i)=>E.ans[i]==null).length;
return `<div class="card" style="text-align:center"><h3>${Pl("result")}</h3><div class="hint">${Pl("grade")}</div><div class="gd">${E.g[0]}</div><div style="font-size:2rem">${E.g[1]} ${ok?"✅":"❌"}</div><div class="de">${E.sc} / ${E.n}</div><div class="hint">${Math.round(E.pct)}% · ✔ ${right} · ✖ ${E.qs.length-right-skip} · ⏭ ${skip} · ⏱ ${Math.floor(E.tm/60)}:${String(E.tm%60).padStart(2,"0")}</div><div class="bar" style="margin:12px 0"><i style="width:${E.pct}%"></i></div><table style="text-align:start">${Object.keys(by).map(k=>`<tr><td>${NMx[k]}</td><td>${by[k][0]*2}/${by[k][1]*2}</td></tr>`).join("")}</table><table style="margin-top:12px;font-size:.8rem"><tr><td>A+ 90–100</td><td>A 80–89</td><td>B+ 70–79</td><td>B 60–69</td></tr><tr><td>C+ 50–59</td><td>C 40–49</td><td>D 33–39</td><td>F &lt;33</td></tr></table><p><button class="btn" onclick="exBegin(${E.n})">${T(UI.again)}</button> <button class="btn alt" onclick="XM.rev=!XM.rev;render()">${Pl("review")}</button> <button class="btn alt" onclick="XM=null;render()">←</button></p></div>`+(E.rev?E.qs.map((q,i)=>`<div class="card"><div class="hint">Q${i+1} ${E.ans[i]===q.a?"✅ "+Pl("correct"):"❌ "+Pl("wrong")}</div><div class="de" style="font-size:1.2rem" dir="auto">${hx(q.q)}</div><div class="opt right" dir="auto">${hx(q.o[q.a])}</div>${E.ans[i]!=null&&E.ans[i]!==q.a?`<div class="opt wrong" dir="auto">${hx(q.o[E.ans[i]])}</div>`:""}</div>`).join(""):"")}
function render(){$("#pf").textContent=PR.av||"🙂";$("#lg").textContent="🌐 "+NM[li()];
$("#nav").innerHTML=[...T(UI.tabs).map((x,i)=>i==2?"🎓 "+Pl("exam"):x),"🤖 AI"].map((t,i)=>`<button class="${i==tab?'on':''}" onclick="tab=${i};flip=false;Q=null;render()"><b>${t.split(" ")[0]}</b><span>${t.slice(t.indexOf(" ")+1)}</span></button>`).join("");
const k=[tab,cat,L,Q?Q.i:"",tab==2?(XM?XM.i+"|"+XM.d:"s"):"",gt,gs].join();$("#app").className=k!=lastK?"fx":"";lastK=k;$("#app").innerHTML=[lessons,grammar,exam,quiz,ai,me][tab]()}
apply();setL(L);
addEventListener("pointerdown",e=>{const s=document.createElement("span");s.className="rip";s.style.left=e.clientX+"px";s.style.top=e.clientY+"px";document.body.appendChild(s);setTimeout(()=>s.remove(),800)});
addEventListener("pointermove",e=>{const t=e.target.closest&&e.target.closest(".card,.opt,nav button,.chips button,.btn");if(!t)return;const r=t.getBoundingClientRect();t.style.setProperty("--x",e.clientX-r.left+"px");t.style.setProperty("--y",e.clientY-r.top+"px")});
</script>
</body>
</html>
 
