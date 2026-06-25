<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" />
<title>SpaceX Ground Systems — Orbital Facility Map</title>

<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />

<script src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.9.0/d3.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/topojson/3.0.2/topojson.min.js"></script>

<style>
  :root{
    --bg:#04060c; --ink:#e8eef7; --ink-dim:#9fb0c6; --ink-faint:#5d6e86;
    --line:#16202f; --atmo:#2aa6d6;
    --op:#74e7ff; --op-glow:#1fb6e6;
    --con:#ffc14d; --con-glow:#e8930f;
    --pln:#b39bff; --pln-glow:#7a5bff;
    --gw:#5ef2a0; --gw-glow:#1fc77a;
    --panel:rgba(9,14,22,0.82); --panel-line:rgba(120,150,190,0.16);
    --chip:rgba(255,255,255,0.04);
  }
  *{box-sizing:border-box}
  html,body{height:100%}
  body{margin:0;background:
      radial-gradient(1200px 800px at 78% -10%, #0a1422 0%, transparent 60%),
      radial-gradient(900px 700px at 8% 110%, #0a1018 0%, transparent 55%), var(--bg);
    color:var(--ink);font-family:"Space Grotesk", ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    overflow:hidden;-webkit-font-smoothing:antialiased}

  #stage{position:fixed;inset:0}
  #stars,#globe{position:absolute;inset:0;width:100%;height:100%;display:block}
  #globe{touch-action:none;cursor:grab}
  #globe.dragging{cursor:grabbing}
  #globe.hot{cursor:pointer}

  .topbar{position:fixed;top:0;left:0;right:0;padding:18px 22px;display:flex;align-items:flex-start;
    justify-content:space-between;gap:16px;pointer-events:none;z-index:6}
  .brand{pointer-events:auto}
  .eyebrow{font-family:"JetBrains Mono",monospace;font-size:11px;letter-spacing:.34em;text-transform:uppercase;color:var(--ink-faint);margin:0 0 6px}
  .brand h1{margin:0;font-size:clamp(19px,2.4vw,28px);font-weight:600;letter-spacing:-.01em;line-height:1}
  .brand h1 b{color:var(--op);font-weight:700}
  .brand .sub{margin:7px 0 0;color:var(--ink-dim);font-size:13px;max-width:44ch;line-height:1.45}
  .counter{pointer-events:auto;text-align:right;font-family:"JetBrains Mono",monospace}
  .counter .n{font-size:clamp(26px,4vw,40px);font-weight:600;line-height:1;color:var(--ink)}
  .counter .l{font-size:10px;letter-spacing:.26em;text-transform:uppercase;color:var(--ink-faint);margin-top:6px}

  .legend{position:fixed;left:22px;bottom:22px;z-index:6;display:flex;flex-direction:column;gap:9px}
  .chip{display:flex;align-items:center;gap:9px;padding:8px 12px 8px 10px;background:var(--panel);
    border:1px solid var(--panel-line);border-radius:999px;color:var(--ink-dim);font-size:12px;cursor:pointer;
    user-select:none;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);
    transition:color .18s,border-color .18s,opacity .18s,transform .12s;font-family:"JetBrains Mono",monospace;letter-spacing:.02em}
  .chip:hover{transform:translateY(-1px)}
  .chip .dot{width:9px;height:9px;border-radius:50%;flex:0 0 auto;box-shadow:0 0 10px currentColor}
  .chip.op .dot{background:var(--op);color:var(--op)}
  .chip.con .dot{background:var(--con);color:var(--con)}
  .chip.pln .dot{background:var(--pln);color:var(--pln)}
  .chip.gw .dot{background:var(--gw);color:var(--gw)}
  .chip[aria-pressed="false"]{opacity:.38}
  .chip[aria-pressed="false"] .dot{box-shadow:none}
  .chip:focus-visible{outline:2px solid var(--op);outline-offset:2px}

  .hint{position:fixed;right:22px;bottom:96px;z-index:6;font-family:"JetBrains Mono",monospace;font-size:11px;
    color:var(--ink-faint);text-align:right;line-height:1.7;pointer-events:none}
  .hint kbd{font-family:inherit;background:var(--chip);border:1px solid var(--panel-line);border-radius:5px;padding:1px 6px;color:var(--ink-dim)}

  .zoomctl{position:fixed;right:22px;bottom:22px;z-index:6;display:flex;flex-direction:column;gap:7px}
  .zbtn{width:40px;height:40px;border-radius:10px;background:var(--panel);border:1px solid var(--panel-line);
    color:var(--ink-dim);cursor:pointer;display:grid;place-items:center;backdrop-filter:blur(10px);
    -webkit-backdrop-filter:blur(10px);transition:color .15s,border-color .15s,background .15s}
  .zbtn:hover{color:var(--ink);background:rgba(255,255,255,0.06)}
  .zbtn svg{width:18px;height:18px}
  .zbtn.home svg{width:16px;height:16px}

  .idx-btn{position:fixed;left:22px;z-index:6;pointer-events:auto;background:var(--panel);border:1px solid var(--panel-line);
    color:var(--ink-dim);border-radius:10px;padding:9px 13px;font-family:"JetBrains Mono",monospace;font-size:12px;cursor:pointer;
    backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);display:flex;align-items:center;gap:8px;transition:color .18s,border-color .18s}
  .idx-btn:hover{color:var(--ink)}
  .idx-btn svg{width:13px;height:13px}
  .index{position:fixed;left:22px;bottom:84px;width:300px;max-width:calc(100vw - 44px);z-index:7;background:var(--panel);
    border:1px solid var(--panel-line);border-radius:14px;backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
    display:flex;flex-direction:column;overflow:hidden;transform:translateX(calc(-100% - 30px));opacity:0;
    transition:transform .32s cubic-bezier(.2,.7,.2,1),opacity .25s}
  .index.open{transform:none;opacity:1}
  .index h2{margin:0;padding:14px 16px 10px;font-size:12px;letter-spacing:.22em;text-transform:uppercase;color:var(--ink-faint);
    font-family:"JetBrains Mono",monospace;border-bottom:1px solid var(--line)}
  .index .scroll{overflow-y:auto;padding:6px;max-height:54vh}
  .index .scroll::-webkit-scrollbar{width:8px}
  .index .scroll::-webkit-scrollbar-thumb{background:#1d2a3c;border-radius:8px}
  .ixhead{font-family:"JetBrains Mono",monospace;font-size:10px;letter-spacing:.2em;text-transform:uppercase;
    color:var(--ink-faint);padding:12px 11px 6px}
  .ix{display:flex;align-items:center;gap:11px;padding:9px 11px;border-radius:9px;cursor:pointer;transition:background .14s}
  .ix:hover{background:rgba(255,255,255,0.05)}
  .ix.active{background:rgba(116,231,255,0.10)}
  .ix .dot{width:8px;height:8px;border-radius:50%;flex:0 0 auto;box-shadow:0 0 8px currentColor}
  .ix .nm{font-size:13px;color:var(--ink);line-height:1.15}
  .ix .lo{font-size:11px;color:var(--ink-faint);margin-top:2px;font-family:"JetBrains Mono",monospace}
  .ix.hidden{display:none}

  .panel{position:fixed;top:0;right:0;bottom:0;width:404px;max-width:92vw;z-index:9;background:var(--panel);
    border-left:1px solid var(--panel-line);backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);
    transform:translateX(100%);transition:transform .42s cubic-bezier(.16,.8,.2,1);display:flex;flex-direction:column}
  .panel.open{transform:none}
  .panel .head{padding:24px 26px 16px;position:relative;border-bottom:1px solid var(--line)}
  .panel .close{position:absolute;top:18px;right:18px;width:34px;height:34px;border-radius:9px;background:var(--chip);
    border:1px solid var(--panel-line);color:var(--ink-dim);cursor:pointer;display:grid;place-items:center;transition:color .15s,background .15s;z-index:2}
  .panel .close:hover{color:var(--ink);background:rgba(255,255,255,0.08)}
  .panel .close svg{width:15px;height:15px}
  .badge{display:inline-flex;align-items:center;gap:7px;font-family:"JetBrains Mono",monospace;font-size:10.5px;
    letter-spacing:.16em;text-transform:uppercase;padding:5px 10px;border-radius:999px;border:1px solid currentColor;margin-bottom:13px}
  .badge .d{width:7px;height:7px;border-radius:50%;background:currentColor;box-shadow:0 0 8px currentColor}
  .badge.op{color:var(--op)} .badge.con{color:var(--con)} .badge.pln{color:var(--pln)} .badge.gw{color:var(--gw)}
  .panel .head h3{margin:0;font-size:23px;font-weight:600;letter-spacing:-.01em;line-height:1.08;padding-right:34px}
  .panel .head .place{margin:8px 0 0;color:var(--ink-dim);font-size:13px;font-family:"JetBrains Mono",monospace}
  .panel .body{padding:0 0 30px;overflow-y:auto}
  .panel .body::-webkit-scrollbar{width:8px}
  .panel .body::-webkit-scrollbar-thumb{background:#1d2a3c;border-radius:8px}

  .media{padding:18px 26px 6px}
  .hero{position:relative;aspect-ratio:16/10;border-radius:12px;overflow:hidden;background:#0c1622;border:1px solid var(--line)}
  .hero img{width:100%;height:100%;object-fit:cover;display:block}
  .hero.noimg::after{content:"Image unavailable";position:absolute;inset:0;display:grid;place-items:center;color:var(--ink-faint);font-family:"JetBrains Mono",monospace;font-size:12px}
  .cap{margin:7px 2px 0;font-size:10.5px;color:var(--ink-faint);font-family:"JetBrains Mono",monospace}
  .cap a{color:var(--ink-faint);text-decoration:none;border-bottom:1px dotted var(--ink-faint)}
  .cap a:hover{color:var(--ink-dim)}
  .thumbs{display:flex;gap:7px;margin-top:9px}
  .thumb{width:58px;height:40px;border-radius:7px;overflow:hidden;cursor:pointer;border:1.5px solid transparent;opacity:.6;
    transition:opacity .15s,border-color .15s;background:#0c1622;flex:0 0 auto}
  .thumb img{width:100%;height:100%;object-fit:cover;display:block}
  .thumb:hover{opacity:.9}
  .thumb.active{opacity:1;border-color:var(--op)}
  .vid{margin-top:14px;position:relative;aspect-ratio:16/9;border-radius:12px;overflow:hidden;background:#0c1622;border:1px solid var(--line)}
  .vid iframe{width:100%;height:100%;border:0;display:block}
  .playcard{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;height:100%;text-decoration:none;
    color:var(--ink-dim);background:radial-gradient(420px 200px at 50% 30%, rgba(42,166,214,0.16), transparent 70%)}
  .playcard:hover{color:var(--ink)}
  .playcard .pbtn{width:52px;height:52px;border-radius:50%;display:grid;place-items:center;background:rgba(116,231,255,0.14);
    border:1px solid var(--op);box-shadow:0 0 22px rgba(31,182,230,0.35)}
  .playcard .pbtn svg{width:20px;height:20px;color:var(--op);margin-left:3px}
  .playcard .pl{font-size:12.5px;font-family:"JetBrains Mono",monospace;letter-spacing:.02em}
  .vlabel{font-family:"JetBrains Mono",monospace;font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-faint);margin:16px 2px 0}

  .txt{padding:18px 26px 0}
  .row{margin-bottom:20px}
  .row .k{font-family:"JetBrains Mono",monospace;font-size:10.5px;letter-spacing:.2em;text-transform:uppercase;color:var(--ink-faint);
    margin-bottom:8px;display:flex;align-items:center;gap:8px}
  .row .k::before{content:"";width:14px;height:1px;background:var(--ink-faint);opacity:.6}
  .row .v{font-size:14.5px;line-height:1.6;color:var(--ink)}
  .row.tl .v{color:var(--ink-dim)}
  .facts{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:9px}
  .facts li{font-size:13.5px;line-height:1.5;color:var(--ink-dim);padding-left:18px;position:relative}
  .facts li::before{content:"";position:absolute;left:2px;top:8px;width:6px;height:6px;border-radius:50%;background:var(--op);box-shadow:0 0 7px var(--op-glow)}
  .coord{margin:0 26px;font-family:"JetBrains Mono",monospace;font-size:12px;color:var(--ink-faint);border-top:1px solid var(--line);
    padding-top:16px;display:flex;justify-content:space-between;gap:10px}

  .tip{position:fixed;z-index:8;pointer-events:none;transform:translate(-50%,calc(-100% - 14px));background:var(--panel);
    border:1px solid var(--panel-line);border-radius:9px;padding:8px 11px;font-size:12.5px;color:var(--ink);white-space:nowrap;
    backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);opacity:0;transition:opacity .12s;box-shadow:0 8px 30px rgba(0,0,0,.5)}
  .tip.show{opacity:1}
  .tip .t2{font-family:"JetBrains Mono",monospace;font-size:10.5px;color:var(--ink-faint);margin-top:2px}

  .overlay{position:fixed;inset:0;z-index:20;display:grid;place-items:center;background:var(--bg);transition:opacity .5s;text-align:center;padding:24px}
  .overlay.hide{opacity:0;pointer-events:none}
  .loader{display:flex;flex-direction:column;align-items:center;gap:18px}
  .ring{width:46px;height:46px;border-radius:50%;border:2px solid #16263a;border-top-color:var(--op);animation:spin 1s linear infinite}
  @keyframes spin{to{transform:rotate(360deg)}}
  .overlay .ld{font-family:"JetBrains Mono",monospace;font-size:12px;letter-spacing:.18em;color:var(--ink-faint);text-transform:uppercase}
  .overlay .err{max-width:46ch}
  .overlay .err h4{margin:0 0 10px;font-size:18px}
  .overlay .err p{color:var(--ink-dim);font-size:14px;line-height:1.6;margin:0 0 14px}
  .overlay .err button{background:var(--op);color:#04121a;border:0;border-radius:9px;padding:10px 18px;font-weight:600;cursor:pointer;font-family:inherit;font-size:14px}

  .notice{position:fixed;top:18px;left:50%;transform:translateX(-50%);z-index:7;background:rgba(232,147,15,0.12);
    border:1px solid rgba(255,193,77,0.35);color:#ffd584;padding:8px 14px;border-radius:999px;font-family:"JetBrains Mono",monospace;
    font-size:11.5px;backdrop-filter:blur(8px);display:none}

  @media (max-width:720px){
    .brand .sub{display:none}
    .counter .n{font-size:30px}
    .panel{top:auto;left:0;right:0;bottom:0;width:100%;max-width:100%;height:82vh;border-left:0;border-top:1px solid var(--panel-line);
      border-radius:18px 18px 0 0;transform:translateY(100%)}
    .panel.open{transform:none}
    .index{top:auto;bottom:124px;left:12px;right:12px;width:auto;transform:translateY(calc(100% + 160px))}
    .index.open{transform:none}
    .index .scroll{max-height:42vh}
    .idx-btn{top:auto !important;bottom:72px;left:12px}
    .legend{left:12px;bottom:120px;flex-direction:row;flex-wrap:wrap}
    .hint{display:none}
    .zoomctl{right:12px;bottom:72px}
    .topbar{padding:14px 14px}
  }
  @media (prefers-reduced-motion:reduce){ *{transition-duration:.01ms !important} .ring{animation:none} }
</style>
</head>
<body>
  <div id="stage"><canvas id="stars"></canvas><canvas id="globe"></canvas></div>
  <div class="notice" id="notice">Coastlines offline — showing facility beacons only</div>

  <header class="topbar">
    <div class="brand">
      <p class="eyebrow">Ground Systems · Earth</p>
      <h1><b>SpaceX</b> Infrastructure Map</h1>
      <p class="sub">Launch, production, test, and operations sites, plus a sample of the Starlink gateway network. Drag to spin; scroll, pinch, the buttons, or double-click to zoom.</p>
    </div>
    <div class="counter"><div class="n" id="siteCount">0</div><div class="l">Sites Shown</div></div>
  </header>

  <button class="idx-btn" id="idxBtn" aria-expanded="false">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="4" y1="6" x2="20" y2="6"/><line x1="4" y1="12" x2="20" y2="12"/><line x1="4" y1="18" x2="20" y2="18"/></svg>
    Site Index
  </button>

  <aside class="index" id="index" aria-hidden="true">
    <h2>Facility Index</h2>
    <div class="scroll" id="idxList"></div>
  </aside>

  <div class="legend" id="legend">
    <button class="chip op"  data-status="operational"  aria-pressed="true">Operational <span class="dot"></span></button>
    <button class="chip con" data-status="construction" aria-pressed="true">Building <span class="dot"></span></button>
    <button class="chip pln" data-status="planned"      aria-pressed="true">Planned <span class="dot"></span></button>
    <button class="chip gw"  data-status="gateway"      aria-pressed="true">Starlink Gateway <span class="dot"></span></button>
  </div>

  <div class="hint">
    <div><kbd>drag</kbd> rotate · <kbd>dbl-click</kbd> zoom in</div>
    <div><kbd>scroll</kbd> / <kbd>pinch</kbd> zoom</div>
  </div>

  <div class="zoomctl">
    <button class="zbtn" id="zin" aria-label="Zoom in"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg></button>
    <button class="zbtn" id="zout" aria-label="Zoom out"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="5" y1="12" x2="19" y2="12"/></svg></button>
    <button class="zbtn home" id="zhome" aria-label="Reset view"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 11l9-8 9 8"/><path d="M5 10v10h14V10"/></svg></button>
  </div>

  <div class="tip" id="tip"></div>

  <aside class="panel" id="panel" aria-hidden="true">
    <div class="head">
      <button class="close" id="closeBtn" aria-label="Close">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="6" y1="6" x2="18" y2="18"/><line x1="18" y1="6" x2="6" y2="18"/></svg>
      </button>
      <div id="pBadge"></div><h3 id="pName"></h3><p class="place" id="pPlace"></p>
    </div>
    <div class="body" id="pBody"></div>
  </aside>

  <div class="overlay" id="overlay">
    <div class="loader" id="loader"><div class="ring"></div><div class="ld" id="loadMsg">Acquiring world geometry…</div></div>
  </div>

<script>
"use strict";
(function(){
  const CC0="SpaceX / Wikimedia Commons (CC0)", WC="Wikimedia Commons";

  // ---- core SpaceX facilities (photos only where a genuine site image exists) ----
  const CORE=[
    { id:"starbase", name:"Starbase", place:"Boca Chica, Texas", lon:-97.156, lat:25.997, status:"operational", tier:1, group:0, type:"HQ · Launch · Production",
      use:"SpaceX headquarters and the primary build, test, and launch complex for the Starship and Super Heavy vehicle. Combines a spaceport, the Starfactory production plant, and a highway test site.",
      timeline:"Operational since 2019 and expanding continuously. The new Texas Gigabay integration tower is under construction, targeted for completion by the end of 2026.",
      facts:["Company headquarters and now an incorporated Texas city","Starfactory (~$164M) largely complete; a ~$250M, 380 ft Gigabay rising beside it","Two orbital Starship pads with 'Mechazilla' catch towers","Build ambition of up to ~1,000 Starships per year at full scale"],
      media:{ images:[
        {file:"Starship & Moonset.jpg", credit:WC},
        {file:"SpaceX Starbase ground tracking station in Boca Chica, Texas.jpg", credit:"Jenny Hautmann / Wikimedia Commons (CC BY-SA 4.0)"},
        {file:"Starbase.jpg", credit:WC} ],
        video:{ id:"aFqjoCbZ4ik", title:"Inside Starfactory with Elon Musk — SpaceX" } } },

    { id:"hawthorne", name:"Hawthorne", place:"1 Rocket Rd, California", lon:-118.328, lat:33.921, status:"operational", tier:1, group:0, type:"Engineering · Manufacturing",
      use:"The original headquarters and main factory: Falcon 9, Falcon Heavy, Dragon, and Merlin engines are designed and built here, and one of SpaceX's primary mission control rooms sits on site.",
      timeline:"Operational since 2007; remains the company's core Falcon/Dragon production and engineering hub.",
      facts:["Vertically integrated campus in the Los Angeles area","Builds Falcon stages, Dragon capsules, and Merlin engines","Houses a primary launch / mission control center"],
      media:{ images:[
        {file:"SpaceX Headquarters, Hawthorne, CA.jpg", credit:WC},
        {file:"American flag hangs in SpaceX headquarters in Hawthorne.jpg", credit:CC0},
        {file:"SpaceX factory Merlin engine.jpg", credit:WC} ],
        video:{ query:"SpaceX Hawthorne factory tour" } } },

    { id:"mcgregor", name:"McGregor Test Facility", place:"McGregor, Texas", lon:-97.466, lat:31.402, status:"operational", tier:1, group:0, type:"Propulsion Test",
      use:"SpaceX's main engine and stage test site. Effectively every Merlin and Raptor engine is hot-fired here, along with stage-level acceptance testing, before flight.",
      timeline:"Operational since 2003 on a former Beal Aerospace site; expanded steadily with new Raptor test stands.",
      facts:["Acceptance-fires Merlin and Raptor engines before flight","Multiple vertical and horizontal test stands","Historically also ran early Grasshopper hop tests"],
      media:{ images:[ {file:"2008 SpaceX's Rocket Development facility, McGregor, TX.jpg", credit:CC0} ],
        video:{ query:"SpaceX McGregor Raptor engine test fire" } } },

    { id:"slc40", name:"Cape Canaveral SLC-40", place:"Cape Canaveral SFS, Florida", lon:-80.577, lat:28.562, status:"operational", tier:1, group:0, type:"Falcon 9 Launch",
      use:"A high-cadence Falcon 9 pad carrying the bulk of Starlink, commercial, and government missions from the East Coast, with a crew access tower and an adjacent booster landing zone.",
      timeline:"Leased in 2007, first Falcon 9 flight in 2010; now one of the busiest launch pads in the world, with over 330 launches.",
      facts:["Workhorse pad for East Coast Falcon 9 flights","Crew access tower added; new Landing Zone 40 alongside","Former Titan rocket complex ('Slick Forty')"],
      media:{ images:[ {file:"CCAFS LC40 Falcon 9 C2plus.jpg", credit:"NASA / Wikimedia Commons"} ],
        video:{ query:"SpaceX Falcon 9 launch SLC-40 Cape Canaveral" } } },

    { id:"lc39a", name:"Kennedy LC-39A", place:"Kennedy Space Center, Florida", lon:-80.604, lat:28.608, status:"operational", tier:1, group:0, type:"Falcon · Starship Launch",
      use:"The historic Apollo and Shuttle pad, now flying Falcon 9, Falcon Heavy, and Crew Dragon. A dedicated Starship launch pad is being added alongside.",
      timeline:"Leased by SpaceX in 2014, flying since 2017. The new Starship launch pad here is targeted to be completed in 2026.",
      facts:["Launched Apollo 11 and most Space Shuttle missions","Only U.S. pad currently flying Falcon Heavy and Crew Dragon","Starship pad construction largely complete as of 2026"],
      media:{ images:[ {file:"Air Force, SpaceX ready to launch first Falcon Heavy (2002221608).jpg", credit:CC0} ],
        video:{ query:"SpaceX Falcon Heavy LC-39A launch" } } },

    { id:"robertsrd", name:"Gigabay Florida (Roberts Road)", place:"Kennedy Space Center, Florida", lon:-80.655, lat:28.572, status:"construction", tier:1, group:0, type:"Production · Integration",
      use:"A new 380 ft Starship integration tower (Florida Gigabay) beside SpaceX's HangarX, with a co-located Starship factory planned to follow so vehicles can be built and refurbished on the Space Coast.",
      timeline:"Under construction; targeted operational by the end of 2026 (FAA filings cite roughly August 2026). Early Florida Starships will be barged from Texas until local production starts.",
      facts:["~815,000 sq ft of workspace; 24 integration work cells","Built to handle vehicles up to 81 m (266 ft) tall","Part of SpaceX's dual-coast Starship strategy"],
      media:{ images:[], video:{ query:"SpaceX Gigabay Florida Roberts Road construction" } } },

    { id:"slc37", name:"Cape Canaveral SLC-37", place:"Cape Canaveral SFS, Florida", lon:-80.564, lat:28.532, status:"planned", tier:2, group:0, type:"Future Starship Launch",
      use:"The former Delta IV complex, slated to host two planned Starship launch pads to raise Florida's launch cadence.",
      timeline:"In planning and early site evaluation; construction expected around 2026–2027, pending environmental reviews. The FAA has studied up to 44 Starship operations per year from Florida.",
      facts:["Two Starship pads planned on the old Delta IV site","Adds redundancy to LC-39A for Florida Starship flights","Subject to ongoing Environmental Impact Statement review"],
      media:{ images:[], video:{ query:"SpaceX SLC-37 Starship Cape Canaveral" } } },

    { id:"slc4e", name:"Vandenberg SLC-4E", place:"Vandenberg SFB, California", lon:-120.611, lat:34.632, status:"operational", tier:1, group:0, type:"Falcon 9 Launch",
      use:"SpaceX's main West Coast pad, used to reach polar and Sun-synchronous orbits that aren't accessible from Florida — heavily used for Starlink and reconnaissance payloads.",
      timeline:"Broke ground in 2011, operational since 2013; includes a landing zone for returning boosters.",
      facts:["Primary U.S. pad for polar / Sun-synchronous launches","Includes a West Coast booster landing zone","Former Titan complex"],
      media:{ images:[ {file:"2016 Falcon 9 at Vandenberg Air Force Base.jpg", credit:CC0} ],
        video:{ query:"SpaceX Falcon 9 Vandenberg SLC-4E launch" } } },

    { id:"slc6", name:"Vandenberg SLC-6", place:"Vandenberg SFB, California", lon:-120.626, lat:34.581, status:"construction", tier:2, group:0, type:"Future Falcon Launch",
      use:"A second West Coast pad being converted from the old Delta IV / Space Shuttle complex to fly Falcon 9 and, later, Falcon Heavy.",
      timeline:"Leased to SpaceX in 2023; legacy infrastructure is being demolished and reconfigured, with Falcon 9 targeted from ~2025 and Falcon Heavy from ~2026.",
      facts:["Adds Falcon Heavy capability on the West Coast","Reuses the cancelled Shuttle West Coast pad","Roughly doubles SpaceX's Vandenberg throughput"],
      media:{ images:[], video:{ query:"SpaceX Vandenberg SLC-6 Falcon construction" } } },

    { id:"redmond", name:"Redmond Satellite Plant", place:"Redmond, Washington", lon:-122.054, lat:47.689, status:"operational", tier:1, group:0, type:"Starlink Manufacturing",
      use:"The design and mass-production center for Starlink satellites, plus constellation R&D and on-orbit control of the network.",
      timeline:"Opened in 2015 and expanded across multiple buildings; builds the satellites that make up the Starlink constellation.",
      facts:["Primary Starlink satellite manufacturing site","Hosts constellation operations and R&D","Production scaled to dozens of satellites per week"],
      media:{ images:[], video:{ query:"SpaceX Starlink satellite factory Redmond" } } },

    { id:"bastrop", name:"Bastrop (Starlink + Chips)", place:"Bastrop, Texas", lon:-97.398, lat:30.180, status:"operational", tier:2, group:0, type:"User Terminals · Semiconductors",
      use:"Builds Starlink user terminals (the dishes) and runs a growing semiconductor / advanced-packaging R&D operation for terminal and satellite electronics.",
      timeline:"Opened December 2023; produced its first million terminals within nine months. A ~$280M semiconductor expansion was announced in 2025.",
      facts:["~1M sq ft user-terminal factory","Projected among the largest U.S. PCB manufacturing sites","Adjacent to The Boring Company's Bastrop site"],
      media:{ images:[], video:{ query:"SpaceX Starlink Bastrop Texas factory" } } },

    { id:"irvine", name:"Irvine Design Office", place:"Irvine, California", lon:-117.854, lat:33.677, status:"operational", tier:2, group:0, type:"Chip · RF Engineering",
      use:"An engineering office focused on satellite signal processing and custom RF / ASIC chip design for the Starlink program.",
      timeline:"Operational since 2016, supporting Starlink user-equipment and silicon development.",
      facts:["Signal-processing and RFIC / ASIC design","Supports Starlink user-terminal electronics"],
      media:{ images:[], video:{ query:"SpaceX Starlink user terminal engineering" } } },

    { id:"dc", name:"Washington D.C. Office", place:"Washington, D.C.", lon:-77.030, lat:38.900, status:"operational", tier:2, group:0, type:"Government Affairs",
      use:"SpaceX's policy, licensing, and government-relations office, handling federal agencies and spectrum / launch regulatory matters.",
      timeline:"Long-standing office supporting regulatory and government business.",
      facts:["Government relations and regulatory affairs","Coordinates launch licensing and spectrum policy"],
      media:{ images:[], video:{ query:"SpaceX government regulatory affairs FAA" } } },

    { id:"portcanaveral", name:"Port Canaveral Operations", place:"Port Canaveral, Florida", lon:-80.618, lat:28.408, status:"operational", tier:2, group:0, type:"Recovery · Droneship",
      use:"East Coast recovery hub: droneships dock here with landed boosters, and recovered hardware and Dragon capsules are processed.",
      timeline:"In use since the mid-2010s as Falcon booster recovery matured.",
      facts:["Homeport for East Coast droneship operations","Booster offload and fairing / Dragon recovery","Supports rapid booster turnaround"],
      media:{ images:[ {file:"SpaceX ASDS moving into position for CRS-7 launch (18610429514).png", credit:CC0} ],
        video:{ query:"SpaceX droneship Port Canaveral booster recovery" } } },

    { id:"longbeach", name:"Port of Long Beach Operations", place:"San Pedro / Long Beach, California", lon:-118.272, lat:33.742, status:"operational", tier:2, group:0, type:"Recovery · Droneship",
      use:"West Coast counterpart to Port Canaveral: droneship homeport and recovery base for boosters landing in the Pacific.",
      timeline:"In use since the mid-2010s for West Coast Falcon recoveries.",
      facts:["West Coast droneship homeport ('Of Course I Still Love You')","Booster and hardware recovery for Vandenberg flights"],
      media:{ images:[ {file:"Of Course I Still Love You.jpg", credit:WC} ],
        video:{ query:"SpaceX droneship Port of Long Beach booster" } } }
  ];

  // ---- Starlink gateways: a representative sample of the ~150-station global network ----
  // coordinates are town/site level (per public regulatory filings)
  const GW_RAW=[
    ["Merrillan Gateway","Merrillan, Wisconsin, USA",44.452,-90.838],
    ["Vernon Gateway","Vernon, Utah, USA",40.090,-112.433],
    ["Punta Gorda Gateway","Punta Gorda, Florida, USA",26.929,-82.050],
    ["Roll Gateway","Roll, Arizona, USA",32.760,-113.980],
    ["Conrad Gateway","Conrad, Montana, USA",48.170,-111.945],
    ["North Bend Gateway","North Bend, Washington, USA",47.495,-121.788],
    ["St. John's Gateway","St. John's, Newfoundland, Canada",47.561,-52.712],
    ["Goonhilly Gateway","The Lizard, Cornwall, United Kingdom",50.048,-5.182],
    ["Whangārei Gateway","Whangārei, New Zealand",-35.725,174.323],
    ["Awarua Gateway","Awarua, New Zealand",-46.533,168.400],
    ["Tom Price Gateway","Tom Price, Western Australia",-22.694,117.793],
    ["Ceduna Gateway","Ceduna, South Australia",-32.126,133.700],
    ["Santiago Gateway","Santiago region, Chile",-33.450,-70.667],
    ["Lagos Gateway","Lagos region, Nigeria",6.524,3.379]
  ];
  const GW = GW_RAW.map((g,i)=>({
    id:"gw-"+i, name:g[0], place:g[1], lat:g[2], lon:g[3], status:"gateway", tier:2, group:1, type:"Starlink Gateway",
    use:"A Starlink gateway (ground station): an antenna farm that links overhead Starlink satellites to terrestrial fiber, routing user traffic to and from the wider internet.",
    timeline:"Part of the operational Starlink ground network — roughly 150 gateways worldwide as of 2026.",
    facts:["Bridges the satellite constellation to the fiber backbone","Sited for fiber access, coverage, and regulatory approval","Shown as a representative sample; newer laser-linked satellites reduce gateway dependence","Coordinates are approximate (town / site level)"],
    media:{ images:[], video:{ query:"Starlink gateway ground station "+g[1] } }
  }));

  const FAC = CORE.concat(GW);

  const STATUS_META = {
    operational:  { label:"Operational",       core:"#74e7ff", glow:"#1fb6e6", cls:"op"  },
    construction: { label:"Under Construction", core:"#ffc14d", glow:"#e8930f", cls:"con" },
    planned:      { label:"Planned",            core:"#b39bff", glow:"#7a5bff", cls:"pln" },
    gateway:      { label:"Starlink Gateway",   core:"#5ef2a0", glow:"#1fc77a", cls:"gw"  }
  };

  function thumbURL(file,w){ return "https://commons.wikimedia.org/wiki/Special:FilePath/"+encodeURIComponent(file)+"?width="+(w||1000); }
  function pageURL(file){ return "https://commons.wikimedia.org/wiki/File:"+encodeURIComponent(file); }

  const starsCanvas=document.getElementById("stars");
  const canvas=document.getElementById("globe"), ctx=canvas.getContext("2d");
  const sctx=starsCanvas.getContext("2d");
  const tip=document.getElementById("tip"), panel=document.getElementById("panel");
  const overlay=document.getElementById("overlay"), loader=document.getElementById("loader"), loadMsg=document.getElementById("loadMsg");
  const notice=document.getElementById("notice");
  const idxBtn=document.getElementById("idxBtn"), index=document.getElementById("index"), idxList=document.getElementById("idxList");
  const legend=document.getElementById("legend"), brand=document.querySelector(".brand"), siteCount=document.getElementById("siteCount");
  const reduceMotion=window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  let W=0,H=0,dpr=1,baseScale=1, land=null, projection, path;
  const graticule=d3.geoGraticule10();
  let rotation=[98,-34,0], velocity=[-0.05,0], lastInteract=0;
  let zoom=1; const ZOOM_MIN=0.85, ZOOM_MAX=120;
  let selected=null, hovered=null;
  const active={operational:true,construction:true,planned:true,gateway:true};
  const projCache=new Map();
  let tween=null;
  const pointers=new Map(); let dragging=false,lastX=0,lastY=0,moved=0,pinch=null;

  function updateCount(){ siteCount.textContent = FAC.filter(f=>active[f.status]).length; }

  function positionControls(){
    if(W>720){ const b=brand.getBoundingClientRect(); const top=Math.round(b.bottom)+16;
      idxBtn.style.top=top+"px"; index.style.top=""; index.style.bottom="84px"; }
    else { idxBtn.style.top=""; index.style.top=""; }
  }

  function resize(){
    dpr=Math.min(window.devicePixelRatio||1,2); W=window.innerWidth; H=window.innerHeight;
    [canvas,starsCanvas].forEach(c=>{c.width=Math.round(W*dpr);c.height=Math.round(H*dpr);c.style.width=W+"px";c.style.height=H+"px";});
    ctx.setTransform(dpr,0,0,dpr,0,0); sctx.setTransform(dpr,0,0,dpr,0,0);
    baseScale=Math.min(W,H)/2*0.86;
    if(projection) projection.scale(baseScale*zoom).translate([W/2,H/2]).rotate(rotation);
    drawStars(); positionControls();
  }

  function drawStars(){
    sctx.clearRect(0,0,W,H); const n=Math.round((W*H)/9000);
    for(let i=0;i<n;i++){const x=Math.random()*W,y=Math.random()*H,r=Math.random()*1.2+0.15,a=Math.random()*0.6+0.12;
      sctx.beginPath();sctx.arc(x,y,r,0,Math.PI*2);sctx.fillStyle="rgba(200,220,255,"+a+")";sctx.fill();}
    for(let i=0;i<Math.round(n/40);i++){const x=Math.random()*W,y=Math.random()*H;sctx.save();
      sctx.shadowBlur=6;sctx.shadowColor="rgba(150,200,255,0.9)";sctx.beginPath();sctx.arc(x,y,1.3,0,Math.PI*2);
      sctx.fillStyle="rgba(220,235,255,0.95)";sctx.fill();sctx.restore();}
  }

  function frame(now){
    requestAnimationFrame(frame);
    if(tween){
      const t=Math.min(1,(now-tween.start)/tween.dur), e=t<.5?2*t*t:1-Math.pow(-2*t+2,2)/2;
      rotation=[tween.from[0]+(tween.to[0]-tween.from[0])*e, tween.from[1]+(tween.to[1]-tween.from[1])*e, 0];
      if(t>=1)tween=null;
    } else if(!dragging && !pinch && !selected && zoom<1.2 && now-lastInteract>2600){
      rotation[0]+=velocity[0]; rotation[1]+=velocity[1];
    }
    if(rotation[1]>89)rotation[1]=89; if(rotation[1]<-89)rotation[1]=-89;
    projection.rotate(rotation); render(now);
  }

  function render(now){
    ctx.clearRect(0,0,W,H);
    const cx=W/2,cy=H/2,R=baseScale*zoom;
    const atmo=ctx.createRadialGradient(cx,cy,R*0.92,cx,cy,R*1.28);
    atmo.addColorStop(0,"rgba(42,166,214,0)");atmo.addColorStop(0.45,"rgba(42,166,214,0.16)");atmo.addColorStop(1,"rgba(42,166,214,0)");
    ctx.beginPath();ctx.arc(cx,cy,R*1.28,0,Math.PI*2);ctx.fillStyle=atmo;ctx.fill();
    const oc=ctx.createRadialGradient(cx-R*0.32,cy-R*0.34,R*0.1,cx,cy,R*1.02);
    oc.addColorStop(0,"#0e1b2e");oc.addColorStop(0.55,"#0a1322");oc.addColorStop(1,"#05080f");
    ctx.beginPath();path({type:"Sphere"});ctx.fillStyle=oc;ctx.fill();
    ctx.beginPath();path(graticule);ctx.strokeStyle="rgba(80,120,165,0.07)";ctx.lineWidth=0.6;ctx.stroke();
    if(land){ctx.beginPath();path(land);
      const lg=ctx.createRadialGradient(cx-R*0.3,cy-R*0.32,R*0.2,cx,cy,R*1.05);
      lg.addColorStop(0,"#23344b");lg.addColorStop(1,"#141f30");ctx.fillStyle=lg;ctx.fill();
      ctx.strokeStyle="rgba(90,130,175,0.18)";ctx.lineWidth=0.5;ctx.stroke();}
    const limb=ctx.createRadialGradient(cx,cy,R*0.6,cx,cy,R);
    limb.addColorStop(0,"rgba(0,0,0,0)");limb.addColorStop(1,"rgba(0,0,0,0.38)");
    ctx.save();ctx.beginPath();ctx.arc(cx,cy,R,0,Math.PI*2);ctx.clip();ctx.fillStyle=limb;ctx.fillRect(cx-R,cy-R,R*2,R*2);ctx.restore();

    const center=[-rotation[0],-rotation[1]]; projCache.clear();
    const pulse=reduceMotion?1:(0.5+0.5*Math.sin(now/620));
    const drawables=[];
    for(const f of FAC){ if(!active[f.status])continue;
      const visible=d3.geoDistance([f.lon,f.lat],center)<Math.PI/2-0.02;
      const p=projection([f.lon,f.lat]);
      if(p)projCache.set(f.id,{x:p[0],y:p[1],visible});
      if(!visible||!p)continue; drawables.push({f,x:p[0],y:p[1]});
    }
    drawables.sort((a,b)=>a.y-b.y);
    for(const d of drawables){
      const m=STATUS_META[d.f.status];
      const isSel=selected&&selected.id===d.f.id, isHov=hovered===d.f.id;
      const base=(d.f.tier===1?4.2:3.0)*(0.85+0.35*Math.min(zoom,2)/2);
      if(isSel&&!reduceMotion){for(let k=0;k<2;k++){const ph=((now/16)+k*30)%60;
        ctx.beginPath();ctx.arc(d.x,d.y,base+ph*0.7,0,Math.PI*2);
        ctx.strokeStyle=hexA(m.core,Math.max(0,0.5-ph/120));ctx.lineWidth=1.2;ctx.stroke();}}
      ctx.save();ctx.shadowBlur=isSel?26:(isHov?20:13);ctx.shadowColor=m.glow;
      ctx.beginPath();ctx.arc(d.x,d.y,base+(isSel?2:0)+pulse*0.9,0,Math.PI*2);
      ctx.fillStyle=m.glow;ctx.globalAlpha=0.55;ctx.fill();ctx.restore();
      ctx.beginPath();ctx.arc(d.x,d.y,base*0.55+(isSel?1.3:0),0,Math.PI*2);ctx.fillStyle="#fff";ctx.fill();
      ctx.beginPath();ctx.arc(d.x,d.y,base+(isSel?2:0),0,Math.PI*2);ctx.strokeStyle=m.core;ctx.lineWidth=1.4;ctx.stroke();
      if(isHov||isSel){ctx.font='600 12.5px "Space Grotesk", sans-serif';
        const tw=ctx.measureText(d.f.name).width,lx=d.x+base+9,ly=d.y;
        ctx.fillStyle="rgba(4,8,14,0.72)";roundRect(ctx,lx-6,ly-11,tw+12,22,5);ctx.fill();
        ctx.fillStyle="#eaf3ff";ctx.textBaseline="middle";ctx.fillText(d.f.name,lx,ly+1);}
    }
  }
  function roundRect(c,x,y,w,h,r){c.beginPath();c.moveTo(x+r,y);c.arcTo(x+w,y,x+w,y+h,r);c.arcTo(x+w,y+h,x,y+h,r);c.arcTo(x,y+h,x,y,r);c.arcTo(x,y,x+w,y,r);c.closePath();}
  function hexA(hex,a){const n=parseInt(hex.slice(1),16);return "rgba("+((n>>16)&255)+","+((n>>8)&255)+","+(n&255)+","+a+")";}

  function pickAt(mx,my){let best=null,bd=1e9;
    for(const f of FAC){if(!active[f.status])continue;const c=projCache.get(f.id);if(!c||!c.visible)continue;
      const d=Math.hypot(c.x-mx,c.y-my);if(d<bd){bd=d;best=f;}} return bd<18?best:null;}
  function dist2(){const p=[...pointers.values()];return Math.hypot(p[0].x-p[1].x,p[0].y-p[1].y);}
  function setZoom(z){zoom=Math.max(ZOOM_MIN,Math.min(ZOOM_MAX,z));projection.scale(baseScale*zoom);lastInteract=performance.now();}

  canvas.addEventListener("pointerdown",e=>{
    pointers.set(e.pointerId,{x:e.clientX,y:e.clientY}); canvas.setPointerCapture(e.pointerId);
    tween=null; lastInteract=performance.now();
    if(pointers.size===1){dragging=true;moved=0;lastX=e.clientX;lastY=e.clientY;canvas.classList.add("dragging");}
    else if(pointers.size===2){dragging=false;pinch={d0:dist2(),z0:zoom};}
  });
  canvas.addEventListener("pointermove",e=>{
    if(pointers.has(e.pointerId))pointers.set(e.pointerId,{x:e.clientX,y:e.clientY});
    if(pinch&&pointers.size>=2){const d=dist2();if(pinch.d0>0)setZoom(pinch.z0*d/pinch.d0);return;}
    if(dragging){const dx=e.clientX-lastX,dy=e.clientY-lastY;moved+=Math.abs(dx)+Math.abs(dy);
      lastX=e.clientX;lastY=e.clientY;const k=0.26/zoom;rotation[0]+=dx*k;rotation[1]-=dy*k;
      velocity[0]=Math.max(-0.4,Math.min(0.4,dx*k*0.18));lastInteract=performance.now();return;}
    const hit=pickAt(e.clientX,e.clientY);hovered=hit?hit.id:null;canvas.classList.toggle("hot",!!hit);
    if(hit){const c=projCache.get(hit.id);tip.style.left=c.x+"px";tip.style.top=c.y+"px";
      tip.innerHTML="<div>"+hit.name+"</div><div class='t2'>"+hit.type+"</div>";tip.classList.add("show");}
    else tip.classList.remove("show");
  });
  function release(e){
    const wasDragging=dragging, clickMoved=moved;
    pointers.delete(e.pointerId); if(pointers.size<2)pinch=null;
    if(pointers.size===0){ dragging=false;canvas.classList.remove("dragging");
      if(wasDragging&&clickMoved<6){const hit=pickAt(e.clientX,e.clientY);if(hit)selectFacility(hit);else closePanel();}
    } else if(pointers.size===1){ const p=[...pointers.values()][0];dragging=true;moved=999;lastX=p.x;lastY=p.y; }
    lastInteract=performance.now();
  }
  canvas.addEventListener("pointerup",release);
  canvas.addEventListener("pointercancel",e=>{pointers.delete(e.pointerId);if(pointers.size<2)pinch=null;if(pointers.size===0){dragging=false;canvas.classList.remove("dragging");}});
  canvas.addEventListener("pointerleave",()=>{hovered=null;tip.classList.remove("show");canvas.classList.remove("hot");});
  canvas.addEventListener("wheel",e=>{e.preventDefault();setZoom(zoom*Math.exp(-e.deltaY*0.003));},{passive:false});
  canvas.addEventListener("dblclick",e=>{
    const g=projection.invert([e.clientX,e.clientY]);
    if(g){flyTo(g[0],g[1]);} setZoom(zoom*2.4);
  });

  document.getElementById("zin").addEventListener("click",()=>setZoom(zoom*1.7));
  document.getElementById("zout").addEventListener("click",()=>setZoom(zoom/1.7));
  document.getElementById("zhome").addEventListener("click",()=>{setZoom(1);flyTo(-98,38);});

  function flyTo(lon,lat){
    const to=[-lon,-lat];
    while(to[0]-rotation[0]>180)to[0]-=360; while(to[0]-rotation[0]<-180)to[0]+=360;
    if(reduceMotion){rotation=[to[0],to[1],0];return;}
    tween={from:[rotation[0],rotation[1]],to,start:performance.now(),dur:780};
  }

  function buildMedia(f){
    const imgs=(f.media&&f.media.images)||[], vid=(f.media&&f.media.video)||null;
    let html='<div class="media">';
    if(imgs.length){
      const first=imgs[0];
      html+='<div class="hero" id="heroWrap"><img id="heroImg" alt="'+f.name+'" loading="lazy" src="'+thumbURL(first.file,1000)+'" '+
            'onerror="this.closest(\'.hero\').classList.add(\'noimg\');this.style.display=\'none\'"></div>';
      html+='<div class="cap" id="heroCap"><a href="'+pageURL(first.file)+'" target="_blank" rel="noopener">'+first.credit+'</a></div>';
      if(imgs.length>1){html+='<div class="thumbs">';
        imgs.forEach((im,i)=>{html+='<div class="thumb'+(i===0?' active':'')+'" data-idx="'+i+'">'+
          '<img loading="lazy" src="'+thumbURL(im.file,180)+'" alt="" onerror="this.closest(\'.thumb\').style.display=\'none\'"></div>';});
        html+='</div>';}
    }
    if(vid){
      html+='<div class="vlabel">Footage</div>';
      if(vid.id){html+='<div class="vid"><iframe src="https://www.youtube-nocookie.com/embed/'+vid.id+'" title="'+(vid.title||f.name)+
        '" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen referrerpolicy="strict-origin-when-cross-origin"></iframe></div>';}
      else{const q=encodeURIComponent(vid.query||("SpaceX "+f.name));
        html+='<div class="vid"><a class="playcard" href="https://www.youtube.com/results?search_query='+q+'" target="_blank" rel="noopener">'+
        '<span class="pbtn"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg></span>'+
        '<span class="pl">Watch facility footage →</span></a></div>';}
    }
    html+='</div>';
    return {html,imgs};
  }

  function selectFacility(f){
    selected=f; flyTo(f.lon,f.lat);
    const m=STATUS_META[f.status];
    document.getElementById("pBadge").innerHTML='<span class="badge '+m.cls+'"><span class="d"></span>'+m.label+'</span>';
    document.getElementById("pName").textContent=f.name;
    document.getElementById("pPlace").textContent=f.place+"  ·  "+f.type;
    const media=buildMedia(f), factsHtml=f.facts.map(x=>"<li>"+x+"</li>").join("");
    const txt='<div class="txt">'+
      '<div class="row"><div class="k">Purpose</div><div class="v">'+f.use+'</div></div>'+
      '<div class="row tl"><div class="k">Timeline</div><div class="v">'+f.timeline+'</div></div>'+
      '<div class="row"><div class="k">Key facts</div><ul class="facts">'+factsHtml+'</ul></div></div>'+
      '<div class="coord"><span>LAT '+f.lat.toFixed(3)+'°</span><span>LON '+f.lon.toFixed(3)+'°</span></div>';
    const body=document.getElementById("pBody"); body.innerHTML=media.html+txt; body.scrollTop=0;
    const heroImg=body.querySelector("#heroImg"), heroCap=body.querySelector("#heroCap a"), heroWrap=body.querySelector("#heroWrap");
    body.querySelectorAll(".thumb").forEach(t=>{t.addEventListener("click",()=>{
      const im=media.imgs[+t.dataset.idx];
      if(heroWrap)heroWrap.classList.remove("noimg");
      if(heroImg){heroImg.style.display="";heroImg.src=thumbURL(im.file,1000);}
      if(heroCap){heroCap.textContent=im.credit;heroCap.href=pageURL(im.file);}
      body.querySelectorAll(".thumb").forEach(x=>x.classList.remove("active")); t.classList.add("active");
    });});
    panel.classList.add("open");panel.setAttribute("aria-hidden","false");syncIndexActive();
  }
  function closePanel(){selected=null;panel.classList.remove("open");panel.setAttribute("aria-hidden","true");
    document.getElementById("pBody").innerHTML="";lastInteract=performance.now();syncIndexActive();}
  document.getElementById("closeBtn").addEventListener("click",closePanel);

  legend.addEventListener("click",e=>{const chip=e.target.closest(".chip");if(!chip)return;
    const s=chip.dataset.status;active[s]=!active[s];chip.setAttribute("aria-pressed",active[s]?"true":"false");
    if(selected&&!active[selected.status])closePanel(); buildIndex(); updateCount();});

  function buildIndex(){
    const order=[...FAC].sort((a,b)=>(a.group-b.group)||(a.tier-b.tier)||a.name.localeCompare(b.name));
    idxList.innerHTML=""; let lastGroup=-1;
    for(const f of order){
      if(f.group!==lastGroup){lastGroup=f.group;
        const h=document.createElement("div");h.className="ixhead";
        h.textContent=f.group===1?"Starlink Gateways":"Launch & Production";idxList.appendChild(h);}
      const m=STATUS_META[f.status];
      const row=document.createElement("div");
      row.className="ix"+(selected&&selected.id===f.id?" active":"")+(active[f.status]?"":" hidden");
      row.dataset.id=f.id;
      row.innerHTML='<span class="dot" style="background:'+m.core+';color:'+m.core+'"></span>'+
        '<div><div class="nm">'+f.name+'</div><div class="lo">'+f.place+'</div></div>';
      row.addEventListener("click",()=>{selectFacility(f);if(W<=720)toggleIndex(false);});
      idxList.appendChild(row);
    }
  }
  function syncIndexActive(){idxList.querySelectorAll(".ix").forEach(r=>r.classList.toggle("active",selected&&r.dataset.id===selected.id));}
  let indexOpen=false;
  function toggleIndex(force){indexOpen=(typeof force==="boolean")?force:!indexOpen;
    index.classList.toggle("open",indexOpen);index.setAttribute("aria-hidden",indexOpen?"false":"true");
    idxBtn.setAttribute("aria-expanded",indexOpen?"true":"false");}
  idxBtn.addEventListener("click",()=>toggleIndex());
  window.addEventListener("keydown",e=>{if(e.key==="Escape"){closePanel();toggleIndex(false);}});

  function startGlobe(){
    projection=d3.geoOrthographic().clipAngle(90).precision(0.4);
    path=d3.geoPath(projection,ctx);
    resize(); window.addEventListener("resize",resize);
    if(document.fonts&&document.fonts.ready)document.fonts.ready.then(positionControls);
    buildIndex(); updateCount(); overlay.classList.add("hide"); requestAnimationFrame(frame);
  }
  function showError(msg){loader.innerHTML='<div class="err"><h4>Couldn\'t load map libraries</h4><p>'+msg+
    '</p><button id="retry">Retry</button></div>';document.getElementById("retry").addEventListener("click",()=>location.reload());}
  async function loadLand(){
    const urls=["https://cdn.jsdelivr.net/npm/world-atlas@2/land-50m.json","https://unpkg.com/world-atlas@2/land-50m.json",
                "https://cdn.jsdelivr.net/npm/world-atlas@2/land-110m.json","https://unpkg.com/world-atlas@2/land-110m.json"];
    for(const u of urls){try{loadMsg.textContent="Acquiring world geometry…";const r=await fetch(u);if(!r.ok)continue;
      const topo=await r.json();land=topojson.feature(topo,topo.objects.land);return true;}catch(err){}}
    return false;
  }
  function boot(){
    if(typeof d3==="undefined"||typeof topojson==="undefined"){
      showError("The mapping libraries (d3 / topojson) were blocked. On a restricted network, allow cdnjs.cloudflare.com in your network settings, then retry. The file also works opened directly in a normal browser.");return;}
    loadLand().then(ok=>{if(!ok)notice.style.display="block";startGlobe();});
  }
  if(document.readyState==="complete"||document.readyState==="interactive")boot();
  else window.addEventListener("DOMContentLoaded",boot);
})();
</script>
</body>
</html>
