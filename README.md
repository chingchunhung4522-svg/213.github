# 213.github<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>流通管理科技專案報告</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700;900&family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #030712;
    --bg2: #0a1628;
    --cyan: #00d4ff;
    --cyan2: #00f5ff;
    --amber: #f59e0b;
    --green: #10b981;
    --text: #e2e8f0;
    --muted: #64748b;
    --card: rgba(0,212,255,0.04);
    --border: rgba(0,212,255,0.15);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Noto Sans TC', sans-serif;
    overflow-x: hidden;
    line-height: 1.7;
  }

  /* ── Grid noise texture ── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(0,212,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,212,255,0.03) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none;
    z-index: 0;
  }

  /* ── HERO ── */
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 4rem 2rem;
    overflow: hidden;
  }

  .hero-glow {
    position: absolute;
    top: 30%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 700px;
    height: 700px;
    background: radial-gradient(circle, rgba(0,212,255,0.12) 0%, transparent 70%);
    pointer-events: none;
    animation: pulse 4s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 0.6; transform: translate(-50%, -50%) scale(1); }
    50% { opacity: 1; transform: translate(-50%, -50%) scale(1.1); }
  }

  .hero-tag {
    font-family: 'Orbitron', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.3em;
    color: var(--cyan);
    text-transform: uppercase;
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.2s forwards;
  }

  .hero h1 {
    font-family: 'Orbitron', monospace;
    font-size: clamp(2rem, 6vw, 4.5rem);
    font-weight: 900;
    line-height: 1.1;
    background: linear-gradient(135deg, #fff 0%, var(--cyan) 50%, var(--cyan2) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 1rem;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.4s forwards;
  }

  .hero-sub {
    font-size: 1.2rem;
    color: var(--muted);
    max-width: 600px;
    margin: 0 auto 3rem;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.6s forwards;
  }

  .hero-stats {
    display: flex;
    gap: 3rem;
    flex-wrap: wrap;
    justify-content: center;
    opacity: 0;
    animation: fadeUp 0.8s ease 0.8s forwards;
  }

  .stat-item {
    text-align: center;
  }

  .stat-num {
    font-family: 'Orbitron', monospace;
    font-size: 2.5rem;
    font-weight: 900;
    color: var(--cyan);
    display: block;
  }

  .stat-label {
    font-size: 0.85rem;
    color: var(--muted);
    letter-spacing: 0.1em;
  }

  .scroll-hint {
    position: absolute;
    bottom: 2rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    color: var(--muted);
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    animation: bounce 2s ease-in-out infinite;
  }

  .scroll-hint::after {
    content: '';
    width: 1px;
    height: 40px;
    background: linear-gradient(to bottom, var(--cyan), transparent);
  }

  @keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(8px); }
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ── SECTIONS ── */
  section {
    position: relative;
    z-index: 1;
    padding: 5rem 2rem;
    max-width: 1200px;
    margin: 0 auto;
  }

  .section-label {
    font-family: 'Orbitron', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.4em;
    color: var(--cyan);
    text-transform: uppercase;
    margin-bottom: 0.5rem;
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  .section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(to right, var(--border), transparent);
  }

  .section-title {
    font-size: clamp(1.8rem, 4vw, 3rem);
    font-weight: 700;
    color: #fff;
    margin-bottom: 3rem;
    line-height: 1.2;
  }

  .section-title span {
    color: var(--cyan);
  }

  /* ── INTRO ── */
  .intro-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-bottom: 2rem;
  }

  @media (max-width: 768px) {
    .intro-grid { grid-template-columns: 1fr; }
  }

  .intro-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 2rem;
    position: relative;
    overflow: hidden;
    transition: border-color 0.3s, transform 0.3s;
  }

  .intro-card:hover {
    border-color: rgba(0,212,255,0.4);
    transform: translateY(-4px);
  }

  .intro-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(to right, var(--cyan), transparent);
  }

  .intro-icon {
    font-size: 2.5rem;
    margin-bottom: 1rem;
  }

  .intro-card h3 {
    font-size: 1.2rem;
    font-weight: 700;
    color: #fff;
    margin-bottom: 0.75rem;
  }

  .intro-card p {
    color: var(--muted);
    font-size: 0.95rem;
    line-height: 1.7;
  }

  /* ── TECH SHOWCASE ── */
  .tech-showcase {
    background: linear-gradient(135deg, var(--bg2), var(--bg));
    border-radius: 0;
    padding: 5rem 0;
    margin: 0;
    max-width: 100%;
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
  }

  .tech-showcase > .inner {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .tech-cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
    margin-top: 3rem;
  }

  .tech-card {
    background: rgba(0,0,0,0.4);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 2rem;
    position: relative;
    overflow: hidden;
    transition: all 0.3s ease;
    cursor: pointer;
  }

  .tech-card:hover {
    border-color: var(--cyan);
    box-shadow: 0 0 30px rgba(0,212,255,0.1);
    transform: translateY(-6px);
  }

  .tech-card-num {
    font-family: 'Orbitron', monospace;
    font-size: 0.7rem;
    color: var(--cyan);
    letter-spacing: 0.3em;
    margin-bottom: 1rem;
    opacity: 0.6;
  }

  .tech-card-icon {
    font-size: 3rem;
    margin-bottom: 1rem;
  }

  .tech-card h3 {
    font-size: 1.3rem;
    font-weight: 700;
    color: #fff;
    margin-bottom: 0.5rem;
  }

  .tech-card .subtitle {
    font-size: 0.8rem;
    color: var(--cyan);
    font-family: 'Orbitron', monospace;
    letter-spacing: 0.1em;
    margin-bottom: 1rem;
  }

  .tech-card p {
    color: #94a3b8;
    font-size: 0.9rem;
    line-height: 1.7;
  }

  .tech-card .tag {
    display: inline-block;
    margin-top: 1.25rem;
    background: rgba(0,212,255,0.1);
    border: 1px solid rgba(0,212,255,0.3);
    border-radius: 20px;
    padding: 0.25rem 0.75rem;
    font-size: 0.75rem;
    color: var(--cyan);
  }

  /* ── VIDEO SECTION ── */
  .videos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
    gap: 1.5rem;
    margin-top: 3rem;
  }

  .video-card {
    background: rgba(0,0,0,0.5);
    border: 1px solid var(--border);
    border-radius: 16px;
    overflow: hidden;
    transition: all 0.3s;
  }

  .video-card:hover {
    border-color: rgba(0,212,255,0.5);
    box-shadow: 0 8px 40px rgba(0,0,0,0.5);
    transform: translateY(-4px);
  }

  .video-thumb {
    position: relative;
    padding-bottom: 56.25%;
    background: var(--bg2);
    overflow: hidden;
  }

  .video-thumb iframe {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    border: 0;
  }

  .video-info {
    padding: 1.25rem 1.5rem;
  }

  .video-info h4 {
    font-size: 1rem;
    font-weight: 600;
    color: #fff;
    margin-bottom: 0.5rem;
    line-height: 1.4;
  }

  .video-info p {
    font-size: 0.85rem;
    color: var(--muted);
  }

  /* ── TIMELINE ── */
  .timeline {
    position: relative;
    padding-left: 3rem;
    margin-top: 3rem;
  }

  .timeline::before {
    content: '';
    position: absolute;
    left: 0.75rem;
    top: 0; bottom: 0;
    width: 1px;
    background: linear-gradient(to bottom, var(--cyan), transparent);
  }

  .tl-item {
    position: relative;
    margin-bottom: 2.5rem;
    opacity: 0;
    transform: translateX(-20px);
    transition: all 0.5s ease;
  }

  .tl-item.visible {
    opacity: 1;
    transform: translateX(0);
  }

  .tl-dot {
    position: absolute;
    left: -2.25rem;
    top: 0.3rem;
    width: 14px; height: 14px;
    background: var(--cyan);
    border-radius: 50%;
    box-shadow: 0 0 10px var(--cyan);
  }

  .tl-content {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.5rem;
  }

  .tl-content h4 {
    font-size: 1.1rem;
    font-weight: 700;
    color: #fff;
    margin-bottom: 0.5rem;
  }

  .tl-content p {
    color: var(--muted);
    font-size: 0.9rem;
  }

  /* ── FOOTER ── */
  footer {
    position: relative;
    z-index: 1;
    border-top: 1px solid var(--border);
    text-align: center;
    padding: 3rem 2rem;
    color: var(--muted);
    font-size: 0.85rem;
  }

  footer .logo {
    font-family: 'Orbitron', monospace;
    font-size: 1.2rem;
    color: var(--cyan);
    margin-bottom: 0.5rem;
    letter-spacing: 0.2em;
  }

  /* ── REVEAL ANIMATION ── */
  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1rem 2rem;
    background: rgba(3,7,18,0.85);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
  }

  .nav-logo {
    font-family: 'Orbitron', monospace;
    font-size: 0.9rem;
    color: var(--cyan);
    letter-spacing: 0.2em;
    text-decoration: none;
  }

  .nav-links {
    display: flex;
    gap: 2rem;
    list-style: none;
  }

  .nav-links a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.85rem;
    transition: color 0.2s;
    letter-spacing: 0.05em;
  }

  .nav-links a:hover { color: var(--cyan); }

  @media (max-width: 600px) {
    .nav-links { display: none; }
  }

  /* ── DIVIDER ── */
  .divider {
    height: 1px;
    background: linear-gradient(to right, transparent, var(--border), transparent);
    max-width: 1200px;
    margin: 0 auto;
  }
