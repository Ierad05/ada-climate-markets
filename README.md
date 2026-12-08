<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@500&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">

<style>
  /* ---------- Page : on remplace le thème par un fond de forum ---------- */
  html, body { background: #dae0e6 !important; }
  body { margin: 0 !important; padding: 0 !important; overflow-x: hidden; }
  header, footer { display: none !important; }
  .wrapper { width: auto !important; max-width: 1100px; margin: 0 auto !important; padding: 0 16px 80px; box-sizing: border-box; }
  section { width: 100% !important; float: none !important; padding: 0 !important; max-width: none !important; }
  .forum, .forum p, .forum li, .forum div { font-family: 'IBM Plex Sans', -apple-system, BlinkMacSystemFont, sans-serif; font-size: 15px; line-height: 1.55; color: #1c1c1c; }
  .forum p { margin: 0 0 0.7em; }
  .forum a { color: #0079d3; text-decoration: none; }
  .forum a:hover { text-decoration: underline; }
  /* ---------- Bandeau du subreddit ---------- */
  .sub-banner { width: 100vw; margin-left: calc(50% - 50vw); height: 110px; background: linear-gradient(115deg, #13263f 0%, #1f4f8a 45%, #2a78d6 75%, #f2a900 130%); }
  .sub-head { width: 100vw; margin-left: calc(50% - 50vw); background: #fff; border-bottom: 1px solid #ccc; margin-bottom: 20px; }
  .sub-head-inner { max-width: 1100px; margin: 0 auto; padding: 0 16px 12px; display: flex; align-items: flex-end; gap: 14px; box-sizing: border-box; }
  .sub-icon { width: 76px; height: 76px; border-radius: 50%; border: 4px solid #fff; margin-top: -28px; background: radial-gradient(circle at 35% 35%, #ffd35c, #f2a900 55%, #c47d00); display: flex; align-items: center; justify-content: center; font-size: 34px; flex-shrink: 0; }
  .sub-title { font-size: 26px !important; font-weight: 700; line-height: 1.1 !important; color: #1c1c1c; }
  .sub-name { font-size: 14px !important; color: #7c7c7c !important; }
  .sub-join { margin-left: auto; background: #0079d3; color: #fff !important; font-weight: 700; font-size: 14px !important; border-radius: 999px; padding: 6px 22px; }
  /* ---------- Mise en page : fil + barre latérale ---------- */
  .forum-layout { display: grid; grid-template-columns: minmax(0, 1fr) 300px; gap: 24px; align-items: start; }
  @media (max-width: 900px) { .forum-layout { grid-template-columns: 1fr; } .sidebar { order: -1; } }
  /* ---------- Post principal ---------- */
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
  /* ---------- Flairs et utilisateurs ---------- */
  .flair { display: inline-block; font-size: 11px !important; font-weight: 600; padding: 1px 8px; border-radius: 999px; background: #edeff1; color: #1c1c1c; margin-left: 6px; vertical-align: 1px; }
  .flair-q { background: #ff4500; color: #fff !important; }
  .flair-dd { background: #0079d3; color: #fff !important; }
  .user { font-weight: 700; }
  .op { font-size: 11px !important; font-weight: 700; color: #0079d3 !important; margin-left: 4px; }
  .avatar { width: 26px; height: 26px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; color: #fff !important; font-size: 12px !important; font-weight: 700; flex-shrink: 0; }
  .a-short { background: #ff4500; } .a-grid { background: #e0a800; } .a-pandas { background: #2e9e5b; }
  .a-sigma { background: #6a4bc4; } .a-old { background: #7a6250; } .a-nola { background: #2a78d6; }
  /* ---------- Graphiques et blocs à produire ---------- */
  .chart { border: 1px solid #edeff1; border-radius: 6px; padding: 6px; margin: 10px 0; background: #fff; }
  .chart iframe { display: block; width: 100%; border: none; }
  .chart-caption { font-size: 12px !important; color: #7c7c7c !important; padding: 4px 6px 2px; }
  .todo { border: 2px dashed #f2a900; background: #fffbea; border-radius: 6px; padding: 10px 12px; margin: 10px 0; font-size: 13px !important; color: #7a5b00 !important; }
  .fill { background: #fff3a8; padding: 0 4px; border-radius: 3px; font-family: 'IBM Plex Mono', monospace; font-size: 0.92em !important; }
  /* ---------- EDIT du post (verdict) ---------- */
  .edit { border-left: 4px solid #ff4500; background: #fff6f2; border-radius: 0 6px 6px 0; margin: 12px 0; }
  .edit > summary { list-style: none; cursor: pointer; padding: 10px 14px; font-weight: 700; color: #ff4500; }
  .edit > summary::-webkit-details-marker { display: none; }
  .edit > summary::before { content: "▸ "; } .edit[open] > summary::before { content: "▾ "; }
  .edit-content { padding: 0 14px 10px; }
  .edit-content ul { margin: 0 0 0.8em; padding-left: 1.3em; }
  /* ---------- Commentaires ---------- */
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
  /* ---------- Blocs "show the math" ---------- */
  .math { background: #f6f7f8; border: 1px solid #edeff1; border-radius: 6px; margin: 8px 0; }
  .math > summary { list-style: none; cursor: pointer; padding: 6px 12px; font-size: 13px !important; font-weight: 700; color: #0079d3; }
  .math > summary::-webkit-details-marker { display: none; }
  .math > summary::before { content: "＋ "; } .math[open] > summary::before { content: "－ "; }
  .math-content { padding: 0 12px 8px; overflow-x: auto; }
  /* ---------- Barre latérale ---------- */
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
</style>

<div class="forum">
<div class="sub-banner"></div>
<div class="sub-head"><div class="sub-head-inner">
<div class="sub-icon">⛈️</div>
<div><div class="sub-title">Climate Trades</div><div class="sub-name">r/ClimateTrades · where storms meet stock prices</div></div>
<span class="sub-join">Joined</span>
</div></div>
<div class="forum-layout">
<!-- ===================== COLONNE PRINCIPALE ===================== -->
<div class="main">
<!-- ===================== POST ORIGINAL ===================== -->
<div class="post">
<div class="vote"><span class="up on">▲</span><span class="score">4.2k</span><span class="down">▼</span></div>
<div class="post-body">
<div class="meta"><span class="sub">r/ClimateTrades</span> · Posted by <span class="user">u/ShortTheStorm</span> · 6 hr. ago <span class="flair flair-q">Question</span></div>
Just found out Katrina did $200B of damage. Biggest disaster in US history. Insurers have to pay for ALL of that, right? So I pulled up the chart expecting a bloodbath... They dropped about 2% over two weeks, then bounced right back. That's it?? Still, a 2% drop is a 2% drop. Next hurricane season I'm shorting the whole sector unless someone talks me out of it.
<div class="chart">
<iframe src="assets/charts/katrina_prologue.html" height="520"></iframe>
<div class="chart-caption">We observe an increase for both sectors before the disaster. The market see the disaster before it is striking.</div>
</div>
<details class="edit">
<summary>EDIT: read the whole thread. Verdict here (spoiler)</summary>
<div class="edit-content">
<p><b>EDIT 1 — TL;DR</b></p>
<ul>
<li>Insurers fall by <span class="fill">[x%]</span> on average after a disaster, then <span class="fill">[recover / don't]</span>.</li>
<li>Utilities <span class="fill">[…]</span>.</li>
<li>Shorting insurers from day 0 to day +20 would have made <span class="fill">[r%]</span> on average, CI <span class="fill">[a; b]</span>, before costs.</li>
<li><span class="fill">[Verdict en une ligne]</span></li>
</ul>
<p><b>EDIT 2 — Things the nerds told me to mention</b></p>
<ul>
<li>[Limite 1]</li>
<li>[Limite 2]</li>
<li>[Limite 3]</li>
</ul>
<p><b>EDIT 3</b> — Full DD here: <a href="https://github.com/epfl-ada/ada2026-ada-2026-project-group-19">GitHub repo &amp; notebook</a>. [Contributions de chaque membre]</p>
</div>
</details>
<div class="actions"><span>💬 [N] Comments</span><span>↗ Share</span><span>☆ Save</span></div>
</div>
</div>
<!-- ===================== COMMENTAIRES ===================== -->
<div class="comments">
<div class="sort">Sort by: <b>Best</b> ▾</div>
<!-- Commentaire humain en haut du fil -->
<div class="comment">
<div class="c-head"><span class="avatar a-nola">N</span><span class="user">u/NOLA_since_89</span><span class="flair">New Orleans</span><span class="time">· 5 hr. ago</span></div>
<div class="c-body"><p>I lived through it. My street was under eight feet of water for weeks. More than a thousand people died, and half my neighbors never came back. You guys are talking about "$200B of damage". For us, that was our homes. Just... remember that while you do your math.</p></div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
<!-- ===================== BRANCHE A ===================== -->
<div class="comment branch">
<div class="c-head"><span class="avatar a-grid">G</span><span class="user">u/GridBull</span><span class="flair">Long utilities</span><span class="time">· 5 hr. ago</span></div>
<div class="c-body"><p> Wrong side, bro. Look at your own chart: utilities were already up 2% BEFORE the storm even hit, and almost +4% three weeks later. Your insurers? A little dip and they bounce back. They just raise premiums next year anyway. Long utilities. Thank me later. </p></div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-old">O</span><span class="user">u/OldDeskTrader</span><span class="flair"> Ex-trader</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body"><p>I was on a trading desk in '05. Let me save you some money. Insurers pay the claims, sure, but they're reinsured, and the year after a big storm they hike premiums. Utilities? Regulated rates. They get to pass rebuilding costs on to their customers. That's why your chart looks the way it does. But here's the real problem: you're both arguing about ONE storm. That's an anecdote, not a trade.</p></div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
<!-- ===================== BRANCHE B ===================== -->
<div class="comment branch">
<div class="c-head"><span class="avatar a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="flair"> Data</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body">
<p>Fair point. So how many storms are we actually talking about? Ok, I checked. NOAA tracks every billion-dollar disaster in the US since 1980, and MAGIC: 403 of them, with their cost. Look at the trend: about 3 a year in the '80s, more than 20 a year in the 2020s. In colour: the three types we can actually test (hurricanes, floods, severe storms), because they have a clear "day 0". Grey: droughts, wildfires and freezes. They creep up over months, so no clean start date. You both are right, there is more damages, so more money to make !</p>
<div class="chart">
<iframe src="assets/charts/disasters_over_time.html" height="660"></iframe>
<div class="chart-caption">Hover over a bar to see the costliest disasters of that year, or switch to "By decade". The two cost peaks: 2005 (Katrina, Rita, Wilma) and 2017 (Harvey, Irma, Maria). Source: NOAA NCEI.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="flair">Stats</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body">
<div class="quote">about 3 a year in the '80s, more than 20 a year in the 2020s</div>
<p>Careful with that trend. Part of it is climate, but part of it is simply that there's more stuff to destroy: more people and more buildings in exposed areas. The $1B threshold is fixed in constant dollars, so the same storm crosses it more easily today than in 1985.</p>
</div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="flair">📊 Data</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body">
<p>[Réponse niveau 2]</p>
<div class="chart">
<iframe src="assets/charts/disasters_by_state.html" height="560"></iframe>
<div class="chart-caption">[Ce qu'il faut voir.] Sources: NOAA NCEI, FEMA.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-grid">G</span><span class="user">u/GridBull</span><span class="flair">⚡ Long utilities</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body"><p>[Réponse niveau 3]</p></div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== BRANCHE C ===================== -->
<div class="comment branch">
<div class="c-head"><span class="avatar a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 4 hr. ago</span></div>
<div class="c-body"><p>OK nerds, you got me. Katrina is one storm. But how do you even test this properly? Which storms do you take, which stocks, and how do you know a drop is because of the storm and not just a bad day on Wall Street?</p></div>
<div class="c-actions"><span>▲ <span class="score">876</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="flair">📊 Data</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body">
<p>Storms first. I started from NOAA's 403 billion-dollar disasters and cut in three steps. <b>1.</b> I stopped at the end of 2019, so COVID doesn't mess everything up: 288 left. <b>2.</b> I kept only disasters that hit on a clear day (hurricanes, floods, severe storms). Droughts and wildfires creep up for months, so there's no "day 0" to test: 215 left. <b>3.</b> When two storms hit less than a month apart, you can't tell which one moved the stocks, so I kept only the costliest: <b>116 disasters</b>.</p>
<p>That last step hurts (almost half the storms go), mostly spring severe storms that come in waves. But mixing two shocks in one window would be worse.</p>
<div class="chart">
<iframe src="assets/charts/events_funnel.html" height="380"></iframe>
<div class="chart-caption">From all US billion-dollar disasters (1980–2024) to the 116 events of the study. Source: NOAA NCEI.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">534</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="flair">📊 Data</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body">
<p>Then the stocks. I had daily prices for about 5,900 US stocks. I matched each one to its industry and headquarters with SEC filings, which worked for 4,850 of them. Then, for every (stock, storm) pair, I threw out the ones I couldn't trust: too little history to learn how the stock normally behaves, missing days around the storm, freshly listed companies, penny stocks under $5, and stocks that barely trade.</p>
<p>For insurers and utilities, that leaves <b>11,722</b> (stock, storm) pairs out of 17,700, from 222 different companies. The $5 rule cuts the most, and it hits the '80s hardest, so the early years have only a handful of firms per storm. Keep that in mind when we look at trends.</p>
<div class="chart">
<iframe src="assets/charts/pairs_funnel.html" height="420"></iframe>
<div class="chart-caption">(Firm, disaster) pairs of insurers and utilities kept after each filter. Hover over a step to see the number of firms. Sources: Kaggle stock prices, SEC EDGAR.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">301</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="flair">∑ Stats</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body">
<p>And for the "bad day on Wall Street" part: think of the market as a class taking an exam every day. If the exam was hard and the whole class fell 2 %, an insurer that fell 2 % did nothing special. So for each stock, I first learn its habits over about a year before the storm: some stocks are nervous and overreact to the class, others barely move. That tells me what it <i>should</i> have done on any given day.</p>
<p>The gap between what it did and what it should have done is the <b>abnormal return</b>. Add those gaps up from 5 days before the storm (forecasts!) to 20 days after: that's the <b>CAR</b>. Average it over all the insurers of a storm, then over all the storms: that's the <b>CAAR</b>, the curve you'll see everywhere below. I leave a month gap before the storm, so the "normal" behaviour can't already contain the storm.</p>
<div class="chart">
<iframe src="assets/charts/windows_diagram.html" height="360"></iframe>
<div class="chart-caption">Timeline for each disaster: the estimation window (about one year, 221 clean trading days that exclude other disasters) ends 30 days before day 0; the reaction is measured from 5 days before to 20 days after.</div>
</div>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ R_{i,t} = \alpha_i + \beta_i R_{m,t} + \varepsilon_{i,t} \]
\[ AR_{i,t} = R_{i,t} - (\hat\alpha_i + \hat\beta_i R_{m,t}) \qquad CAR_i(\tau_1,\tau_2) = \sum_{t=\tau_1}^{\tau_2} AR_{i,t} \]
\[ CAAR_{s,e}(\tau) = \frac{1}{N_{s,e}} \sum_{i \in s} CAR_{i,e}(-5,\tau) \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">967</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-old">O</span><span class="user">u/OldDeskTrader</span><span class="flair">🏛 Ex-trader</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>Stocks move 1 or 2 % on a random Tuesday for no reason. How do you know your average isn't just that noise? And forty insurers reacting to the same storm on the same day aren't forty independent bets.</p></div>
<div class="c-actions"><span>▲ <span class="score">248</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="flair">∑ Stats</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>Exactly, and that's the trap most backtests fall into. A typical stock does move about ±1.3 % a day against the market, so one storm proves nothing. And the insurers of the same storm move together, so I don't count them separately: I average them into <b>one number per storm</b>, and test across storms. That leaves 29 hurricanes, not 1,285 "observations". Fewer, but honest.</p>
<p>Then I ask: is the average across storms far enough from zero, given how much it varies from storm to storm? That's the t-test and the 95 % interval below. If the interval contains zero, I can't rule out that nothing happened.</p>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ t = \frac{\overline{CAAR}(\tau)}{s_{CAAR}/\sqrt{E}} \qquad \text{CI}_{95\%} = \overline{CAAR}(\tau) \pm t_{0.975,\,E-1}\,\frac{s_{CAAR}}{\sqrt{E}} \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">412</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar a-old">O</span><span class="user">u/OldDeskTrader</span><span class="flair">🏛 Ex-trader</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>Starting 5 days before is smart. Hurricanes are on the news a week before they land, and the desks don't wait for landfall to start positioning. If you only looked from day 0, you'd miss part of the move.</p></div>
<div class="c-actions"><span>▲ <span class="score">163</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== BRANCHE D (le cœur) ===================== -->
<div class="comment branch">
<div class="c-head"><span class="avatar a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="flair">∑ Stats</span><span class="time">· 3 hr. ago</span></div>
<div class="c-body">
<p>OK, enough anecdotes. I ran the whole thing: 116 disasters since 1980, about a hundred insurers and a hundred utilities. For every storm and every stock, I measured how much it beat or missed what the market predicted, then averaged everything by sector and disaster type.</p>
<p>Three things jump out. <b>One:</b> nothing happens on landfall day. No crash, no panic. <b>Two:</b> after hurricanes, insurers slowly slide: about <b>−0.7 %</b> against the market over the next 10 trading days, and −1.1 % after 20. <b>Three:</b> after floods and severe storms, basically nothing, for both sectors.</p>
<p>But before you get excited: with only 29 hurricanes, a statistician would say p = 0.09. Not enough to be sure. And once you account for the fact that I tested three disaster types, it's even weaker.</p>
<div class="chart">
<iframe src="assets/charts/sector_caar_by_type.html" height="520"></iframe>
<div class="chart-caption">CAAR at day +20 (from day 0): −1.14 % for insurers and −0.63 % for utilities after hurricanes; main test (insurers, 10 days after hurricanes): −0.72 %, p = 0.09. Floods and severe storms: no clear reaction. Shaded areas: 95 % confidence intervals.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">1.8k</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-short">S</span><span class="user">u/ShortTheStorm</span><span class="op">OP</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>−1.1 % every hurricane, that's a free lunch. Short insurers on landfall, cover a month later, repeat every season. Or go long utilities and short insurers at the same time. How much would I have made?</p></div>
<div class="c-actions"><span>▲ <span class="score">412</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="flair">∑ Stats</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>I backtested all three trades, from landfall to 20 trading days later. Shorting insurers after hurricanes would have beaten the market by <b>+1.1 %</b> per storm on average, but the 95 % range goes from −0.04 % to +2.3 %. Going long utilities after hurricanes actually <i>lost</i> 0.6 %. And the combo (long utilities, short insurers) made only +0.5 % after hurricanes, range −1.0 % to +2.1 %: worse than shorting insurers alone, because utilities dropped too.</p>
<p>Funny thing: over all 116 disasters, the combo is the best of the three (+0.7 %, range −0.1 % to +1.5 %). But it leans on the utility numbers, and I don't trust those (see my placebo below).</p>
<p>And all of that is before trading costs and borrowing fees, these are returns <i>relative</i> to the market (so you'd have to hedge it), and you'd get only 29 hurricane trades in 40 years. Not a free lunch. A free snack, maybe.</p>
<div class="chart">
<iframe src="assets/charts/strategy_returns.html" height="400"></iframe>
<div class="chart-caption">Average return relative to the market of each trade, opened on day 0 and closed on day +20, before costs. Dot: average per disaster; bar: 95 % interval across disasters. Every bar crosses 0: none of these trades is reliably profitable.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">655</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="flair">∑ Stats</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>Before anyone opens a position: is −0.7 % even real, or just noise? Stocks move every day for a hundred reasons. So I ran a placebo. I took every disaster, moved it to a random date of the same year with no disaster nearby, and re-ran the <i>exact</i> same analysis. 200 times.</p>
<p>If our method invents effects, the fake dates should look just as bad as the real ones. They don't: the red line is the real hurricanes, and only about 1 fake date in 20 gives a drop that extreme. So the dip after hurricanes is probably not pure luck. But "1 in 20" is right at the edge, and the effect gets smaller if you drop the storms that hit during a market crash (Ike + Lehman, 2008). Suggestive, not proof.</p>
<div class="chart">
<iframe src="assets/charts/placebo_insurers_cyclones.html" height="440"></iframe>
<div class="chart-caption">Test statistic of insurers after hurricanes (CAR over the 10 days after day 0): real disasters (red line) vs 200 random dates without any disaster. Bars in orange are fake dates at least as extreme as the real ones.</div>
</div>
<p>Same test for utilities: the method finds "losses" even on random dates, so their numbers are biased. I wouldn't trade anything on utilities from this data.</p>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ p_{emp} = \frac{1 + \#\{b : |t_b| \ge |t_{obs}|\}}{B + 1} \approx 0.05, \qquad B = 200 \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">1.1k</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar a-old">O</span><span class="user">u/OldDeskTrader</span><span class="flair">🏛 Ex-trader</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>−1 % is tiny because you're averaging the wrong crowd. "Insurers" in your data is a mix: property insurers, life insurers, brokers… A hurricane doesn't kill anyone's life policy. The guys who pay for roofs and flooded cars are the property &amp; casualty insurers. Split them out and I bet the drop is much bigger.</p></div>
<div class="c-actions"><span>▲ <span class="score">389</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="flair">📊 Data</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body">
<p>Good call, so I split them by industry code: property &amp; casualty insurers (SIC 6331, 55 firms) vs everyone else in the sector (51 firms). Plot twist: it's the <i>other way around</i>. After hurricanes, the P&amp;C insurers barely move, −0.5 % after 20 days, while the rest of the sector drops to −1.7 %.</p>
<p>My guess: P&amp;C insurers are reinsured, and everyone knows they'll hike premiums after a big storm, like you said earlier. But don't build a trade on it: both ranges include zero (−1.5 % to +0.5 % for P&amp;C, −3.5 % to 0 % for the rest) and they overlap almost everywhere, so with 29 hurricanes we can't really tell the groups apart.</p>
<div class="chart">
<iframe src="assets/charts/pc_vs_other_insurers.html" height="440"></iframe>
<div class="chart-caption">Average cumulative abnormal return since day 0 after hurricanes, for property &amp; casualty insurers (SIC 6331, 55 firms) and for the other firms of the sector (51 firms). Shaded: 95 % interval across hurricanes. The bands overlap: the difference is not significant.</div>
</div>
</div>
<div class="c-actions"><span>▲ <span class="score">210</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
<div class="comment">
<div class="c-head"><span class="avatar a-grid">G</span><span class="user">u/GridBull</span><span class="flair">⚡ Long utilities</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>So my utilities did... nothing? After hurricanes they're even slightly down. Fine. But averages hide stuff. I bet the ones actually sitting in the storm's path tell a different story.</p></div>
<div class="c-actions"><span>▲ <span class="score">57</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
<!-- ===================== BRANCHE E ===================== -->
<div class="comment branch">
<div class="c-head"><span class="avatar a-grid">G</span><span class="user">u/GridBull</span><span class="flair">⚡ Long utilities</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body">
<p>[Commentaire niveau 1]</p>
<div class="todo">📊 sector_caar_explorer.html (pas encore dans assets/charts). Quand le fichier existe, remplace ce bloc par :<br>&lt;div class="chart"&gt;&lt;iframe src="assets/charts/sector_caar_explorer.html" height="550"&gt;&lt;/iframe&gt;&lt;/div&gt;</div>
</div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-old">O</span><span class="user">u/OldDeskTrader</span><span class="flair">🏛 Ex-trader</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body"><p>[Réponse niveau 2]</p></div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
<!-- ===================== BRANCHE F ===================== -->
<div class="comment branch">
<div class="c-head"><span class="avatar a-grid">G</span><span class="user">u/GridBull</span><span class="flair">⚡ Long utilities</span><span class="time">· 2 hr. ago</span></div>
<div class="c-body"><p>[Commentaire niveau 1]</p></div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-pandas">P</span><span class="user">u/pandas_and_chill</span><span class="flair">📊 Data</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body">
<p>[Réponse]</p>
<div class="todo">📊 state_exposure_chart.html (pas encore dans assets/charts). Remplace ce bloc par un &lt;div class="chart"&gt; avec l'iframe quand le fichier existe.</div>
</div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="flair">∑ Stats</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body"><p>[Réponse niveau 3]</p></div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
</div>
</div>
<!-- ===================== BRANCHE G ===================== -->
<div class="comment branch">
<div class="c-head"><span class="avatar a-old">O</span><span class="user">u/OldDeskTrader</span><span class="flair">🏛 Ex-trader</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body">
<p>[Commentaire niveau 1]</p>
<div class="todo">📊 time_trend_chart.html (pas encore dans assets/charts). Remplace ce bloc par un &lt;div class="chart"&gt; avec l'iframe quand le fichier existe.</div>
<details class="math">
<summary>show the math</summary>
<div class="math-content">
\[ CAAR_e = \gamma_0 + \gamma_1\,\text{year}_e + \gamma_2 \log(\text{cost}_e) + u_e \]
</div>
</details>
</div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
<div class="replies">
<div class="comment">
<div class="c-head"><span class="avatar a-sigma">Σ</span><span class="user">u/sigma_hat</span><span class="flair">∑ Stats</span><span class="time">· 45 min. ago</span></div>
<div class="c-body"><p>[Réponse niveau 2]</p></div>
<div class="c-actions"><span>▲ <span class="score">[votes]</span> ▼</span><span>💬 Reply</span><span>Share</span></div>
</div>
</div>
</div>
<!-- Exemple de commentaire contredit par les données : ajoute la classe "downvoted"
<div class="comment downvoted">
<div class="c-head"><span class="avatar a-grid">G</span><span class="user">u/GridBull</span><span class="time">· 1 hr. ago</span></div>
<div class="c-body"><p>[Texte]</p></div>
<div class="c-actions"><span>▲ <span class="score">-42</span> ▼</span><span>💬 Reply</span></div>
</div>
-->
</div>
</div>
<!-- ===================== BARRE LATÉRALE ===================== -->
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
<div class="cast"><span class="avatar a-short">S</span><div><div class="user">u/ShortTheStorm</div><div class="cast-role">Wants to short insurers. Asks the naive questions.</div></div></div>
<div class="cast"><span class="avatar a-grid">G</span><div><div class="user">u/GridBull</div><div class="cast-role">Bets on utilities going up. Loves to disagree.</div></div></div>
<div class="cast"><span class="avatar a-pandas">P</span><div><div class="user">u/pandas_and_chill</div><div class="cast-role">Data scientist. Finds, cleans, plots.</div></div></div>
<div class="cast"><span class="avatar a-sigma">Σ</span><div><div class="user">u/sigma_hat</div><div class="cast-role">Stats person. Keeps everyone honest.</div></div></div>
<div class="cast"><span class="avatar a-old">O</span><div><div class="user">u/OldDeskTrader</div><div class="cast-role">Former trader. Been there in '05.</div></div></div>
</div>
</div>
<div class="side-box">
<div class="side-title">Sources</div>
<div class="side-content">
<p>NOAA Billion-Dollar Disasters · Nasdaq daily prices (Kaggle) · SEC EDGAR · Fama-French · FEMA</p>
<p style="font-size:12px; color:#7c7c7c;">EPFL CS-401 Applied Data Analysis · Group 19</p>
</div>
</div>
</div>
</div>
</div>

<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js" onload="renderMathInElement(document.body, {delimiters: [{left: '\\[', right: '\\]', display: true}, {left: '\\(', right: '\\)', display: false}]});"></script>
