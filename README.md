<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<title>メル札</title>
<style>
  :root {
    --bg: #f2f3f7;
    --surface: #ffffff;
    --surface-2: #f8f9fb;
    --text: #181a1f;
    --muted: #6c727f;
    --border: rgba(0, 0, 0, 0.08);
    --accent: #e53935;
    --accent-dark: #c62828;
    --accent-soft: #ffebee;
    --blue: #1976d2;
    --blue-soft: #e3f2fd;
    --ok: #2e7d32;
    --ok-soft: #e8f5e9;
    --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.05);
    --shadow-md: 0 6px 20px rgba(0, 0, 0, 0.08);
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

  /* トップヘッダー */
  header {
    position: sticky;
    top: 0;
    z-index: 30;
    background: rgba(255, 255, 255, 0.88);
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--border);
    padding: calc(env(safe-area-inset-top) + 10px) 16px 10px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .app-brand {
    display: flex;
    align-items: center;
    gap: 8px;
    font-weight: 800;
    font-size: 1.05rem;
    letter-spacing: -0.02em;
  }

  .app-icon {
    width: 28px;
    height: 28px;
    border-radius: 8px;
    background: linear-gradient(135deg, #ff5252, #d32f2f);
    color: #fff;
    display: grid;
    place-items: center;
    font-size: 0.9rem;
    font-weight: 900;
    box-shadow: 0 2px 6px rgba(229, 57, 53, 0.35);
  }

  .header-pill {
    font-size: 0.72rem;
    font-weight: 700;
    color: var(--accent);
    background: var(--accent-soft);
    padding: 4px 10px;
    border-radius: 999px;
  }

  /* メイン領域 */
  main {
    max-width: 640px;
    margin: 0 auto;
    padding: 12px 12px calc(var(--nav-h) + env(safe-area-inset-bottom) + 92px);
  }

  .hidden { display: none !important; }

  /* カード */
  .card {
    background: var(--surface);
    border-radius: var(--radius);
    padding: 14px;
    margin-bottom: 12px;
    box-shadow: var(--shadow-sm);
    border: 1px solid var(--border);
  }

  .card-title {
    font-size: 0.9rem;
    font-weight: 800;
    margin: 0 0 10px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }

  .smart-card {
    background: linear-gradient(180deg, #fff5f5 0%, #ffffff 65%);
    border: 1.5px solid rgba(229, 57, 53, 0.28);
  }

  .profit-card {
    background: linear-gradient(180deg, #f3f8ff 0%, #ffffff 70%);
    border: 1px solid rgba(25, 118, 210, 0.18);
  }

  /* フォーム */
  label.field {
    display: block;
    font-size: 0.74rem;
    font-weight: 700;
    color: var(--muted);
    margin-bottom: 4px;
  }

  input[type="text"],
  input[type="number"],
  textarea,
  select {
    width: 100%;
    padding: 11px 12px;
    border: 1px solid rgba(0, 0, 0, 0.12);
    border-radius: 12px;
    font-size: 16px;
    font-family: inherit;
    background: var(--surface-2);
    color: var(--text);
    transition: border-color 0.15s, background 0.15s;
  }

  input:focus, textarea:focus, select:focus {
    outline: none;
    border-color: var(--accent);
    background: #fff;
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

  /* ボタン */
  .btn-row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 10px;
  }

  .btn {
    border: 1px solid rgba(0, 0, 0, 0.1);
    background: #fff;
    color: var(--text);
    padding: 10px 14px;
    border-radius: 12px;
    font-size: 0.85rem;
    font-weight: 700;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    transition: transform 0.08s ease, background 0.15s;
    user-select: none;
  }

  .btn:active {
    transform: scale(0.96);
  }

  .btn-primary {
    background: var(--accent);
    color: #fff;
    border-color: var(--accent);
    box-shadow: 0 3px 10px rgba(229, 57, 53, 0.28);
  }

  .btn-ok {
    background: var(--ok);
    color: #fff;
    border-color: var(--ok);
  }

  .btn-blue {
    background: var(--blue);
    color: #fff;
    border-color: var(--blue);
  }

  .btn-ghost {
    background: var(--surface-2);
    border-color: transparent;
    padding: 6px 10px;
    font-size: 0.78rem;
  }

  .btn-mic-inline {
    background: #181a1f;
    color: #fff;
    border-color: #181a1f;
    padding: 10px 14px;
  }

  .btn-mic-inline.recording {
    background: var(--accent);
    border-color: var(--accent);
    animation: pulse 1.1s infinite;
  }

  .btn-flex { flex: 1; min-width: 110px; }

  /* チップ */
  .chips {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 8px;
  }

  .chip {
    background: var(--surface-2);
    border: 1px solid rgba(0, 0, 0, 0.08);
    padding: 7px 12px;
    border-radius: 999px;
    font-size: 0.78rem;
    font-weight: 600;
    cursor: pointer;
    user-select: none;
    transition: all 0.12s;
  }

  .chip:active { transform: scale(0.94); }

  .chip.active {
    background: var(--accent-soft);
    border-color: var(--accent);
    color: var(--accent);
  }

  /* 文字数カウンター */
  .counter {
    font-size: 0.76rem;
    font-weight: 800;
    padding: 3px 9px;
    border-radius: 999px;
    background: var(--ok-soft);
    color: var(--ok);
  }

  .counter.over {
    background: var(--accent-soft);
    color: var(--accent);
  }

  /* 利益表示 */
  .profit-bar {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
    margin-top: 12px;
    background: #fff;
    border-radius: 12px;
    padding: 10px;
    border: 1px solid rgba(25, 118, 210, 0.15);
    text-align: center;
  }

  .profit-bar span {
    display: block;
    font-size: 0.7rem;
    color: var(--muted);
    font-weight: 600;
  }

  .profit-bar strong {
    font-size: 1rem;
    font-weight: 800;
  }

  .plus { color: var(--ok); }
  .minus { color: var(--accent); }

  .output-area {
    min-height: 220px;
    font-size: 0.9rem;
    line-height: 1.6;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    background: #fafafa;
  }

  .hint {
    font-size: 0.74rem;
    color: var(--muted);
    margin: 4px 0 0;
  }

  /* 履歴アイテム */
  .history-item {
    background: #fff;
    border-radius: 14px;
    padding: 12px;
    margin-bottom: 10px;
    border: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
  }

  .history-title {
    font-weight: 800;
    font-size: 0.92rem;
    margin-bottom: 2px;
  }

  .history-meta {
    font-size: 0.72rem;
    color: var(--muted);
  }

  .history-profit {
    display: inline-block;
    margin-top: 6px;
    font-size: 0.74rem;
    font-weight: 700;
    color: var(--blue);
    background: var(--blue-soft);
    padding: 3px 8px;
    border-radius: 8px;
  }

  .history-body {
    font-size: 0.78rem;
    color: #444;
    background: var(--surface-2);
    padding: 8px;
    border-radius: 10px;
    margin-top: 8px;
    max-height: 76px;
    overflow: hidden;
    white-space: pre-wrap;
  }

  .empty {
    text-align: center;
    padding: 40px 12px;
    color: var(--muted);
    font-size: 0.9rem;
  }

  /* 片手操作用：下部クイックアクションバー */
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
    border: none;
    background: #181a1f;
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
    animation: pulse 1.1s infinite;
  }

  .fab-copy {
    flex: 1.2;
    height: 48px;
    border-radius: 999px;
    border: none;
    background: var(--accent);
    color: #fff;
    font-size: 0.88rem;
    font-weight: 800;
    box-shadow: 0 6px 18px rgba(229, 57, 53, 0.35);
    cursor: pointer;
  }

  .fab-copy:active { transform: scale(0.95); }

  .fab-save {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    border: none;
    background: var(--ok);
    color: #fff;
    font-size: 1.1rem;
    font-weight: 800;
    box-shadow: 0 6px 16px rgba(46, 125, 50, 0.3);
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
    0% { box-shadow: 0 0 0 0 rgba(229, 57, 53, 0.55); }
    70% { box-shadow: 0 0 0 12px rgba(229, 57, 53, 0); }
    100% { box-shadow: 0 0 0 0 rgba(229, 57, 53, 0); }
  }

  /* ボトムナビゲーションバー */
  nav.bottom-nav {
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    z-index: 50;
    height: calc(var(--nav-h) + env(safe-area-inset-bottom));
    padding-bottom: env(safe-area-inset-bottom);
    background: rgba(255, 255, 255, 0.94);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border-top: 1px solid var(--border);
    display: grid;
    grid-template-columns: repeat(3, 1fr);
  }

  .nav-item {
    border: none;
    background: transparent;
    color: var(--muted);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 3px;
    font-size: 0.7rem;
    font-weight: 700;
    cursor: pointer;
  }

  .nav-item .icon {
    font-size: 1.25rem;
    line-height: 1;
  }

  .nav-item.active {
    color: var(--accent);
  }

  /* トースト通知 */
  .toast {
    position: fixed;
    left: 50%;
    top: calc(env(safe-area-inset-top) + 64px);
    transform: translateX(-50%) translateY(-16px);
    background: rgba(24, 26, 31, 0.94);
    color: #fff;
    padding: 10px 18px;
    border-radius: 999px;
    font-size: 0.84rem;
    font-weight: 700;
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
    <div class="app-icon">札</div>
    <span>メル札ジェネレーター</span>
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
      <textarea id="rawInput" rows="3" placeholder="例：無印のデニムジャケット、XL、肩幅47、身幅55、着丈68、袖丈65、裄丈88、未使用に近い、1〜3日で発送"></textarea>
      <div class="btn-row">
        <button class="btn btn-mic-inline" id="btnMicInline" type="button">
          <svg class="mic-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" x2="12" y1="19" y2="22"/></svg>
          <span>マイク</span>
        </button>
        <button class="btn btn-primary btn-flex" id="btnParse" type="button">⚡ 自動反映</button>
        <button class="btn" id="btnClearRaw" type="button">クリア</button>
      </div>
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

    <div class="card profit-card">
      <div class="card-title"><span>🔎 相場検索 & 💰 利益</span></div>
      <input type="text" id="searchQuery" placeholder="相場検索キーワード（自動入力）">
      <div class="btn-row">
        <button class="btn btn-blue btn-flex" id="btnMercariSold" type="button">メルカリ売切</button>
        <button class="btn btn-flex" id="btnMercariOnSale" type="button">販売中</button>
        <button class="btn btn-flex" id="btnYahooClosed" type="button">ヤフオク相場</button>
        <button class="btn btn-flex" id="btnAucfan" type="button">オークファン</button>
      </div>

      <div class="grid-2" style="margin-top:12px;">
        <div><label class="field">想定売価（円）</label><input type="number" inputmode="numeric" id="salePrice" placeholder="3500"></div>
        <div><label class="field">仕入れ値（円）</label><input type="number" inputmode="numeric" id="costPrice" placeholder="800"></div>
        <div><label class="field">送料（円）</label><input type="number" inputmode="numeric" id="shippingCost" value="210"></div>
        <div><label class="field">手数料（%）</label><input type="number" inputmode="numeric" id="feeRate" value="10"></div>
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

    <div class="card">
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
        <span>保存した札 (<span id="histCountTitle">0</span>)</span>
        <div style="display:flex; gap:6px;">
          <button class="btn btn-ghost" id="btnExportJson" type="button">JSON</button>
          <button class="btn btn-ghost" id="btnClearHistory" type="button">全削除</button>
        </div>
      </div>
      <input type="text" id="histSearch" placeholder="キーワードで検索" style="margin-bottom:12px;">
      <div id="historyList"></div>
    </div>
  </section>
</main>

<!-- 片手操作クイックバー（作成タブのみ表示） -->
<div class="quick-bar" id="quickBar">
  <button class="fab-rec" id="btnRecord" type="button">
    <svg class="mic-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3Z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" x2="12" y1="19" y2="22"/></svg>
    <span>マイク</span>
  </button>
  <button class="fab-copy" id="btnCopyAll" type="button">📋 全コピー</button>
  <button class="fab-save" id="btnSaveHistory" type="button" title="履歴に保存">＋</button>
</div>

<!-- ボトムナビ -->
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
const STORAGE_KEY = 'mercari_fuda_history_v1';
const TPL_KEY = 'mercari_fuda_template_v1';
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
  'salePrice', 'costPrice', 'shippingCost', 'feeRate'
];

let manualSearchQuery = false;
let toastTimer = null;

function showToast(msg) {
  const el = $('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 2200);
}

// テンプレート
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

// タブ切り替え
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
  const rate = parseFloat($('feeRate').value) || 0;

  const fee = Math.floor(sale * (rate / 100));
  const profit = sale - fee - ship - cost;
  const margin = sale > 0 ? Math.round((profit / sale) * 100) : 0;

  $('calcFee').textContent = `¥${fee.toLocaleString()}`;
  const pEl = $('calcProfit');
  pEl.textContent = `¥${profit.toLocaleString()}`;
  pEl.className = profit > 0 ? 'plus' : (profit < 0 ? 'minus' : '');
  $('calcMargin').textContent = `${margin}%`;
  return { sale, cost, ship, rate, fee, profit, margin };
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
    $('searchQuery').value = [brand, item, size].filter(Boolean).join(' ');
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
  let remaining = text.replace(/ /g, ' ').replace(/，|,/g, '、').replace(/から/g, '〜').replace(/センチ|cm/gi, '').trim();
  if (!remaining) return;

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
  showToast('自動読み取りして反映しました');
}

$('btnParse').addEventListener('click', () => parseRawText($('rawInput').value));
$('btnClearRaw').addEventListener('click', () => { $('rawInput').value = ''; });
$('btnDemoText').addEventListener('click', () => {
  $('rawInput').value = '無印良品のデニムジャケット、XL、ネイビー、肩幅47、身幅55、着丈68、袖丈65、裄丈88、未使用に近い、スナップボタン、1〜3日で発送';
  parseRawText($('rawInput').value);
});

// 音声入力（下部マイク＆カード内マイク共通）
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

// コピー
function copyText(text, label) {
  navigator.clipboard.writeText(text).then(() => showToast(`${label}をコピーしました`));
}
$('btnCopyTitle').addEventListener('click', () => copyText($('outTitle').value, 'タイトル'));
$('btnCopyBody').addEventListener('click', () => copyText($('outBody').value, '本文'));
$('btnCopyAll').addEventListener('click', () => copyText(`${$('outTitle').value}\n\n${$('outBody').value}`, 'タイトル＋本文'));

// リセット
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

// 履歴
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
    title: title || '（無題の札）',
    body,
    data,
    profitInfo: calcProfit()
  });
  saveHistory(list);
  showToast('履歴に保存しました');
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
    const pHtml = (item.profitInfo && item.profitInfo.sale > 0)
      ? `<div class="history-profit">売価 ¥${item.profitInfo.sale.toLocaleString()} / 利益 ¥${item.profitInfo.profit.toLocaleString()} (${item.profitInfo.margin}%)</div>`
      : '';
    return `
      <div class="history-item">
        <div class="history-title">${escapeHtml(item.title)}</div>
        <div class="history-meta">${escapeHtml(item.savedAt)}</div>
        ${pHtml}
        <div class="history-body">${escapeHtml(item.body)}</div>
        <div class="btn-row">
          <button class="btn btn-ghost btn-flex" onclick="restoreItem(${item.id})">読み込む</button>
          <button class="btn btn-ghost btn-flex" onclick="copyItem(${item.id})">コピー</button>
          <button class="btn btn-ghost" onclick="deleteItem(${item.id})">削除</button>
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
  if (item) copyText(`${item.title}\n\n${item.body}`, '履歴の札');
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
  a.download = 'mercari_history.json';
  a.click();
});

syncTplInputs();
saveHistory(loadHistory());
generate();
</script>
</body>
</html>