</style>
</head>
<body>

<nav>
  <a href="#" class="nav-logo">LOGISTICS TECH</a>
  <ul class="nav-links">
    <li><a href="#intro">概覽</a></li>
    <li><a href="#tech">核心技術</a></li>
    <li><a href="#videos">影片資料</a></li>
    <li><a href="#trends">趨勢展望</a></li>
  </ul>
</nav>

<!-- HERO -->
<div class="hero">
  <div class="hero-glow"></div>
  <div class="hero-tag">流通管理科技專案報告 · 2025</div>
  <h1>物流科技<br>智能革命</h1>
  <p class="hero-sub">從機器人倉儲、無人機配送到人機協作，探索現代流通管理的科技突破浪潮</p>
  <div class="hero-stats">
    <div class="stat-item">
      <span class="stat-num">5+</span>
      <span class="stat-label">核心科技領域</span>
    </div>
    <div class="stat-item">
      <span class="stat-num">20分</span>
      <span class="stat-label">無人機送餐時間</span>
    </div>
    <div class="stat-item">
      <span class="stat-num">-19°C</span>
      <span class="stat-label">自動化冷鏈倉儲</span>
    </div>
    <div class="stat-item">
      <span class="stat-num">24/7</span>
      <span class="stat-label">智能機器人運作</span>
    </div>
  </div>
  <div class="scroll-hint">SCROLL</div>
