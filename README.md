<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Imtihon va Oʻrganish</title>
<meta name="theme-color" content="#5b4bff"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-capable" content="yes">
<style>
:root{--bg:#f4f3ff;--card:#fff;--tx:#1b1a2e;--mut:#6b6a85;--pri:#5b4bff;--pri2:#9a5cff;--ok:#12a36b;--bad:#e5484d;--bd:#e4e2f5;--warn:#f5a524;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f0e1a;--card:#1a1930;--tx:#ecebff;--mut:#9d9bbd;--bd:#2c2a4a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f0e1a;--card:#1a1930;--tx:#ecebff;--mut:#9d9bbd;--bd:#2c2a4a;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.wrap{max-width:900px;margin:0 auto;padding:12px}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;border:0}
input,select,textarea{background:var(--bg);border:1px solid var(--bd);border-radius:10px;padding:7px 10px;width:100%}
textarea{resize:vertical}
.nav{display:flex;gap:6px;align-items:center;flex-wrap:wrap;padding-bottom:10px}
.nav .t{padding:6px 12px;border-radius:99px;background:var(--card);border:1px solid var(--bd);font-size:13px;font-weight:600;white-space:nowrap}
.nav .t.on{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff;border-color:transparent}
.b{padding:6px 12px;border-radius:10px;font-size:13px;font-weight:600}
.p{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff}
.g{background:var(--card);border:1px solid var(--bd)}
.g.fl{border-color:var(--warn);color:var(--warn)}.dn{color:var(--bad)}
button:disabled{opacity:.4;cursor:default}
.hero{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff;border-radius:20px;padding:20px;margin-bottom:12px}
.hero h1{margin:0 0 4px;font-size:clamp(20px,5vw,28px)}.hero p{margin:0;opacity:.9;font-size:14px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:14px;margin-bottom:12px}
.card h3{margin:0 0 8px;font-size:16px}
.mut{color:var(--mut)}small{color:var(--mut)}
.chips{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px}
.chip{padding:5px 11px;border-radius:99px;background:var(--bg);border:1px solid var(--bd);font-size:13px}
.chip.on{border-color:var(--pri);background:rgba(91,75,255,.15)}
.r2{display:flex;gap:8px;flex-wrap:wrap;align-items:end;margin-top:8px}
.r2 label{flex:1;min-width:90px;font-size:12px;color:var(--mut)}
.top{display:flex;justify-content:space-between;align-items:center;margin-bottom:6px}
.tm{font-variant-numeric:tabular-nums;font-weight:800;background:var(--card);border:1px solid var(--bd);padding:4px 12px;border-radius:10px}
.tm.low{color:var(--bad);border-color:var(--bad)}
.bar{height:5px;background:var(--bd);border-radius:9px;overflow:hidden;margin-bottom:10px}
.bar i{display:block;height:100%;background:linear-gradient(90deg,var(--pri),var(--pri2));transition:.3s}
.lay{display:grid;grid-template-columns:1fr 210px;gap:12px;align-items:start}
@media(max-width:720px){.lay{grid-template-columns:1fr}}
.q{font-size:17px;font-weight:600;margin:0 0 12px}
.opt{display:flex;gap:10px;align-items:center;width:100%;text-align:left;background:var(--bg);border:2px solid var(--bd);padding:9px 11px;border-radius:12px;margin-bottom:8px}
.opt span{min-width:26px;height:26px;border-radius:8px;background:var(--card);border:1px solid var(--bd);display:grid;place-items:center;font-weight:700;font-size:13px}
.opt.sel{border-color:var(--pri);background:rgba(91,75,255,.12)}
.opt.ok{border-color:var(--ok);background:rgba(18,163,107,.13)}
.opt.no{border-color:var(--bad);background:rgba(229,72,77,.12)}
.row{display:flex;gap:8px;flex-wrap:wrap;justify-content:space-between;margin-top:8px}
.grid{display:grid;grid-template-columns:repeat(6,1fr);gap:5px}
.n{aspect-ratio:1;border-radius:8px;background:var(--bg);border:1px solid var(--bd);font-size:12px}
.n.done{background:rgba(91,75,255,.18);border-color:var(--pri)}.n.fl{outline:2px solid var(--warn)}.n.cur{background:var(--pri);color:#fff}
.ex{margin:8px 0;padding:9px 11px;border-radius:10px;background:var(--bg);color:var(--mut);font-size:14px;white-space:pre-wrap}
.ring{width:120px;height:120px;border-radius:50%;margin:0 auto 8px;display:grid;place-items:center;font-size:26px;font-weight:800}
.ring b{width:92px;height:92px;border-radius:50%;background:var(--card);display:grid;place-items:center}
.hl{display:flex;justify-content:space-between;gap:8px;padding:7px 0;border-bottom:1px solid var(--bd);font-size:14px}
.tag{font-size:11px;font-weight:700;padding:1px 8px;border-radius:99px;background:var(--bg);border:1px solid var(--bd)}
.chat{min-height:200px}
.bub{padding:8px 11px;border-radius:14px;margin:6px 0;max-width:92%;white-space:pre-wrap;font-size:14px}
.bub.u{background:var(--pri);color:#fff;margin-left:auto}.bub.a{background:var(--card);border:1px solid var(--bd)}
pre{background:var(--bg);padding:8px;border-radius:8px;overflow-x:auto;white-space:pre;margin:6px 0;color:var(--tx)}
.toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--tx);color:var(--bg);padding:8px 16px;border-radius:99px;font-size:14px;z-index:9}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.5);display:grid;place-items:center;padding:20px;z-index:5}
.modal .card{max-width:340px;width:100%;margin:0}
.es{min-height:260px;margin:8px 0}
.seg{display:flex;gap:4px;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:4px;margin-bottom:12px}.seg button{flex:1;padding:7px 4px;border-radius:9px;background:transparent;font-size:13px;font-weight:600}.seg .on{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff}
.bar2{position:sticky;bottom:calc(8px + env(safe-area-inset-bottom,0px));display:flex;justify-content:space-between;align-items:center;background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:8px 12px;box-shadow:0 6px 20px rgba(0,0,0,.15);z-index:3}.qn{font-weight:800;color:var(--pri)}.vr{display:flex;gap:8px;align-items:center;margin-top:6px}.vr input[type=radio]{width:22px;height:22px;flex:none;accent-color:var(--ok)}.sw{display:flex;gap:6px;flex-wrap:wrap}
body{background:radial-gradient(1100px 480px at 8% -8%,rgba(91,75,255,.2),transparent),radial-gradient(800px 380px at 100% 0,rgba(154,92,255,.16),transparent),var(--bg);background-attachment:fixed}
.wrap{padding:0 14px 40px}
.nav{position:sticky;top:0;z-index:20;flex-wrap:nowrap;overflow-x:auto;scrollbar-width:none;margin:0 -14px 10px;padding:10px 14px;background:color-mix(in srgb,var(--bg) 78%,transparent);-webkit-backdrop-filter:blur(14px);backdrop-filter:blur(14px)}
.nav::-webkit-scrollbar{display:none}.nav .t{flex:none;padding:7px 14px}
.card{border-radius:20px;box-shadow:0 4px 18px rgba(60,50,140,.07)}
.hero{border-radius:26px;box-shadow:0 14px 34px rgba(91,75,255,.3);position:relative;overflow:hidden}.hero:after{content:"";position:absolute;right:-40px;top:-50px;width:170px;height:170px;border-radius:50%;background:rgba(255,255,255,.14)}
.b,.chip,.opt,.tile{transition:transform .12s,box-shadow .15s}.b:active,.chip:active,.opt:active,.tile:active{transform:scale(.97)}
.kp{display:flex;gap:10px;margin-top:14px;position:relative;z-index:1}.kp div{flex:1;background:rgba(255,255,255,.18);border-radius:14px;padding:8px 10px}.kp b{display:block;font-size:20px}.kp span{font-size:11px;opacity:.92}
.tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:10px;margin-bottom:12px}
.tile{background:var(--card);border:1px solid var(--bd);border-radius:18px;padding:14px;text-align:left;box-shadow:0 4px 14px rgba(60,50,140,.07)}.tile:hover{transform:translateY(-2px)}.tile i{font-style:normal;font-size:26px;display:block}.tile b{display:block;margin-top:4px}.tile small{display:block}
.sg{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-bottom:12px}.sc{background:var(--card);border:1px solid var(--bd);border-radius:18px;padding:14px;box-shadow:0 4px 14px rgba(60,50,140,.07)}.sc b{font-size:26px;display:block;background:linear-gradient(135deg,var(--pri),var(--pri2));-webkit-background-clip:text;background-clip:text;color:transparent}.sc span{font-size:12px;color:var(--mut)}
.cols{display:flex;align-items:flex-end;gap:4px;height:100px}.cols div{flex:1;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;gap:3px;height:100%;font-size:10px;color:var(--mut)}.cols i{width:100%;border-radius:6px 6px 2px 2px;background:linear-gradient(180deg,var(--pri2),var(--pri));min-height:3px}
.hb{margin:10px 0}.hl2{display:flex;justify-content:space-between;font-size:14px}.hb .tk{height:8px;background:var(--bd);border-radius:9px;overflow:hidden;margin-top:4px}.hb .tk i{display:block;height:100%;border-radius:9px}
.pill{font-weight:700;padding:2px 10px;border-radius:99px;font-size:12px;color:#fff;white-space:nowrap}
@keyframes up{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}#app>*{animation:up .3s both}
.chip{transition:.15s}.chip.on{box-shadow:0 2px 10px rgba(91,75,255,.25);font-weight:700}.sub-l{font-size:12px;font-weight:700;color:var(--mut);text-transform:uppercase;letter-spacing:.04em;margin:4px 0 6px;display:block}
.wk{display:flex;gap:6px}.wk div{flex:1;text-align:center;display:flex;flex-direction:column;align-items:center;gap:4px;font-size:11px;color:var(--mut)}.wk i{width:34px;height:34px;border-radius:50%;background:conic-gradient(var(--ok) calc(var(--p)*1%),var(--bd) 0);position:relative}.wk i:after{content:"";position:absolute;inset:5px;background:var(--card);border-radius:50%}.wk .td span{color:var(--pri);font-weight:800}
.tk2{display:flex;align-items:center;gap:10px;padding:10px 10px 10px 12px;margin-top:8px;border-radius:14px;background:var(--bg);border-left:5px solid var(--c)}.ck{width:30px;height:30px;border-radius:50%;border:2px solid var(--c);background:transparent;flex:none;color:#fff;font-weight:800}.ck.on{background:var(--c)}.tb{flex:1;min-width:0;cursor:pointer}.tb b{display:block}.dn2{text-decoration:line-through;opacity:.55}
.wt{display:flex;gap:8px;align-items:center;background:linear-gradient(135deg,#2b579a,#1e3f7a);color:#fff;border-radius:16px 16px 0 0;padding:8px 10px}.wt input{background:rgba(255,255,255,.16);border:0;color:#fff;font-weight:700;flex:1;min-width:0}.wt input::placeholder{color:#dbe6ff}.wt .mut{color:#dbe6ff;font-size:12px;white-space:nowrap}.wt .b{background:rgba(255,255,255,.18);border:0;color:#fff}
.rb{position:sticky;top:54px;z-index:10;display:flex;flex-wrap:wrap;gap:4px 8px;background:var(--card);border:1px solid var(--bd);border-top:0;padding:6px 8px;box-shadow:0 4px 12px rgba(0,0,0,.08)}
.g1{display:flex;gap:3px;align-items:center;padding-right:8px;border-right:1px solid var(--bd)}.g1:last-child{border:0}.g1 select{width:auto;padding:4px 6px;font-size:13px}
.tb2{min-width:32px;height:32px;padding:0 7px;border-radius:8px;background:transparent;font-size:14px;display:inline-flex;align-items:center;justify-content:center;position:relative}.tb2:hover{background:var(--bg)}.tb2:active{background:var(--bd)}
.clr input{position:absolute;inset:0;opacity:0;width:100%;height:100%;padding:0;border:0;cursor:pointer}
.desk{background:var(--bd);padding:18px 8px}
.paper{background:#fff;color:#1b1a2e;max-width:794px;min-height:900px;margin:0 auto;padding:44px 52px;box-shadow:0 2px 14px rgba(0,0,0,.18);outline:none;font:16px/1.6 Calibri,"Segoe UI",system-ui,sans-serif;border-radius:2px;word-wrap:break-word}
.paper h1{font-size:28px;color:#2b579a;margin:.4em 0}.paper h2{font-size:22px;color:#2b579a;margin:.5em 0}.paper h3{font-size:18px;color:#1e3f7a}.paper hr{border:0;border-top:1px solid #ccc}
@media(max-width:600px){.paper{padding:22px 18px;min-height:600px}}
.sb{position:sticky;bottom:0;display:flex;justify-content:space-between;align-items:center;background:#2b579a;color:#fff;font-size:12px;padding:5px 12px;border-radius:0 0 14px 14px}.sb .tb2{color:#fff;min-width:24px;height:24px}
.ng{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:12px}
.nc{background:var(--card);border:1px solid var(--bd);border-radius:16px;overflow:hidden;cursor:pointer;box-shadow:0 4px 14px rgba(60,50,140,.07);display:flex;flex-direction:column;transition:transform .15s}.nc:hover{transform:translateY(-2px)}
.np{padding:14px;border-top:5px solid #2b579a;flex:1}.np b{display:block}.np span{font-size:13px;color:var(--mut);display:block;margin-top:6px;max-height:60px;overflow:hidden}
.nf{display:flex;justify-content:space-between;align-items:center;padding:8px 12px;border-top:1px solid var(--bd)}
body{background:radial-gradient(1100px 480px at 8% -8%,color-mix(in srgb,var(--pri) 20%,transparent),transparent),radial-gradient(800px 380px at 100% 0,color-mix(in srgb,var(--pri2) 16%,transparent),transparent),var(--bg);background-attachment:fixed}
.hero{box-shadow:0 14px 34px color-mix(in srgb,var(--pri) 30%,transparent)}.chip.on{background:color-mix(in srgb,var(--pri) 15%,transparent)}.opt.sel{background:color-mix(in srgb,var(--pri) 12%,transparent)}.n.done{background:color-mix(in srgb,var(--pri) 18%,transparent)}
:root[data-theme="ocean"]{--bg:#eef7fb;--card:#fff;--tx:#0f2a3d;--mut:#5b7a8c;--pri:#0a84d6;--pri2:#19c3c9;--bd:#d3e8f2;color-scheme:light}
:root[data-theme="forest"]{--bg:#f1f7f1;--card:#fff;--tx:#172a1d;--mut:#5f7a66;--pri:#1f9d55;--pri2:#7cc242;--bd:#d9e8dc;color-scheme:light}
:root[data-theme="sunset"]{--bg:#fff6f0;--card:#fff;--tx:#2d1b14;--mut:#8a6b5e;--pri:#f4511e;--pri2:#ff9a3c;--bd:#f3dfd3;color-scheme:light}
:root[data-theme="rose"]{--bg:#fff1f5;--card:#fff;--tx:#33121f;--mut:#8f6577;--pri:#e0307a;--pri2:#ff6fa8;--bd:#f6d9e4;color-scheme:light}
:root[data-theme="midnight"]{--bg:#0b1020;--card:#141b33;--tx:#e8ecff;--mut:#98a2c8;--pri:#5b8cff;--pri2:#9b6bff;--bd:#263054;color-scheme:dark}
.th{display:grid;grid-template-columns:repeat(auto-fill,minmax(100px,1fr));gap:10px;margin-top:10px}.thc{background:var(--bg);border:2px solid var(--bd);border-radius:16px;padding:10px;display:flex;flex-direction:column;align-items:center;gap:6px;font-size:12px;font-weight:600}.thc i{width:100%;height:42px;border-radius:10px;border:1px solid var(--bd)}.thc.on{border-color:var(--pri);box-shadow:0 0 0 3px color-mix(in srgb,var(--pri) 22%,transparent)}
input:focus,select:focus,textarea:focus{outline:2px solid color-mix(in srgb,var(--pri) 55%,transparent);border-color:var(--pri)}
.b.p{box-shadow:0 6px 16px color-mix(in srgb,var(--pri) 35%,transparent)}.nav .t.on{box-shadow:0 6px 16px color-mix(in srgb,var(--pri) 40%,transparent)}
.tile i{width:46px;height:46px;border-radius:14px;display:grid;place-items:center;background:color-mix(in srgb,var(--pri) 13%,transparent);margin-bottom:6px}
.opt{border-radius:16px;padding:12px 14px}.hero h1{letter-spacing:-.02em}
.fc{perspective:1200px;margin:6px 0 12px;cursor:pointer}.fci{position:relative;min-height:330px;transition:transform .55s cubic-bezier(.2,.8,.2,1);transform-style:preserve-3d}.fc.fl .fci{transform:rotateY(180deg)}
.fcf,.fcb{position:absolute;inset:0;backface-visibility:hidden;-webkit-backface-visibility:hidden;border-radius:26px;padding:22px;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:8px;overflow:auto;box-shadow:0 14px 34px color-mix(in srgb,var(--pri) 24%,transparent)}
.fcf{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff}.fcf .b{background:rgba(255,255,255,.2);color:#fff;border:0}
.fcb{background:var(--card);border:1px solid var(--bd);transform:rotateY(180deg);justify-content:flex-start;padding-top:44px}
.fw{font-size:clamp(30px,9vw,46px);font-weight:800;letter-spacing:-.02em;word-break:break-word}.fp{font-size:18px;opacity:.92}.hint{opacity:.85;margin-top:6px;color:inherit}
.lvb{position:absolute;top:14px;right:14px;padding:3px 12px;border-radius:99px;background:rgba(255,255,255,.22);font-weight:800;font-size:12px}.fcb .lvb{background:color-mix(in srgb,var(--pri) 14%,transparent);color:var(--pri)}
.lvb.s{position:static;display:inline-block;background:color-mix(in srgb,var(--pri) 14%,transparent);color:var(--pri);padding:1px 9px}
.fcn{display:flex;gap:8px;justify-content:center;flex-wrap:wrap}.fpg{text-align:center;color:var(--mut);font-size:13px;margin:10px 0}
.ti{width:56px;height:56px;object-fit:cover;border-radius:12px;flex:none;cursor:zoom-in}.imgp img{max-width:100%;max-height:200px;border-radius:14px;display:block;margin:6px 0}
.tgp{position:absolute;top:100%;left:8px;z-index:30;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:10px;box-shadow:0 10px 30px rgba(0,0,0,.2)}.tg8{display:grid;grid-template-columns:repeat(8,22px);gap:3px;margin-bottom:6px}.tg8 i{width:22px;height:22px;border:1px solid var(--bd);border-radius:4px;display:block}.tg8 i.on{background:var(--pri);border-color:var(--pri)}
.paper table{border-collapse:collapse;width:100%}.paper td{border:1px solid #9aa3b5;padding:6px 10px}
.lb{position:fixed;inset:0;background:rgba(0,0,0,.84);display:grid;place-items:center;z-index:50;padding:14px}.lb img{max-width:100%;max-height:88vh;border-radius:14px}
input[type=range]{padding:0;accent-color:var(--pri)}
.mg{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:8px 0}.mc{perspective:700px;aspect-ratio:1/1.1;cursor:pointer}.mci{position:relative;width:100%;height:100%;transition:transform .4s;transform-style:preserve-3d}.mc.o .mci,.mc.d .mci{transform:rotateY(180deg)}
.mf,.mb{position:absolute;inset:0;backface-visibility:hidden;-webkit-backface-visibility:hidden;border-radius:16px;display:grid;place-items:center;text-align:center;padding:6px;font-weight:700;font-size:14px;word-break:break-word}
.mf{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff;font-size:28px;box-shadow:0 6px 16px color-mix(in srgb,var(--pri) 30%,transparent)}
.mb{background:var(--card);border:2px solid var(--bd);transform:rotateY(180deg)}.mb.w{color:var(--pri)}.mc.d .mb{border-color:var(--ok);background:color-mix(in srgb,var(--ok) 14%,var(--card))}
.gs{font-weight:700;font-size:13px;color:var(--mut)}.gq{font-size:20px;font-weight:700;text-align:center;margin:10px 0 16px;white-space:pre-wrap}
.lt{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin:12px 0}.lt button{width:44px;height:50px;border-radius:12px;background:var(--bg);border:2px solid var(--bd);font-size:22px;font-weight:800;text-transform:uppercase;box-shadow:0 3px 0 var(--bd)}.lt button:disabled{opacity:.3;box-shadow:none}.lt.sl button{background:var(--card)}.lt.sl button.f{border-color:var(--pri)}.lt.sl.good button{border-color:var(--ok);background:color-mix(in srgb,var(--ok) 16%,var(--card))}.lt.sl.bad button{border-color:var(--bad);animation:shk .4s}
@keyframes shk{25%{transform:translateX(-5px)}75%{transform:translateX(5px)}}
.bq{margin:10px 0 14px;padding:10px 14px;border-left:4px solid var(--pri);background:color-mix(in srgb,var(--pri) 8%,transparent);border-radius:0 12px 12px 0;font-style:italic;font-size:17px}
.tile .gb{margin-top:6px;font-weight:700;color:var(--pri)}.mo{display:grid;grid-template-columns:1fr 1fr;gap:8px}.mo .opt{margin:0}
.seg{overflow-x:auto;scrollbar-width:none}.seg::-webkit-scrollbar{display:none}.seg button{white-space:nowrap;flex:1 0 auto;padding:7px 10px}
.fc{max-width:340px;margin:6px auto 10px}.fci{min-height:240px}.fcf,.fcb{padding:14px;border-radius:20px;gap:6px}.fcb{padding-top:34px}.fw{font-size:clamp(24px,7vw,32px)}.fp{font-size:15px}.lvb{top:10px;right:10px;font-size:11px}.fcn .b{padding:5px 10px}
</style>
</head>
<body>
<div class="wrap"><div class="nav" id="nav"></div><div id="aw" class="card" style="display:none"><b id="at"></b><audio id="au" controls onerror="$('#at').
