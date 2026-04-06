<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Personal Brand Blueprint ✨</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Fredoka+One&display=swap');

    :root {
      --orange:  #FF8C42;
      --purple:  #8B5CF6;
      --green:   #22C55E;
      --teal:    #14B8A6;
      --red:     #EF4444;
      --gold:    #F59E0B;
      --blue:    #1E6EC8;
      --sky:     #3B82F6;
      --dark:    #1e1b4b;
      --white:   #ffffff;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Nunito', sans-serif;
      background: linear-gradient(135deg, #0f172a 0%, #1e1b4b 50%, #0f172a 100%);
      min-height: 100vh;
      overflow-x: hidden;
      color: #fff;
    }

    /* ── floating bubbles bg ── */
    .bubbles-bg { position: fixed; inset: 0; pointer-events: none; z-index: 0; overflow: hidden; }
    .bubble {
      position: absolute;
      border-radius: 50%;
      opacity: .08;
      animation: floatUp linear infinite;
    }
    @keyframes floatUp {
      0%   { transform: translateY(110vh) scale(1); opacity: .08; }
      100% { transform: translateY(-10vh) scale(1.2); opacity: 0; }
    }

    /* ── wrapper ── */
    .wrapper { position: relative; z-index: 1; max-width: 960px; margin: 0 auto; padding: 30px 20px 60px; }

    /* ── hero header ── */
    .hero {
      text-align: center;
      padding: 50px 20px 40px;
      position: relative;
    }
    .hero-badge {
      display: inline-block;
      background: linear-gradient(135deg, var(--orange), var(--gold));
      color: #fff;
      font-family: 'Fredoka One', cursive;
      font-size: 13px;
      letter-spacing: 2px;
      padding: 6px 18px;
      border-radius: 50px;
      margin-bottom: 18px;
      box-shadow: 0 4px 20px rgba(255,140,66,.4);
      animation: pulse 2s ease-in-out infinite;
    }
    @keyframes pulse { 0%,100%{transform:scale(1);} 50%{transform:scale(1.05);} }

    .hero h1 {
      font-family: 'Fredoka One', cursive;
      font-size: clamp(2.4rem, 6vw, 4rem);
      line-height: 1.1;
      background: linear-gradient(135deg, #fff 0%, #c7d2fe 50%, var(--orange) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      margin-bottom: 16px;
      filter: drop-shadow(0 2px 12px rgba(139,92,246,.4));
    }
    .hero p {
      max-width: 580px;
      margin: 0 auto 12px;
      font-size: 1.05rem;
      color: #c7d2fe;
      line-height: 1.7;
    }
    .hero .tagline {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--gold);
      margin-top: 14px;
      letter-spacing: .5px;
    }

    /* ── intro cards row ── */
    .intro-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin: 30px 0;
    }
    @media(max-width:600px){ .intro-row{ grid-template-columns:1fr; } }

    .intro-card {
      background: rgba(255,255,255,.07);
      border: 1.5px solid rgba(255,255,255,.12);
      border-radius: 24px;
      padding: 22px 24px;
      backdrop-filter: blur(12px);
      transition: transform .25s, box-shadow .25s;
    }
    .intro-card:hover { transform: translateY(-4px); box-shadow: 0 12px 40px rgba(139,92,246,.25); }
    .intro-card .icon { font-size: 2rem; margin-bottom: 10px; }
    .intro-card h3 { font-size: 1rem; font-weight: 800; color: var(--gold); margin-bottom: 8px; }
    .intro-card p  { font-size: .88rem; color: #c7d2fe; line-height: 1.65; }

    /* ── wheel ── */
    .wheel-section { text-align: center; margin: 40px 0 10px; }
    .wheel-section h2 {
      font-family: 'Fredoka One', cursive;
      font-size: 1.7rem;
      color: #e0e7ff;
      margin-bottom: 6px;
    }
    .wheel-section p { font-size: .9rem; color: #a5b4fc; margin-bottom: 28px; }

    .wheel-container {
      position: relative;
      width: min(420px, 90vw);
      height: min(420px, 90vw);
      margin: 0 auto 10px;
    }
    .wheel-svg { width: 100%; height: 100%; }

    /* segment hover */
    .wheel-segment { cursor: pointer; transition: filter .2s; }
    .wheel-segment:hover { filter: brightness(1.25) drop-shadow(0 0 10px rgba(255,255,255,.3)); }
    .wheel-segment.active { filter: brightness(1.35) drop-shadow(0 0 14px rgba(255,255,255,.5)); }

    /* center YOU bubble */
    .center-circle {
      position: absolute;
      top: 50%; left: 50%;
      transform: translate(-50%,-50%);
      width: 23%;
      height: 23%;
      background: radial-gradient(circle, #fff 0%, #c7d2fe 60%, var(--sky) 100%);
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-family: 'Fredoka One', cursive;
      font-size: clamp(.9rem, 3vw, 1.4rem);
      color: var(--dark);
      box-shadow: 0 0 0 6px rgba(255,255,255,.2), 0 8px 30px rgba(0,0,0,.4);
      animation: pulse 2.4s ease-in-out infinite;
      pointer-events: none;
    }

    /* ── section cards ── */
    .sections-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
      margin-top: 40px;
    }
    @media(max-width:620px){ .sections-grid{ grid-template-columns:1fr; } }

    .section-card {
      border-radius: 28px;
      overflow: hidden;
      cursor: pointer;
      transition: transform .25s, box-shadow .3s;
      position: relative;
    }
    .section-card:hover  { transform: translateY(-6px) scale(1.01); }
    .section-card.active { transform: translateY(-6px) scale(1.01); }

    .card-header {
      padding: 20px 22px 18px;
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .card-emoji {
      width: 52px; height: 52px;
      border-radius: 50%;
      background: rgba(255,255,255,.22);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.6rem;
      flex-shrink: 0;
      box-shadow: 0 4px 14px rgba(0,0,0,.2);
      transition: transform .3s;
    }
    .section-card:hover .card-emoji { transform: rotate(10deg) scale(1.1); }

    .card-title-wrap { flex: 1; }
    .card-title {
      font-family: 'Fredoka One', cursive;
      font-size: 1.2rem;
      color: #fff;
      line-height: 1.2;
    }
    .card-subtitle { font-size: .78rem; color: rgba(255,255,255,.75); margin-top: 3px; }

    .card-toggle {
      width: 28px; height: 28px;
      border-radius: 50%;
      background: rgba(255,255,255,.22);
      display: flex; align-items: center; justify-content: center;
      font-size: .85rem;
      transition: transform .3s;
      flex-shrink: 0;
    }
    .section-card.active .card-toggle { transform: rotate(180deg); }

    .card-body {
      max-height: 0;
      overflow: hidden;
      transition: max-height .45s cubic-bezier(.4,0,.2,1), padding .3s;
      background: rgba(0,0,0,.18);
    }
    .card-body.open { max-height: 700px; }
    .card-body-inner { padding: 0 22px 22px; }

    .card-body ul {
      list-style: none;
      padding: 0;
      margin: 10px 0 14px;
    }
    .card-body ul li {
      display: flex; gap: 8px;
      font-size: .88rem;
      color: rgba(255,255,255,.88);
      margin-bottom: 7px;
      line-height: 1.55;
    }
    .card-body ul li::before { content: '✦'; flex-shrink: 0; opacity: .7; }

    .card-body p {
      font-size: .88rem;
      color: rgba(255,255,255,.82);
      line-height: 1.65;
      margin-bottom: 10px;
    }

    .action-box {
      background: rgba(255,255,255,.12);
      border-radius: 14px;
      padding: 14px 16px;
      margin-top: 12px;
      border-left: 3px solid rgba(255,255,255,.5);
    }
    .action-box .action-label {
      font-size: .72rem;
      font-weight: 800;
      letter-spacing: 1.5px;
      color: rgba(255,255,255,.6);
      margin-bottom: 6px;
    }
    .action-box p {
      font-size: .86rem;
      color: #fff;
      margin: 0;
    }

    .tip-box {
      background: rgba(255,255,255,.09);
      border-radius: 12px;
      padding: 11px 14px;
      margin-top: 10px;
      font-size: .84rem;
      color: rgba(255,255,255,.78);
      line-height: 1.6;
      font-style: italic;
    }
    .tip-box strong { color: #fff; font-style: normal; }

    .example-box {
      background: rgba(0,0,0,.2);
      border-radius: 12px;
      padding: 12px 16px;
      margin-top: 10px;
      border-left: 3px solid var(--gold);
    }
    .example-box .ex-label {
      font-size: .7rem;
      font-weight: 800;
      letter-spacing: 1.5px;
      color: var(--gold);
      margin-bottom: 5px;
    }
    .example-box p { font-size: .86rem; color: rgba(255,255,255,.85); margin: 0; font-style: italic; }

    /* card color themes */
    .card-orange { background: linear-gradient(135deg, #FF8C42 0%, #f97316 100%); }
    .card-purple { background: linear-gradient(135deg, #8B5CF6 0%, #6d28d9 100%); }
    .card-green  { background: linear-gradient(135deg, #22C55E 0%, #16a34a 100%); }
    .card-teal   { background: linear-gradient(135deg, #14B8A6 0%, #0d9488 100%); }
    .card-red    { background: linear-gradient(135deg, #EF4444 0%, #dc2626 100%); }
    .card-gold   { background: linear-gradient(135deg, #F59E0B 0%, #d97706 100%); }

    /* ── mantra banner ── */
    .mantra {
      margin: 44px 0 10px;
      text-align: center;
      background: linear-gradient(135deg, rgba(139,92,246,.3), rgba(59,130,246,.3));
      border: 1.5px solid rgba(139,92,246,.4);
      border-radius: 28px;
      padding: 32px 28px;
      backdrop-filter: blur(10px);
    }
    .mantra h2 {
      font-family: 'Fredoka One', cursive;
      font-size: clamp(1.5rem, 4vw, 2.2rem);
      background: linear-gradient(90deg, var(--orange), var(--purple), var(--sky));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      margin-bottom: 10px;
    }
    .mantra p { font-size: .95rem; color: #c7d2fe; max-width: 500px; margin: 0 auto; line-height: 1.7; }

    /* ── challenge banner ── */
    .challenge-banner {
      margin: 28px 0 0;
      background: linear-gradient(135deg, var(--gold) 0%, var(--orange) 100%);
      border-radius: 28px;
      padding: 30px 28px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    .challenge-banner::before {
      content: '🔥';
      position: absolute;
      font-size: 6rem;
      opacity: .08;
      top: -10px; right: -10px;
    }
    .challenge-banner h3 {
      font-family: 'Fredoka One', cursive;
      font-size: 1.5rem;
      color: #fff;
      margin-bottom: 8px;
      text-shadow: 0 2px 8px rgba(0,0,0,.2);
    }
    .challenge-banner p { font-size: .9rem; color: rgba(255,255,255,.9); line-height: 1.65; max-width: 480px; margin: 0 auto; }
    .challenge-days {
      display: flex;
      justify-content: center;
      gap: 14px;
      margin-top: 20px;
      flex-wrap: wrap;
    }
    .day-bubble {
      width: 52px; height: 52px;
      background: rgba(255,255,255,.25);
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-family: 'Fredoka One', cursive;
      font-size: .95rem;
      color: #fff;
      box-shadow: 0 4px 12px rgba(0,0,0,.15);
      cursor: pointer;
      transition: transform .2s, background .2s;
      border: 2px solid rgba(255,255,255,.35);
    }
    .day-bubble:hover  { transform: scale(1.15); background: rgba(255,255,255,.4); }
    .day-bubble.done   { background: rgba(255,255,255,.55); color: var(--dark); }

    /* ── footer ── */
    .footer {
      text-align: center;
      margin-top: 50px;
      padding-top: 28px;
      border-top: 1px solid rgba(255,255,255,.1);
    }
    .footer p { font-size: .82rem; color: rgba(255,255,255,.35); }
    .footer .brand { font-family: 'Fredoka One', cursive; font-size: 1rem; color: rgba(255,255,255,.55); margin-bottom: 6px; }

    /* scrollbar */
    ::-webkit-scrollbar { width: 7px; }
    ::-webkit-scrollbar-track { background: #0f172a; }
    ::-webkit-scrollbar-thumb { background: rgba(139,92,246,.5); border-radius: 99px; }

    /* ── progress ring ── */
    .progress-area {
      text-align: center;
      margin: 30px 0 0;
    }
    .progress-area h3 { font-family: 'Fredoka One', cursive; font-size: 1.1rem; color: #a5b4fc; margin-bottom: 14px; }
    .progress-bar-wrap {
      background: rgba(255,255,255,.08);
      border-radius: 99px;
      height: 14px;
      max-width: 380px;
      margin: 0 auto;
      overflow: hidden;
    }
    .progress-bar {
      height: 100%;
      background: linear-gradient(90deg, var(--purple), var(--sky), var(--teal));
      border-radius: 99px;
      width: 0%;
      transition: width .5s ease;
    }
    .progress-text { font-size: .8rem; color: #94a3b8; margin-top: 7px; }

    /* ── tooltip ── */
    [data-tip] { position: relative; }
    [data-tip]::after {
      content: attr(data-tip);
      position: absolute;
      bottom: calc(100% + 8px);
      left: 50%;
      transform: translateX(-50%);
      background: rgba(30,27,74,.95);
      border: 1px solid rgba(255,255,255,.15);
      color: #e0e7ff;
      font-size: .75rem;
      padding: 6px 12px;
      border-radius: 10px;
      white-space: nowrap;
      pointer-events: none;
      opacity: 0;
      transition: opacity .2s;
      z-index: 99;
    }
    [data-tip]:hover::after { opacity: 1; }

    /* shimmer on hero */
    @keyframes shimmer {
      0%   { background-position: -200% center; }
      100% { background-position:  200% center; }
    }
  </style>
</head>
<body>

<!-- floating bubbles -->
<div class="bubbles-bg" id="bubblesContainer"></div>

<div class="wrapper">

  <!-- ── HERO ── -->
  <div class="hero">
    <div class="hero-badge">✨ MODULE · PERSONAL BRANDING ✨</div>
    <h1>Personal Brand<br>Blueprint</h1>
    <p>Your niche tells you <em>what</em> to talk about.<br>
       Your brand tells people <em>why</em> they remember you.</p>
    <p>Two creators can post the exact same content —<br>
       <strong style="color:#fff;">the one with the strong brand wins.</strong></p>
    <p class="tagline">Be Recognizable. Be Trusted. 💫</p>
  </div>

  <!-- ── INTRO CARDS ── -->
  <div class="intro-row">
    <div class="intro-card">
      <div class="icon">🎯</div>
      <h3>What Is Personal Branding?</h3>
      <p>It is <strong>not</strong> a logo. It is how people recognize and remember you. Your brand is built from your niche + your personality working together.</p>
    </div>
    <div class="intro-card">
      <div class="icon">⚡</div>
      <h3>The Golden Rule</h3>
      <p>Trying to appeal to <strong>everyone</strong> weakens your brand. Strong brands attract the <em>right</em> audience — not the biggest one.</p>
    </div>
  </div>

  <!-- ── WHEEL ── -->
  <div class="wheel-section">
    <h2>🎡 The Brand Wheel</h2>
    <p>Tap a segment to jump to that section ↓</p>
    <div class="wheel-container">
      <svg class="wheel-svg" viewBox="0 0 300 300" xmlns="http://www.w3.org/2000/svg">
        <!-- segment paths (6 equal slices, starting top) -->
        <!-- Creator Identity — orange, top-left -->
        <path class="wheel-segment" id="seg-identity" d="M150,150 L150,10 A140,140 0 0,0 28.8,80 Z"
          fill="#FF8C42" onclick="jumpTo('identity')" data-tip="Creator Identity"/>
        <!-- Visual Branding — purple, top-right -->
        <path class="wheel-segment" id="seg-visual" d="M150,150 L28.8,80 A140,140 0 0,0 28.8,220 Z"
          fill="#8B5CF6" onclick="jumpTo('visual')" data-tip="Visual Branding"/>
        <!-- Brand Voice — teal, left -->
        <path class="wheel-segment" id="seg-voice" d="M150,150 L28.8,220 A140,140 0 0,0 150,290 Z"
          fill="#14B8A6" onclick="jumpTo('voice')" data-tip="Brand Voice"/>
        <!-- Content Style — green, bottom-right -->
        <path class="wheel-segment" id="seg-content" d="M150,150 L150,290 A140,140 0 0,0 271.2,220 Z"
          fill="#22C55E" onclick="jumpTo('content')" data-tip="Content Style"/>
        <!-- Storytelling — red, right -->
        <path class="wheel-segment" id="seg-story" d="M150,150 L271.2,220 A140,140 0 0,0 271.2,80 Z"
          fill="#EF4444" onclick="jumpTo('story')" data-tip="Storytelling"/>
        <!-- Consistency — gold, top -->
        <path class="wheel-segment" id="seg-consistency" d="M150,150 L271.2,80 A140,140 0 0,0 150,10 Z"
          fill="#F59E0B" onclick="jumpTo('consistency')" data-tip="Consistency"/>

        <!-- divider lines -->
        <line x1="150" y1="150" x2="150" y2="10"      stroke="rgba(255,255,255,.25)" stroke-width="2"/>
        <line x1="150" y1="150" x2="28.8" y2="80"     stroke="rgba(255,255,255,.25)" stroke-width="2"/>
        <line x1="150" y1="150" x2="28.8" y2="220"    stroke="rgba(255,255,255,.25)" stroke-width="2"/>
        <line x1="150" y1="150" x2="150" y2="290"     stroke="rgba(255,255,255,.25)" stroke-width="2"/>
        <line x1="150" y1="150" x2="271.2" y2="220"   stroke="rgba(255,255,255,.25)" stroke-width="2"/>
        <line x1="150" y1="150" x2="271.2" y2="80"    stroke="rgba(255,255,255,.25)" stroke-width="2"/>

        <!-- segment labels -->
        <text x="95"  y="76"  text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Creator</text>
        <text x="95"  y="87"  text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Identity</text>

        <text x="52"  y="160" text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Visual</text>
        <text x="52"  y="172" text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Branding</text>

        <text x="95"  y="240" text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Brand</text>
        <text x="95"  y="252" text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Voice</text>

        <text x="205" y="240" text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Content</text>
        <text x="205" y="252" text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Style</text>

        <text x="248" y="160" text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Story-</text>
        <text x="248" y="172" text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">telling</text>

        <text x="205" y="76"  text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">Consis-</text>
        <text x="205" y="87"  text-anchor="middle" fill="#fff" font-size="9.5" font-family="Nunito" font-weight="800">tency</text>
      </svg>
      <div class="center-circle">YOU</div>
    </div>
  </div>

  <!-- ── PROGRESS ── -->
  <div class="progress-area">
    <h3>📖 Sections Explored</h3>
    <div class="progress-bar-wrap"><div class="progress-bar" id="progressBar"></div></div>
    <p class="progress-text" id="progressText">0 of 6 sections opened</p>
  </div>

  <!-- ── SECTION CARDS ── -->
  <div class="sections-grid">

    <!-- 1 · Creator Identity -->
    <div class="section-card card-orange" id="identity" onclick="toggleCard(this)">
      <div class="card-header">
        <div class="card-emoji">🙋</div>
        <div class="card-title-wrap">
          <div class="card-title">Creator Identity</div>
          <div class="card-subtitle">Who you help & your niche</div>
        </div>
        <div class="card-toggle">▼</div>
      </div>
      <div class="card-body">
        <div class="card-body-inner">
          <p>Before designing <em>anything</em>, define who you are as a creator. This is the foundation everything else builds on.</p>
          <ul>
            <li>Who do I help?</li>
            <li>What problem do I solve for them?</li>
            <li>What makes my approach different?</li>
          </ul>
          <div class="example-box">
            <div class="ex-label">✦ BRAND STATEMENT EXAMPLE</div>
            <p>"I help beginners start online businesses using AI and digital products."</p>
          </div>
          <p style="margin-top:12px;">Also choose <strong>3 personality words</strong> for your content. These guide how you show up online.</p>
          <ul>
            <li>Educational · Bold · Relatable</li>
            <li>Funny · Honest · Motivational</li>
            <li>Calm · Strategic · Inspiring</li>
          </ul>
          <div class="tip-box"><strong>💡 Tip:</strong> Your personality words should feel <em>natural</em>, not like a costume. Pick ones that match how you already talk.</div>
        </div>
      </div>
    </div>

    <!-- 2 · Visual Branding -->
    <div class="section-card card-purple" id="visual" onclick="toggleCard(this)">
      <div class="card-header">
        <div class="card-emoji">🎨</div>
        <div class="card-title-wrap">
          <div class="card-title">Visual Branding</div>
          <div class="card-subtitle">Colors, fonts & profile photo</div>
        </div>
        <div class="card-toggle">▼</div>
      </div>
      <div class="card-body">
        <div class="card-body-inner">
          <p>Your visuals should be <strong>instantly recognizable</strong> — even before someone reads your name.</p>
          <ul>
            <li>Pick 2–3 brand colors and stick to them</li>
            <li>Choose 1 main font for all graphics</li>
            <li>Keep clothing style consistent on camera</li>
            <li>Use the same background setting</li>
            <li>Professional-but-you profile photo</li>
          </ul>
          <div class="action-box">
            <div class="action-label">⚡ ACTION STEP</div>
            <p>Create a simple brand kit in Canva. Include your colors, fonts, and a few logo/watermark options.</p>
          </div>
          <div class="tip-box"><strong>🎯 Quick rule:</strong> If you covered your username, would someone still know it's <em>your</em> content? That's the visual brand goal.</div>
        </div>
      </div>
    </div>

    <!-- 3 · Brand Voice -->
    <div class="section-card card-teal" id="voice" onclick="toggleCard(this)">
      <div class="card-header">
        <div class="card-emoji">🎙️</div>
        <div class="card-title-wrap">
          <div class="card-title">Brand Voice</div>
          <div class="card-subtitle">Your style & tone everywhere</div>
        </div>
        <div class="card-toggle">▼</div>
      </div>
      <div class="card-body">
        <div class="card-body-inner">
          <p>Your voice should sound the <strong>same everywhere</strong> — captions, comments, emails, stories. Consistency builds recognition and trust.</p>
          <ul>
            <li>Decide: casual OR professional</li>
            <li>Decide: funny OR serious</li>
            <li>Decide: short punchy sentences OR in-depth</li>
            <li>Pick your common phrases / catchphrases</li>
          </ul>
          <div class="tip-box"><strong>✍️ Golden tip:</strong> Write captions the way you <em>speak</em>. Read them out loud — if it sounds stiff, rewrite it. Authenticity builds trust faster than perfection.</div>
          <p style="margin-top:12px;">Create a "voice doc" — a simple note with your dos, don'ts, tone words, and example sentences. Refer to it when creating.</p>
        </div>
      </div>
    </div>

    <!-- 4 · Content Style -->
    <div class="section-card card-green" id="content" onclick="toggleCard(this)">
      <div class="card-header">
        <div class="card-emoji">🎬</div>
        <div class="card-title-wrap">
          <div class="card-title">Content Style</div>
          <div class="card-subtitle">Signature content & series</div>
        </div>
        <div class="card-toggle">▼</div>
      </div>
      <div class="card-body">
        <div class="card-body-inner">
          <p>Great creators have <strong>signature content</strong> people look forward to. It's their thing. Build yours.</p>
          <ul>
            <li>A weekly recurring series or topic</li>
            <li>A recognizable editing style</li>
            <li>A format that's uniquely yours (POV, tutorials, day-in-life)</li>
            <li>A recurring hook or intro phrase</li>
          </ul>
          <p>Study creators you admire and ask: <em>"What makes their content instantly recognizable?"</em> — then find your own version.</p>
          <div class="action-box">
            <div class="action-label">⚡ ACTION STEP</div>
            <p>Create <strong>one weekly content series</strong> and commit to it for 30 days straight. Don't quit before the data tells a story.</p>
          </div>
        </div>
      </div>
    </div>

    <!-- 5 · Storytelling -->
    <div class="section-card card-red" id="story" onclick="toggleCard(this)">
      <div class="card-header">
        <div class="card-emoji">📖</div>
        <div class="card-title-wrap">
          <div class="card-title">Storytelling</div>
          <div class="card-subtitle">Share your journey</div>
        </div>
        <div class="card-toggle">▼</div>
      </div>
      <div class="card-body">
        <div class="card-body-inner">
          <p>Stories build <strong>deep connection</strong>. People follow people — not just information. Tips are forgettable; journeys are unforgettable.</p>
          <ul>
            <li>Why you started — your origin story</li>
            <li>Struggles you've faced (and survived)</li>
            <li>Lessons you're learning right now</li>
            <li>Behind-the-scenes moments</li>
            <li>Wins AND losses — both build trust</li>
          </ul>
          <div class="tip-box"><strong>🛡️ Boundary tip:</strong> You do <em>not</em> need to share everything. Share enough to be real. Draw your line and protect it.</div>
          <p style="margin-top:12px;">People connect more with your <strong>journey</strong> than your tips. The mess, the growth, the honest moments — that's what gets remembered.</p>
        </div>
      </div>
    </div>

    <!-- 6 · Consistency -->
    <div class="section-card card-gold" id="consistency" onclick="toggleCard(this)">
      <div class="card-header">
        <div class="card-emoji">📅</div>
        <div class="card-title-wrap">
          <div class="card-title">Consistency</div>
          <div class="card-subtitle">Show up regularly</div>
        </div>
        <div class="card-toggle">▼</div>
      </div>
      <div class="card-body">
        <div class="card-body-inner">
          <p>Brands are built through <strong>repetition</strong>. You can't build recognition if you keep changing your look, voice, or vibe every month.</p>
          <ul>
            <li>Same colors — always</li>
            <li>Same tone — everywhere</li>
            <li>Regular posting schedule</li>
            <li>Don't constantly rebrand</li>
            <li>Trust the process — recognition takes time</li>
          </ul>
          <div class="tip-box"><strong>⏳ Real talk:</strong> Most people rebrand right before their brand starts clicking. Consistency feels boring — until it works.</div>
          <div class="action-box">
            <div class="action-label">⚡ ACTION STEP — 90-Day Challenge</div>
            <p>For 90 days: keep the <strong>same visuals</strong> + same <strong>tone</strong> + show up on schedule. Do not tweak. Do not switch. Just execute. <em>This is how brands grow.</em></p>
          </div>
        </div>
      </div>
    </div>

  </div><!-- /sections-grid -->

  <!-- ── MANTRA ── -->
  <div class="mantra">
    <h2>Two Creators. One Winner. 🏆</h2>
    <p>Two creators can post the exact same content. The one with the strong brand wins every single time — more follows, more trust, more sales. This is why branding isn't optional. It's the game.</p>
  </div>

  <!-- ── 90-DAY CHALLENGE ── -->
  <div class="challenge-banner">
    <h3>🔥 Your 90-Day Brand Consistency Challenge</h3>
    <p>Click the milestones below to track your journey. Same visuals. Same tone. Same energy. For 90 days straight.</p>
    <div class="challenge-days">
      <div class="day-bubble" onclick="toggleDay(this)" data-tip="Day 1">1</div>
      <div class="day-bubble" onclick="toggleDay(this)" data-tip="Day 7">7</div>
      <div class="day-bubble" onclick="toggleDay(this)" data-tip="Day 14">14</div>
      <div class="day-bubble" onclick="toggleDay(this)" data-tip="Day 30">30</div>
      <div class="day-bubble" onclick="toggleDay(this)" data-tip="Day 45">45</div>
      <div class="day-bubble" onclick="toggleDay(this)" data-tip="Day 60">60</div>
      <div class="day-bubble" onclick="toggleDay(this)" data-tip="Day 75">75</div>
      <div class="day-bubble" onclick="toggleDay(this)" data-tip="Day 90 🎉">90</div>
    </div>
  </div>

  <!-- ── FOOTER ── -->
  <div class="footer">
    <div class="brand">Personal Brand Blueprint ✨</div>
    <p>Be Recognizable. Be Trusted. Be You.</p>
  </div>

</div><!-- /wrapper -->

<script>
  /* ── floating bubbles ── */
  (function(){
    const colors = ['#FF8C42','#8B5CF6','#22C55E','#14B8A6','#EF4444','#F59E0B','#3B82F6'];
    const c = document.getElementById('bubblesContainer');
    for(let i=0;i<22;i++){
      const b = document.createElement('div');
      b.className = 'bubble';
      const size = 30 + Math.random()*90;
      b.style.cssText = `
        width:${size}px; height:${size}px;
        left:${Math.random()*100}%;
        background:${colors[Math.floor(Math.random()*colors.length)]};
        animation-duration:${8+Math.random()*16}s;
        animation-delay:${Math.random()*12}s;
      `;
      c.appendChild(b);
    }
  })();

  /* ── card toggle + progress ── */
  const openCards = new Set();

  function toggleCard(card){
    const body = card.querySelector('.card-body');
    const isOpen = card.classList.contains('active');
    if(isOpen){
      card.classList.remove('active');
      body.classList.remove('open');
      openCards.delete(card.id);
    } else {
      card.classList.add('active');
      body.classList.add('open');
      openCards.add(card.id);
    }
    updateProgress();
  }

  function updateProgress(){
    const total = 6;
    const count = openCards.size;
    const pct   = Math.round((count/total)*100);
    document.getElementById('progressBar').style.width = pct+'%';
    document.getElementById('progressText').textContent = count+' of '+total+' sections opened';
  }

  /* ── jump from wheel ── */
  function jumpTo(id){
    const card = document.getElementById(id);
    if(!card) return;
    if(!card.classList.contains('active')){
      card.classList.add('active');
      card.querySelector('.card-body').classList.add('open');
      openCards.add(id);
      updateProgress();
    }
    setTimeout(()=>{ card.scrollIntoView({behavior:'smooth', block:'center'}); }, 80);
  }

  /* ── 90-day challenge bubbles ── */
  function toggleDay(el){
    el.classList.toggle('done');
    if(el.classList.contains('done')) el.textContent = '✓';
    else el.textContent = el.getAttribute('data-tip').replace('Day ','').replace(' 🎉','');
  }
</script>
</body>
</html>
