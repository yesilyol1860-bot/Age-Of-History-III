<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Age of History — Büyük Strateji</title>
  <style>
    :root {
      --bg-dark: #0b121c;
      --panel-bg: #131d2b;
      --panel-elev: #1b283b;
      --border: rgba(255, 255, 255, 0.12);
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --gold: #fbbf24;
      --danger: #ef4444;
      --ok: #22c55e;
    }

    * { box-sizing: border-box; }

    html, body {
      margin: 0;
      padding: 0;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      background: var(--bg-dark);
      color: var(--text);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    }

    #app {
      display: grid;
      grid-template-columns: 1fr 370px;
      width: 100%;
      height: 100%;
    }

    #map-stage {
      position: relative;
      background: radial-gradient(circle at 50% 45%, #17304d 0%, #0d1b2c 75%, #08111c 100%);
      overflow: hidden;
    }

    svg#world-map {
      width: 100%;
      height: 100%;
      display: block;
      user-select: none;
      touch-action: none;
      cursor: grab;
    }

    svg#world-map.panning {
      cursor: grabbing;
    }

    .topbar {
      position: absolute;
      top: 12px;
      left: 12px;
      right: 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      justify-content: space-between;
      pointer-events: none;
    }

    .hud-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      pointer-events: auto;
    }

    .chip {
      background: rgba(15, 23, 42, 0.88);
      backdrop-filter: blur(6px);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 13px;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .chip strong {
      color: var(--gold);
      font-variant-numeric: tabular-nums;
    }

    button {
      background: var(--panel-elev);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 7px 11px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s;
    }

    button:hover:not(:disabled) {
      background: #253752;
      border-color: rgba(255, 255, 255, 0.28);
    }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    button.primary {
      background: #0284c7;
      border-color: #38bdf8;
    }

    button.primary:hover:not(:disabled) {
      background: #0369a1;
    }

    button.danger {
      background: #991b1b;
      border-color: #f87171;
    }

    .zoom-controls {
      position: absolute;
      bottom: 14px;
      left: 14px;
      display: flex;
      gap: 6px;
      z-index: 4;
    }

    .toast {
      position: absolute;
      bottom: 14px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 23, 42, 0.94);
      border: 1px solid var(--accent);
      color: var(--text);
      padding: 8px 14px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      z-index: 5;
      max-width: 75%;
      text-align: center;
      display: none;
    }

    #side-panel {
      background: var(--panel-bg);
      border-left: 1px solid var(--border);
      padding: 12px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .card {
      background: var(--panel-elev);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px;
    }

    .card h3 {
      margin: 0 0 8px 0;
      font-size: 14px;
      color: var(--accent);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .row {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      align-items: center;
      margin-top: 6px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      font-size: 12px;
    }

    .stat-box {
      background: rgba(10, 16, 26, 0.55);
      border: 1px solid rgba(255, 255, 255, 0.06);
      border-radius: 7px;
      padding: 6px 8px;
    }

    .stat-box span {
      display: block;
      color: var(--muted);
      font-size: 11px;
    }

    .stat-box b {
      font-size: 13px;
      font-variant-numeric: tabular-nums;
    }

    select, input[type="text"], input[type="range"] {
      width: 100%;
      background: #0d1520;
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 7px;
      padding: 6px 8px;
      font-size: 12px;
    }

    .province-poly {
      stroke: #09111a;
      stroke-width: 1.6;
      vector-effect: non-scaling-stroke;
      transition: filter 0.12s;
      cursor: pointer;
    }

    .province-poly:hover {
      filter: brightness(1.15);
    }

    .province-poly.selected {
      stroke: #ffffff;
      stroke-width: 3;
      vector-effect: non-scaling-stroke;
    }

    .province-poly.target {
      stroke: #fbbf24;
      stroke-width: 2.8;
      stroke-dasharray: 6 3;
      vector-effect: non-scaling-stroke;
    }

    .prov-label {
      font-size: 13px;
      font-weight: 800;
      fill: #fffdf7;
      stroke: #070d14;
      stroke-width: 3.5;
      paint-order: stroke fill;
      pointer-events: none;
      text-anchor: middle;
    }

    .army-pill-bg {
      fill: rgba(9, 15, 24, 0.9);
      stroke: rgba(255, 255, 255, 0.65);
      stroke-width: 1.4;
      pointer-events: none;
    }

    .army-pill-txt {
      font-size: 13px;
      font-weight: 900;
      fill: #fde047;
      font-variant-numeric: tabular-nums;
      pointer-events: none;
      text-anchor: middle;
      dominant-baseline: central;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(4, 8, 15, 0.8);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 20;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: var(--panel-bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      max-width: 560px;
      width: 100%;
      max-height: 85vh;
      overflow-y: auto;
      padding: 16px;
    }

    .log-list {
      max-height: 150px;
      overflow-y: auto;
      font-size: 12px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .log-item {
      padding: 5px 7px;
      border-radius: 6px;
      background: rgba(10, 16, 26, 0.5);
      border-left: 3px solid var(--accent);
    }

    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      display: inline-block;
    }
  </style>
</head>
<body>
<div id="app">
  <div id="map-stage">
    <div class="topbar">
      <div class="hud-group">
        <div class="chip"><span id="player-dot" class="dot"></span><span id="player-nation-name">Türkiye</span></div>
        <div class="chip">Tur: <strong id="hud-turn">1</strong></div>
        <div class="chip">Hazine: <strong id="hud-gold">500</strong></div>
        <div class="chip">Gelir/Tur: <strong id="hud-income">+0</strong></div>
        <div class="chip">Toprak: <strong id="hud-provinces">0</strong></div>
        <div class="chip">Ordu: <strong id="hud-army">0</strong></div>
      </div>
      <div class="hud-group">
        <button id="btn-end-turn" class="primary">Turu Bitir</button>
        <button id="btn-save">Kaydet</button>
        <button id="btn-load">Yükle</button>
        <button id="btn-guide">Rehber</button>
      </div>
    </div>

    <svg id="world-map" viewBox="0 0 1600 840" preserveAspectRatio="xMidYMid meet">
      <g id="grid-layer" opacity="0.22"></g>
      <g id="provinces-layer"></g>
      <g id="labels-layer"></g>
    </svg>

    <div class="zoom-controls">
      <button id="btn-zoom-in">+</button>
      <button id="btn-zoom-out">−</button>
      <button id="btn-zoom-reset">Sıfırla</button>
    </div>

    <div id="toast" class="toast"></div>
  </div>

  <aside id="side-panel">
    <div class="card">
      <h3>Ülke Seçimi ve Doktrin</h3>
      <label style="font-size:11px;color:var(--muted)">Yönetilen Ülke (18 Ülke):</label>
      <select id="nation-select"></select>
      <div class="row">
        <label style="font-size:11px;color:var(--muted);width:100%">Askeri Doktrin:</label>
        <select id="doctrine-select">
          <option value="balanced">Dengeli Komuta (+10% Gelir, +10% Saldırı)</option>
          <option value="blitz">Yıldırım Taarruzu (+25% Saldırı, -10% Savunma)</option>
          <option value="fortress">Tahkimat Savunması (+30% Savunma, -10% Gelir)</option>
          <option value="mercantile">Ticaret Ağı (+25% Gelir, -10% Asker Maliyeti)</option>
        </select>
      </div>
      <div class="row">
        <label style="font-size:11px;color:var(--muted)">Vergi Oranı: <b id="tax-label">20%</b></label>
        <input id="tax-range" type="range" min="5" max="45" step="5" value="20" />
      </div>
    </div>

    <div class="card" id="province-card">
      <h3>Seçili Eyalet <span id="prov-owner-badge" style="font-size:11px;color:var(--gold)">-</span></h3>
      <div id="prov-empty" style="font-size:12px;color:var(--muted)">
        Haritadan bir eyalete tıkla. Kendi eyaletinden komşu eyalete asker kaydırabilir veya saldırabilirsin.
      </div>
      <div id="prov-details" style="display:none">
        <div class="grid-2">
          <div class="stat-box"><span>Eyalet</span><b id="p-name">-</b></div>
          <div class="stat-box"><span>Ordu</span><b id="p-army">0</b></div>
          <div class="stat-box"><span>Ekonomi</span><b id="p-econ">0</b></div>
          <div class="stat-box"><span>Kale Seviyesi</span><b id="p-fort">0</b></div>
        </div>
        <div class="row">
          <button id="btn-recruit">+50 Ordu (100 Altın)</button>
          <button id="btn-fortify">Kale Yap (140 Altın)</button>
        </div>
        <div class="row">
          <button id="btn-invest">Ekonomi Yatır (120 Altın)</button>
          <button id="btn-clear-target">Hedefi Temizle</button>
        </div>
        <div id="move-attack-box" style="margin-top:8px;display:none">
          <div style="font-size:12px;color:var(--gold);margin-bottom:4px">
            Hedef Eyalet: <b id="target-prov-name">-</b> (<span id="target-prov-relation">-</span>)
          </div>
          <div class="row">
            <label style="font-size:11px;color:var(--muted)">Gönderilecek Ordu: <b id="move-amount-label">50</b></label>
            <input id="move-amount-range" type="range" min="10" max="100" step="10" value="50" />
          </div>
          <div class="row">
            <button id="btn-move-or-attack" class="primary" style="width:100%">Hareket / Saldırı</button>
          </div>
        </div>
      </div>
    </div>

    <div class="card">
      <h3>Diplomasi</h3>
      <select id="diplo-nation-select"></select>
      <div class="row">
        <span style="font-size:12px">İlişki: <b id="diplo-rel">0</b></span>
        <span style="font-size:12px">Durum: <b id="diplo-status">Barış</b></span>
      </div>
      <div class="row">
        <button id="btn-declare-war" class="danger">Savaş İlan Et</button>
        <button id="btn-make-peace">Barış Teklif Et (80)</button>
        <button id="btn-improve-rel">İlişki Geliştir (60)</button>
      </div>
    </div>

    <div class="card">
      <h3>Müzik ve Ses (Web Audio + MP3/OGG)</h3>
      <div class="row">
        <button id="btn-audio-toggle">Sesi Aç / Kapat</button>
        <button id="btn-play-anthem">Ülke Temasını Çal</button>
      </div>
      <div class="row">
        <input id="custom-audio-url" type="text" placeholder="MP3 / OGG URL bağlantısı yapıştır..." />
        <button id="btn-apply-url">URL Bağla</button>
      </div>
      <div class="row">
        <input id="custom-audio-file" type="file" accept="audio/*" style="font-size:11px" />
      </div>
      <div id="audio-status" style="font-size:11px;color:var(--muted);margin-top:4px">Durum: Hazır</div>
    </div>

    <div class="card">
      <h3>Olay Günlüğü</h3>
      <div id="log-list" class="log-list"></div>
    </div>
  </aside>
</div>

<div id="guide-modal" class="modal-backdrop">
  <div class="modal">
    <h3 style="margin-top:0;color:var(--accent)">Age of History — Hızlı Rehber</h3>
    <p style="font-size:13px;line-height:1.5">
      • <b>Harita Kontrolü:</b> Fare tekerleği veya +/− butonlarıyla yakınlaştırabilir, 5 pikselden fazla sürükleyerek haritayı kaydırabilirsin.<br>
      • <b>Savaş ve Hareket:</b> Kendi eyaletini seç, ardından komşu bir eyalete tıkla. Kendi eyaletinse ordu kaydırır; düşman eyaletiyse önce savaş ilan edip saldırabilirsin.<br>
      • <b>Ekonomi ve Doktrin:</b> Vergi oranı, ekonomi yatırımı, kale yapımı ve doktrin seçimi gelir ve savunma dengeni belirler.<br>
      • <b>Sesler:</b> Ülkeye özel sentezlenmiş marş/tema çalar; istersen kendi MP3/OGG dosyanı veya bağlantını da bağlayabilirsin.
    </p>
    <div class="row" style="justify-content:flex-end">
      <button id="btn-close-guide" class="primary">Kapat</button>
    </div>
  </div>
</div>

<script>
const NATIONS = [
  { id: "tur", name: "Türkiye", color: "#e11d48", style: "mehter" },
  { id: "ger", name: "Almanya", color: "#64748b", style: "march" },
  { id: "fra", name: "Fransa", color: "#2563eb", style: "classical" },
  { id: "gbr", name: "Birleşik Krallık", color: "#dc2626", style: "maritime" },
  { id: "ita", name: "İtalya", color: "#16a34a", style: "mediterranean" },
  { id: "esp", name: "İspanya", color: "#eab308", style: "iberian" },
  { id: "rus", name: "Rusya", color: "#0ea5e9", style: "steppe" },
  { id: "swe", name: "İsveç", color: "#3b82f6", style: "nordic" },
  { id: "egy", name: "Mısır", color: "#d97706", style: "desert" },
  { id: "eth", name: "Etiyopya", color: "#65a30d", style: "highland" },
  { id: "zaf", name: "Güney Afrika", color: "#14b8a6", style: "savanna" },
  { id: "chn", name: "Çin", color: "#ef4444", style: "pentatonic" },
  { id: "jpn", name: "Japonya", color: "#f43f5e", style: "koto" },
  { id: "ind", name: "Hindistan", color: "#f97316", style: "raga" },
  { id: "usa", name: "ABD", color: "#1d4ed8", style: "brass" },
  { id: "can", name: "Kanada", color: "#b91c1c", style: "frontier" },
  { id: "bra", name: "Brezilya", color: "#15803d", style: "tropical" },
  { id: "arg", name: "Arjantin", color: "#38bdf8", style: "tango" }
];

const DOCTRINES = {
  balanced: { name: "Dengeli Komuta", incomeMult: 1.1, atkMult: 1.1, defMult: 1.0, costMult: 1.0 },
  blitz: { name: "Yıldırım Taarruzu", incomeMult: 1.0, atkMult: 1.25, defMult: 0.9, costMult: 1.0 },
  fortress: { name: "Tahkimat Savunması", incomeMult: 0.9, atkMult: 1.0, defMult: 1.3, costMult: 1.0 },
  mercantile: { name: "Ticaret Ağı", incomeMult: 1.25, atkMult: 1.0, defMult: 1.0, costMult: 0.9 }
};

// 48 geometrik eyalet (1600x840 koordinat uzayı, çakışmasız çokgenler)
const INITIAL_PROVINCES = [
  // Kuzey Amerika (8)
  { id: "p01", name: "Alaska", owner: "usa", army: 120, econ: 18, fort: 1, label: [175, 165], badge: [175, 192], pts: [[85,115],[225,105],[265,160],[210,220],[115,205]] },
  { id: "p02", name: "Batı Kanada", owner: "can", army: 130, econ: 22, fort: 1, label: [345, 150], badge: [345, 177], pts: [[275,105],[415,100],[435,195],[280,205]] },
  { id: "p03", name: "Orta Kanada", owner: "can", army: 140, econ: 24, fort: 1, label: [495, 145], badge: [495, 172], pts: [[425,98],[565,102],[550,200],[442,195]] },
  { id: "p04", name: "Quebec", owner: "can", army: 135, econ: 25, fort: 1, label: [625, 165], badge: [625, 192], pts: [[573,105],[685,125],[665,215],[558,202]] },
  { id: "p05", name: "Kaliforniya", owner: "usa", army: 160, econ: 34, fort: 1, label: [295, 255], badge: [295, 282], pts: [[255,215],[355,212],[340,315],[240,285]] },
  { id: "p06", name: "Büyük Düzlükler", owner: "usa", army: 170, econ: 32, fort: 1, label: [425, 255], badge: [425, 282], pts: [[363,212],[495,212],[495,305],[348,312]] },
  { id: "p07", name: "Doğu ABD", owner: "usa", army: 190, econ: 38, fort: 2, label: [565, 255], badge: [565, 282], pts: [[503,212],[650,225],[620,315],[503,305]] },
  { id: "p08", name: "Meksika", owner: "bra", army: 120, econ: 24, fort: 1, label: [375, 355], badge: [375, 382], pts: [[285,305],[465,318],[495,405],[395,425]] },

  // Güney Amerika (6)
  { id: "p09", name: "Kolombiya", owner: "bra", army: 115, econ: 22, fort: 1, label: [455, 455], badge: [455, 482], pts: [[415,432],[515,425],[505,505],[425,495]] },
  { id: "p10", name: "Amazon", owner: "bra", army: 150, econ: 28, fort: 1, label: [575, 485], badge: [575, 512], pts: [[522,425],[655,445],[635,540],[512,515]] },
  { id: "p11", name: "Brezilya Kıyısı", owner: "bra", army: 185, econ: 36, fort: 2, label: [695, 525], badge: [695, 552], pts: [[662,452],[755,505],[715,595],[642,548]] },
  { id: "p12", name: "Peru", owner: "arg", army: 110, econ: 20, fort: 1, label: [465, 555], badge: [465, 582], pts: [[422,505],[505,522],[492,615],[432,595]] },
  { id: "p13", name: "Pampa", owner: "arg", army: 145, econ: 28, fort: 1, label: [565, 615], badge: [565, 642], pts: [[512,528],[632,555],[605,665],[502,625]] },
  { id: "p14", name: "Patagonya", owner: "arg", army: 105, econ: 18, fort: 1, label: [525, 715], badge: [525, 742], pts: [[495,635],[595,675],[545,785],[482,755]] },

  // Avrupa (10)
  { id: "p15", name: "İskoçya-Londra", owner: "gbr", army: 165, econ: 34, fort: 2, label: [755, 195], badge: [755, 222], pts: [[725,145],[795,145],[805,235],[720,235]] },
  { id: "p16", name: "İskandinavya", owner: "swe", army: 150, econ: 28, fort: 1, label: [885, 135], badge: [885, 162], pts: [[825,95],[965,88],[935,185],[835,185]] },
  { id: "p17", name: "İberya", owner: "esp", army: 145, econ: 28, fort: 1, label: [755, 305], badge: [755, 332], pts: [[715,265],[805,268],[795,345],[710,338]] },
  { id: "p18", name: "Galya", owner: "fra", army: 170, econ: 35, fort: 2, label: [825, 255], badge: [825, 282], pts: [[812,215],[875,215],[870,295],[812,292]] },
  { id: "p19", name: "Renanya", owner: "ger", army: 185, econ: 38, fort: 2, label: [915, 235], badge: [915, 262], pts: [[882,195],[965,195],[960,275],[878,275]] },
  { id: "p20", name: "Çizme", owner: "ita", army: 150, econ: 30, fort: 1, label: [905, 315], badge: [905, 342], pts: [[878,282],[945,282],[955,365],[905,355]] },
  { id: "p21", name: "Balkanlar", owner: "tur", army: 140, econ: 26, fort: 1, label: [985, 305], badge: [985, 332], pts: [[955,275],[1035,275],[1025,345],[962,345]] },
  { id: "p22", name: "Anadolu", owner: "tur", army: 210, econ: 40, fort: 2, label: [1065, 335], badge: [1065, 362], pts: [[1015,305],[1145,305],[1135,368],[1025,365]] },
  { id: "p23", name: "Kafkasya", owner: "rus", army: 135, econ: 24, fort: 1, label: [1155, 285], badge: [1155, 312], pts: [[1115,245],[1205,245],[1195,315],[1125,310]] },
  { id: "p24", name: "Doğu Ovası", owner: "rus", army: 195, econ: 36, fort: 2, label: [1055, 185], badge: [1055, 212], pts: [[975,115],[1155,115],[1145,235],[972,235]] },

  // Afrika (8)
  { id: "p25", name: "Mağrip", owner: "egy", army: 120, econ: 22, fort: 1, label: [805, 405], badge: [805, 432], pts: [[735,365],[885,368],[875,435],[745,432]] },
  { id: "p26", name: "Nil Vadisi", owner: "egy", army: 165, econ: 32, fort: 2, label: [955, 415], badge: [955, 442], pts: [[895,372],[1025,375],[1015,455],[892,448]] },
  { id: "p27", name: "Sahel", owner: "egy", army: 110, econ: 19, fort: 1, label: [845, 485], badge: [845, 512], pts: [[755,442],[945,448],[935,525],[765,518]] },
  { id: "p28", name: "Gine Kıyısı", owner: "eth", army: 115, econ: 21, fort: 1, label: [825, 565], badge: [825, 592], pts: [[765,528],[895,535],[885,605],[775,598]] },
  { id: "p29", name: "Habeşistan", owner: "eth", army: 155, econ: 27, fort: 2, label: [1015, 525], badge: [1015, 552], pts: [[955,465],[1085,485],[1065,575],[948,5
