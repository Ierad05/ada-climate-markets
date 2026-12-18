<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:ital,wght@0,400;0,500;0,600;0,700;1,400;1,600&family=IBM+Plex+Mono:wght@500&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">

<style>
  html, body { background: #dae0e6 !important; }
  body { margin: 0 !important; padding: 0 !important; overflow-x: hidden; }
  header, footer { display: none !important; }
  .wrapper { width: auto !important; max-width: 1360px; margin: 0 auto !important; padding: 0 20px 80px; box-sizing: border-box; }
  section { width: 100% !important; float: none !important; padding: 0 !important; max-width: none !important; }
  .forum, .forum p, .forum li, .forum div { font-family: 'IBM Plex Sans', -apple-system, BlinkMacSystemFont, sans-serif; font-size: 15px; line-height: 1.55; color: #1c1c1c; }
  .forum p { margin: 0 0 0.7em; }
  .forum a { color: #0079d3; text-decoration: none; }
  .forum a:hover { text-decoration: underline; }
  /* ---------- Subreddit banner ---------- */
  .sub-banner { width: 100vw; margin-left: calc(50% - 50vw); height: 170px; position: relative; overflow: hidden; background: linear-gradient(180deg, #0b1626 0%, #16304f 55%, #1f4f8a 100%); }
  .sub-banner svg { position: absolute; top: 0; left: 0; width: 100%; height: 100%; }
  .sub-banner svg * { vector-effect: non-scaling-stroke; }
  .forum .sub-banner .day0 { position: absolute; left: calc(55% + 8px); top: 42px; font-family: 'IBM Plex Mono', monospace !important; font-size: 11px !important; color: #f2a900 !important; letter-spacing: 0.05em; }
  .sub-banner .bolt { opacity: 0; animation: bolt 7s infinite; }
  .sub-banner .flash { opacity: 0; animation: flashbg 7s infinite; }
  @keyframes bolt { 0%, 90%, 100% { opacity: 0; } 91% { opacity: 1; } 92.5% { opacity: 0.1; } 94% { opacity: 0.9; } 96% { opacity: 0; } }
  @keyframes flashbg { 0%, 90%, 100% { opacity: 0; } 91% { opacity: 0.18; } 92.5% { opacity: 0; } 94% { opacity: 0.12; } 96% { opacity: 0; } }
  .sub-head { width: 100vw; margin-left: calc(50% - 50vw); background: #fff; border-bottom: 1px solid #ccc; margin-bottom: 0; }
  .sub-head-inner { max-width: 1360px; margin: 0 auto; padding: 0 20px 12px; display: flex; align-items: flex-end; gap: 14px; box-sizing: border-box; }
  .sub-icon { position: relative; z-index: 2; width: 76px; height: 76px; border-radius: 50%; border: 4px solid #fff; margin-top: -28px; background: radial-gradient(circle at 35% 35%, #2a4f80, #13263f 70%); display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
  .sub-icon svg { animation: spin 14s linear infinite; }
  @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(-360deg); } }
  .ticker { width: 100vw; margin-left: calc(50% - 50vw); margin-bottom: 20px; background: #0b1626; overflow: hidden; white-space: nowrap; border-bottom: 2px solid #f2a900; padding: 7px 0; }
  .ticker-track { display: inline-flex; animation: tick 60s linear infinite; }
  .ticker:hover .ticker-track { animation-play-state: paused; }
  .ticker-track > span { padding-right: 48px; }
  .forum .ticker, .forum .ticker span { font-family: 'IBM Plex Mono', monospace !important; font-size: 13px !important; color: #d7e3f4 !important; line-height: 1.4 !important; }
  .forum .ticker b { color: #f2a900 !important; }
  .forum .ticker .dn { color: #ff6b5e !important; }
  .forum .ticker .up { color: #3ddc84 !important; }
  @keyframes tick { from { transform: translateX(0); } to { transform: translateX(-50%); } }
  @media (prefers-reduced-motion: reduce) { .sub-banner *, .sub-icon svg, .ticker-track { animation: none !important; } }
  .sub-title { font-size: 26px !important; font-weight: 700; line-height: 1.1 !important; color: #1c1c1c; }
  .sub-name { font-size: 14px !important; color: #7c7c7c !important; }
  .sub-join { margin-left: auto; background: #0079d3; color: #fff !important; font-weight: 700; font-size: 14px !important; border-radius: 999px; padding: 6px 22px; }
  /* ---------- Layout: thread + sidebar ---------- */
  .forum-layout { display: grid; grid-template-columns: minmax(0, 1fr) 260px; gap: 20px; align-items: start; }
  @media (max-width: 900px) { .forum-layout { grid-template-columns: 1fr; } .sidebar { order: -1; } }
  /* ---------- Main post ---------- */
  .post { display: flex; background: #fff; border: 1px solid #ccc; border-radius: 6px; overflow: hidden; margin-bottom: 14px; }
  .vote { width: 44px; flex-shrink: 0; background: #f8f9fa; display: flex; flex-direction: column; align-items: center; padding-top: 10px; gap: 2px; }
  .vote .up, .vote .down { font-size: 16px !important; color: #878a8c !important; line-height: 1 !important; }
  .vote .up.on { color: #ff4500 !important; }
  .vote .score { font-weight: 700; font-size: 13px !important; }
  .post-body { padding: 10px 16px 6px; min-width: 0; flex: 1; }
  .meta { font-size: 12px !important; color: #7c7c7c !important; margin-bottom: 6px; }
  .meta .sub { font-weight: 700; color: #1c1c1c; }
  .post-title { font-size: 22px !important; font-weight: 600; line-height: 1.3 !important; margin: 4px 0 10px; color: #1c1c1c; }
  .actions, .c-actions { display: flex; flex-wrap: wrap; gap: 14px; font-size: 12px !important; font-weight: 700; color: #878a8c !important; padding: 6px 0; }
  /* ---------- Flairs and users ---------- */
  .flair { display: inline-block; font-size: 11px !important; font-weight: 600; padding: 1px 8px; border-radius: 999px; background: #edeff1; color: #1c1c1c; margin-left: 6px; vertical-align: 1px; }
  .flair-q { background: #ff4500; color: #fff !important; }
  .flair-dd { background: #0079d3; color: #fff !important; }
  .user { font-weight: 700; }
  .op { font-size: 11px !important; font-weight: 700; color: #0079d3 !important; margin-left: 4px; }
  .avatar { width: 26px; height: 26px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; color: #fff !important; font-size: 12px !important; font-weight: 700; flex-shrink: 0; }
  .a-short { background: #ff4500; } .a-grid { background: #e0a800; } .a-pandas { background: #2e9e5b; }
  .avatar.photo { background-size: cover !important; background-position: center; color: transparent !important; }
  .a-short.photo  { background-image: url("assets/img/avatar/short.jpeg"); }
  .a-grid.photo   { background-image: url("assets/img/avatar/grid.jpeg"); }
  .a-pandas.photo { background-image: url("assets/img/avatar/pandas.jpeg"); }
  .a-sigma.photo  { background-image: url("assets/img/avatar/stats.jpeg"); }
  .a-old.photo    { background-image: url("assets/img/avatar/olddesk.jpeg"); }
  .a-sigma { background: #6a4bc4; } .a-old { background: #7a6250; } .a-nola { background: #2a78d6; }
  .sidebar .avatar.photo { cursor: zoom-in; }
  #avatar-zoom { position: fixed; inset: 0; z-index: 9999; display: none; align-items: center; justify-content: center; background: rgba(0,0,0,0.75); cursor: zoom-out; }
  #avatar-zoom.open { display: flex; }
  #avatar-zoom img { width: min(360px, 80vw); height: min(360px, 80vw); object-fit: cover; border-radius: 50%; border: 4px solid #fff; box-shadow: 0 10px 40px rgba(0,0,0,0.5); }
  /* ---------- Charts and placeholder blocks ---------- */
  .chart { border: 1px solid #edeff1; border-radius: 6px; padding: 6px; margin: 10px 0; background: #fff; }
  .chart iframe { display: block; width: 100%; border: none; }
  .chart-caption { font-size: 12px !important; color: #7c7c7c !important; padding: 4px 6px 2px; }
  .forum .post-body > p, .forum .c-body > p, .forum .c-body > ul { max-width: 78ch; }
  .todo { border: 2px dashed #f2a900; background: #fffbea; border-radius: 6px; padding: 10px 12px; margin: 10px 0; font-size: 13px !important; color: #7a5b00 !important; }
  .fill { background: #fff3a8; padding: 0 4px; border-radius: 3px; font-family: 'IBM Plex Mono', monospace; font-size: 0.92em !important; }
  /* ---------- Post EDIT (verdict) ---------- */
  .edit { border-left: 4px solid #ff4500; background: #fff6f2; border-radius: 0 6px 6px 0; margin: 12px 0; }
  .edit > summary { list-style: none; cursor: pointer; padding: 10px 14px; font-weight: 700; color: #ff4500; }
  .edit > summary::-webkit-details-marker { display: none; }
  .edit > summary::before { content: "▸ "; } .edit[open] > summary::before { content: "▾ "; }
  .edit-content { padding: 0 14px 10px; }
  .edit-content ul { margin: 0 0 0.8em; padding-left: 1.3em; }
  /* ---------- Comments ---------- */
  .comments { background: #fff; border: 1px solid #ccc; border-radius: 6px; padding: 12px 16px 16px; }
  .sort { font-size: 12px !important; color: #7c7c7c !important; border-bottom: 1px solid #edeff1; padding-bottom: 8px; margin-bottom: 14px; }
  .comment { margin-top: 14px; }
  .c-head { display: flex; align-items: center; gap: 8px; font-size: 12px !important; }
  .c-head .time { color: #7c7c7c !important; font-size: 12px !important; }
  .c-body { margin: 4px 0 0 34px; }
  .c-actions { margin-left: 34px; padding: 2px 0; }
  .replies { margin-left: 12px; padding-left: 20px; border-left: 2px solid #edeff1; }
  .replies:hover { border-left-color: #0079d3; }
  .downvoted .c-body { opacity: 0.5; }
  .downvoted .c-actions .score { color: #7193ff !important; }
  .branch { border-top: 1px solid #edeff1; margin-top: 18px; padding-top: 4px; }
  /* ---------- "show the math" blocks ---------- */
  .math { background: #f6f7f8; border: 1px solid #edeff1; border-radius: 6px; margin: 8px 0; }
  .math > summary { list-style: none; cursor: pointer; padding: 6px 12px; font-size: 13px !important; font-weight: 700; color: #0079d3; }
  .math > summary::-webkit-details-marker { display: none; }
  .math > summary::before { content: "＋ "; } .math[open] > summary::before { content: "－ "; }
  .math-content { padding: 0 12px 8px; overflow-x: auto; }
  /* ---------- Sidebar ---------- */
  .sidebar { position: sticky; top: 16px; display: flex; flex-direction: column; gap: 14px; }
  .side-box { background: #fff; border: 1px solid #ccc; border-radius: 6px; overflow: hidden; }
  .side-title { background: #0079d3; color: #fff !important; font-weight: 700; font-size: 13px !important; padding: 10px 12px; }
  .side-content { padding: 12px; }
  .side-stats { display: flex; gap: 24px; margin: 8px 0; }
  .side-stats b { display: block; font-size: 16px !important; }
  .side-stats span { font-size: 12px !important; color: #7c7c7c !important; }
  .cast { display: flex; gap: 10px; align-items: flex-start; padding: 6px 0; border-bottom: 1px solid #edeff1; }
  .cast:last-child { border-bottom: none; }
  .cast-role { font-size: 12px !important; color: #555 !important; line-height: 1.35 !important; }
  .quote { border-left: 4px solid #c5c1ad; padding: 2px 10px !important; margin: 4px 0 8px 0 !important; color: #555 !important; font-size: 14px !important; }
  /* ---------- AutoModerator (table of contents), awards, collapsed sub-threads ---------- */
  html { scroll-behavior: smooth; }
  .branch { scroll-margin-top: 16px; }
  .automod { background: #f0f7ff; border: 1px solid #cfe3fb; border-radius: 6px; padding: 8px 10px 4px; margin-bottom: 4px; }
  .automod .toc a { white-space: nowrap; }
  .a-mod { background: #6b7c8f; }
  .flair-mod { background: #2e9e5b; color: #fff !important; }
  .award { display: inline-block; font-size: 11px !important; font-weight: 600; padding: 1px 8px; border-radius: 999px; background: #fff4d6; color: #8a6100 !important; border: 1px solid #f5dc9a; }
  .more { margin-top: 6px; }
  .more > summary { list-style: none; cursor: pointer; display: inline-block; font-size: 12px !important; font-weight: 700; color: #0079d3; margin-left: 34px; padding: 4px 10px; border: 1px solid #cfe3fb; border-radius: 999px; background: #f6faff; }
  .more > summary::-webkit-details-marker { display: none; }
  .more > summary:hover { background: #e8f2ff; }
  .more[open] > summary { font-size: 0 !important; }
  .more[open] > summary::after { content: "▾ Hide these 5 replies"; font-size: 12px; }
  /* ---------- "Stormy night" background, raised cards, branch headings, tags ---------- */
  html, body { background: radial-gradient(1200px 600px at 70% -10%, #1f4f8a 0%, rgba(31,79,138,0) 60%), linear-gradient(180deg, #0f1b2d 0%, #13233a 40%, #172a44 100%) !important; background-attachment: fixed !important; }
  .post, .comments, .side-box { border: none !important; border-radius: 10px !important; box-shadow: 0 6px 24px rgba(0,0,0,0.25), 0 1px 3px rgba(0,0,0,0.2); }
  .side-title { background: #13263f !important; border-bottom: 2px solid #f2a900; letter-spacing: .02em; }
  .chart { border: 1px solid #e6e9ee !important; border-radius: 8px !important; }
  .branch { border-top: none !important; margin-top: 26px !important; padding-top: 0 !important; }
  .branch::before { content: attr(data-kicker); display: block; font-family: 'IBM Plex Mono', monospace; font-size: 11px; letter-spacing: .12em; color: #8a97a8; border-top: 1px solid #edeff1; padding-top: 14px; margin-bottom: 4px; }
  .tag { display: inline-block; font-size: 11px !important; font-weight: 600; padding: 1px 8px; border-radius: 4px; margin-left: 4px; }
  .tag-data { background: #e6f4ec; color: #1f7a45 !important; } .tag-stats { background: #efeafb; color: #5638a8 !important; }
  .tag-trader { background: #f3eee9; color: #6b5242 !important; } .tag-bull { background: #fdf3d6; color: #8a6100 !important; }
  .automod .toc a { display: inline-block; padding: 2px 10px; border: 1px solid #cfe3fb; border-radius: 999px; background: #fff; margin: 2px; }
  .automod .toc a:hover { background: #e8f2ff; text-decoration: none; }
</style>

<div class="forum">
<div class="sub-banner">
<svg viewBox="0 0 1200 170" preserveAspectRatio="none" aria-hidden="true">
<defs>
<pattern id="rain" width="36" height="36" patternUnits="userSpaceOnUse"><line x1="28" y1="0" x2="20" y2="16" stroke="#9fc3ff" stroke-opacity="0.35" stroke-width="1.2"/><line x1="10" y1="18" x2="2" y2="34" stroke="#9fc3ff" stroke-opacity="0.25" stroke-width="1"/><animateTransform attributeName="patternTransform" type="translate" from="0 0" to="-16 36" dur="0.5s" repeatCount="indefinite"/></pattern>
<linearGradient id="area" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#ff4d4d" stop-opacity="0.35"/><stop offset="1" stop-color="#ff4d4d" stop-opacity="0"/></linearGradient>
</defs>
<g stroke="#ffffff" stroke-opacity="0.06"><line x1="0" y1="60" x2="1200" y2="60"/><line x1="0" y1="100" x2="1200" y2="100"/><line x1="0" y1="140" x2="1200" y2="140"/><line x1="200" y1="0" x2="200" y2="170"/><line x1="400" y1="0" x2="400" y2="170"/><line x1="600" y1="0" x2="600" y2="170"/><line x1="800" y1="0" x2="800" y2="170"/><line x1="1000" y1="0" x2="1000" y2="170"/></g>
<path d="M0,95 L80,90 L160,93 L240,82 L320,86 L400,74 L480,78 L560,66 L620,70 L660,64 L700,104 L740,118 L790,112 L840,128 L900,120 L960,110 L1020,114 L1080,100 L1140,104 L1200,96 L1200,170 L0,170 Z" fill="url(#area)"/>
<polyline points="0,95 80,90 160,93 240,82 320,86 400,74 480,78 560,66 620,70 660,64 700,104 740,118 790,112 840,128 900,120 960,110 1020,114 1080,100 1140,104 1200,96" fill="none" stroke="#ff5a4f" stroke-width="8" stroke-opacity="0.2"/>
<polyline points="0,95 80,90 160,93 240,82 320,86 400,74 480,78 560,66 620,70 660,64 700,104 740,118 790,112 840,128 900,120 960,110 1020,114 1080,100 1140,104 1200,96" fill="none" stroke="#ff5a4f" stroke-width="2.5"/>
<line x1="660" y1="40" x2="660" y2="170" stroke="#f2a900" stroke-width="1.5" stroke-dasharray="4 4"/>
<rect width="1200" height="170" fill="url(#rain)"/>
<g fill="#0a1422" opacity="0.85"><ellipse cx="150" cy="8" rx="220" ry="45"/><ellipse cx="420" cy="-2" rx="260" ry="50"/><ellipse cx="760" cy="6" rx="240" ry="45"/><ellipse cx="1050" cy="-2" rx="260" ry="52"/></g>
<polyline class="bolt" points="712,20 694,58 710,58 688,104" fill="none" stroke="#fff6c2" stroke-width="3" stroke-linejoin="round"/>
<rect class="flash" width="1200" height="170" fill="#ffffff"/>
</svg>
<span class="day0">DAY 0 · landfall</span>
</div>
<div class="sub-head"><div class="sub-head-inner">
<div class="sub-icon"><svg viewBox="0 0 24 24" width="46" height="46" aria-hidden="true"><path fill="#f2a900" d="M12 3C8 3 5 5 4 8c2-1 4.5-1 6 0-3 1-5 3.5-5 6 0 3.9 3.1 7 7 7 4 0 7-2 8-5-2 1-4.5 1-6 0 3-1 5-3.5 5-6 0-3.9-3.1-7-7-7z"/><circle cx="12" cy="12" r="2.6" fill="#13263f"/></svg></div>
<div><div class="sub-title">Climate Trades</div><div class="sub-name">r/ClimateTrades · where storms meet stock prices</div></div>
<span class="sub-join">Joined</span>
</div></div>
<div class="ticker"><div class="ticker-track">
<span><b>403</b> BILLION-DOLLAR DISASTERS SINCE 1980 &nbsp;|&nbsp; <b>~3/YEAR</b> IN THE '80s <span class="dn">▲</span> <b>20+/YEAR</b> IN THE 2020s &nbsp;|&nbsp; <b>KATRINA</b> $200B · COSTLIEST EVER &nbsp;|&nbsp; MOST HIT: <b>FLORIDA</b> 20 · <b>TEXAS</b> 18 &nbsp;|&nbsp; <b>116</b> DISASTERS STUDIED · 1980–2019 &nbsp;|&nbsp; <b>30</b> HURRICANES · <b>23</b> FLOODS · <b>63</b> SEVERE STORMS &nbsp;|&nbsp; <b>222</b> INSURERS &amp; UTILITIES · <b>11,571</b> STOCK–STORM PAIRS &nbsp;|&nbsp; <b>THE QUESTION</b> · SHORT INSURERS AFTER THE NEXT HURRICANE? <span class="up">→ READ THE THREAD</span></span>
<span aria-hidden="true"><b>403</b> BILLION-DOLLAR DISASTERS SINCE 1980 &nbsp;|&nbsp; <b>~3/YEAR</b> IN THE '80s <span class="dn">▲</span> <b>20+/YEAR</b> IN THE 2020s &nbsp;|&nbsp; <b>KATRINA</b> $200B · COSTLIEST EVER &nbsp;|&nbsp; MOST HIT: <b>FLORIDA</b> 20 · <b>TEXAS</b> 18 &nbsp;|&nbsp; <b>116</b> DISASTERS STUDIED · 1980–2019 &nbsp;|&nbsp; <b>30</b> HURRICANES · <b>23</b> FLOODS · <b>63</b> SEVERE STORMS &nbsp;|&nbsp; <b>222</b> INSURERS &amp; UTILITIES · <b>11,571</b> STOCK–STORM PAIRS &nbsp;|&nbsp; <b>THE QUESTION</b> · SHORT INSURERS AFTER THE NEXT HURRICANE? <span class="up">→ READ THE THREAD</span></span>
</div></div>
<div class="forum-layout">
<!-- ===================== MAIN COLUMN ===================== -->
<div class="main">
<!-- ===================== ORIGINAL POST ===================== -->
<div class="post">
<div class="vote"><span class="up on">▲</span><span class="score">4.2k</span><span class="down">▼</span></div>
<div class="post-body">
<div class="meta"><span class="sub">r/ClimateTrades</span> · Posted by <span class="user">u/ShortTheStorm</span> · 6 hr. ago <span class="flair flair-q">Question</span></div>
<div class="post-title">Katrina did $200B of damage and insurers barely moved. Should I short them next hurricane season?</div>
<p>Just found out Katrina did $200B of damage. Costliest disaster in US history. Insurers have to pay for ALL of that, right? So I pulled up insurers against the rest of the market, expecting a bloodbath... They dropped about 2% over two weeks, then bounced right back. That's it?? Still, a 2% drop is a 2% drop. Next hurricane season I'm shorting the whole sector unless someone talks me out of it.</p>
<div class="chart">
<iframe src="assets/charts/katrina_prologue.html" height="480"></iframe>
<div class="chart-caption">Insurers and utilities around Katrina, compared with the market: each line is how much the stocks did better or worse than the market alone would predict (how we compute that is explained in "How we test it" below). Day 0 is the Florida landfall (25 Aug 2005). Insurers peak at day 0, start sliding the next day and fall sharply from day +2, when Katrina hits Louisiana and the levees fail: about −2 points against the market by day +10 (from +0.5 % to −1.4 %), then they recover. Utilities rise. One storm only: an anecdote, not a result.</div>
</div>
<details class="edit">
<summary>EDIT by OP, after reading the whole thread: my verdict (spoiler)</summary>
<div class="edit-content">
<p><b>EDIT 1 - TL;DR</b> (OP here: this is what I took away from all the comments below)</p>
<p>1. Insurers fall by about <b>0.7 %</b> against the market in the 10 trading days after a hurricane (−1.2 % after 20), and on average they don't bounce back. After floods and severe storms: nothing significant.</p>
<p>2. Bigger hurricanes hit harder: each time a hurricane's cost doubles, insurers lose about <b>0.4 points</b> more (p = 0.048). A lead, not proof.</p>
<p>3. Utilities: no reaction on average. The ones based in the states that actually get hit do about <b>0.6 points</b> worse than the others, but that's borderline.</p>
<p>4. Shorting insurers from day 0 to day +20 after hurricanes would have made <b>+1.2 %</b> on average, CI [−0.06 %; +2.4 %], before costs. Over all disasters: +0.7 %, CI [−0.07 %; +1.4 %].</p>
<p>5. Verdict: Wall Street barely flinches. Hurricanes leave a small, slow mark on insurers, but not big enough to prove, and not big enough to trade. Not shorting.</p>
<p><b>EDIT 2 - Things the nerds told me to mention</b></p>
<p>1. Only 29 hurricanes: an effect of this size is detected less than half the time. "Not significant" doesn't mean "nothing happens".</p>
<p>2. Survivorship bias: the price data only has companies still listed in 2020. An insurer that went bankrupt after a big hurricane (Andrew put several out of business in 1992) is simply not in it, so the biggest losers are missing from our averages. The real drop is probably a bit bigger than what we measure.</p>
<p>3. The size of the drop depends on the model (−0.4 % with a fancier one) and shrinks without the hurricanes that hit during market crashes (Ike + Lehman in 2008, Michael + the October 2018 sell-off).</p>
<p>4. A company's headquarters isn't where its business is: an insurer in Illinois can cover houses in Florida.</p>
<p><b>EDIT 3</b> - Full DD here: <a href="https://github.com/epfl-ada/ada2026-ada-2026-project-group-19/blob/HEAD/results.ipynb">GitHub repo &amp; notebook</a>.</p>
</div>
</details>
<div class="actions"><span>312 Comments</span><span>↗ Share</span><span>☆ Save</span></div>
</div>
</div>
<!-- ===================== COMMENTS ===================== -->
<div class="comments">
<div class="sort">Sort by: <b>Best</b> ▾</div>
<div class="comment automod">
<div class="c-head"><span class="avatar a-mod">🤖</span><span class="user">u/AutoModerator</span><span class="flair flair-mod">MOD</span><span class="time">· pinned</span></div>
<div class="c-body"><p>Long thread, here's the map:</p>
<p class="toc"><a href="#where">Where storms hit</a> <a href="#method">How we test it</a> <a href="#results">The results</a> <a href="#size">Do the monsters matter?</a> <a href="#location">Does location matter?</a> <a href="#time">Is it getting worse?</a> <a href="#verdict">OP's verdict</a></p>
<p style="font-size:13px; color:#555;">Charts are interactive: hover, click, use the menus. "show the math" opens the formulas.</p></div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar a-nola">N</span><span class="user">u/NOLA_since_89</span><span class="time">· 5 hr. ago</span></div>
<div class="c-body"><p>I lived through it. My street was under eight feet of water for weeks. More than a thousand people died, and half my neighbors never came back. You guys are talking about "$200B of damage". For us, that was our homes. Just... remember that while you do your math.</p></div>
<div class="c-actions"><span>▲ <span class="score">3.4k</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
<!-- ===================== BRANCH: ONE STORM ===================== -->
<div class="comment branch" data-kicker="ONE STORM">
<div class="c-head"><span class="avatar photo a-grid">G</span><span class="user">u/GridBull</span><span class="tag tag-bull">Long utilities</span><span class="time">· 5 hr. ago</span></div>
<div class="c-body"><p>Wrong side, bro. Look at your own chart: utilities were already up 2% BEFORE it even hit Louisiana, and around +4% three weeks later. Your insurers? A little dip and they bounce back. They just raise premiums next year anyway. Long utilities. Thank me later.</p></div>
<div class="c-actions"><span>▲ <span class="score">1.1k</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-old">O</span><span class="user">u/OldDeskTrader</span><span class="tag tag-trader">Ex-trader</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body"><p>I was on a trading desk in '05. Let me save you some money. Insurers pay the claims, sure, but they're reinsured, and the year after a big storm they hike premiums. Utilities? Regulated rates. They get to pass rebuilding costs on to their customers. That's why your chart looks the way it does. But here's the real problem: you're both arguing about ONE storm. That's an anecdote, not a trade.</p></div>
<div class="c-actions"><span>▲ <span class="score">2.3k</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
<!-- ===================== BRANCH: WHERE STORMS HIT ===================== -->
<div class="comment branch" id="where" data-kicker="WHERE STORMS HIT">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body">
<p>Fair point. So how many disasters are we actually talking about? <a href="https://www.ncei.noaa.gov/access/billions/">NOAA</a> tracks every billion-dollar disaster in the US since 1980, with its cost, and there are <b>403</b> of them. Look at the trend: about 3 a year in the '80s, more than 20 a year in the 2020s. In colour: the three types we can actually test (hurricanes, floods, severe storms), because they hit on a clear "day 0". In grey: droughts and wildfires, which creep up over weeks or months, so there's no clean start date, plus winter storms and freezes, which are rare and don't really hit the homes and power grids we care about.</p>
<p>So it's not one disaster, it's hundreds, and they're getting more frequent. Enough to test properly.</p>
<div class="chart">
<iframe src="assets/charts/disasters_over_time.html" height="600"></iframe>
<div class="chart-caption">Hover over a bar to see the costliest disasters of that year, or switch to "By decade". The two cost peaks: 2005 (Katrina, Rita, Wilma) and 2017 (Harvey, Irma, Maria). Source: <a href="https://www.ncei.noaa.gov/access/billions/">NOAA NCEI</a>.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">1.3k</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body">
<div class="quote">about 3 a year in the '80s, more than 20 a year in the 2020s</div>
<p>Careful with that trend. Part of it is climate, but part of it is simply that there's more stuff to destroy: more people and more buildings in exposed areas. The $1B threshold is fixed in constant dollars, so the same storm crosses it more easily today than in 1985.</p>
</div>
<div class="c-actions"><span>▲ <span class="score">742</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body">
<p>And where do they hit? I matched each of the 116 disasters we study to the states where <a href="https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2">FEMA</a> declared a major disaster. No surprise: the Gulf coast is ground zero. Florida (<b>20</b> disasters) and Texas (<b>18</b>) get hit the most, then Alabama, Mississippi and Louisiana, mostly by hurricanes. The Plains and the Midwest come next (Missouri, Kentucky, the Dakotas), with tornadoes and floods. The West barely shows up, because its big disasters are wildfires and droughts, which we left out.</p>
<p>Move the slider, and click any state to see which disasters hit it. From 18 disasters in the '80s to 42 in the 2010s, the map fills up. The 2000s are the hurricane decade on the Gulf coast (Katrina, Ivan, Wilma). In the 2010s the damage is spread wider: tornadoes and floods in the Plains, Sandy in the Northeast. And that matters for us, because a utility's power lines are where the storms are. An insurer can sell policies anywhere.</p>
<div class="chart">
<iframe src="assets/charts/disasters_by_state_panel.html" height="630"></iframe>
<div class="chart-caption">Number of the 116 studied disasters (hurricanes, floods, severe storms, 1980–2019) that hit each state, by decade. Click a state to list its disasters, costliest first. A state counts as hit when <a href="https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2">FEMA</a> issued a major disaster declaration for it; a disaster that affects several states counts once in each. Same colour scale for all decades (the "All 1980–2019" view has its own scale). Disasters with no FEMA declaration (mostly hail storms) are not shown. Sources: <a href="https://www.ncei.noaa.gov/access/billions/">NOAA NCEI</a>, <a href="https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2">FEMA</a>.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">615</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
<!-- ===================== BRANCH: HOW WE TEST IT ===================== -->
<div class="comment branch" id="method" data-kicker="HOW WE TEST IT">
<div class="c-head"><span class="avatar photo a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body"><p>OK nerds, you got me. Katrina is one storm. But how do you even test this properly? Which disasters do you take, which stocks, and how do you know a drop is because of the storm and not just a bad day on Wall Street?</p></div>
<div class="c-actions"><span>▲ <span class="score">876</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body">
<p>Disasters first. I started from <a href="https://www.ncei.noaa.gov/access/billions/">NOAA</a>'s 403 billion-dollar disasters and cut in three steps.</p>
<p>1. I stopped at the end of 2019, so COVID doesn't mess everything up: 288 left.</p>
<p>2. I kept only disasters that hit on a clear day (hurricanes, floods, severe storms). Droughts and wildfires creep up for months, so there's no "day 0" to test, and winter storms and freezes are rare and off-topic: 215 left.</p>
<p>3. When two disasters hit less than about five weeks apart, their reaction windows overlap and you can't tell which one moved the stocks, so I kept only the costliest: <b>116 disasters</b>.</p>
<p>That last step hurts (almost half the disasters go), mostly spring severe storms that come in waves. But mixing two shocks in one window would be worse.</p>
<div class="chart">
<iframe src="assets/charts/events_funnel.html" height="720"></iframe>
<div class="chart-caption">Click through the filters to see why disasters are excluded. Hover over a square for its name, type, and date. Source: <a href="https://www.ncei.noaa.gov/access/billions/">NOAA NCEI</a>.</div>
</div>
<div class="c-actions"><span>▲ <span class="score">534</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body">
<p>Then the stocks. I had <a href="https://www.kaggle.com/datasets/jacksoncrow/stock-market-dataset">daily prices</a> for about 5,900 US stocks. I matched each one to its industry and headquarters with <a href="https://www.sec.gov/search-filings/edgar-application-programming-interfaces">SEC filings</a>, which worked for 4,850 of them. Then, for every (stock, disaster) pair, I threw out the ones I couldn't trust:</p>
<p>1. Too little history: fewer than 120 normal trading days in the year before, so we can't learn how the stock usually behaves.</p>
<p>2. Missing days in the 26 days around the disaster.</p>
<p>3. Freshly listed: on the market for less than 6 months.</p>
<p>4. Penny stocks: price under $5 a month before.</p>
<p>5. Barely traded: no trades on more than 10 % of days.</p>
<p>For insurers and utilities, that leaves <b>11,571</b> (stock, disaster) pairs out of 17,479, from 222 different companies. The early years suffer most: in the '80s there are only a handful of firms per disaster. Keep that in mind when we look at trends.</p>
<div class="chart">
<iframe src="assets/charts/pairs_funnel.html" height="870"></iframe>
<div class="chart-caption">Click through the eligibility filters; each tile represents up to 50 firm-disaster pairs. Hover over a tile to see the count, filter reason, and example stocks/events. Current sample: 17,479 pairs reduce to 11,571 (222 firms). Sources: <a href="https://www.kaggle.com/datasets/jacksoncrow/stock-market-dataset">Kaggle stock prices</a>, <a href="https://www.sec.gov/search-filings/edgar-application-programming-interfaces">SEC EDGAR</a>.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">301</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body">
<p>And for the "bad day on Wall Street" part: think of the market as a class taking an exam every day. If the exam was hard and the whole class fell 2 %, an insurer that fell 2 % did nothing special. So for each stock, I first learn its habits over about a year before the storm: some stocks are nervous and overreact to the class, others barely move. That tells me what it <i>should</i> have done on any given day.</p>
<p>The gap between what it did and what it should have done is the abnormal return. Add those gaps up over a window around the disaster: that's the CAR. Average it over all the insurers of a disaster, then over all the disasters: that's the CAAR, the number you'll see everywhere below. I leave a month gap before the disaster, so the "normal" behaviour can't already contain the disaster.</p>
<div class="chart">
<iframe src="assets/charts/windows_diagram.html" height="360"></iframe>
<div class="chart-caption">Timeline for each disaster: the estimation window (about one year, 221 clean trading days that exclude other disasters) ends 30 days before day 0; the reaction is measured from 5 days before to 20 days after.</div>
</div>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
<p>The stock's habits, learned over the year before (the estimation window): its return \(R_{i,t}\) on day \(t\) is explained by the market's return \(R_{m,t}\). \(\beta_i\) says how strongly the stock follows the market, \(\alpha_i\) is its usual drift.</p>
\[ R_{i,t} = \alpha_i + \beta_i R_{m,t} + \varepsilon_{i,t} \]
<p>Abnormal return: what the stock did minus what its habits predicted. CAR: the abnormal returns added up over a window (from day \(\tau_1\) to day \(\tau_2\)).</p>
\[ AR_{i,\tau} = R_{i,\tau} - (\hat\alpha_i + \hat\beta_i R_{m,\tau}) \qquad CAR_i(\tau_1,\tau_2) = \sum_{\tau=\tau_1}^{\tau_2} AR_{i,\tau} \]
<p>One number per disaster: the average CAR of the \(N_{e,s}\) firms of sector \(s\) for disaster \(e\). Then the CAAR: the average over the \(E_s\) disasters (for example the 29 hurricanes).</p>
\[ CAR_{e,s} = \frac{1}{N_{e,s}} \sum_{i \in s} CAR_{i,e} \qquad CAAR_s = \frac{1}{E_s} \sum_{e=1}^{E_s} CAR_{e,s} \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">967</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-old">O</span><span class="user">u/OldDeskTrader</span><span class="tag tag-trader">Ex-trader</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>Stocks move 1 or 2 % on a random Tuesday for no reason. How do you know your average isn't just that noise? And forty insurers reacting to the same storm on the same day aren't forty independent bets.</p></div>
<div class="c-actions"><span>▲ <span class="score">248</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>Exactly, and that's the trap most backtests fall into. A typical stock does move about ±1.3 % a day against the market, so one storm proves nothing. And the insurers of the same storm move together, so I don't count them separately: I average them into one number per storm, and test across storms. That leaves 29 hurricanes, not 1,270 "observations". Fewer, but honest.</p>
<p>Then I ask: is the average across storms far enough from zero, given how much it varies from storm to storm? That's the t-test and the 95 % interval below. If the interval contains zero, I can't rule out that nothing happened. The main result: for insurers in the 10 days after hurricanes, the average is −0.72 %, t = −1.75, p = 0.09, and the 95 % interval (−1.57 % to +0.12 %) contains zero. Suggestive, not proof.</p>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ t = \frac{CAAR_s}{s_{CAR}/\sqrt{E_s}} \qquad \text{CI}_{95\%} = CAAR_s \pm t_{0.975,\,E_s-1}\,\frac{s_{CAR}}{\sqrt{E_s}} \]
<p>\(E_s\) = number of disasters in the test (29 for hurricanes), not the number of firms. \(s_{CAR}\) = how much the per-disaster CAR varies from one disaster to the next. The bigger \(|t|\), the less likely the average is just noise; the interval is the range of plausible values for the true average.</p>
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">412</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>Wait, I'm lost... What's a p-value? Is 0.09 a 9 % chance our result is wrong?</p></div>
<div class="c-actions"><span>▲ <span class="score">18</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-grid">G</span><span class="user">u/GridBull</span><span class="tag tag-bull">Long utilities</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>You're trying to short the market without knowing what a p-value is? It measures how surprising your data would be if there were no real effect; it isn't the probability your theory is true. <a href="https://en.wikipedia.org/wiki/P-value">Read this</a>. Educate yourself before you trade.</p></div>
<div class="c-actions"><span>▲ <span class="score">42</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-old">O</span><span class="user">u/OldDeskTrader</span><span class="tag tag-trader">Ex-trader</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>Starting 5 days before is smart. Hurricanes are on the news a week before they land, and the desks don't wait for landfall to start positioning. If you only looked from day 0, you'd miss part of the move.</p></div>
<div class="c-actions"><span>▲ <span class="score">163</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== BRANCH: THE RESULTS ===================== -->
<div class="comment branch" id="results" data-kicker="THE RESULTS">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body">
<p>OK, enough anecdotes. I ran the whole thing: 116 disasters since 1980, about a hundred insurers and a hundred utilities. For every disaster and every stock, I measured how much it beat or missed what the market predicted, then averaged everything by sector and disaster type.</p>
<p>Three things jump out.</p>
<p>1. Nothing happens on landfall day. No crash, no panic.</p>
<p>2. After hurricanes, insurers slowly slide: about <b>−0.7 %</b> against the market over the next 10 trading days, and <b>−1.2 %</b> after 20.</p>
<p>3. After floods and severe storms, basically nothing, for both sectors.</p>
<p>But before you get excited: with only 29 hurricanes, a statistician would say p = 0.09. Not enough to be sure. And once you account for the fact that I tested three disaster types, it's even weaker.</p>
<div class="chart">
<iframe src="assets/charts/sector_caar_explorer.html" height="580"></iframe>
<div class="chart-caption">Daily cumulative abnormal return (day −5 to +20) by sector and disaster type: use the menu to switch between insurers and utilities, and between all disasters, hurricanes, floods and severe storms. After hurricanes:−1.19 % for insurers and −0.65 % for utilities at day +20; main test (insurers, 10 days after hurricanes): −0.72 %, p = 0.09. Shaded bands: 95 % confidence intervals across events.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">1.8k</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-grid">G</span><span class="user">u/GridBull</span><span class="tag tag-bull">Long utilities</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>Fellas, i feel like we're only looking at utilities when there's hurricanes, but thats not the full picture. Shouldn't we also talk about floods and storms? Like, utilities should clearly be winners in this case since the power demand would obviously spike...</p>
</div>
<div class="c-actions"><span>▲ <span class="score">534</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>Good point, so I ran every disaster type for both sectors. None of these reactions is statistically significant, at least with the data I could find.</p>
<p>Overall, utilities show nothing (<b>+0.10 %</b>):</p>
<p>1. For hurricanes it's slightly negative (−0.30 % at day +10, −0.65 % at day +20), which is the opposite of what you suggested.</p>
<p>2. For floods (<b>+0.37 %</b>) and severe storms (<b>+0.20 %</b>) it's very slightly positive, so slightly we can't even exclude that it's just noise.</p>
<p>Same goes for insurers, for floods (−0.09 %) as well as severe storms (−0.20 %). Pick any of them in the menu of sigma_hat's chart above to see the curves.</p>
</div>
<div class="c-actions"><span>▲ <span class="score">412</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>−1.2 % every hurricane, that's a free lunch. Short insurers on landfall, cover a month later, repeat every season. Or go long utilities and short insurers at the same time. How much would I have made?</p></div>
<div class="c-actions"><span>▲ <span class="score">412</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>I backtested all three trades, from landfall to 20 trading days later. Shorting insurers after hurricanes would have beaten the market by <b>+1.2 %</b> per storm on average, but the 95 % range goes from −0.06 % to +2.4 %. Going long utilities after hurricanes actually <i>lost</i> 0.65 %. And the combo (long utilities, short insurers) made only <b>+0.5 %</b> after hurricanes, range −1.1 % to +2.1 %: worse than shorting insurers alone, because utilities dropped too.</p>
<p>Funny thing: over all 116 disasters, the combo is the best of the three (+0.8 %, range 0.0 % to +1.6 %). But it leans on the utility numbers, and I don't trust those (see my placebo below).</p>
<p>And all of that is before trading costs and borrowing fees, these are returns <i>relative</i> to the market (so you'd have to hedge it), and you'd get only 29 hurricane trades in 40 years. Not a free lunch. A free snack, maybe.</p>
<div class="chart">
<iframe src="assets/charts/strategy_returns.html" height="400"></iframe>
<div class="chart-caption">Average return relative to the market of each trade, opened on day 0 and closed on day +20, before costs. Dot: average per disaster; bar: 95 % interval across disasters. Every bar reaches or crosses 0: none of these trades is reliably profitable.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">655</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>Before anyone opens a position: is the −0.7 % (insurers, 10 days after hurricanes) even real, or just noise? Stocks move every day for a hundred reasons. So I ran a placebo. I took every disaster, moved it to a random date of the same year with no disaster nearby, and re-ran the <i>exact</i> same analysis. 200 times.</p>
<p>If our method invents effects, the fake dates should look just as bad as the real ones. They don't. Read the chart like this: each bar counts fake runs, i.e. how many of the 200 fake-date analyses gave a result of that size. Most land between −1.7 and +1.7. The red line is the result with the real hurricanes (t = −1.75): only <b>9 fake runs out of 200</b>, about 1 in 20, are as extreme. So the dip after hurricanes is probably not pure luck. But "1 in 20" is right at the edge, and the effect gets smaller if you drop the storms that hit during a market crash (Ike + Lehman, 2008). Suggestive, not proof.</p>
<div class="chart">
<iframe src="assets/charts/placebo_insurers_cyclones.html" height="440"></iframe>
<div class="chart-caption">Test statistic of insurers after hurricanes (CAR over the 10 days after day 0): real disasters (red line) vs 200 random dates without any disaster. Orange bars: fake runs at least as extreme as the real one in either direction (|t| ≥ 1.75). None happened to land above +1.75, which is why they are all on the left.</div>
</div>
<p>Same test for utilities, and that's where it breaks. On random dates, the test should flag a "significant" move about 5 % of the time. For utilities it does it <b>46 %</b> of the time, and the average fake t is −1.77. So the method finds losses for utilities even when nothing happened: their numbers are biased, and I wouldn't trade anything on utilities from this data.</p>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ p_{emp} = \frac{1 + \#\{b : |t_b| \ge |t_{obs}|\}}{B + 1} \approx 0.05, \qquad B = 200 \]
<p>\(B\) = 200 fake runs, \(t_b\) = the test statistic of fake run \(b\), \(t_{obs}\) = the real one. \(p_{emp}\) = share of fake runs at least as extreme as reality: (9 + 1) out of 201.</p>
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">1.1k</span> ▼</span><span>Reply</span><span>Share</span></div>
<details class="more"><summary>▸ 5 more replies · the stats nerds argue about it</summary>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-old">O</span><span class="user">u/OldDeskTrader</span><span class="tag tag-trader">Ex-trader</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body"><p>Hold on. A buddy ran your data through the textbook event-study test (BMP) and got t = −5.1 for insurers after hurricanes. That's a slam dunk. Why are you calling a "1 in 20" coin flip "suggestive"?</p></div>
<div class="c-actions"><span>▲ <span class="score">389</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body">
<p>Because BMP counts every insurer as an independent bet. After a hurricane, all the insurers move together, so it sees nearly 1,300 (insurer, hurricane) pairs where there are really 29 storms. That's how you get −5.1.</p>
<p>The Kolari–Pynnönen fix accounts for how much insurers move together. With it, the p-value goes from "basically zero" to <b>0.07</b>, almost exactly what the one-number-per-storm test gives (p = 0.09). Same data, honest count.</p>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ SCAR_{i,e} = \frac{CAR_{i,e}}{\hat\sigma_{i}\sqrt{L}} \qquad t_{BMP} = \frac{\overline{SCAR}}{s_{SCAR}/\sqrt{N}} \]
\[ t_{KP} = t_{BMP}\,\sqrt{\frac{1-\bar r}{1+(N-1)\,\bar r}} \qquad \bar r = \text{average correlation between the firms' abnormal returns} \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">702</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 58 min. ago</span></div>
<div class="c-body">
<p>Two more checks that don't care about the average at all. Stock returns have extreme days, and a few big losers can drag an average down on their own, so these tests only look at signs and rankings.</p>
<p>1. Sign test: on a normal day, about 49 % of insurers beat the market. After hurricanes, <b>45 %</b> do. That's fewer, but not clearly fewer (p = 0.23).</p>
<p>2. Rank test: p = 0.53.</p>
<p>So more insurers than usual end up below the market: the drop is shared, it's not just a few big losers. But the gap is small, and once you account for insurers moving together, these tests can't confirm it either. (After floods it's the opposite: most insurers actually go up, and the slightly negative average comes from a few big losers.)</p>
</div>
<div class="c-actions"><span>▲ <span class="score">341</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 55 min. ago</span></div>
<div class="c-body"><p>And one last tax: I tested three kinds of disasters (hurricanes, floods, severe storms), so I had three chances to get lucky. The Holm correction charges for that, and p = 0.09 becomes <b>0.27</b>.</p></div>
<div class="c-actions"><span>▲ <span class="score">228</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 45 min. ago</span></div>
<div class="c-body"><p>So the one test that says "huge" is the one that double-counts, and the honest ones all say "maybe". Got it. My short is looking less genius by the minute.</p></div>
<div class="c-actions"><span>▲ <span class="score">611</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</details>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-old">O</span><span class="user">u/OldDeskTrader</span><span class="tag tag-trader">Ex-trader</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>−1.2 % (insurers, 20 days after hurricanes) is tiny because you're averaging the wrong crowd. "Insurers" in your data is a mix: property insurers, life insurers, brokers… A hurricane doesn't kill anyone's life policy. The guys who pay for roofs and flooded cars are the property &amp; casualty insurers. Split them out and I bet the drop is much bigger.</p></div>
<div class="c-actions"><span>▲ <span class="score">389</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body">
<p>Good call, so I split them by industry code: property &amp; casualty insurers (SIC 6331, 58 firms) vs the other insurers (50 firms: life, health, surety and title insurers). Plot twist: it's the <i>other way around</i>. After hurricanes, the P&amp;C insurers barely move, <b>−0.5 %</b> after 20 days, while the other insurers drop to <b>−2.1 %</b>.</p>
<p>My guess: P&amp;C insurers are reinsured, and everyone knows they'll hike premiums after a big storm, like you said earlier. The formal test over the 10 days after says the same: P&amp;C −0.54 %, the others −1.05 %, and the difference is far from significant (p = 0.39). But don't build a trade on it: both ranges include zero (−1.5 % to +0.5 % for P&amp;C, −4.1 % to 0 % for the other insurers) and they overlap almost everywhere, so with 29 hurricanes we can't really tell the groups apart.</p>
<div class="chart">
<iframe src="assets/charts/pc_vs_other_insurers.html" height="440"></iframe>
<div class="chart-caption">Average cumulative abnormal return since day 0 after hurricanes, for property &amp; casualty insurers (SIC 6331, 58 firms) and for the other insurers (50 firms: life, health, surety and title). Shaded: 95 % interval across hurricanes. The bands overlap: the difference is not significant.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">210</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== BRANCH: DO THE MONSTERS MATTER? ===================== -->
<div class="comment branch" id="size" data-kicker="DO THE MONSTERS MATTER?">
<div class="c-head"><span class="avatar photo a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body"><p>Wait, you're averaging Katrina with some $1B hailstorm in Kansas. Of course nothing shows up. The market doesn't care about small disasters, it cares about the monsters. Just look at the big ones.</p></div>
<div class="c-actions"><span>▲ <span class="score">522</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body">
<p>Fair, so I took the top 10 % by cost: every disaster above $15B. That gives 12 monsters, 11 hurricanes plus the 1993 Midwest floods. I fixed that cutoff <i>before</i> looking at the results, so I couldn't move it until it gave a nice answer.</p>
<p>Over the 10 days after, insurers lose <b>−0.57 %</b> against the market after a monster, against <b>−0.28 %</b> after the other 101 disasters. Bigger, but the gap is nowhere near significant (p = 0.70). Utilities: same story (p = 0.22). Look at the bars: Harvey and Michael sink insurers by 3–4 %, but Hugo and the '93 floods push them <i>up</i>. Twelve storms that disagree that much won't settle anything.</p>
<div class="chart">
<iframe src="assets/charts/largest_disasters.html" height="440"></iframe>
<div class="chart-caption">Insurers' return against the market over days 0 to +10 for the 12 disasters above $15B (top 10 % of the 116 by cost, 2024 USD), costliest at the top. Lines: average over these 12 (−0.57 %) and over the 101 others (−0.28 %). Welch test of the difference: p = 0.70 for insurers, p = 0.22 for utilities.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">344</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 55 min. ago</span></div>
<div class="c-body">
<p>Don't throw OP's idea away yet. With 12 events, that test can only spot a <i>huge</i> gap, it can't rule out a moderate one. And the "monster" group mixes 11 hurricanes with a flood, which is apples and oranges.</p>
<p>So instead of a cutoff, I used the cost of every hurricane, as a sliding scale. And there something shows up: each time a hurricane's cost doubles, insurers lose about <b>0.4 points</b> more against the market (−0.39, 95 % CI [−0.78; −0.004], p = 0.048, 29 hurricanes). The four costliest hurricanes in our data (Katrina, Harvey, Sandy, Andrew) are all followed by a drop.</p>
<p>Three checks:</p>
<p>1. If I drop the 2 hurricanes whose window was hit by a market shock (an extreme market move, or a crisis like Lehman during Ike), the slope barely moves: −0.38 (p = 0.06).</p>
<p>2. If I give more weight to the storms where we observe many insurers, it gets steeper: −0.45 (p = 0.008).</p>
<p>3. It's not just costs growing over time: without controlling for the decade, −0.37 (p = 0.01).</p>
<p>One honest caveat: nobody planned this test, and once I correct for the 8 regressions I tried, p becomes about 0.38. And nothing like it for floods, severe storms or utilities.</p>
<p>It makes sense: the market prices real losses, and most "billion-dollar" disasters are just too small to dent a listed insurer. That would also explain why the average in the results branch is so small.</p>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ t = \frac{\overline{CAR}_{large} - \overline{CAR}_{other}}{\sqrt{s^2_{large}/n_{large} + s^2_{other}/n_{other}}} \qquad \text{(Welch, unequal variances)} \]
\[ \text{Insurers: } -0.57\ (n=12) \text{ vs } -0.28\ (n=101),\ p = 0.70 \qquad \text{Utilities: } -0.54 \text{ vs } +0.18,\ p = 0.22 \]
\[ \text{Hurricanes only (insurers): } CAR_e = a + c\,\log_2(\text{cost}_e) + d\,\text{decade}_e + \varepsilon_e \]
\[ \text{Main: } \hat c = -0.39 \ [-0.78, -0.004],\ p = 0.048\ (n = 29,\ p_{Holm} \approx 0.38) \]
\[ \text{Without confounded: } \hat c = -0.38 \ [-0.78, +0.02],\ p = 0.062\ (n = 27) \]
\[ \text{Weighted by number of insurers: } \hat c = -0.45 \ [-0.79, -0.12],\ p = 0.008\ (n = 29) \] \[ \text{Without the decade control: } \hat c = -0.37 \ [-0.65, -0.08],\ p = 0.011\ (n = 29) \]
\[ \text{95 \% CI in brackets, robust (HC1) standard errors} \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">498</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar photo a-old">O</span><span class="user">u/OldDeskTrader</span><span class="tag tag-trader">Ex-trader</span><span class="time">· 50 min. ago</span></div>
<div class="c-body"><p>Put that next to the P&amp;C split above: P&amp;C insurers didn't drop more than the rest, but bigger hurricanes hit harder. If both hold up, the market isn't asking "which insurer pays for this roof", it's asking "how big is this one", and it marks down the whole sector. Both results are shaky though, so call it a hypothesis.</p></div>
<div class="c-actions"><span>▲ <span class="score">276</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== BRANCH: DOES LOCATION MATTER? ===================== -->
<div class="comment branch" id="location" data-kicker="DOES LOCATION MATTER?">
<div class="c-head"><span class="avatar photo a-grid">G</span><span class="user">u/GridBull</span><span class="tag tag-bull">Long utilities</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>So my utilities did... nothing? After hurricanes they're even slightly down. Fine. But averages hide stuff: your averages mix a utility in Ohio with one whose power lines are literally underwater. Split them. The ones sitting in the storm's path HAVE to do worse.</p></div>
<div class="c-actions"><span>▲ <span class="score">612</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body">
<p>Fine, let's split them. <a href="https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2">FEMA</a> tells me which states got a major disaster declaration for each disaster, and <a href="https://www.sec.gov/search-filings/edgar-application-programming-interfaces">SEC filings</a> tell me where each company has its headquarters. So for the <i>same</i> disaster and the <i>same</i> sector, I compare the firms at home in a hit state with all the others. Anything national (interest rates, a bad day on Wall Street) hits both groups the same way and cancels out.</p>
<p>Utilities: you're half right. The ones headquartered in a hit state do <b>0.64 points</b> worse over the 10 days after the storm (73 disasters, p = 0.056), and 0.83 points worse after hurricanes. Insurers: nothing at all, <b>+0.04 points</b>, p = 0.93. sigma_hat's chart below has all eight comparisons.</p>
</div>
<div class="c-actions"><span>▲ <span class="score">488</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body">
<p>Two things before anyone celebrates.</p>
<p>1. A headquarters is not where the assets are. An insurer in Hartford can write half its home policies in Florida, so "HQ in the hit state" says almost nothing about its losses. That's why insurers show no gap. Utilities are different: their wires and plants are mostly in their home state, so for them the test actually means something.</p>
<p>2. I ran 8 comparisons here, and the best one is p = 0.056. That's borderline, not proof. And 17 disasters (mostly hail storms) have no <a href="https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2">FEMA</a>-declared state, so they can't enter this test at all. The good news: since this compares utilities with utilities in the same disaster, the bias we found for utilities in the placebo should mostly cancel out (that is our guess, we did not test it). So of all our utility results, this is the one I'd trust most. Every bar below crosses zero, but the utility diamonds all sit on the negative side.</p>
<div class="chart">
<iframe src="assets/charts/state_exposure_delta.html" height="440"></iframe>
<div class="chart-caption">Extra return over the 10 days after the disaster of firms headquartered in a hit state, compared with the same sector elsewhere in the same disaster. Diamond: estimate; bar: 95 % interval.</div>
</div>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ CAR_{i,e}(0,+10) = \delta \cdot \text{InState}_{i,e} + \mu_e + \varepsilon_{i,e} \]
\[ \text{InState}_{i,e} = 1 \text{ if the HQ of firm } i \text{ is in a state with a FEMA major disaster declaration for event } e \]
\[ \mu_e = \text{one intercept per disaster (absorbs everything common to the disaster)}, \quad \text{SE clustered by disaster} \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">301</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== BRANCH: IS IT GETTING WORSE? ===================== -->
<div class="comment branch" id="time" data-kicker="IS IT GETTING WORSE?">
<div class="c-head"><span class="avatar photo a-old">O</span><span class="user">u/OldDeskTrader</span><span class="tag tag-trader">Ex-trader</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body"><p>Last thing. In '92, Andrew put several insurers out of business and nobody saw it coming. Since then we got catastrophe models, cat bonds, way more reinsurance. So which is it: did the market learn to shrug storms off, or is it more nervous now that every season costs more?</p></div>
<div class="c-actions"><span>▲ <span class="score">395</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="tag tag-data">Data</span><span class="time">· 50 min. ago</span></div>
<div class="c-body">
<p>Here's the whole history: one dot per disaster since 1980, how much insurers beat or missed the market in the 10 days after. Hover a dot for the disaster's name and cost, click the legend to hide a disaster type.</p>
<p>Honestly? It's a cloud. Single disasters swing the sector by several points in both directions, and the line through it is flat: <b>+0.04 points per decade</b> (p = 0.90), already controlling for the fact that disasters got more expensive. Remember my chart at the top: we went from about 3 billion-dollar disasters a year to more than 20. The bill grew. The reaction to each disaster didn't.</p>
<div class="chart">
<iframe src="assets/charts/time_trend_chart.html" height="460"></iframe>
<div class="chart-caption">Return of the insurer portfolio against the market over the 10 days after each disaster, 1980–2019. Colour: disaster type. Solid line: trend over all insurers (at the median disaster cost). Dashed: only the insurers listed over the whole period (exploratory).</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">281</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 45 min. ago</span></div>
<div class="c-body">
<p>"Flat" means "we can't see a change", not "nothing changed". 116 disasters over 40 years, with only a handful of insurers per storm in the '80s (the $5 rule from earlier), is not much to see a trend. What the data does say: a change of more than about 2.5 points over the four decades is unlikely. Utilities: flat too (<b>−0.17 points per decade</b>, p = 0.45). And across all disaster types together, bigger ones don't clearly hit harder (p = 0.40 for insurers). Within hurricanes it's a different story, see <a href="#size">the monsters branch</a>.</p>
<p>One hint in OldDeskTrader's direction: if I keep only the insurers listed over the whole period (the dashed line), the drop does get stronger over time. But that's a small group of survivors, and remember that firms which went under aren't in our data at all. Exploratory, not a result.</p>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ CAR_{e,s} = \gamma_{k(e),s} + b_s\,\text{decade}_e + c_s\,\log(\text{cost}_e) + \varepsilon_{e,s}, \qquad \gamma_{k(e),s} = \text{one intercept per disaster type and sector}, \qquad \text{decade}_e = \frac{\text{year}_e - 2000}{10} \]
\[ \hat b_{ins} = +0.04 \ [-0.54, +0.62],\ p = 0.90 \qquad \hat b_{util} = -0.17 \ [-0.62, +0.27],\ p = 0.45 \] \[ \hat c_{ins} = -0.21,\ p = 0.40 \qquad \hat c_{util} = +0.11,\ p = 0.72 \]
\[ \text{SE clustered by event; costs in 2024 USD (NOAA, CPI-adjusted)} \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">203</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== END OF THREAD: OP ===================== -->
<div class="comment branch" id="verdict" data-kicker="OP'S VERDICT">
<div class="c-head"><span class="avatar photo a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 30 min. ago</span></div>
<div class="c-body"><p>Ok. I came here to short the whole sector after the next hurricane. What I got: no crash on landfall day, a slow −1 % that may or may not be real, a trade that makes maybe +1 % before costs 29 times in 40 years, and a market that hasn't changed its mind since the '80s. Not shorting. Edited my post with the TL;DR. Thanks nerds.</p>
<p>For the people who scrolled to the end, everything in one table:</p>
<table style="border-collapse:collapse; font-size:13px; width:100%; margin:8px 0;">
<tr style="background:#f6f7f8; text-align:left;"><th style="padding:6px; border-bottom:1px solid #ddd;">Question</th><th style="padding:6px; border-bottom:1px solid #ddd;">What we measured</th><th style="padding:6px; border-bottom:1px solid #ddd;">Result</th><th style="padding:6px; border-bottom:1px solid #ddd;">Verdict</th></tr>
<tr><td style="padding:6px; border-bottom:1px solid #eee;">Do insurers drop after hurricanes?</td><td style="padding:6px; border-bottom:1px solid #eee;">Insurers vs market, 10 days after, 29 hurricanes</td><td style="padding:6px; border-bottom:1px solid #eee;">−0.72 %, p = 0.09 (0.27 after Holm)</td><td style="padding:6px; border-bottom:1px solid #eee;">Suggestive</td></tr>
<tr><td style="padding:6px; border-bottom:1px solid #eee;">After floods and severe storms?</td><td style="padding:6px; border-bottom:1px solid #eee;">Insurers vs market, 10 days after</td><td style="padding:6px; border-bottom:1px solid #eee;">−0.09 % and −0.20 %</td><td style="padding:6px; border-bottom:1px solid #eee;">Nothing</td></tr>
<tr><td style="padding:6px; border-bottom:1px solid #eee;">Do utilities win?</td><td style="padding:6px; border-bottom:1px solid #eee;">Utilities vs market, 10 days after, all disasters</td><td style="padding:6px; border-bottom:1px solid #eee;">+0.10 %, and the method is biased for utilities</td><td style="padding:6px; border-bottom:1px solid #eee;">Nothing we trust</td></tr>
<tr><td style="padding:6px; border-bottom:1px solid #eee;">Can I make money?</td><td style="padding:6px; border-bottom:1px solid #eee;">Short insurers from day 0 to day +20, hurricanes</td><td style="padding:6px; border-bottom:1px solid #eee;">+1.2 %, 95 % range −0.06 % to +2.4 %, before costs</td><td style="padding:6px; border-bottom:1px solid #eee;">Not reliable</td></tr>
<tr><td style="padding:6px; border-bottom:1px solid #eee;">Do the monsters matter?</td><td style="padding:6px; border-bottom:1px solid #eee;">Drop per doubling of a hurricane's cost, insurers, 10 days</td><td style="padding:6px; border-bottom:1px solid #eee;">−0.39 points, p = 0.048 (0.38 after Holm)</td><td style="padding:6px; border-bottom:1px solid #eee;">Lead (exploratory)</td></tr>
<tr><td style="padding:6px; border-bottom:1px solid #eee;">P&amp;C vs other insurers?</td><td style="padding:6px; border-bottom:1px solid #eee;">10 days after hurricanes</td><td style="padding:6px; border-bottom:1px solid #eee;">−0.54 % vs −1.05 %, difference p = 0.39</td><td style="padding:6px; border-bottom:1px solid #eee;">Can't tell apart</td></tr>
<tr><td style="padding:6px; border-bottom:1px solid #eee;">Does location matter?</td><td style="padding:6px; border-bottom:1px solid #eee;">Utilities in a hit state vs elsewhere, same disaster, 10 days</td><td style="padding:6px; border-bottom:1px solid #eee;">−0.64 points, p = 0.056 (insurers: +0.04, p = 0.93)</td><td style="padding:6px; border-bottom:1px solid #eee;">Borderline</td></tr>
<tr><td style="padding:6px;">Is it getting worse?</td><td style="padding:6px;">Change of the insurer reaction per decade, 1980–2019</td><td style="padding:6px;">+0.04 points per decade, p = 0.90</td><td style="padding:6px;">No trend seen</td></tr>
</table>
</div>
<div class="c-actions"><span>▲ <span class="score">1.1k</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="tag tag-stats">Stats</span><span class="time">· 25 min. ago</span></div>
<div class="c-body">
<p>Before anyone screenshots this table, a few caveats on top of the ones in OP's EDIT 2:</p>
<p>1. Day 0 is NOAA's start date, not always the main hit. For Katrina, day 0 is the Florida landfall; Louisiana and the levees come two days later, exactly when insurers start to fall. So part of the reaction is spread over the window, which is one reason there's no jump on landfall day.</p>
<p>2. We only know where a company has its headquarters and what it does <i>today</i> (its current industry code). A firm that changed business since the '80s, or writes its policies far from home, can end up in the wrong box.</p>
<p>3. Our sample is not the whole market. Only 83 % of the stocks could be matched to an industry, and the overlap rule threw out almost half of the disasters, mostly spring storms. Merging overlapping storms instead of dropping them gives the same conclusions.</p>
<p>4. Some choices we never varied: the length of the "normal behaviour" year, the $5 and trading filters, and windows longer than 20 days. Each variant means re-running the whole pipeline.</p>
<p>5. Comparing with the market removes anything that moves the whole market. If a monster storm drags the entire market down, that part of the effect is gone from our numbers.</p>
<p>That's why every result above says "suggestive" or "lead", never "proof". Full list in section 9 of the <a href="https://github.com/epfl-ada/ada2026-ada-2026-project-group-19/blob/HEAD/results.ipynb">notebook</a>.</p>
</div>
<div class="c-actions"><span>▲ <span class="score">517</span> ▼</span><span>Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar photo a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 20 min. ago</span></div>
<div class="c-body"><p>Fair. Still not shorting.</p></div>
<div class="c-actions"><span>▲ <span class="score">846</span> ▼</span><span>Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== END OF THREAD: AUTOMODERATOR ===================== -->
<div class="comment automod">
<div class="c-head"><span class="avatar a-mod">🤖</span><span class="user">u/AutoModerator</span><span class="flair flair-mod">MOD</span><span class="time">· 10 min. ago</span></div>
<div class="c-body"><p><b>This thread is now archived.</b> Thanks everyone for keeping it civil, and for all the confidence intervals.</p>
<p>Want to check the work? Code: <a href="https://github.com/epfl-ada/ada2026-ada-2026-project-group-19">GitHub repo</a> · Full analysis: <a href="https://github.com/epfl-ada/ada2026-ada-2026-project-group-19/blob/HEAD/results.ipynb">results.ipynb</a> · Data sources are listed in the sidebar.</p>
<p style="font-size:13px; color:#555;">I am a bot, and this action was performed automatically. EPFL CS-401 Applied Data Analysis · Group 19.</p></div>
</div>
</div>
</div>
</div>
<!-- ===================== SIDEBAR ===================== -->
<div class="sidebar">
<div class="side-box">
<div class="side-title">About Community</div>
<div class="side-content">
<p>Where climate disasters meet the stock market. Forty years of storms, floods and hurricanes, and the question nobody likes to ask: does anyone make money?</p>
<div class="side-stats"><div><b>116</b><span>Disasters</span></div><div><b>4.9k</b><span>Stocks</span></div><div><b>40</b><span>Years</span></div></div>
</div>
</div>
<div class="side-box">
<div class="side-title">The Regulars</div>
<div class="side-content">
<div class="cast"><span class="avatar photo a-short">S</span><div><div class="user">u/ShortTheStorm</div><div class="cast-real">Antoine</div><div class="cast-role">Wants to short insurers. Asks the naive questions.</div></div></div>
<div class="cast"><span class="avatar photo a-grid">G</span><div><div class="user">u/GridBull</div><div class="cast-real">Lola</div><div class="cast-role">Bets on utilities going up. Loves to disagree.</div></div></div>
<div class="cast"><span class="avatar photo a-pandas">P</span><div><div class="user">u/pandas_and_chill</div><div class="cast-real">Ines</div><div class="cast-role">Data scientist. Finds, cleans, plots.</div></div></div>
<div class="cast"><span class="avatar photo a-sigma">Σ</span><div><div class="user">u/sigma_hat</div><div class="cast-real">Titouan</div><div class="cast-role">Stats person. Keeps everyone honest.</div></div></div>
<div class="cast"><span class="avatar photo a-old">O</span><div><div class="user">u/OldDeskTrader</div><div class="cast-real">Vadim</div><div class="cast-role">Former trader. Been there in '05.</div></div></div>
</div>
</div>
<div class="side-box">
<div class="side-title">Sources</div>
<div class="side-content">
<p><a href="https://www.ncei.noaa.gov/archive/accession/oas/209268">NOAA Billion-Dollar Disasters</a> · <a href="https://www.kaggle.com/datasets/jacksoncrow/stock-market-dataset">Nasdaq daily prices (Kaggle)</a> · <a href="https://www.sec.gov/search-filings/edgar-application-programming-interfaces">SEC EDGAR</a> · <a href="https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html">Fama-French</a> · <a href="https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2">FEMA</a></p>
<p style="font-size:12px; color:#7c7c7c;">EPFL CS-401 Applied Data Analysis · Group 19</p>
</div>
</div>
</div>
</div>
</div>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js" onload="renderMathInElement(document.body, {delimiters: [{left: '\\[', right: '\\]', display: true}, {left: '\\(', right: '\\)', display: false}]});"></script>

<!-- ===================== INTERACTIVE THREAD ===================== -->
<style>
  /* votes: Reddit-style pill with outline arrows */
  .vpill { display: inline-flex; align-items: center; gap: 0; background: #eaedef; border-radius: 999px; padding: 0 2px;
           color: #1c1c1c !important; transition: background .12s; }
  .vpill .vbtn { display: inline-flex; align-items: center; justify-content: center; width: 26px; height: 26px; border-radius: 50%;
                 cursor: pointer; user-select: none; color: inherit; transition: color .12s, background .12s; }
  .vpill .vbtn svg { width: 16px; height: 16px; display: block; }
  .vpill .vbtn:hover { background: #d9dcde; }
  .vpill .vbtn.up:hover { color: #d93a00; }
  .vpill .vbtn.down:hover { color: #6a5cff; }
  .c-actions .vpill .score { color: #1c1c1c !important; font-weight: 700; font-size: 12px; min-width: 18px; text-align: center; }
  .vpill.v-up { background: #d93a00; color: #fff !important; }
  .vpill.v-down { background: #6a5cff; color: #fff !important; }
  .c-actions .vpill.v-up .score, .c-actions .vpill.v-down .score { color: #fff !important; }
  .vpill.v-up .vbtn:hover, .vpill.v-down .vbtn:hover { background: rgba(0,0,0,.15); color: #fff; }
  .vbtn.on svg path { fill: currentColor; }
  .vbtn:focus-visible, .ctoggle:focus-visible, .c-actions .act:focus-visible { outline: 2px solid #0079d3; outline-offset: 1px; }
  /* the post's vertical vote column */
  .vote .vbtn { display: inline-flex; width: 26px; height: 26px; align-items: center; justify-content: center; border-radius: 4px; cursor: pointer; }
  .vote .vbtn svg { width: 18px; height: 18px; display: block; }
  .vote .vbtn:hover { background: #e8e8e8; }
  .vote .up.on { color: #d93a00 !important; }
  .vote .down.on { color: #6a5cff !important; }
  .vote .score.s-up { color: #d93a00 !important; }
  .vote .score.s-down { color: #6a5cff !important; }
  .score.bump { animation: vbump .25s ease-out; display: inline-block; }
  @keyframes vbump { 50% { transform: scale(1.25); } }
  /* collapse */
  .ctoggle { cursor: pointer; user-select: none; font-size: 11px; color: #878a8c; border: 1px solid #d5d7d9; border-radius: 3px;
             padding: 0 4px; line-height: 15px; margin-right: -2px; }
  .ctoggle:hover { color: #0079d3; border-color: #0079d3; }
  .comment.collapsed > :not(.c-head) { display: none !important; }
  .comment.collapsed > .c-head { opacity: .65; }
  .chidden { color: #878a8c; font-size: 12px; font-style: italic; }
  .replies { cursor: default; }
  .replies.line-hover { border-left-color: #0079d3 !important; }
  /* actions */
  .c-actions .act { cursor: pointer; border-radius: 3px; padding: 0 4px; }
  .c-actions .act:hover { background: #e8e8e8; }
  .comment.flash > .c-body { animation: cflash 1.6s ease-out; }
  @keyframes cflash { 0%, 30% { background: #fff3c4; } 100% { background: transparent; } }
  /* toast */
  #rct-toast { position: fixed; left: 50%; bottom: 24px; transform: translateX(-50%) translateY(20px); opacity: 0;
               background: #1c1c1c; color: #fff; font-size: 13px; padding: 9px 16px; border-radius: 20px;
               transition: opacity .2s, transform .2s; z-index: 9999; pointer-events: none; max-width: 90vw; text-align: center; }
  #rct-toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
  /* reading bar */
  #rct-progress { position: fixed; top: 0; left: 0; height: 3px; width: 0; background: #ff4500; z-index: 9998; }
  /* online counter */
  .rct-online { display: flex; align-items: center; gap: 6px; font-size: 12px; color: #555; margin-top: 8px; }
  .rct-online i { width: 8px; height: 8px; border-radius: 50%; background: #46d160; display: inline-block; animation: rpulse 2s infinite; }
  @keyframes rpulse { 50% { opacity: .35; } }
  /* easter egg */
  .rct-storm { position: fixed; top: -40px; font-size: 28px; z-index: 9997; pointer-events: none; animation: rfall linear forwards; }
  @keyframes rfall { to { transform: translateY(110vh) rotate(720deg); } }
  @media (prefers-reduced-motion: reduce) { .score.bump, .comment.flash > .c-body, .rct-online i, .rct-storm { animation: none !important; } }
</style>
<div id="rct-progress"></div><div id="rct-toast" role="status" aria-live="polite"></div>
<script>
(function () {
  function store(k, v) { try { localStorage.setItem(k, v); } catch (e) {} }
  function load(k) { try { return localStorage.getItem(k); } catch (e) { return null; } }
  var toastTimer;
  function toast(msg) {
    var t = document.getElementById("rct-toast"); if (!t) return;
    t.textContent = msg; t.classList.add("show");
    clearTimeout(toastTimer); toastTimer = setTimeout(function () { t.classList.remove("show"); }, 2600);
  }
  function button(el, label, fn) {
    el.setAttribute("role", "button"); el.setAttribute("tabindex", "0");
    if (label) el.setAttribute("aria-label", label);
    el.addEventListener("click", fn);
    el.addEventListener("keydown", function (e) { if (e.key === "Enter" || e.key === " ") { e.preventDefault(); fn(e); } });
  }
  /* ---------- 1. votes ---------- */
  var ARROW = '<svg viewBox="0 0 20 20" aria-hidden="true"><path d="M10 2.6 2.4 10.4h4.7v6.9h5.8v-6.9h4.7z" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/></svg>';
  function arrow(dir) {
    var el = document.createElement("span"); el.className = "vbtn " + dir; el.innerHTML = ARROW;
    if (dir === "down") el.firstChild.style.transform = "rotate(180deg)";
    return el;
  }
  function parse(t) {
    t = t.trim().replace("−", "-"); var k = /k$/i.test(t);
    var n = parseFloat(t.replace(/k$/i, "").replace(/,/g, ""));
    return isNaN(n) ? null : Math.round(k ? n * 1000 : n);
  }
  function show(n, exact) {
    var s = Math.abs(n) >= 1000 && !exact ? (n / 1000).toFixed(1).replace(/\.0$/, "") + "k" : n.toLocaleString("en-US");
    return s.replace("-", "−");
  }
  function setupVote(up, score, down, key) {
    var base = parse(score.textContent); if (base === null) return;
    var state = up.classList.contains("on") ? 1 : 0, initial = state; base -= state;
    var saved = load(key); if (saved !== null) state = parseInt(saved, 10) || 0;
    function render(anim) {
      score.textContent = show(base + state, state !== initial);
      up.classList.toggle("on", state === 1); down.classList.toggle("on", state === -1);
      score.classList.toggle("s-up", state === 1); score.classList.toggle("s-down", state === -1);
      var pill = score.parentNode;
      if (pill.classList.contains("vpill")) { pill.classList.toggle("v-up", state === 1); pill.classList.toggle("v-down", state === -1); }
      up.setAttribute("aria-pressed", state === 1); down.setAttribute("aria-pressed", state === -1);
      if (anim) { score.classList.remove("bump"); void score.offsetWidth; score.classList.add("bump"); }
    }
    function vote(v) { state = state === v ? 0 : v; store(key, state); render(true); }
    button(up, "Upvote", function () { vote(1); }); button(down, "Downvote", function () { vote(-1); });
    render(false);
  }
  /* ---------- 2. collapse ---------- */
  function countReplies(c) { return c.querySelectorAll(".comment").length; }
  function setupCollapse(c) {
    var head = c.querySelector(":scope > .c-head"); if (!head) return;
    var t = document.createElement("span"); t.className = "ctoggle"; t.textContent = "−";
    var hidden = document.createElement("span"); hidden.className = "chidden"; hidden.style.display = "none";
    head.insertBefore(t, head.firstChild); head.appendChild(hidden);
    function set(on) {
      c.classList.toggle("collapsed", on); t.textContent = on ? "+" : "−";
      t.setAttribute("aria-expanded", !on);
      var n = countReplies(c);
      hidden.textContent = n ? "· " + n + (n > 1 ? " replies" : " reply") + " hidden" : "· hidden";
      hidden.style.display = on ? "" : "none";
    }
    button(t, "Collapse or expand this comment", function () { set(!c.classList.contains("collapsed")); });
    c._rctCollapse = set;
  }
  // click on the vertical thread line collapses the parent comment, like on Reddit
  function setupLines() {
    document.querySelectorAll(".replies").forEach(function (r) {
      var parent = r.closest(".comment");
      if (!parent || !parent._rctCollapse) return;
      function onLine(e) { return e.target === r && e.offsetX < 14; }
      r.addEventListener("mousemove", function (e) { r.classList.toggle("line-hover", onLine(e)); r.style.cursor = onLine(e) ? "pointer" : ""; });
      r.addEventListener("mouseleave", function () { r.classList.remove("line-hover"); r.style.cursor = ""; });
      r.addEventListener("click", function (e) { if (onLine(e)) { parent._rctCollapse(true); parent.scrollIntoView({ block: "nearest", behavior: "smooth" }); } });
    });
  }
  /* ---------- 3. Share copies a link to the comment, Reply is a joke ---------- */
  var replies = [
    "Thread archived: this data story is final. Go read the notebook instead.",
    "u/sigma_hat wants a p-value before you reply.",
    "Reply denied: your comment did not pass the placebo test.",
    "Comment removed by AutoModerator: not enough confidence intervals.",
    "u/OldDeskTrader: been there in '92, still unimpressed."
  ];
  function setupActions(c, id) {
    var a = c.querySelector(":scope > .c-actions"); if (!a) return;
    a.querySelectorAll(":scope > span").forEach(function (s) {
      var txt = s.textContent.trim();
      if (txt === "Share") {
        s.classList.add("act");
        button(s, "Copy a link to this comment", function () {
          var url = location.href.split("#")[0] + "#" + id;
          var done = function () { toast("Link copied. Send it to your favourite insurer."); };
          if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(url).then(done, function () { location.hash = id; toast("Link in the address bar, copy it from there."); });
          else { location.hash = id; toast("Link in the address bar, copy it from there."); }
        });
      } else if (txt === "Reply") {
        s.classList.add("act");
        button(s, "Reply", function () { toast(replies[Math.floor(Math.random() * replies.length)]); });
      }
    });
  }
  function openHash() {
    var id = location.hash.slice(1); if (!id) return;
    var c = document.getElementById(id); if (!c || !c.classList.contains("comment")) return;
    var p = c; while (p) { if (p.tagName === "DETAILS") p.open = true; if (p._rctCollapse && p.classList.contains("collapsed")) p._rctCollapse(false); p = p.parentElement; }
    c.scrollIntoView({ block: "center" }); c.classList.remove("flash"); void c.offsetWidth; c.classList.add("flash");
  }
  /* ---------- 4. reading bar, online counter, easter egg ---------- */
  function setupProgress() {
    var bar = document.getElementById("rct-progress"); if (!bar) return;
    function upd() {
      var h = document.documentElement.scrollHeight - window.innerHeight;
      bar.style.width = (h > 0 ? Math.min(100, 100 * window.scrollY / h) : 0) + "%";
    }
    window.addEventListener("scroll", upd, { passive: true }); upd();
  }
  function setupOnline() {
    var box = document.querySelector(".side-stats"); if (!box) return;
    var d = document.createElement("div"); d.className = "rct-online";
    var n = 1180 + Math.floor(Math.random() * 120);
    d.innerHTML = '<i></i><span></span>';
    box.parentNode.insertBefore(d, box.nextSibling);
    function upd() { n = Math.max(900, n + Math.floor(Math.random() * 21) - 10); d.querySelector("span").textContent = n.toLocaleString("en-US") + " nerds online"; }
    upd(); setInterval(upd, 4000);
  }
  function setupEgg() {
    var seq = ["ArrowUp", "ArrowUp", "ArrowDown", "ArrowDown", "ArrowLeft", "ArrowRight", "ArrowLeft", "ArrowRight", "b", "a"], i = 0;
    document.addEventListener("keydown", function (e) {
      i = (e.key === seq[i]) ? i + 1 : (e.key === seq[0] ? 1 : 0);
      if (i === seq.length) {
        i = 0; toast("Hurricane season unlocked. Insurers: −0.72 %. Stay safe.");
        for (var k = 0; k < 24; k++) {
          var s = document.createElement("span"); s.className = "rct-storm"; s.textContent = "🌀";
          s.style.left = Math.random() * 100 + "vw"; s.style.animationDuration = (2.5 + Math.random() * 2.5) + "s";
          s.style.animationDelay = Math.random() * 1.5 + "s"; document.body.appendChild(s);
          setTimeout(function (el) { el.remove(); }, 7000, s);
        }
      }
    });
  }
  function init() {
    var i = 0;
    document.querySelectorAll(".vote").forEach(function (v) {
      var up = v.querySelector(".up"), sc = v.querySelector(".score"), dn = v.querySelector(".down");
      if (up && sc && dn) {
        up.classList.add("vbtn"); up.innerHTML = ARROW; dn.classList.add("vbtn"); dn.innerHTML = ARROW;
        dn.firstChild.style.transform = "rotate(180deg)";
        setupVote(up, sc, dn, "rct-vote-" + (i++));
      }
    });
    var comments = document.querySelectorAll(".comment");
    comments.forEach(function (c, k) {
      if (!c.id) c.id = "c" + (k + 1);
      var a = c.querySelector(":scope > .c-actions"), sc = a && a.querySelector(".score");
      if (sc) {
        var box = sc.parentNode;
        if (/▲/.test(box.textContent) && /▼/.test(box.textContent)) {
          var up = arrow("up"), dn = arrow("down");
          box.textContent = ""; box.classList.add("vpill");
          box.appendChild(up); box.appendChild(sc); box.appendChild(dn);
          setupVote(up, sc, dn, "rct-vote-" + (i++));
        }
      }
      setupCollapse(c); setupActions(c, c.id);
    });
    setupLines(); setupProgress(); setupOnline(); setupEgg();
    openHash(); window.addEventListener("hashchange", openHash);
  }
  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", init); else init();
})();
</script>

<!-- ===================== EXTRAS: FUN & EASTER EGGS ===================== -->
<style>
  /* shared floating tooltip (glossary + hover cards) */
  #rx-tip { position: absolute; z-index: 9996; max-width: 280px; background: #1c1c1c; color: #fff; font-size: 12.5px; line-height: 1.45;
            padding: 8px 11px; border-radius: 8px; box-shadow: 0 6px 20px rgba(0,0,0,.25); pointer-events: none; opacity: 0; transition: opacity .12s; }
  #rx-tip.show { opacity: 1; }
  #rx-tip b { color: #ffd166; }
  .gloss { border-bottom: 1.5px dotted #0079d3; cursor: help; }
  .gloss:not(.pv) { font-weight: 700; }
  .gloss.pv { border-bottom-color: #d93a00; }
  /* hover card */
  #rx-tip.card { background: #fff; color: #1c1c1c; border: 1px solid #e2e4e6; width: 250px; padding: 12px; }
  .rx-card-top { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
  .rx-card-top .avatar { width: 38px !important; height: 38px !important; font-size: 16px !important; }
  .rx-card-name { font-weight: 700; font-size: 14px; }
  .rx-card-role { color: #555; font-size: 12px; }
  .rx-card-stats { display: flex; gap: 16px; margin: 8px 0 6px; font-size: 12px; }
  .rx-card-stats b { display: block; font-size: 13px; color: #1c1c1c; }
  .rx-card-bio { font-size: 12px; color: #333; font-style: italic; }
  .c-head .user, .meta .user, .cast .user { cursor: pointer; }
  .c-head .avatar, .cast .avatar { cursor: pointer; transition: transform .15s; }
  .c-head .avatar:active, .cast .avatar:active { transform: scale(.85); }
  /* poll */
  .rx-poll { border: 1px solid #e2e4e6; border-radius: 8px; padding: 12px 14px; margin: 14px 0 10px; background: #fbfcfd; }
  .rx-poll-q { font-weight: 700; font-size: 14px; margin-bottom: 2px; }
  .rx-poll-sub { font-size: 12px; color: #7c7c7c; margin-bottom: 10px; }
  .rx-opt { position: relative; display: block; width: 100%; text-align: left; border: 1px solid #d5d7d9; background: #fff; border-radius: 6px;
            padding: 7px 10px; margin: 6px 0; font: inherit; font-size: 13px; cursor: pointer; overflow: hidden; }
  .rx-opt:hover { border-color: #0079d3; }
  .rx-opt .bar { position: absolute; left: 0; top: 0; bottom: 0; background: #e8f2ff; width: 0; transition: width .6s ease-out; z-index: 0; }
  .rx-opt.mine .bar { background: #ffe2d6; }
  .rx-opt span { position: relative; z-index: 1; }
  .rx-opt .pct { float: right; font-weight: 700; }
  .rx-poll.done .rx-opt { cursor: default; }
  .rx-reveal { margin-top: 10px; padding: 10px 12px; border-left: 4px solid #d93a00; background: #fff5f0; border-radius: 4px; font-size: 13px; }
  /* dark mode: invert the page, re-invert media so charts and colours look normal */
  .rx-dark-btn { position: relative; display: inline-flex; align-items: center; padding: 2px; margin-left: 10px;
                 border: 1.5px solid #0079d3; border-radius: 999px; background: #fff; cursor: pointer;
                 font: 700 14px 'IBM Plex Sans', -apple-system, sans-serif; }
  .rx-dark-btn::before { content: ""; position: absolute; top: 2px; bottom: 2px; left: 2px; width: calc(50% - 2px);
                         border-radius: 999px; background: #0079d3; transition: transform .25s ease; }
  .rx-dark-btn[aria-checked="true"]::before { transform: translateX(100%); }
  .rx-dark-btn span { position: relative; z-index: 1; flex: 1 1 0; min-width: 62px; text-align: center;
                      padding: 4px 14px; line-height: 1.2; color: #0079d3; transition: color .25s; }
  .rx-dark-btn[aria-checked="false"] .l-light, .rx-dark-btn[aria-checked="true"] .l-dark { color: #fff; }
  .rx-dark-btn:hover span { text-decoration: none; }
  .rx-dark-btn:focus-visible { outline: 2px solid #0079d3; outline-offset: 2px; }
  @media (prefers-reduced-motion: reduce) { .rx-dark-btn::before, .rx-dark-btn span { transition: none; } }
  /* only the cards are switched: the stormy page background and the banner stay as they are */
  html.rx-dark .main, html.rx-dark .sidebar { filter: invert(.92) hue-rotate(180deg); }
  html.rx-dark .main iframe, html.rx-dark .main img, html.rx-dark .main .avatar, html.rx-dark .sidebar .avatar,
  html.rx-dark .main .award, html.rx-dark .main .flair, html.rx-dark .main .vpill.v-up, html.rx-dark .main .vpill.v-down { filter: invert(1) hue-rotate(180deg); }
  /* ticker links */
  .ticker b.rx-link { cursor: pointer; text-decoration: underline dotted; }
  /* downvote burst */
  .rx-burst { position: fixed; z-index: 9999; pointer-events: none; font-size: 18px; animation: rxburst .9s ease-out forwards; }
  @keyframes rxburst { to { transform: translate(var(--dx), var(--dy)) rotate(360deg) scale(.4); opacity: 0; } }
  .rx-hint { font-size: 11px; color: #9a9a9a; margin-top: 6px; }
  /* hover card: readable numbers (the glossary's yellow is only for the black tooltips) + team line */
  #rx-tip.card b, #rx-tip.card .rx-card-stats b { color: #1c1c1c; }
  .rx-card-real { margin-top: 8px; padding-top: 8px; border-top: 1px solid #edeff1; font-size: 12px; color: #555; }
  #rx-tip.card .rx-card-real b { color: #0079d3; }
  .cast-real { font-size: 12px; font-weight: 600; color: #0079d3; line-height: 1.3; }
  /* dark mode: the card lives outside .main/.sidebar, so it gets its own dark colours */
  html.rx-dark #rx-tip.card { background: #1f2329; color: #e4e6eb; border-color: #3a3f47; }
  html.rx-dark #rx-tip.card b, html.rx-dark #rx-tip.card .rx-card-stats b, html.rx-dark .rx-card-name { color: #f2f3f5; }
  html.rx-dark .rx-card-role, html.rx-dark .rx-card-real { color: #b0b3b8; }
  html.rx-dark .rx-card-bio { color: #d0d2d6; }
  html.rx-dark .rx-card-real { border-top-color: #3a3f47; }
  html.rx-dark #rx-tip.card .rx-card-real b { color: #6cb4ff; }
  @media (prefers-reduced-motion: reduce) { .rx-burst, .rx-opt .bar { animation: none !important; transition: none !important; } }
</style>
<script>
(function () {
  function store(k, v) { try { localStorage.setItem(k, v); } catch (e) {} }
  function load(k) { try { return localStorage.getItem(k); } catch (e) { return null; } }
  var reduce = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  var tTimer;
  function toast(msg) {
    var t = document.getElementById("rct-toast");
    if (!t) { t = document.createElement("div"); t.id = "rct-toast"; document.body.appendChild(t); }
    t.textContent = msg; t.classList.add("show");
    clearTimeout(tTimer); tTimer = setTimeout(function () { t.classList.remove("show"); }, 2800);
  }
  function el(tag, cls, html) { var e = document.createElement(tag); if (cls) e.className = cls; if (html != null) e.innerHTML = html; return e; }
  function userOf(c) { var u = c.querySelector(":scope > .c-head .user"); return u ? u.textContent.trim() : ""; }
  function bodyText(c) { var b = c.querySelector(":scope > .c-body"); return b ? b.textContent : ""; }
  function findComment(user, text) {
    var all = document.querySelectorAll(".comment");
    for (var i = 0; i < all.length; i++) if (userOf(all[i]) === user && bodyText(all[i]).indexOf(text) >= 0) return all[i];
    return null;
  }
  /* ---------- shared tooltip ---------- */
  var tip = el("div"); tip.id = "rx-tip"; document.body.appendChild(tip);
  function showTip(target, html, isCard) {
    tip.className = isCard ? "card" : ""; tip.innerHTML = html;
    var r = target.getBoundingClientRect();
    tip.style.left = "0px"; tip.style.top = "0px"; tip.classList.add("show");
    var w = tip.offsetWidth, h = tip.offsetHeight;
    var x = Math.min(Math.max(8, r.left + r.width / 2 - w / 2), document.documentElement.clientWidth - w - 8);
    var y = r.top - h - 8; if (y < 8) y = r.bottom + 8;
    tip.style.left = (x + window.scrollX) + "px"; tip.style.top = (y + window.scrollY) + "px";
  }
  function hideTip() { tip.classList.remove("show"); }
  function hover(target, htmlFn, isCard) {
    target.addEventListener("mouseenter", function () { showTip(target, htmlFn(), isCard); });
    target.addEventListener("mouseleave", hideTip);
    target.addEventListener("focus", function () { showTip(target, htmlFn(), isCard); });
    target.addEventListener("blur", hideTip);
  }
  /* ---------- 1. glossary ---------- */
  var GLOSS = [
    ["abnormal returns?", "<b>Abnormal return</b>: what a stock did minus what the market alone predicted for it that day."],
    ["CAAR", "<b>CAAR</b>: the CAR averaged over many firms and disasters. The typical reaction of a sector."],
    ["CAR", "<b>CAR</b>: abnormal returns added up over a window of days. Negative = the stock did worse than the market predicted."],
    ["placebo", "<b>Placebo</b>: run the same analysis on fake dates with no disaster. If fake dates look as bad, the method is fooling us."],
    ["Holm(?: correction)?", "<b>Holm correction</b>: we ran several tests, so each p-value is made stricter. Fewer chances to win by luck."],
    ["BMP", "<b>BMP test</b>: a test on individual firms that allows volatility to jump during the disaster."],
    ["Kolari–Pynnönen", "<b>Kolari–Pynnönen</b>: a fix for firms of the same disaster moving together, so they don't count as independent bets."],
    ["survivorship bias", "<b>Survivorship bias</b>: only firms still alive in 2020 are in the data. The ones a disaster killed are missing."],
    ["Fama-French", "<b>Fama-French</b>: a fancier model of normal returns, using the market plus company size and value factors."],
    ["P&C|P&amp;C", "<b>P&amp;C insurers</b>: property &amp; casualty, the ones paying for roofs, cars and businesses after a disaster."],
    ["market model", "<b>Market model</b>: each stock's habits, learned over the year before: how much it usually follows the market."],
    ["t-test", "<b>t-test</b>: is the average far enough from zero, given how much it varies? |t| above about 2 means probably not noise."],
    ["95 % interval|confidence interval", "<b>95 % interval</b>: the range of plausible values for the true effect. If it contains 0, no effect is possible too."]
  ];
  function pTip(v) {
    if (v < 0.05) return "<b>p = " + v + "</b>: below 0.05, unlikely to be pure chance. (Still check the placebo.)";
    if (v < 0.10) return "<b>p = " + v + "</b>: so close… but no. Could still be chance.";
    return "<b>p = " + v + "</b>: could easily be noise.";
  }
  function setupGlossary() {
    var re = new RegExp("\\b(" + GLOSS.map(function (g) { return g[0]; }).join("|") + ")\\b|p = (0\\.\\d+)", "g");
    var scopes = document.querySelectorAll(".c-body, .post-body > p, .rx-none");
    scopes.forEach(function (scope) {
      if (scope.closest(".math-content, .chart, .rx-poll")) return;
      var used = {};
      var walker = document.createTreeWalker(scope, NodeFilter.SHOW_TEXT, {
        acceptNode: function (n) {
          if (!n.nodeValue.trim() || /\\[\(\[]/.test(n.nodeValue)) return NodeFilter.FILTER_REJECT;
          if (n.parentNode.closest(".math-content, .chart, .katex, a, .gloss, summary, table")) return NodeFilter.FILTER_REJECT;
          return NodeFilter.FILTER_ACCEPT;
        }
      });
      var nodes = []; while (walker.nextNode()) nodes.push(walker.currentNode);
      nodes.forEach(function (n) {
        var s = n.nodeValue, last = 0, m, frag = document.createDocumentFragment(), changed = false;
        re.lastIndex = 0;
        while ((m = re.exec(s))) {
          var html = null, key;
          if (m[2]) { html = pTip(m[2]); key = "p" + m.index; }
          else {
            for (var g = 0; g < GLOSS.length; g++) if (new RegExp("^(" + GLOSS[g][0] + ")$").test(m[1])) { html = GLOSS[g][1]; key = g; break; }
            if (used[key]) html = null;
          }
          if (!html) continue;
          used[key] = true; changed = true;
          frag.appendChild(document.createTextNode(s.slice(last, m.index)));
          var sp = el("span", "gloss" + (m[2] ? " pv" : "")); sp.textContent = m[0]; sp.tabIndex = 0;
          (function (h) { hover(sp, function () { return h; }); })(html);
          frag.appendChild(sp); last = m.index + m[0].length;
        }
        if (changed) { frag.appendChild(document.createTextNode(s.slice(last))); n.parentNode.replaceChild(frag, n); }
      });
    });
  }
  /* ---------- 2. poll + reveal ---------- */
  var POLL = ["A crash (more than −5 %)", "A small dip (about −1 %)", "Nothing at all", "They go up"];
  var BASE = [412, 268, 191, 137];
  function renderPoll(box, pick) {
    var counts = BASE.slice(); if (pick != null) counts[pick] += 1;
    var total = counts.reduce(function (a, b) { return a + b; }, 0);
    // round down, then give the missing points to the largest remainders, so the shares add up to exactly 100 %
    var raw = counts.map(function (c) { return 100 * c / total; });
    var pcts = raw.map(Math.floor);
    var left = 100 - pcts.reduce(function (a, b) { return a + b; }, 0);
    raw.map(function (r, i) { return i; })
       .sort(function (a, b) { return (raw[b] - pcts[b]) - (raw[a] - pcts[a]); })
       .slice(0, left).forEach(function (i) { pcts[i] += 1; });
    box.querySelectorAll(".rx-opt").forEach(function (b, i) {
      var pct = pcts[i];
      b.querySelector(".pct").textContent = pick == null ? "" : pct + " %";
      b.classList.toggle("mine", pick === i);
      var bar = b.querySelector(".bar"); setTimeout(function () { bar.style.width = (pick == null ? 0 : pct) + "%"; }, 30);
    });
    box.classList.toggle("done", pick != null);
    box.querySelector(".rx-poll-sub").textContent = pick == null ? "Vote before reading the thread. The answer is at the very end."
      : (total.toLocaleString("en-US") + " votes · you picked “" + POLL[pick] + "”. Scroll to OP's verdict to see who was right.");
  }
  function setupPoll() {
    var post = document.querySelector(".post-body"); if (!post) return;
    var box = el("div", "rx-poll");
    box.appendChild(el("div", "rx-poll-q", "Poll: what happens to insurers in the 10 days after a hurricane?"));
    box.appendChild(el("div", "rx-poll-sub"));
    POLL.forEach(function (label, i) {
      var b = el("button", "rx-opt"); b.type = "button";
      b.innerHTML = '<div class="bar"></div><span>' + label + '</span><span class="pct"></span>';
      b.addEventListener("click", function () { if (box.classList.contains("done")) return; store("rx-poll", i); renderPoll(box, i); updateReveal(); });
      box.appendChild(b);
    });
    var edit = post.querySelector("details.edit");
    post.insertBefore(box, edit || null);
    try { localStorage.removeItem("rx-poll"); } catch (e) {} renderPoll(box, null);
  }
  var revealBox;
  function updateReveal() {
    if (!revealBox) return;
    var saved = load("rx-poll");
    var you = saved == null ? "You didn't vote in the poll at the top. Too scared?" :
      "You guessed: “" + POLL[parseInt(saved, 10)] + "”. " + (parseInt(saved, 10) === 1 ? "Correct, you could join the nerds." : "Not quite.");
    revealBox.innerHTML = "<b>Poll result.</b> " + you + " Reality: a small dip, −0.72 % against the market in 10 days, and even that could be chance (p = 0.09).";
  }
  function setupReveal() {
    var v = findComment("u/ShortTheStorm", "everything in one table"); if (!v) return;
    revealBox = el("div", "rx-reveal"); v.querySelector(":scope > .c-body").appendChild(revealBox); updateReveal();
    return v;
  }
  /* ---------- 5. talking avatars + 10. hover cards ---------- */
  var PEOPLE = {
    "a-short":  { name: "u/ShortTheStorm", real: "Antoine", did: "interactive figures of the disaster, stock-disaster filters, data story and Katrina prologue", karma: "4.4k", cake: "Aug 29, 2005", bio: "Thinks every disaster is a trade. Learning, slowly.",
                  lines: ["sir, this is a casino", "short everything ", "wait, what's a confidence interval?", "OK nerds, you got me."] },
    "a-grid":   { name: "u/GridBull", real: "Lola", did: "SEC matching (CIK, sectors, HQ states), website design, figures", karma: "12.9k", cake: "Jan 1, 2001", bio: "Long utilities since birth. Never wrong, sometimes early.",
                  lines: ["Long utilities. Thank me later.", "Wrong side, bro.", "Downvote me, the grid always wins."] },
    "a-pandas": { name: "u/pandas_and_chill", real: "Ines", did: "NOAA and FEMA events pipeline, website design, easter eggs", karma: "31.0k", cake: "Mar 14, 2015", bio: "Finds the data, cleans the data, plots the data. Mostly cleans.",
                  lines: ["brb, merging dataframes", "df.dropna() and chill", "I made a chart for that.", "KeyError: 'feelings'"] },
    "a-sigma":  { name: "u/sigma_hat", real: "Titouan", did: "event-study tests, robustness checks, regressions, notebook", karma: "27.3k", cake: "Jun 24, 1908", bio: "Asks for the p-value before saying hello.",
                  lines: ["p = 0.091. Not today.", "Correlation is not causation.", "Did you correct for multiple tests?", "Show me the interval."] },
    "a-old":    { name: "u/OldDeskTrader", real: "Vadim", did: "prices and market data, market and Fama-French models, placebo tests", karma: "88.8k", cake: "Oct 19, 1987", bio: "Traded through Andrew, Katrina and Lehman. Still unimpressed.",
                  lines: ["Been there in '92.", "Kids these days and their backtests.", "Premiums go up. Always.", "Still unimpressed."] },
    "a-nola":   { name: "u/NOLA_since_89", karma: "3.4k", cake: "Aug 29, 2005", bio: "Lived through Katrina. Reminds everyone these are homes, not data points.",
                  lines: ["Remember the people behind the numbers.", "Stay safe out there.", "New Orleans"] },
    "a-mod":    { name: "u/AutoModerator", karma: "∞", cake: "the beginning of time", bio: "I am a bot. Beep boop.",
                  lines: ["Beep boop. Please read the rules.", "This comment has been flagged for excessive optimism.", "I am a bot, and this action was performed automatically."] }
  };
  var roles = {};
  document.querySelectorAll(".cast").forEach(function (c) {
    var u = c.querySelector(".user"), r = c.querySelector(".cast-role"); if (u && r) roles[u.textContent.trim()] = r.textContent.trim();
  });
  function personOf(avatar) { for (var k in PEOPLE) if (avatar && avatar.classList.contains(k)) return k; return null; }
  function setupAvatars() {
    var count = {};
    document.querySelectorAll(".c-head .avatar, .cast .avatar").forEach(function (a) {
      var k = personOf(a); if (!k) return;
      a.setAttribute("role", "button"); a.tabIndex = 0;
      function say() { count[k] = (count[k] || 0) + 1; var L = PEOPLE[k].lines; toast(PEOPLE[k].name + ": " + L[(count[k] - 1) % L.length]); }
      a.addEventListener("click", say); a.addEventListener("keydown", function (e) { if (e.key === "Enter") say(); });
    });
  }
  function setupCards() {
    document.querySelectorAll(".c-head .user, .meta .user, .cast .user").forEach(function (u) {
      var name = u.textContent.trim(), key = null;
      for (var k in PEOPLE) if (PEOPLE[k].name === name) key = k;
      if (!key) return;
      var p = PEOPLE[key];
      u.tabIndex = 0;
      hover(u, function () {
        var av = document.querySelector(".avatar." + key); var letter = av ? av.textContent : "?";
        var photo = av && av.classList.contains("photo") ? " photo" : "";
        return '<div class="rx-card-top"><span class="avatar' + photo + ' ' + key + '">' + letter + '</span><div><div class="rx-card-name">' + p.name +
          '</div><div class="rx-card-role">' + (roles[p.name] || "Member of r/ClimateTrades") + '</div></div></div>' +
          '<div class="rx-card-stats"><div><b>' + p.karma + '</b>karma</div><div><b>' + p.cake + '</b>cake day</div></div>' +
          '<div class="rx-card-bio">' + p.bio + '</div>' +
          (p.real ? '<div class="rx-card-real">Played by <b>' + p.real + '</b> · ' + p.did + '</div>' : '');
      }, true);
    });
  }
  /* ---------- 12. dark mode ---------- */
  function setupDark() {
    var head = document.querySelector(".sub-head-inner"); if (!head) return;
    var b = el("button", "rx-dark-btn"); b.type = "button";
    b.setAttribute("role", "switch"); b.setAttribute("aria-label", "Dark mode");
    b.innerHTML = '<span class="l-light">Light</span><span class="l-dark">Dark</span>';
    function set(on) {
      document.documentElement.classList.toggle("rx-dark", on);
      b.setAttribute("aria-checked", on ? "true" : "false");
      store("rx-dark", on ? 1 : 0);
    }
    b.addEventListener("click", function () { set(!document.documentElement.classList.contains("rx-dark")); });
    head.appendChild(b); set(load("rx-dark") === "1");
  }
  /* ---------- ticker links ---------- */
  function setupTicker() {
    function go(sel) { var f = document.querySelector(sel); if (f) (f.closest(".chart") || f).scrollIntoView({ behavior: reduce ? "auto" : "smooth", block: "center" }); }
    var map = [[/KATRINA/, 'iframe[src*="katrina"]'], [/403|YEAR/, 'iframe[src*="disasters_over_time"]'],
               [/FLORIDA|TEXAS|LOUISIANA|MOST HIT/, 'iframe[src*="disasters_by_state"]']];
    document.querySelectorAll(".ticker b").forEach(function (b) {
      map.forEach(function (m) { if (m[0].test(b.textContent)) { b.classList.add("rx-link"); b.title = "Jump to the chart"; b.addEventListener("click", function () { go(m[1]); }); } });
    });
  }
  /* ---------- easter egg: type 'storm', downvote burst ---------- */
  function rain(n) {
    for (var k = 0; k < n; k++) {
      var s = el("span", "rct-storm"); s.textContent = "🌀";
      s.style.left = Math.random() * 100 + "vw"; s.style.animationDuration = (2.5 + Math.random() * 2.5) + "s";
      s.style.animationDelay = Math.random() * 1.2 + "s"; document.body.appendChild(s);
      setTimeout(function (x) { x.remove(); }, 7000, s);
    }
  }
  function setupTyping() {
    var buf = "";
    document.addEventListener("keydown", function (e) {
      if (e.target.closest && e.target.closest("input, textarea, select")) return;
      if (e.key.length !== 1) return;
      buf = (buf + e.key.toLowerCase()).slice(-10);
      if (/storm$/.test(buf)) { buf = ""; toast("🌀 Hurricane season unlocked. Insurers: −0.72 %. Stay safe."); if (!reduce) rain(24); }
    });
  }
  function setupBurst() {
    document.addEventListener("click", function (e) {
      var d = e.target.closest && e.target.closest(".vbtn.down"); if (!d || reduce) return;
      setTimeout(function () {
        if (!d.classList.contains("on")) return;
        var r = d.getBoundingClientRect();
        for (var k = 0; k < 7; k++) {
          var s = el("span", "rx-burst"); s.textContent = "▼"; s.style.color = "#6a5cff";
          s.style.left = (r.left + r.width / 2 - 9) + "px"; s.style.top = (r.top + r.height / 2 - 9) + "px";
          var a = Math.random() * 2 * Math.PI, dist = 40 + Math.random() * 40;
          s.style.setProperty("--dx", Math.cos(a) * dist + "px"); s.style.setProperty("--dy", Math.sin(a) * dist + "px");
          document.body.appendChild(s); setTimeout(function (x) { x.remove(); }, 1000, s);
        }
      }, 0);
    });
  }
  function setupHint() {
    var on = document.querySelector(".rct-online") || document.querySelector(".side-stats"); if (!on) return;
    on.parentNode.insertBefore(el("div", "rx-hint", "psst… try typing <i>storm</i> anywhere"), on.nextSibling);
  }
  function init() {
    setupGlossary(); setupPoll(); setupReveal();
    setupAvatars(); setupCards(); setupDark(); setupTicker(); setupTyping(); setupBurst(); setupHint();
  }
  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", init); else setTimeout(init, 0);
})();
</script>

<!-- ===================== JOIN BUTTON ===================== -->
<style>
  .sub-join { cursor: pointer; user-select: none; border: 1.5px solid #0079d3; min-width: 64px; text-align: center;
              transition: background .15s, color .15s, border-color .15s, transform .1s; }
  .sub-join:active { transform: scale(.96); }
  .sub-join.joined { background: transparent; color: #0079d3 !important; }
  .sub-join.joined:hover { border-color: #d93a00; color: #d93a00 !important; }
  .sub-join:focus-visible { outline: 2px solid #0079d3; outline-offset: 2px; }
</style>
<script>
(function () {
  function store(k, v) { try { localStorage.setItem(k, v); } catch (e) {} }
  function load(k) { try { return localStorage.getItem(k); } catch (e) { return null; } }
  var timer;
  function toast(msg) {
    var t = document.getElementById("rct-toast");
    if (!t) { t = document.createElement("div"); t.id = "rct-toast"; document.body.appendChild(t); }
    t.textContent = msg; t.classList.add("show");
    clearTimeout(timer); timer = setTimeout(function () { t.classList.remove("show"); }, 2600);
  }
  var WELCOME = [
    "Welcome aboard, storm chaser",
    "You're in. Batten down the hatches",
    "Joined. May your shorts survive landfall"
  ];
  var BYE = "Leaving already? The next hurricane won't wait";
  function init() {
    var btn = document.querySelector(".sub-join"); if (!btn) return;
    var joined = load("rx-joined") !== "0";
    btn.setAttribute("role", "button"); btn.tabIndex = 0;
    function render() {
      btn.classList.toggle("joined", joined);
      btn.textContent = joined ? "Joined" : "Join";
      btn.setAttribute("aria-pressed", joined);
    }
    function toggle() {
      joined = !joined; store("rx-joined", joined ? 1 : 0); render();
      toast(joined ? WELCOME[Math.floor(Math.random() * WELCOME.length)] : BYE);
    }
    btn.addEventListener("click", toggle);
    btn.addEventListener("keydown", function (e) { if (e.key === "Enter" || e.key === " ") { e.preventDefault(); toggle(); } });
    btn.addEventListener("mouseenter", function () { if (joined) btn.textContent = "Leave"; });
    btn.addEventListener("mouseleave", render);
    render();
  }
  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", init); else init();
})();
</script>
<div id="avatar-zoom"><img alt=""></div>
<script>
{
  const box = document.getElementById('avatar-zoom');
  const img = box.querySelector('img');
  document.querySelectorAll('.sidebar .avatar.photo').forEach(a => {
    a.addEventListener('click', () => {
      const m = getComputedStyle(a).backgroundImage.match(/url\(["']?(.*?)["']?\)/);
      if (!m) return;
      img.src = m[1];
      box.classList.add('open');
    });
  });
  box.addEventListener('click', () => box.classList.remove('open'));
  document.addEventListener('keydown', e => { if (e.key === 'Escape') box.classList.remove('open'); });
}
</script>