</div>

<!-- INTRO -->
<section id="intro">
  <div class="section-label">報告概覽</div>
  <h2 class="section-title reveal">科技重塑<span>物流產業</span>版圖</h2>
  <div class="intro-grid reveal">
    <div class="intro-card">
      <div class="intro-icon">🤖</div>
      <h3>人機協作新典範</h3>
      <p>亞馬遜等全球物流巨頭積極導入機器人技術，透過人機協作模式提升倉儲效率，從撿貨、入庫到配送，全面自動化正加速落地。</p>
    </div>
    <div class="intro-card">
      <div class="intro-icon">🚁</div>
      <h3>低空經濟崛起</h3>
      <p>無人機送餐配送已突破20分鐘極速門檻，專家預測「低空經濟時代」正式來臨，無人機物流將成為偏鄉及城市最後一哩路的關鍵解方。</p>
    </div>
    <div class="intro-card">
      <div class="intro-icon">❄️</div>
      <h3>智能冷鏈突破</h3>
      <p>統一新物流園區實現零下19度環境全自動化補貨作業，機器人取代人工在極端低溫環境中持續運作，大幅提升冷鏈供應鏈效率。</p>
    </div>
    <div class="intro-card">
      <div class="intro-icon">💡</div>
      <h3>台灣製造業轉型</h3>
      <p>機器手臂技術在台灣物流業快速普及，探討其是否真正取代人力，以及台灣企業如何在自動化浪潮中尋找轉型新思路與競爭優勢。</p>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- TECH SHOWCASE -->
