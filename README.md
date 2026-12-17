<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<title>MERUTAG | メルタグ</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #dfe5ee;
    --surface: #ffffff;
    --surface-2: #f1f5f9;
    --text: #111827;
    --muted: #475569;
    --border: #cbd5e1;
    --input-border: #b8c4d4;
    --accent: #d32f2f;
    --accent-dark: #b71c1c;
    --accent-soft: #fde8e8;
    --blue: #1565c0;
    --blue-soft: #e3f0ff;
    --ok: #1b7e3c;
    --ok-soft: #e3f7eb;
    --warn: #c2410c;
    --warn-soft: #ffedd5;
    --gold: #c6a15b;
    --shadow-sm: 0 2px 6px rgba(15, 23, 42, 0.08);
    --shadow-md: 0 8px 24px rgba(15, 23, 42, 0.14);
    --radius: 16px;
    --nav-h: 68px;
  }

  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
  }

  html, body {
    margin: 0;
    padding: 0;
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Yu Gothic UI", sans-serif;
    line-height: 1.45;
    overscroll-behavior-y: none;
  }

  header {
    position: sticky;
    top: 0;
    z-index: 30;
    background: rgba(255, 255, 255, 0.96);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border-bottom: 1.5px solid #cbd5e1;
    padding: calc(env(safe-area-inset-top) + 10px) 16px 10px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    box-shadow: 0 2px 8px rgba(15, 23, 42, 0.05);
  }

  .app-brand {
    display: flex;
    align-items: center;
    gap: 8px;
    opacity: 0.95;
  }

  .brand-mark {
    width: 24px;
    height: 24px;
    flex-shrink: 0;
    display: block;
  }

  .brand-wordmark {
    display: flex;
    flex-direction: column;
    line-height: 1;
  }

  .brand-en {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 1.08rem;
    font-weight: 600;
    letter-spacing: 0.22em;
    color: #1f1d1a;
    text-transform: uppercase;
  }

  .brand-sub {
    font-size: 0.56rem;
    letter-spacing: 0.28em;
    color: #7a6847;
    margin-top: 2px;
    font-weight: 700;
  }

  .header-pill {
    font-size: 0.7rem;
    font-weight: 800;
    letter-spacing: 0.05em;
    color: #5a4620;
    background: #f6ecd7;
    border: 1px solid #d7be89;
    padding: 4px 11px;
    border-radius: 999px;
  }

  main {
    max-width: 640px;
    margin: 0 auto;
    padding: 14px 12px calc(var(--nav-h) + env(safe-area-inset-bottom) + 92px);
  }

  .hidden { display: none !important; }

  .card {
    background: var(--surface);
    border-radius: var(--radius);
    padding: 15px;
    margin-bottom: 14px;
    box-shadow: var(--shadow-sm);
    border: 1.5px solid var(--border);
  }

  .card-title {
    font-size: 0.94rem;
    font-weight: 800;
    color: #0f172a;
    margin: 0 0 11px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }

  /* 各カードの役割がひと目で分かる配色 */
  .smart-card {
    background: linear-gradient(180deg, #fff1f0 0%, #ffffff 78%);
    border: 1.5px solid #f0b4b4;
    border-left: 5px solid var(--accent);
  }

  .profit-card {
    background: linear-gradient(180deg, #eef6ff 0%, #ffffff 80%);
    border: 1.5px solid #b3d1f7;
    border-left: 5px solid var(--blue);
  }

  .output-card {
    background: linear-gradient(180deg, #f0faf4 0%, #ffffff 82%);
    border: 1.5px solid #a7dfbe;
    border-left: 5px solid var(--ok);
  }

  label.field {
    display: block;
    font-size: 0.76rem;
    font-weight: 800;
    color: #334155;
    margin-bottom: 4px;
  }

  input[type="text"],
  input[type="number"],
  input[type="url"],
  textarea,
  select {
    width: 100%;
    padding: 11px 12px;
    border: 1.5px solid var(--input-border);
    border-radius: 12px;
    font-size: 16px;
    font-family: inherit;
    background: #ffffff;
    color: var(--text);
    transition: border-color 0.15s, box-shadow 0.15s;
  }

  input::placeholder,
  textarea::placeholder {
    color: #94a3b8;
  }

  input:focus, textarea:focus, select:focus {
    outline: none;
    border-color: var(--blue);
    box-shadow: 0 0 0 3px rgba(21, 101, 192, 0.16);
    background: #ffffff;
  }

  textarea { resize: vertical; }

  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
  }

  .btn-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 10px;
  }

  .btn {
    border: 1.5px solid #cbd5e1;
    background: #ffffff;
    color: #0f172a;
    padding: 10px 14px;
    border-radius: 12px;
    font-size: 0.85rem;
    font-weight: 800;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    transition: transform 0.08s ease, background 0.15s;
    user-select: none;
    text-decoration: none;
  }

  .btn:active { transform: scale(0.96); }

  .btn-primary {
    background: var(--accent);
    color: #fff;
    border-color: var(--accent-dark);
    box-shadow: 0 3px 10px rgba(211, 47, 47, 0.28);
  }

  .btn-ok {
    background: var(--ok);
    color: #fff;
    border-color: #14532d;
  }

  .btn-blue {
    background: var(--blue);
    color: #fff;
    border-color: #0d47a1;
  }

  .btn-warn {
    background: var(--warn-soft);
    color: #9a3412;
    border-color: #fdba74;
  }

  .btn-ghost {
    background: #e9eef5;
    color: #1e293b;
    border-color: #cbd5e1;
    padding: 7px 10px;
    font-size: 0.78rem;
  }

  .btn-sm {
    padding: 6px 10px;
    font-size: 0.76rem;
    border-radius: 9px;
  }

  .btn-mic-inline {
    background: #1e293b;
    color: #fff;
    border-color: #0f172a;
    padding: 10px 14px;
  }

  .btn-mic-inline.recording {
    background: var(--accent);
    border-color: var(--accent-dark);
    animation: pulse 1.1s infinite;
  }

  .btn-flex { flex: 1; min-width: 100px; }

  .chips {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 8px;
  }

  .chip {
    background: #eef2f7;
    border: 1.5px solid #cbd5e1;
    color: #1e293b;
    padding: 7px 12px;
    border-radius: 999px;
    font-size: 0.78rem;
    font-weight: 700;
    cursor: pointer;
    user-select: none;
    transition: all 0.12s;
  }

  .chip:active { transform: scale(0.94); }

  .chip.active {
    background: var(--accent-soft);
    border-color: var(--accent);
    color: var(--accent-dark);
  }

  .counter {
    font-size: 0.76rem;
    font-weight: 800;
    padding: 3px 10px;
    border-radius: 999px;
    background: var(--ok-soft);
    color: var(--ok);
    border: 1px solid #86efac;
  }

  .counter.over {
    background: var(--accent-soft);
    color: var(--accent-dark);
    border-color: #fca5a5;
  }

  .profit-bar {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin-top: 12px;
    background: #ffffff;
    border-radius: 12px;
    padding: 12px 10px;
    border: 1.5px solid #93c5fd;
    text-align: center;
  }

  .profit-bar span {
    display: block;
    font-size: 0.72rem;
    color: #475569;
    font-weight: 700;
  }

  .profit-bar strong {
    font-size: 1.08rem;
    font-weight: 900;
    color: #0f172a;
  }

  .plus { color: #15803d !important; }
  .minus { color: #c62828 !important; }

  .output-area {
    min-height: 220px;
    font-size: 0.9rem;
    line-height: 1.6;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    background: #ffffff;
  }

  .hint {
    font-size: 0.75rem;
    color: #475569;
    margin: 5px 0 0;
  }

  .bulk-panel {
    background: #fff7ed;
    border: 1.5px solid #fdba74;
    border-radius: 14px;
    padding: 12px;
    margin-bottom: 12px;
  }

  .bulk-title {
    font-size: 0.8rem;
    font-weight: 800;
    color: #9a3412;
    margin: 0 0 8px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .history-item {
    background: #f8fafc;
    border-radius: 14px;
    padding: 12px;
    margin-bottom: 10px;
    border: 1.5px solid #cbd5e1;
    box-shadow: var(--shadow-sm);
  }

  .history-item.at-floor {
    border-color: #ef4444;
    background: #fef2f2;
  }

  .history-title {
    font-weight: 800;
    font-size: 0.94rem;
    color: #0f172a;
    margin-bottom: 2px;
  }

  .history-meta {
    font-size: 0.72rem;
    color: #475569;
    font-weight: 600;
  }

  .history-price-box {
    margin-top: 8px;
    padding: 9px 10px;
    background: var(--blue-soft);
    border: 1px solid #93c5fd;
    border-radius: 10px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
  }

  .history-price-box.warn-floor {
    background: var(--accent-soft);
    border-color: #fca5a5;
  }

  .history-price-main {
    font-size: 0.98rem;
    font-weight: 900;
    color: var(--blue);
  }

  .history-price-box.warn-floor .history-price-main {
    color: var(--accent-dark);
  }

  .history-price-sub {
    font-size: 0.76rem;
    font-weight: 800;
    color: #0f172a;
  }

  .history-price-ten {
    width: 100%;
    font-size: 0.75rem;
    color: #334155;
    font-weight: 700;
    border-top: 1px dashed #94a3b8;
    padding-top: 5px;
    margin-top: 2px;
  }

  .history-body {
    font-size: 0.78rem;
    color: #1e293b;
    background: #ffffff;
    border: 1px solid #cbd5e1;
    padding: 8px;
    border-radius: 10px;
    margin-top: 8px;
    max-height: 68px;
    overflow: hidden;
    white-space: pre-wrap;
  }

  .empty {
    text-align: center;
    padding: 40px 12px;
    color: #475569;
    font-size: 0.9rem;
    font-weight: 700;
  }

  .quick-bar {
    position: fixed;
    left: 12px;
    right: 12px;
    bottom: calc(var(--nav-h) + env(safe-area-inset-bottom) + 8px);
    max-width: 616px;
    margin: 0 auto;
    z-index: 40;
    display: flex;
    gap: 8px;
    align-items: center;
  }

  .fab-rec {
    flex: 1.1;
    height: 48px;
    border-radius: 999px;
    border: 1.5px solid #0f172a;
    background: #1e293b;
    color: #fff;
    font-size: 0.88rem;
    font-weight: 800;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    box-shadow: var(--shadow-md);
    cursor: pointer;
    transition: transform 0.08s, background 0.15s;
  }

  .fab-rec:active { transform: scale(0.95); }

  .fab-rec.recording {
    background: var(--accent);
    border-color: var(--accent-dark);
    animation: pulse 1.1s infinite;
  }

  .fab-copy {
    flex: 1.2;
    height: 48px;
    border-radius: 999px;
    border: 1.5px solid var(--accent-dark);
    background: var(--accent);
    color: #fff;
    font-size: 0.88rem;
    font-weight: 800;
    box-shadow: 0 6px 18px rgba(211, 47, 47, 0.35);
    cursor: pointer;
  }

  .fab-copy:active { transform: scale(0.95); }

  .fab-save {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    border: 1.5px solid #14532d;
    background: var(--ok);
    color: #fff;
    font-size: 1.2rem;
    font-weight: 800;
    box-shadow: 0 6px 16px rgba(27, 126, 60, 0.32);
    cursor: pointer;
    flex-shrink: 0;
  }

  .fab-save:active { transform: scale(0.92); }

  .mic-svg {
    width: 18px;
    height: 18px;
    flex-shrink: 0;
  }

  @keyframes pulse {
    0% { box-shadow: 0 0 0 0 rgba(211, 47, 47, 0.55); }
    70% { box-shadow: 0 0 0 12px rgba(211, 47, 47, 0); }
    100% { box-shadow: 0 0 0 0 rgba(211, 47, 47, 0); }
  }

  nav.bottom-nav {
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    z-index: 50;
    height: calc(var(--nav-h) + env(safe-area-inset-bottom));
    padding-bottom: env(safe-area-inset-bottom);
    background: #ffffff;
    border-top: 1.5px solid #cbd5e1;
    box-shadow: 0 -2px 10px rgba(15, 23, 42, 0.06);
    display: grid;
    grid-template-columns: repeat(3, 1fr);
  }

  .nav-item {
    border: none;
    background: transparent;
    color: #475569;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 3px;
    font-size: 0.72rem;
    font-weight: 800;
    cursor: pointer;
  }

  .nav-item .icon {
    font-size: 1.25rem;
    line-height: 1;
  }

  .nav-item.active {
    color: var(--accent);
    background: #fff1f0;
  }

  .toast {
    position: fixed;
    left: 50%;
    top: calc(env(safe-area-inset-top) + 64px);
    transform: translateX(-50%) translateY(-16px);
    background: #0f172a;
    color: #fff;
    padding: 10px 18px;
    border-radius: 999px;
    font-size: 0.84rem;
    font-weight: 800;
    z-index: 100;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s, transform 0.2s;
    white-space: nowrap;
    box-shadow: var(--shadow-md);
  }

  .toast.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
</style>
</head>
<body>

<header>
  <div class="app-brand">
    <svg class="brand-mark" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
      <defs>
        <linearGradient id="merutagGold" x1="0" y1="0" x2="32" y2="32" gradientUnits="userSpaceOnUse">
          <stop offset="0%" stop-color="#e8d09a"/>
          <stop offset="48%" stop-color="#c69f54"/>
          <stop offset="100%" stop-color="#8e6b2d"/>
        </linearGradient>
      </defs>
      <path d="M16 3.5L26.5 9.2V22.8L16 28.5L5.5 22.8V9.2L16 3.5Z" stroke="url(#merutagGold)" stroke-width="1.25" stroke-linejoin="round"/>
      <path d="M10.5 21.5V12.2C10.5 11.4 11.4 11 12 11.6L16 15.6L20 11.6C20.6 11 21.5 11.4 21.5 12.2V21.5" stroke="url(#merutagGold)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="16" cy="8.2" r="1.15" fill="url(#merutagGold)"/>
    </svg>
    <div class="brand-wordmark">
      <span class="brand-en">Merutag</span>
      <span class="brand-sub">メルタグ</span>
    </div>
  </div>
  <span class="header-pill" id="modeBadge">作成中</span>
</header>

<div class="toast" id="toast">コピーしました</div>

<main>
  <!-- 作成タブ -->
  <section id="tab-editor">
    <div class="card smart-card">
      <div class="card-title">
        <span>🎤 順不同メモ・音声入力</span>
        <button class="btn btn-ghost" id="btnDemoText" type="button">例を入力</button>
      </div>
      <textarea id="rawInput" rows="3" placeholder="例：無印のデニムジャケット、XL、ネイビー、肩幅47、身幅55、着丈68、売価3500、仕入れ800、底値2000、ネコポス"></textarea>
      <div class="btn-row">
        <button class="btn btn-mic-inline" id="btnMicInline" type="button">
          <svg class="mic-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" x2="12" y1="19" y2="22"/></svg>
          <span>マイク</span>
        </button>
        <button class="btn btn-primary btn-flex" id="btnParse" type="button">⚡ 自動反映</button>
        <button class="btn" id="btnClearRaw" type="button">クリア</button>
      </div>
      <p class="hint">※売価・仕入れ・底値・送料（ネコポス等）・URL・検索語も自動で下へ振り分けます。</p>
    </div>

    <div class="card profit-card">
      <div class="card-title"><span>🔎 相場検索 & 💰 利益・値下げ計算</span></div>
      <input type="text" id="searchQuery" placeholder="相場検索キーワード（自動入力）">
      <div class="btn-row">
        <button class="btn btn-blue btn-flex" id="btnMercariSold" type="button">メルカリ売切</button>
        <button class="btn btn-flex" id="btnMercariOnSale" type="button">販売中</button>
        <button class="btn btn-flex" id="btnYahooClosed" type="button">ヤフオク相場</button>
        <button class="btn btn-flex" id="btnAucfan" type="button">オークファン</button>
      </div>

      <div class="grid-2" style="margin-top:12px;">
        <div><label class="field">想定売価（円）</label><input type="number" inputmode="numeric" id="salePrice" placeholder="3500"></div>
        <div><label class="field">最低価格・底値（円）</label><input type="number" inputmode="numeric" id="floorPrice" placeholder="例：2000"></div>
        <div><label class="field">仕入れ値（円）</label><input type="number" inputmode="numeric" id="costPrice" placeholder="800"></div>
        <div><label class="field">送料（円）</label><input type="number" inputmode="numeric" id="shippingCost" value="210"></div>
      </div>
      <div class="grid-2" style="margin-top:10px;">
        <div><label class="field">手数料（%）</label><input type="number" inputmode="numeric" id="feeRate" value="10"></div>
        <div><label class="field">商品ページURL（直リンク用）</label><input type="url" id="itemUrl" placeholder="https://jp.mercari.com/item/..."></div>
      </div>
      <div class="chips">
        <span class="chip ship-chip" data-cost="210">ネコポス210</span>
        <span class="chip ship-chip" data-cost="230">ゆうパケ230</span>
        <span class="chip ship-chip" data-cost="450">コンパクト450</span>
        <span class="chip ship-chip" data-cost="750">60サイズ750</span>
      </div>
      <div class="profit-bar">
        <div><span>手数料</span><strong id="calcFee">¥0</strong></div>
        <div><span>純利益</span><strong id="calcProfit">¥0</strong></div>
        <div><span>利益率</span><strong id="calcMargin">0%</strong></div>
      </div>
      <div class="hint" id="tenPercentPreview" style="margin-top:8px; font-weight:800; color:var(--blue);"></div>
    </div>

    <div class="card">
      <div class="card-title">
        <span>基本情報</span>
        <select id="category" style="width:auto; padding:6px 10px; font-size:0.82rem; font-weight:700;">
          <option value="tops">トップス</option>
          <option value="bottoms">ボトムス</option>
          <option value="other">その他</option>
        </select>
      </div>
      <div class="grid-2">
        <div>
          <label class="field">ブランド</label>
          <input type="text" id="brand" placeholder="無印良品">
        </div>
        <div>
          <label class="field">アイテム名</label>
          <input type="text" id="itemName" placeholder="デニムジャケット">
        </div>
        <div>
          <label class="field">カラー</label>
          <input type="text" id="color" placeholder="ネイビー">
        </div>
        <div>
          <label class="field">サイズ</label>
          <input type="text" id="size" placeholder="XL / 27cm">
        </div>
      </div>
      <div style="margin-top:10px;">
        <label class="field">特徴・補足</label>
        <input type="text" id="features" placeholder="スナップボタン 右胸刺繍 など">
        <div class="chips" id="featureChips">
          <span class="chip" data-text="美品">美品</span>
          <span class="chip" data-text="右胸刺繍">右胸刺繍</span>
          <span class="chip" data-text="スナップボタン">スナップボタン</span>
          <span class="chip" data-text="自宅保管">自宅保管</span>
          <span class="chip" data-text="即購入OK">即購入OK</span>
        </div>
      </div>
    </div>

    <div class="card" id="measureCard">
      <div class="card-title"><span>平置き採寸（約cm）</span></div>
      <div class="grid-3" id="measureTops">
        <div><label class="field">肩幅</label><input type="text" inputmode="decimal" id="m_shoulder" placeholder="47"></div>
        <div><label class="field">身幅</label><input type="text" inputmode="decimal" id="m_width" placeholder="55"></div>
        <div><label class="field">着丈</label><input type="text" inputmode="decimal" id="m_length" placeholder="68"></div>
        <div><label class="field">袖丈</label><input type="text" inputmode="decimal" id="m_sleeve" placeholder="65"></div>
        <div><label class="field">裄丈</label><input type="text" inputmode="decimal" id="m_yuki" placeholder="88"></div>
      </div>
      <div class="grid-3 hidden" id="measureBottoms">
        <div><label class="field">ウエスト</label><input type="text" inputmode="decimal" id="m_waist" placeholder="78"></div>
        <div><label class="field">股上</label><input type="text" inputmode="decimal" id="m_rise" placeholder="28"></div>
        <div><label class="field">股下</label><input type="text" inputmode="decimal" id="m_inseam" placeholder="74"></div>
        <div><label class="field">総丈</label><input type="text" inputmode="decimal" id="m_total" placeholder="102"></div>
        <div><label class="field">ワタリ</label><input type="text" inputmode="decimal" id="m_thigh" placeholder="30"></div>
        <div><label class="field">裾幅</label><input type="text" inputmode="decimal" id="m_hem" placeholder="19"></div>
      </div>
    </div>

    <div class="card">
      <div class="card-title"><span>状態・発送</span></div>
      <div class="grid-2">
        <div>
          <label class="field">状態</label>
          <select id="condition">
            <option value="">（未選択）</option>
            <option value="新品、未使用">新品、未使用</option>
            <option value="未使用に近い">未使用に近い</option>
            <option value="目立った傷や汚れなし" selected>目立った傷や汚れなし</option>
            <option value="やや傷や汚れあり">やや傷や汚れあり</option>
            <option value="傷や汚れあり">傷や汚れあり</option>
            <option value="全体的に状態が悪い">全体的に状態が悪い</option>
          </select>
        </div>
        <div>
          <label class="field">発送日数</label>
          <select id="shipDays">
            <option value="1〜2日">1〜2日</option>
            <option value="2〜3日">2〜3日</option>
            <option value="1〜3日" selected>1〜3日</option>
            <option value="4〜7日">4〜7日</option>
          </select>
        </div>
      </div>
      <div style="margin-top:10px;">
        <label class="field">配送方法</label>
        <input type="text" id="shipMethod" value="らくらく・ゆうゆうメルカリ便（匿名配送）">
      </div>
    </div>

    <div class="card output-card">
      <div class="card-title">
        <span>タイトル</span>
        <span class="counter" id="titleCounter">0 / 40</span>
      </div>
      <input type="text" id="outTitle" style="font-weight:700; margin-bottom:12px;">

      <div class="card-title">
        <span>本文（コピペ用）</span>
        <button class="btn btn-ghost" id="btnResetForm" type="button">リセット</button>
      </div>
      <textarea id="outBody" class="output-area"></textarea>

      <div class="btn-row">
        <button class="btn btn-flex" id="btnCopyTitle" type="button">タイトルコピー</button>
        <button class="btn btn-flex" id="btnCopyBody" type="button">本文コピー</button>
      </div>
    </div>
  </section>

  <!-- テンプレ設定タブ -->
  <section id="tab-template" class="hidden">
    <div class="card">
      <div class="card-title">
        <span>定型文テンプレート</span>
        <button class="btn btn-ghost" id="btnResetTpl" type="button">初期値</button>
      </div>
      <p class="hint" style="margin-bottom:12px;">
        発送文の <code>{{method}}</code>（配送方法）と <code>{{days}}</code>（発送日数）は自動置換されます。
      </p>
      <div style="margin-bottom:12px;">
        <label class="field">冒頭あいさつ</label>
        <textarea id="tplIntro" rows="2"></textarea>
      </div>
      <div style="margin-bottom:12px;">
        <label class="field">発送について</label>
        <textarea id="tplShipping" rows="4"></textarea>
      </div>
      <div style="margin-bottom:12px;">
        <label class="field">その他・結び</label>
        <textarea id="tplFooter" rows="5"></textarea>
      </div>
      <button class="btn btn-primary" style="width:100%;" id="btnSaveTpl" type="button">この内容で保存する</button>
    </div>
  </section>

  <!-- 履歴タブ -->
  <section id="tab-history" class="hidden">
    <div class="card">
      <div class="card-title">
        <span>保存したタグ (<span id="histCountTitle">0</span>)</span>
        <div style="display:flex; gap:6px;">
          <button class="btn btn-ghost" id="btnExportJson" type="button">JSON</button>
          <button class="btn btn-ghost" id="btnClearHistory" type="button">全削除</button>
        </div>
      </div>

      <div class="bulk-panel">
        <div class="bulk-title">
          <span>⚡ 表示中をまとめて値下げ計算</span>
          <span class="hint" style="margin:0;">※300円未満＆底値ガード付</span>
        </div>
        <div class="btn-row" style="margin-top:0;">
          <button class="btn btn-warn btn-flex btn-sm" id="btnBulkMinus100" type="button">一括 −100円</button>
          <button class="btn btn-warn btn-flex btn-sm" id="btnBulkMinus10Pct" type="button">一括 10%引き</button>
          <button class="btn btn-ghost btn-sm" id="btnBulkUndo" type="button">直前に戻す</button>
        </div>
      </div>

      <input type="text" id="histSearch" placeholder="キーワードで検索" style="margin-bottom:12px;">
      <div id="historyList"></div>
    </div>
  </section>
</main>

<div class="quick-bar" id="quickBar">
  <button class="fab-rec" id="btnRecord" type="button">
    <svg class="mic-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" x2="12" y1="19" y2="22"/></svg>
    <span>マイク</span>
  </button>
  <button class="fab-copy" id="btnCopyAll" type="button">📋 全コピー</button>
  <button class="fab-save" id="btnSaveHistory" type="button" title="履歴に保存">＋</button>
</div>

<nav class="bottom-nav">
  <button class="nav-item active" data-tab="editor">
    <span class="icon">✏️</span>
    <span>作成</span>
  </button>
  <button class="nav-item" data-tab="template">
    <span class="icon">📄</span>
    <span>定型文</span>
  </button>
  <button class="nav-item" data-tab="history">
    <span class="icon">🗂️</span>
    <span>履歴 (<span id="histCount">0</span>)</span>
  </button>
</nav>

<script>
const STORAGE_KEY = 'mercari_tag_history_v1';
const TPL_KEY = 'mercari_tag_template_v1';
const $ = id => document.getElementById(id);

const DEFAULT_TPL = {
  intro: 'ご覧いただきありがとうございます。',
  shipping: '【発送について】\n{{method}}にて発送いたします。\nお支払い確認後、{{days}}程度で発送予定です。\n梱包時は折りたたんで発送いたしますので、たたみジワはご了承ください。',
  footer: '【その他】\n自宅保管の中古品にご理解いただける方、よろしくお願いいたします。\n気になる点がございましたら、お気軽にコメントください。\n即購入OKです。'
};

const fields = [
  'category', 'brand', 'itemName', 'color', 'size', 'features',
  'm_shoulder', 'm_width', 'm_length', 'm_sleeve', 'm_yuki',
  'm_waist', 'm_rise', 'm_inseam', 'm_total', 'm_thigh', 'm_hem',
  'condition', 'shipDays', 'shipMethod',
  'salePrice', 'floorPrice', 'costPrice', 'shippingCost', 'feeRate', 'itemUrl'
];

let manualSearchQuery = false;
let toastTimer = null;
let lastHistoryBackup = null;

function showToast(msg) {
  const el = $('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 2200);
}

function calcTenPercentOff(price) {
  if (!price || price <= 0) return 0;
  const raw = Math.floor((price * 0.9) / 10) * 10;
  return Math.max(300, raw);
}

function computeProfitObj(sale, cost, ship, rate) {
  const fee = Math.floor(sale * (rate / 100));
  const profit = sale - fee - ship - cost;
  const margin = sale > 0 ? Math.round((profit / sale) * 100) : 0;
  return { sale, cost, ship, rate, fee, profit, margin };
}

function loadTpl() {
  try {
    const saved = JSON.parse(localStorage.getItem(TPL_KEY) || 'null');
    return saved ? { ...DEFAULT_TPL, ...saved } : { ...DEFAULT_TPL };
  } catch { return { ...DEFAULT_TPL }; }
}
function saveTplObj(tpl) { localStorage.setItem(TPL_KEY, JSON.stringify(tpl)); }
function syncTplInputs() {
  const tpl = loadTpl();
  $('tplIntro').value = tpl.intro;
  $('tplShipping').value = tpl.shipping;
  $('tplFooter').value = tpl.footer;
}

$('btnSaveTpl').addEventListener('click', () => {
  saveTplObj({
    intro: $('tplIntro').value,
    shipping: $('tplShipping').value,
    footer: $('tplFooter').value
  });
  generate();
  showToast('定型文を保存しました');
});

$('btnResetTpl').addEventListener('click', () => {
  if (!confirm('定型文を初期値に戻しますか？')) return;
  saveTplObj({ ...DEFAULT_TPL });
  syncTplInputs();
  generate();
  showToast('初期値に戻しました');
});

const modeLabels = { editor: '作成中', template: '定型文設定', history: '履歴' };
document.querySelectorAll('.nav-item').forEach(btn => {
  btn.addEventListener('click', () => {
    const tab = btn.dataset.tab;
    document.querySelectorAll('.nav-item').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    $('tab-editor').classList.toggle('hidden', tab !== 'editor');
    $('tab-template').classList.toggle('hidden', tab !== 'template');
    $('tab-history').classList.toggle('hidden', tab !== 'history');
    $('quickBar').classList.toggle('hidden', tab !== 'editor');
    $('modeBadge').textContent = modeLabels[tab] || '';
    if (tab === 'history') renderHistory();
    if (tab === 'template') syncTplInputs();
    window.scrollTo({ top: 0, behavior: 'smooth' });
  });
});

function updateMeasureVisibility() {
  const cat = $('category').value;
  $('measureCard').classList.toggle('hidden', cat === 'other');
  $('measureTops').classList.toggle('hidden', cat !== 'tops');
  $('measureBottoms').classList.toggle('hidden', cat !== 'bottoms');
}

function calcProfit() {
  const sale = parseFloat($('salePrice').value) || 0;
  const cost = parseFloat($('costPrice').value) || 0;
  const ship = parseFloat($('shippingCost').value) || 0;
  const rate = parseFloat($('feeRate').value) || 10;

  const p = computeProfitObj(sale, cost, ship, rate);

  $('calcFee').textContent = `¥${p.fee.toLocaleString()}`;
  const pEl = $('calcProfit');
  pEl.textContent = `¥${p.profit.toLocaleString()}`;
  pEl.className = p.profit > 0 ? 'plus' : (p.profit < 0 ? 'minus' : '');
  $('calcMargin').textContent = `${p.margin}%`;

  const previewEl = $('tenPercentPreview');
  if (sale > 0) {
    const off100 = Math.max(300, sale - 100);
    const p100 = computeProfitObj(off100, cost, ship, rate);
    const off10 = calcTenPercentOff(sale);
    const p10 = computeProfitObj(off10, cost, ship, rate);
    previewEl.textContent = `−100円：¥${off100.toLocaleString()} (利益 ¥${p100.profit.toLocaleString()}) ／ 10%引き：¥${off10.toLocaleString()} (利益 ¥${p10.profit.toLocaleString()})`;
  } else {
    previewEl.textContent = '';
  }

  return p;
}

function getSearchKeyword() {
  const q = $('searchQuery').value.trim();
  if (!q) {
    showToast('キーワードを入力してください');
    return null;
  }
  return encodeURIComponent(q);
}

$('btnMercariSold').addEventListener('click', () => {
  const q = getSearchKeyword();
  if (q) window.open(`https://jp.mercari.com/search?keyword=${q}&status=sold_out%7Ctrading`, '_blank');
});
$('btnMercariOnSale').addEventListener('click', () => {
  const q = getSearchKeyword();
  if (q) window.open(`https://jp.mercari.com/search?keyword=${q}&status=on_sale`, '_blank');
});
$('btnYahooClosed').addEventListener('click', () => {
  const q = getSearchKeyword();
  if (q) window.open(`https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=${q}`, '_blank');
});
$('btnAucfan').addEventListener('click', () => {
  const q = getSearchKeyword();
  if (q) window.open(`https://aucfan.com/search1/q-${q}/`, '_blank');
});

$('searchQuery').addEventListener('input', () => {
  manualSearchQuery = $('searchQuery').value.trim().length > 0;
});

document.querySelectorAll('.ship-chip').forEach(chip => {
  chip.addEventListener('click', () => {
    $('shippingCost').value = chip.dataset.cost;
    calcProfit();
  });
});

function generate() {
  updateMeasureVisibility();
  const tpl = loadTpl();
  const cat = $('category').value;
  const brand = $('brand').value.trim();
  const item = $('itemName').value.trim();
  const color = $('color').value.trim();
  const size = $('size').value.trim();
  const features = $('features').value.trim();
  const cond = $('condition').value;
  const shipDays = $('shipDays').value;
  const shipMethod = $('shipMethod').value.trim();

  if (!manualSearchQuery) {
    $('searchQuery').value = [brand, item, size, color].filter(Boolean).join(' ');
  }

  const titleParts = [brand, item, features.split(/[、,\s ]+/)[0], size, color].filter(Boolean);
  $('outTitle').value = titleParts.join(' ');
  updateTitleCounter();

  let measureLines = [];
  if (cat === 'tops') {
    [['肩幅','m_shoulder'],['身幅','m_width'],['着丈','m_length'],['袖丈','m_sleeve'],['裄丈','m_yuki']].forEach(([l, id]) => {
      const v = $(id).value.trim();
      if (v) measureLines.push(`${l}：${v}`);
    });
  } else if (cat === 'bottoms') {
    [['ウエスト','m_waist'],['股上','m_rise'],['股下','m_inseam'],['総丈','m_total'],['ワタリ','m_thigh'],['裾幅','m_hem']].forEach(([l, id]) => {
      const v = $(id).value.trim();
      if (v) measureLines.push(`${l}：${v}`);
    });
  }

  let lines = [];
  if (tpl.intro.trim()) { lines.push(tpl.intro.trim(), ''); }
  if (brand || item) lines.push(`${[brand, item].filter(Boolean).join(' ')}です。`);
  if (color) lines.push(`カラー：${color}`);
  if (size) lines.push(`サイズ：${size}`);
  if (features) lines.push(`特徴：${features}`);
  if (cond) lines.push(`状態：${cond}`);

  if (measureLines.length > 0) {
    lines.push('', '【平置き採寸（約cm）】', ...measureLines, '※素人採寸のため多少の誤差はご了承ください。');
  }

  if (tpl.shipping.trim()) {
    lines.push('', tpl.shipping.replace(/\{\{method\}\}/g, shipMethod || 'メルカリ便').replace(/\{\{days\}\}/g, shipDays || '1〜3日').trim());
  }

  if (tpl.footer.trim()) { lines.push('', tpl.footer.trim()); }

  $('outBody').value = lines.join('\n');
  calcProfit();
}

function updateTitleCounter() {
  const len = $('outTitle').value.length;
  const el = $('titleCounter');
  el.textContent = `${len} / 40`;
  el.classList.toggle('over', len > 40);
}

$('outTitle').addEventListener('input', updateTitleCounter);
fields.forEach(id => {
  $(id).addEventListener('input', generate);
  $(id).addEventListener('change', generate);
});

document.querySelectorAll('#featureChips .chip').forEach(chip => {
  chip.addEventListener('click', () => {
    const word = chip.dataset.text;
    const cur = $('features').value.trim();
    if (cur.includes(word)) {
      $('features').value = cur.replace(word, '').replace(/\s{2,}/g, ' ').trim();
      chip.classList.remove('active');
    } else {
      $('features').value = cur ? `${cur} ${word}` : word;
      chip.classList.add('active');
    }
    generate();
  });
});

function parseRawText(text) {
  let remaining = text.replace(/ /g, ' ').replace(/，/g, ',').replace(/から/g, '〜').trim();
  if (!remaining) return;

  const urlMatch = remaining.match(/https?:\/\/[^\s、,]+/);
  if (urlMatch) {
    $('itemUrl').value = urlMatch[0].trim();
    remaining = remaining.replace(urlMatch[0], ' ');
  }

  remaining = remaining.replace(/(\d),(\d{3})/g, '$1$2').replace(/,/g, '、');

  const extractPrice = (regex, id) => {
    const m = remaining.match(regex);
    if (m) {
      $(id).value = m[1];
      remaining = remaining.replace(m[0], ' ');
      return true;
    }
    return false;
  };

  extractPrice(/(?:想定売価|売価|販売価格|出品価格|価格|値段)[\s:：約¥]*(\d+)\s*円?/, 'salePrice');
  extractPrice(/(?:仕入れ値|仕入値|仕入れ|仕入|原価)[\s:：約¥]*(\d+)\s*円?/, 'costPrice');
  extractPrice(/(?:最低価格|底値|最低|下限)[\s:：約¥]*(\d+)\s*円?/, 'floorPrice');
  extractPrice(/送料[\s:：約¥]*(\d+)\s*円?/, 'shippingCost');

  if (/ネコポス/.test(remaining)) { $('shippingCost').value = '210'; remaining = remaining.replace(/ネコポス/g, ' '); }
  else if (/ゆうパケ(?:ットポスト)?/.test(remaining)) { $('shippingCost').value = '230'; remaining = remaining.replace(/ゆうパケ(?:ットポスト)?/g, ' '); }
  else if (/コンパクト/.test(remaining)) { $('shippingCost').value = '450'; remaining = remaining.replace(/コンパクト/g, ' '); }
  else if (/60サイズ/.test(remaining)) { $('shippingCost').value = '750'; remaining = remaining.replace(/60サイズ/g, ' '); }

  if (!$('salePrice').value) {
    const bareYen = remaining.match(/(\d{3,6})\s*円/);
    if (bareYen) {
      $('salePrice').value = bareYen[1];
      remaining = remaining.replace(bareYen[0], ' ');
    }
  }

  remaining = remaining.replace(/センチ|cm/gi, '');

  const extractNum = (regex, id) => {
    const m = remaining.match(regex);
    if (m) {
      $(id).value = m[1];
      remaining = remaining.replace(m[0], ' ');
      return true;
    }
    return false;
  };

  let isTops = false, isBottoms = false;
  if (extractNum(/肩幅[\s:：約]*(\d+(?:\.\d+)?)/, 'm_shoulder')) isTops = true;
  if (extractNum(/身幅[\s:：約]*(\d+(?:\.\d+)?)/, 'm_width')) isTops = true;
  if (extractNum(/着丈[\s:：約]*(\d+(?:\.\d+)?)/, 'm_length')) isTops = true;
  if (extractNum(/袖丈[\s:：約]*(\d+(?:\.\d+)?)/, 'm_sleeve')) isTops = true;
  if (extractNum(/裄丈|ゆきたけ[\s:：約]*(\d+(?:\.\d+)?)/, 'm_yuki')) isTops = true;

  if (extractNum(/ウエスト[\s:：約]*(\d+(?:\.\d+)?)/, 'm_waist')) isBottoms = true;
  if (extractNum(/股上[\s:：約]*(\d+(?:\.\d+)?)/, 'm_rise')) isBottoms = true;
  if (extractNum(/股下[\s:：約]*(\d+(?:\.\d+)?)/, 'm_inseam')) isBottoms = true;
  if (extractNum(/総丈[\s:：約]*(\d+(?:\.\d+)?)/, 'm_total')) isBottoms = true;
  if (extractNum(/ワタリ|わたり[\s:：約]*(\d+(?:\.\d+)?)/, 'm_thigh')) isBottoms = true;
  if (extractNum(/裾幅[\s:：約]*(\d+(?:\.\d+)?)/, 'm_hem')) isBottoms = true;

  if (isBottoms && !isTops) $('category').value = 'bottoms';
  else if (isTops) $('category').value = 'tops';

  const condList = ['新品、未使用','新品未使用','新品','未使用に近い','目立った傷や汚れなし','やや傷や汚れあり','傷や汚れあり','全体的に状態が悪い'];
  for (const c of condList) {
    if (remaining.includes(c)) {
      $('condition').value = (c === '新品未使用' || c === '新品') ? '新品、未使用' : c;
      remaining = remaining.replace(c, ' ');
      break;
    }
  }

  const shipMatch = remaining.match(/([1-4])\s*[〜~\-]\s*([2-7])\s*日(?:で?発送)?/);
  if (shipMatch) {
    const val = `${shipMatch[1]}〜${shipMatch[2]}日`;
    if (Array.from($('shipDays').options).some(o => o.value === val)) $('shipDays').value = val;
    remaining = remaining.replace(shipMatch[0], ' ');
  }

  const sizeMatch = remaining.match(/(?:^|[\s、])(XXL|XL|LL|XS|S|M|L|FREE|フリー|\d{2}(?:\.\d)?)(?=$|[\s、])/i);
  if (sizeMatch) {
    $('size').value = sizeMatch[1].toUpperCase();
    remaining = remaining.replace(sizeMatch[0], ' ');
  }

  const colors = ['ブラック','黒','ホワイト','白','ネイビー','紺','グレー','灰色','インディゴ','ブルー','青','グリーン','緑','カーキ','ベージュ','ブラウン','茶','レッド','赤','イエロー','黄','ピンク','パープル','紫'];
  for (const col of colors) {
    if (remaining.includes(col)) {
      $('color').value = col;
      remaining = remaining.replace(col, ' ');
      break;
    }
  }

  const chunks = remaining.split(/[、\n]+/).map(s => s.trim()).filter(Boolean);
  let featureExtras = [];
  for (const ch of chunks) {
    const noMatch = ch.match(/^(.+?)の(.+)$/);
    if (noMatch && !$('brand').value && !$('itemName').value) {
      $('brand').value = noMatch[1].trim();
      $('itemName').value = noMatch[2].trim();
    } else if (!$('itemName').value && /(ジャケット|シャツ|Tシャツ|パーカー|スウェット|コート|ニット|セーター|パンツ|デニム|ジーンズ|スラックス|スカート|ワンピース|スニーカー|バッグ|キャップ)/.test(ch)) {
      $('itemName').value = ch;
    } else {
      featureExtras.push(ch);
    }
  }
  if (featureExtras.length > 0) {
    const cur = $('features').value.trim();
    $('features').value = cur ? `${cur} ${featureExtras.join(' ')}` : featureExtras.join(' ');
  }

  manualSearchQuery = false;
  generate();
  showToast('相場検索・利益計算・基本情報に自動反映しました');
}

$('btnParse').addEventListener('click', () => parseRawText($('rawInput').value));
$('btnClearRaw').addEventListener('click', () => { $('rawInput').value = ''; });
$('btnDemoText').addEventListener('click', () => {
  $('rawInput').value = '無印良品のデニムジャケット、XL、ネイビー、肩幅47、身幅55、着丈68、売価3500、仕入れ800、底値2000、ネコポス、未使用に近い、スナップボタン、1〜3日で発送';
  parseRawText($('rawInput').value);
});

const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
let recognition = null;
let isRecording = false;
const micButtons = () => [$('btnRecord'), $('btnMicInline')];

function updateMicUI(recording) {
  micButtons().forEach(btn => {
    btn.classList.toggle('recording', recording);
    const label = btn.querySelector('span');
    if (label) label.textContent = recording ? '停止' : 'マイク';
  });
}

if (SpeechRecognition) {
  recognition = new SpeechRecognition();
  recognition.lang = 'ja-JP';
  recognition.interimResults = true;
  recognition.continuous = true;
  let finalTranscript = '';
  recognition.onresult = (event) => {
    let interim = '';
    for (let i = event.resultIndex; i < event.results.length; i++) {
      const t = event.results[i][0].transcript;
      if (event.results[i].isFinal) finalTranscript += t + '、';
      else interim += t;
    }
    $('rawInput').value = finalTranscript + interim;
  };
  recognition.onend = () => {
    isRecording = false;
    updateMicUI(false);
    if ($('rawInput').value.trim()) parseRawText($('rawInput').value);
  };
  recognition.onerror = () => {
    isRecording = false;
    updateMicUI(false);
    showToast('音声認識に失敗しました');
  };
}

function toggleMic() {
  if (!recognition) { showToast('このブラウザは音声入力非対応です'); return; }
  if (isRecording) {
    recognition.stop();
  } else {
    isRecording = true;
    updateMicUI(true);
    recognition.start();
    showToast('音声入力を開始しました');
  }
}

$('btnRecord').addEventListener('click', toggleMic);
$('btnMicInline').addEventListener('click', toggleMic);

function copyText(text, label) {
  navigator.clipboard.writeText(text).then(() => showToast(`${label}をコピーしました`));
}
$('btnCopyTitle').addEventListener('click', () => copyText($('outTitle').value, 'タイトル'));
$('btnCopyBody').addEventListener('click', () => copyText($('outBody').value, '本文'));
$('btnCopyAll').addEventListener('click', () => copyText(`${$('outTitle').value}\n\n${$('outBody').value}`, 'タイトル＋本文'));

$('btnResetForm').addEventListener('click', () => {
  if (!confirm('入力内容をリセットしますか？')) return;
  fields.forEach(id => {
    if (id === 'category') $(id).value = 'tops';
    else if (id === 'condition') $(id).value = '目立った傷や汚れなし';
    else if (id === 'shipDays') $(id).value = '1〜3日';
    else if (id === 'shipMethod') $(id).value = 'らくらく・ゆうゆうメルカリ便（匿名配送）';
    else if (id === 'shippingCost') $(id).value = '210';
    else if (id === 'feeRate') $(id).value = '10';
    else $(id).value = '';
  });
  manualSearchQuery = false;
  $('searchQuery').value = '';
  document.querySelectorAll('#featureChips .chip').forEach(c => c.classList.remove('active'));
  generate();
  showToast('リセットしました');
});

function loadHistory() {
  try { return JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]'); } catch { return []; }
}
function saveHistory(list) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
  $('histCount').textContent = list.length;
  $('histCountTitle').textContent = list.length;
}

$('btnSaveHistory').addEventListener('click', () => {
  const title = $('outTitle').value.trim();
  const body = $('outBody').value.trim();
  if (!title && !body) return;
  const data = {};
  fields.forEach(id => data[id] = $(id).value);
  const list = loadHistory();
  list.unshift({
    id: Date.now(),
    savedAt: new Date().toLocaleString('ja-JP'),
    title: title || '（無題のタグ）',
    body,
    data,
    profitInfo: calcProfit()
  });
  saveHistory(list);
  showToast('履歴に保存しました');
});

function applyDiscountToItem(item, mode) {
  if (!item.data) item.data = {};
  const sale = parseFloat(item.data.salePrice) || (item.profitInfo ? item.profitInfo.sale : 0);
  if (sale <= 0) return false;

  const floor = parseFloat(item.data.floorPrice) || 0;
  const minLimit = Math.max(300, floor);

  let nextSale = sale;
  if (mode === 'minus100') {
    nextSale = Math.max(minLimit, sale - 100);
  } else if (mode === 'minus10pct') {
    nextSale = Math.max(minLimit, calcTenPercentOff(sale));
  }

  const changed = nextSale !== sale;
  item.data.salePrice = String(nextSale);
  const cost = parseFloat(item.data.costPrice) || 0;
  const ship = parseFloat(item.data.shippingCost) || 210;
  const rate = parseFloat(item.data.feeRate) || 10;
  item.profitInfo = computeProfitObj(nextSale, cost, ship, rate);
  return changed;
}

window.discountItem = (id, mode) => {
  const list = loadHistory();
  const item = list.find(x => x.id === id);
  if (!item) return;
  lastHistoryBackup = JSON.stringify(list);
  const changed = applyDiscountToItem(item, mode);
  saveHistory(list);
  renderHistory();
  if (changed) {
    showToast(`${mode === 'minus100' ? '−100円' : '10%引き'}に更新しました`);
  } else {
    showToast('最低価格（または売価未入力）のため据え置きです');
  }
};

window.editItemUrl = (id) => {
  const list = loadHistory();
  const item = list.find(x => x.id === id);
  if (!item) return;
  if (!item.data) item.data = {};
  const cur = item.data.itemUrl || '';
  const input = prompt('メルカリの商品ページURLを貼り付けてください', cur);
  if (input === null) return;
  item.data.itemUrl = input.trim();
  saveHistory(list);
  renderHistory();
  showToast(item.data.itemUrl ? 'URLを保存しました' : 'URLをクリアしました');
};

window.copyPrice = (price) => {
  navigator.clipboard.writeText(String(price)).then(() => showToast(`¥${price.toLocaleString()} をコピーしました`));
};

function runBulkDiscount(mode) {
  const q = $('histSearch').value.trim().toLowerCase();
  const list = loadHistory();
  if (list.length === 0) return;

  lastHistoryBackup = JSON.stringify(list);
  let count = 0;
  list.forEach(item => {
    const match = !q || (item.title + ' ' + item.body).toLowerCase().includes(q);
    if (match && applyDiscountToItem(item, mode)) {
      count++;
    }
  });
  saveHistory(list);
  renderHistory();
  showToast(count > 0 ? `${count}件を${mode === 'minus100' ? '−100円' : '10%引き'}にしました` : '値下げできる対象がありませんでした');
}

$('btnBulkMinus100').addEventListener('click', () => runBulkDiscount('minus100'));
$('btnBulkMinus10Pct').addEventListener('click', () => runBulkDiscount('minus10pct'));
$('btnBulkUndo').addEventListener('click', () => {
  if (!lastHistoryBackup) {
    showToast('戻せる操作がありません');
    return;
  }
  saveHistory(JSON.parse(lastHistoryBackup));
  lastHistoryBackup = null;
  renderHistory();
  showToast('直前の価格に戻しました');
});

function renderHistory() {
  const q = $('histSearch').value.trim().toLowerCase();
  const list = loadHistory().filter(item => !q || (item.title + ' ' + item.body).toLowerCase().includes(q));
  const container = $('historyList');
  if (list.length === 0) {
    container.innerHTML = '<div class="empty">保存された履歴はまだありません</div>';
    return;
  }
  container.innerHTML = list.map(item => {
    const data = item.data || {};
    const sale = (item.profitInfo && item.profitInfo.sale) ? item.profitInfo.sale : (parseFloat(data.salePrice) || 0);
    const cost = parseFloat(data.costPrice) || 0;
    const ship = parseFloat(data.shippingCost) || 210;
    const rate = parseFloat(data.feeRate) || 10;
    const floor = parseFloat(data.floorPrice) || 0;
    const url = (data.itemUrl || '').trim();

    let priceHtml = '';
    let isAtFloor = false;

    if (sale > 0) {
      const p = computeProfitObj(sale, cost, ship, rate);
      const tenOff = calcTenPercentOff(sale);
      const pTen = computeProfitObj(tenOff, cost, ship, rate);
      isAtFloor = (floor > 0 && sale <= floor) || sale <= 300;
      const floorText = floor > 0 ? ` / 底値¥${floor.toLocaleString()}` : '';
      priceHtml = `
        <div class="history-price-box ${isAtFloor ? 'warn-floor' : ''}">
          <span class="history-price-main" onclick="copyPrice(${sale})" title="タップで価格コピー">¥${sale.toLocaleString()}</span>
          <span class="history-price-sub">利益 ¥${p.profit.toLocaleString()} (${p.margin}%)${floorText}${isAtFloor ? ' ⚠️底値' : ''}</span>
          <div class="history-price-ten">10%引き目安：¥${tenOff.toLocaleString()}（利益 ¥${pTen.profit.toLocaleString()} / ${pTen.margin}%）</div>
        </div>
        <div class="btn-row" style="margin-top:6px;">
          <button class="btn btn-warn btn-sm btn-flex" onclick="discountItem(${item.id}, 'minus100')">−100円</button>
          <button class="btn btn-warn btn-sm btn-flex" onclick="discountItem(${item.id}, 'minus10pct')">10%引き</button>
          <button class="btn btn-ghost btn-sm" onclick="copyPrice(${sale})">価格コピー</button>
        </div>
      `;
    }

    const linkBtn = url
      ? `<a class="btn btn-blue btn-sm btn-flex" href="${escapeHtml(url)}" target="_blank" rel="noopener">↗ 商品ページ</a>`
      : `<button class="btn btn-ghost btn-sm btn-flex" onclick="editItemUrl(${item.id})">＋ URL登録</button>`;

    const editUrlBtn = url
      ? `<button class="btn btn-ghost btn-sm" onclick="editItemUrl(${item.id})">URL編集</button>`
      : '';

    return `
      <div class="history-item ${isAtFloor ? 'at-floor' : ''}">
        <div class="history-title">${escapeHtml(item.title)}</div>
        <div class="history-meta">${escapeHtml(item.savedAt)}</div>
        ${priceHtml}
        <div class="history-body">${escapeHtml(item.body)}</div>
        <div class="btn-row" style="margin-top:8px;">
          ${linkBtn}
          ${editUrlBtn}
          <button class="btn btn-ghost btn-sm btn-flex" onclick="restoreItem(${item.id})">読込</button>
          <button class="btn btn-ghost btn-sm btn-flex" onclick="copyItem(${item.id})">全文コピー</button>
          <button class="btn btn-ghost btn-sm" onclick="deleteItem(${item.id})">削除</button>
        </div>
      </div>
    `;
  }).join('');
}

function escapeHtml(str) {
  return String(str).replace(/[&<>"']/g, s => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[s]));
}

window.restoreItem = (id) => {
  const item = loadHistory().find(x => x.id === id);
  if (!item || !item.data) return;
  fields.forEach(f => { if (item.data[f] !== undefined) $(f).value = item.data[f]; });
  manualSearchQuery = false;
  generate();
  document.querySelector('.nav-item[data-tab="editor"]').click();
  showToast('履歴から読み込みました');
};

window.copyItem = (id) => {
  const item = loadHistory().find(x => x.id === id);
  if (item) copyText(`${item.title}\n\n${item.body}`, '履歴のタグ');
};

window.deleteItem = (id) => {
  if (!confirm('この履歴を削除しますか？')) return;
  saveHistory(loadHistory().filter(x => x.id !== id));
  renderHistory();
  showToast('削除しました');
};

$('histSearch').addEventListener('input', renderHistory);
$('btnClearHistory').addEventListener('click', () => {
  if (!confirm('履歴をすべて削除しますか？')) return;
  saveHistory([]);
  renderHistory();
  showToast('全削除しました');
});
$('btnExportJson').addEventListener('click', () => {
  const blob = new Blob([JSON.stringify(loadHistory(), null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'merutag_history.json';
  a.click();
});

syncTplInputs();
saveHistory(loadHistory());
generate();
</script>
</body>
</html>