<div class="tech-showcase" id="tech">
  <div class="inner">
    <div class="section-label">核心技術解析</div>
    <h2 class="section-title reveal">五大<span>科技應用</span>領域</h2>
    <div class="tech-cards">

      <div class="tech-card reveal">
        <div class="tech-card-num">01 / AMAZON</div>
        <div class="tech-card-icon">📦</div>
        <h3>亞馬遜配送站</h3>
        <div class="subtitle">HUMAN-ROBOT COLLABORATION</div>
        <p>亞馬遜配送站導入科技系統，實現人機協作無縫整合。透過智能分揀系統與機械輔助設備，大幅縮短配送前置時間，並降低工作人員的體力負荷。</p>
        <span class="tag">人機協作</span>
      </div>

      <div class="tech-card reveal">
        <div class="tech-card-num">02 / DRONE DELIVERY</div>
        <div class="tech-card-icon">🚁</div>
        <h3>無人機偏鄉送餐</h3>
        <div class="subtitle">LOW-ALTITUDE ECONOMY</div>
        <p>無人機配送技術突破地理限制，偏鄉地區僅需20分鐘即可完成配送。低空經濟時代的到來，預示著物流配送模式將迎來根本性變革。</p>
        <span class="tag">低空經濟</span>
      </div>

      <div class="tech-card reveal">
        <div class="tech-card-num">03 / AMAZON BLUEBIRD</div>
        <div class="tech-card-icon">🦾</div>
        <h3>亞馬遜「藍鳥」機器人</h3>
        <div class="subtitle">AUTONOMOUS FULFILLMENT</div>
        <p>亞馬遜最新「藍鳥」機器人系統能全自動完成撿貨與入庫作業。這款高度靈活的機器人透過AI視覺識別與精準機械臂，實現高度自主化的倉儲作業。</p>
        <span class="tag">自主機器人</span>
      </div>

      <div class="tech-card reveal">
        <div class="tech-card-num">04 / COLD CHAIN</div>
        <div class="tech-card-icon">❄️</div>
        <h3>統一新物流園區冷鏈</h3>
        <div class="subtitle">AUTONOMOUS COLD STORAGE</div>
        <p>在零下19度極低溫環境中，統一新物流園區實現完全自動化補貨作業。機器人系統無需人工干預，全天候在低溫倉儲環境中精準作業。</p>
        <span class="tag">冷鏈自動化</span>
      </div>

      <div class="tech-card reveal">
        <div class="tech-card-num">05 / TAIWAN</div>
        <div class="tech-card-icon">🏭</div>
        <h3>台灣機器手臂應用</h3>
        <div class="subtitle">TAIWAN NEW APPROACH</div>
        <p>台灣物流業積極引進機器手臂技術，深入探討自動化與人力就業之間的平衡。台灣新思路：如何在科技升級中保持人力價值並創造新型態職缺。</p>
        <span class="tag">台灣轉型</span>
      </div>

    </div>
  </div>
</div>

<!-- VIDEOS -->
<section id="videos">
  <div class="section-label">影片參考資料</div>
  <h2 class="section-title reveal">深度<span>影片</span>報導</h2>
  <p class="reveal" style="color:var(--muted); margin-top:-2rem; margin-bottom:1rem;">本報告收錄五部精選影片，涵蓋亞馬遜物流科技、無人機送餐、冷鏈自動化與台灣機器手臂應用等主題。</p>
  <div class="videos-grid">

    <div class="video-card reveal">
      <div class="video-thumb">
        <iframe src="https://www.youtube.com/embed/KJppS6MRGrA" allowfullscreen loading="lazy"></iframe>
      </div>
      <div class="video-info">
        <h4>亞馬遜配送站科技助攻人機協作</h4>
        <p>中央社影音新聞 · 深入解析亞馬遜如何透過科技強化人機協作模式</p>
      </div>
    </div>

    <div class="video-card reveal">
      <div class="video-thumb">
        <iframe src="https://www.youtube.com/embed/XHjHEufrcno" allowfullscreen loading="lazy"></iframe>
      </div>
      <div class="video-info">
        <h4>無人機偏鄉送餐只要20分鐘！</h4>
        <p>十點不一樣 20251226 · 低空經濟時代來臨，專家深度解析未來趨勢</p>
      </div>
    </div>

    <div class="video-card reveal">
      <div class="video-thumb">
        <iframe src="https://www.youtube.com/embed/WBBd3A54h24" allowfullscreen loading="lazy"></iframe>
      </div>
      <div class="video-info">
        <h4>亞馬遜「藍鳥」機器人 撿貨入庫全包辦</h4>
        <p>十點不一樣 20251024 · 全球最先進倉儲機器人實戰展示</p>
      </div>
    </div>

    <div class="video-card reveal">
      <div class="video-thumb">
        <iframe src="https://www.youtube.com/embed/GhH6RfI7tTU" allowfullscreen loading="lazy"></iframe>
      </div>
      <div class="video-info">
        <h4>直擊統一新物流園區 零下19度補貨不求人</h4>
        <p>冷鏈自動化革命 · 極端低溫環境下的全自動倉儲作業實況</p>
      </div>
    </div>

    <div class="video-card reveal">
      <div class="video-thumb">
        <iframe src="https://www.youtube.com/embed/1cclComCXiQ" allowfullscreen loading="lazy"></iframe>
      </div>
      <div class="video-info">
        <h4>機器手臂取代人類？台灣新思路</h4>
        <p>三立iNEWS 20250922 · 台灣物流業自動化轉型與人力就業新思維</p>
      </div>
    </div>

  </div>
</section>

<div class="divider"></div>

<!-- TRENDS -->
<section id="trends">
  <div class="section-label">趨勢展望</div>
  <h2 class="section-title reveal">物流科技<span>發展脈絡</span></h2>
  <div class="timeline">
    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-content">
        <h4>🏭 倉儲自動化全面普及</h4>
        <p>機器人系統從亞馬遜等電商巨頭延伸至台灣本土物流業，撿貨、分揀、入庫等重複性高風險工作逐步由機器接手，人力轉向監控、維修與優化等高附加價值角色。</p>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-content">
        <h4>🚁 低空物流生態系建立</h4>
        <p>無人機配送從試驗走向商業化落地，偏鄉醫療物資、餐飲配送等場景率先突破。低空交通管理（UTM）法規逐步完善，低空經濟產業生態系正式成型。</p>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-content">
        <h4>❄️ 智能冷鏈供應鏈升級</h4>
        <p>冷鏈全程溫控自動化解決方案快速成熟，結合IoT感測器、AI預測維護與機器人作業系統，確保食品藥品在最嚴苛環境下的品質安全與供應效率。</p>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-content">
        <h4>🤝 人機協作新型就業模式</h4>
        <p>科技取代重複性勞動的同時，創造出機器人操作員、AI系統維護師、物流數據分析師等新興職缺。台灣流通業正積極培訓跨域人才，迎接人機共融的新工作形態。</p>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-content">
        <h4>🌏 全球供應鏈重組機遇</h4>
        <p>AI與自動化技術重塑全球供應鏈競爭格局，台灣憑藉製造業深厚底蘊與科技整合能力，有望在智能物流設備製造與系統整合領域搶佔國際市場份額。</p>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="logo">LOGISTICS TECH REPORT</div>
  <p>流通管理科技專案報告 · 2025 · 智能物流時代新視野</p>
</footer>

<script>
  // Intersection Observer for reveal animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

  document.querySelectorAll('.reveal, .tl-item').forEach(el => observer.observe(el));

  // Stagger tech cards
  document.querySelectorAll('.tech-card').forEach((card, i) => {
    card.style.transitionDelay = `${i * 0.1}s`;
  });
</script>
</body>
</html>
