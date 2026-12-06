<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Anton&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400..700&display=swap" rel="stylesheet">

<div id="hero">
  <div class="hero-content">
    <p class="hero-kicker">EPFL CS-401 Applied Data Analysis · Group 19</p>
    <h1 class="hero-title">Wall Street vs. Extreme Weather</h1>
    <p class="hero-question">Do US stock markets price in billion-dollar climate disasters?</p>
    <button class="hero-button" onclick="enterSite()">Get started</button>
  </div>
  <div class="hero-arrow" onclick="enterSite()">⌄</div>
</div>
<button id="back-to-top" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">↑</button>

<style>
  html { scroll-behavior: smooth; }
  body { overflow-x: hidden; }
  body, p, li { font-family: 'Source Sans 3', sans-serif; font-size: 18px; line-height: 1.7; color: #333; }
  h1, h2, h3, h4 { font-family: 'Anton', serif; color: #111; }
  strong, b { font-weight: 700; }
  #hero {
    position: relative;
    width: 100vw; height: 100vh;
    margin-left: calc(50% - 50vw);
    background: linear-gradient(to right, rgba(0,0,0,0.85) 0%, rgba(0,0,0,0.4) 60%, rgba(0,0,0,0.2) 100%),
                url("assets/img/hero.jpg") center / cover no-repeat;
    display: flex; align-items: center;
    padding: 0 8vw; box-sizing: border-box;
    margin-bottom: 3em;
  }
  .hero-content { max-width: 650px; color: #fff; }
  .hero-kicker { font-size: 0.95em; letter-spacing: 0.15em; text-transform: uppercase; color: #ccc; margin: 0 0 1em; }
  #hero .hero-title { font-size: clamp(2.5em, 6vw, 4.5em); line-height: 1.05; color: #fff; margin: 0 0 0.4em; border: none; }
  .hero-question { font-size: clamp(1.2em, 2.2vw, 1.8em); font-weight: 300; color: #eee; margin: 0 0 2.5em; }
  .hero-button {
    background: transparent; color: #fff;
    border: 1.5px solid #fff; border-radius: 40px;
    padding: 1em 3em; font-size: 0.9em; letter-spacing: 0.2em; text-transform: uppercase;
    cursor: pointer; transition: background 0.3s, color 0.3s;
  }
  .hero-button:hover { background: #fff; color: #000; }
  .hero-arrow {
    position: absolute; bottom: 30px; left: 50%; transform: translateX(-50%);
    color: #fff; font-size: 2.5em; cursor: pointer; opacity: 0.7;
    animation: bounce 2s infinite;
  }
  @keyframes bounce { 0%,100% { transform: translate(-50%, 0); } 50% { transform: translate(-50%, 10px); } }
  #back-to-top {
    position: fixed; bottom: 25px; right: 25px; z-index: 1000;
    width: 45px; height: 45px; border-radius: 50%;
    border: none; background: rgba(0,0,0,0.6); color: #fff; font-size: 1.3em;
    cursor: pointer; opacity: 0; visibility: hidden; transition: opacity 0.4s, visibility 0.4s;
  }
  #back-to-top.visible { opacity: 1; visibility: visible; }
  @media (min-width: 961px) {
    header { display: none; }
    .wrapper { width: 90%; max-width: 1100px; margin: 0 auto; }
    section { width: 100%; float: none; }
    footer { width: 100%; float: none; position: static; }
  }
  .reveal { opacity: 0; transform: translateY(30px); transition: opacity 0.4s ease, transform 0.4s ease; }
  .reveal.visible { opacity: 1; transform: none; }
  section h2 { text-align: center; font-size: 2.6em; margin: 2.5em 0 1em; border-bottom: none; }
  section h2::after { content: ""; display: block; width: 60px; height: 3px; background: #d64545; margin: 0.4em auto 0; }
  .chart-toggle { margin: 2.5em 0; filter: drop-shadow(0 4px 6px rgba(0,0,0,0.15)); }
  .chart-toggle summary { list-style: none; cursor: pointer; position: relative; display: block; max-width: 420px; margin: 0 auto; padding: 0.7em 2.5em 1.4em; text-align: center; font-family: 'Caveat', cursive; font-size: 1.7em; font-weight: 700; color: #1f2a44; background: #fdf8ec; transform: rotate(-1.5deg); transition: transform 0.3s; clip-path: polygon(0 0, calc(100% - 28px) 0, 100% 28px, 100% 90%, 96% 100%, 92% 91%, 88% 99%, 84% 90%, 80% 100%, 76% 92%, 72% 99%, 68% 90%, 64% 100%, 60% 91%, 56% 99%, 52% 90%, 48% 100%, 44% 92%, 40% 99%, 36% 90%, 32% 100%, 28% 91%, 24% 99%, 20% 90%, 16% 100%, 12% 92%, 8% 99%, 4% 90%, 0 100%); }
  .chart-toggle summary::before { content: ""; position: absolute; top: 0; right: 0; width: 28px; height: 28px; background: linear-gradient(225deg, transparent 50%, #e2d6b8 50%); }
  .chart-toggle summary::-webkit-details-marker { display: none; }
  .chart-toggle summary:hover { transform: rotate(0deg) scale(1.03); }
  .chart-toggle[open] summary { margin-bottom: 1.5em; transform: rotate(0deg); }
  .big-question-sub { text-align: center; font-style: italic; color: #777; font-size: 1.4em; margin-bottom: 2em; }
  .questions { text-align: center; margin: 2.5em auto; max-width: 700px; }
  .q { font-size: 1.2em; font-weight: 600; line-height: 1.4; margin: 1.6em 0; }
  .cards-hint { text-align: center; color: #888; font-style: italic; font-size: 0.95em; }
  .suspects { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.5em; margin: 1.5em 0 3em; }
  .suspect { height: 300px; perspective: 1000px; cursor: pointer; }
  .suspect-inner { position: relative; width: 100%; height: 100%; transition: transform 0.6s; transform-style: preserve-3d; }
  .suspect.flipped .suspect-inner { transform: rotateY(180deg); }
  .suspect-front, .suspect-back { position: absolute; inset: 0; backface-visibility: hidden; -webkit-backface-visibility: hidden; box-sizing: border-box; }
  .suspect-front { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 0.9em; border-radius: 4px 14px 14px 4px; background-color: #6b2b2b; background-image: repeating-linear-gradient(45deg, rgba(255,255,255,0.025) 0 2px, transparent 2px 6px); box-shadow: inset 18px 0 0 rgba(0,0,0,0.28), inset 20px 0 0 rgba(255,255,255,0.08), 0 10px 22px rgba(0,0,0,0.25); transition: transform 0.3s, box-shadow 0.3s; }
  .suspect:nth-child(2) .suspect-front { background-color: #1f2f4d; }
  .suspect:nth-child(3) .suspect-front { background-color: #2f4a33; }
  .suspect:hover .suspect-front { transform: translateY(-4px); box-shadow: inset 18px 0 0 rgba(0,0,0,0.28), inset 20px 0 0 rgba(255,255,255,0.08), 0 16px 28px rgba(0,0,0,0.3); }
  .suspect-front::before { content: ""; position: absolute; top: 0; bottom: 0; right: 30px; width: 13px; background: #151515; box-shadow: -2px 0 4px rgba(0,0,0,0.35), inset 3px 0 0 rgba(255,255,255,0.08); }
  .suspect-front::after { content: ""; position: absolute; bottom: -22px; right: 62px; width: 18px; height: 42px; background: #c9a227; clip-path: polygon(0 0, 100% 0, 100% 100%, 50% 78%, 0 100%); }
  .suspect-icon { display: none; }
  .suspect-front .suspect-name { background: #f5efe0; color: #1f2a44; font-family: 'Caveat', cursive; font-size: 2em; font-weight: 700; padding: 0.15em 0.9em; border-radius: 3px; box-shadow: 0 2px 4px rgba(0,0,0,0.3); transform: rotate(-2deg); margin-right: 25px; text-align: center; }
  .suspect-tag { padding: 0.25em 0.9em; border: 2px solid #f5efe0; border-radius: 3px; color: #f5efe0; font-size: 0.75em; font-weight: 700; letter-spacing: 0.15em; text-transform: uppercase; margin-right: 25px; }
  .suspect-back { transform: rotateY(180deg); padding: 1.2em 1.4em 1.2em 3.2em; border-radius: 14px 4px 4px 14px; color: #1f2a44; font-family: 'Caveat', cursive; background-color: #fdf8ec; background-image: linear-gradient(90deg, transparent 2.3em, #e8a0a0 2.3em, #e8a0a0 2.42em, transparent 2.42em), repeating-linear-gradient(transparent, transparent 1.75em, #d6e2ef 1.75em, #d6e2ef 1.8em); box-shadow: 0 10px 22px rgba(0,0,0,0.2); }
  .suspect-back .suspect-name { font-family: 'Caveat', cursive; font-size: 1.9em; font-weight: 700; color: #b33; margin-bottom: 0.2em; }
  .suspect-line { font-size: 1.25em; line-height: 1.4; }
  .suspect-back strong { color: #1f2a44; }
  .tag-pays { background: #111; }
  .tag-gets { background: #111; }
  .tag-both { background: #111; }
  .suspect-line { font-family: 'Caveat', cursive; font-size: 1.35em; line-height: 1.3; }
  .suspect-back .suspect-name { font-size: 1.9em; }
  .kit-box { position: relative; margin: 3em 0; padding: 0.5em 2em 1.5em 4.5em; border: none; border-radius: 3px; color: #1f2a44; font-family: 'Caveat', cursive; background-color: #fdf8ec; background-image: linear-gradient(90deg, transparent 3.2em, #e8a0a0 3.2em, #e8a0a0 3.35em, transparent 3.35em), repeating-linear-gradient(transparent, transparent 1.95em, #d6e2ef 1.95em, #d6e2ef 2em); box-shadow: 0 2px 4px rgba(0,0,0,0.08), 0 10px 25px rgba(0,0,0,0.1); transform: rotate(-0.4deg); }
  .kit-box::before { content: ""; position: absolute; top: -14px; left: 50%; width: 130px; height: 30px; transform: translateX(-50%) rotate(2deg); background: rgba(235, 220, 170, 0.75); box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
  .kit-box summary { list-style: none; cursor: pointer; }
  .kit-box summary::-webkit-details-marker { display: none; }
  .kit-box > summary { padding: 0.8em 0 0.4em; font-size: 2em; font-weight: 700; color: #1f2a44; }
  .kit-box > summary::after { content: "＋"; float: right; font-size: 0.7em; color: #b33; }
  .kit-box[open] > summary::after { content: "－"; }
  .kit-content, .kit-content p { font-family: 'Caveat', cursive; font-size: 1.45em; line-height: 1.38; color: #1f2a44; }
  .kit-content strong { color: #b33; }
  .kit-item { border-bottom: 1px dashed #b9c6d6; }
  .kit-item > summary { padding: 0.4em 0; font-size: 1.15em; font-weight: 700; }
  .kit-item > summary::after { content: "▾"; float: right; color: #b33; transition: transform 0.3s; }
  .kit-item[open] > summary::after { transform: rotate(180deg); }
  .kit-item p { font-size: 1em; margin: 0 0 0.8em; }
  .kit-excluded > summary { color: #8a8f99; text-decoration: line-through; text-decoration-color: #b33; }
  .kit-box + .kit-box { margin-top: -3em; border-top: 2px dashed #c9b98f; border-radius: 0 0 3px 3px; }
  .kit-box + .kit-box::before { display: none; }
  .assignment { text-align: center; max-width: 650px; margin: 2em auto 3em; }
  .assignment p { font-family: 'Caveat', cursive; font-size: 1.6em; line-height: 1.35; color: #1f2a44; }
  .assignment-stamp { display: inline-block; font-family: 'Courier New', monospace; font-weight: 700; font-size: 1.1em; letter-spacing: 0.2em; text-transform: uppercase; color: #b33; border: 3px solid #b33; padding: 0.3em 1em; transform: rotate(-4deg); opacity: 0.85; margin-bottom: 0.8em; }
</style>
<script>
  (function () {
    var hero = document.getElementById("hero");
    document.body.prepend(hero);
    var cs = getComputedStyle(document.body);
    hero.style.marginTop = -(parseFloat(cs.paddingTop) + parseFloat(cs.marginTop)) + "px";
    var btn = document.getElementById("back-to-top");
    window.addEventListener("scroll", function () {
      btn.classList.toggle("visible", window.scrollY > window.innerHeight * 0.8);
    });
  })();
  function enterSite() {
    var hero = document.getElementById("hero");
    window.scrollTo({ top: hero.offsetTop + hero.offsetHeight, behavior: "smooth" });
  }
</script>




---



## Prologue: the day New Orleans drowned


**Thursday, 25 August 2005.** A hurricane named Katrina crosses southern Florida. On Wall Street, it's an ordinary Thursday.

**Monday, 29 August.** Katrina makes landfall in Louisiana. Within hours, the levees protecting New Orleans give way. Within days, most of the city is under water.

It will become the costliest disaster in modern US history: around $200 billion in today's dollars.

And on Wall Street? Trading goes on. The market barely blinks.

A city drowns, and the market looks away. Or does it? Somewhere in those stock prices are the companies that will pay for this, and maybe some that will profit from it. Let's look closer.

<details class="chart-toggle">
<summary>See what happened </summary>
<iframe src="assets/charts/katrina_prologue.html" width="100%" height="520px" style="border:none;"></iframe>
</details>


Utilities were already climbing before the storm reached the coast. Insurers, who would have to pay the claims, slid for two weeks before recovering. The market did see Katrina. It just didn't panic. 

<p class="big-question">So who really profits from the storm?</p>
<p class="big-question-sub">That is what we set out to investigate.</p>



## The bill keeps growing

Katrina was not an exception. Between 1980 and 2024, the United States was hit by 403 weather disasters that each cost more than a billion dollars, and they come more and more often.

<iframe src="assets/charts/disasters_over_time.html" width="100%" height="660px" style="border:none;"></iframe>

<p style="font-size:0.9em; color:#555; margin-top:-0.5em;"><em><strong>Figure 2.</strong> Billion-dollar weather disasters in the United States, 1980–2024. The three types we study are in colour. Hover over a bar to see the costliest disasters of that year. Source: NOAA NCEI.</em></p>

In the 1980s, a billion-dollar disaster struck the US about three times a year. In the 2020s, it is more than twenty. Every one of them sends a bill worth billions. And every bill has to be paid by someone. Insurers pay the claims. Power companies rebuild their lines. Families lose their homes.





## Where does it hit?
To follow the money, we first need to follow the climate disasters. Where do they hit, and has that changed over forty years? Here is every billion-dollar disaster in the United States, decade by decade, from 1980 to 2019.


<iframe src="assets/charts/disasters_by_state.html" width="100%" height="560px" style="border:none;"></iframe>

<p style="font-size:0.9em; color:#555; margin-top:-0.5em;"><em><strong>Figure 2.</strong> Number of billion-dollar disasters that hit each US state, by decade (1980–2019). A disaster that affects several states counts once in each of them. Move the slider to compare decades; the colour scale is the same for all of them. Hover over a state to see its costliest disasters. Sources: NOAA NCEI, FEMA disaster declarations.</em></p>



So here is our (uncomfortable) research question:

<div class="questions">
  <div class="q">Is someone also getting richer? A trader betting against insurers the moment a storm forms? An investor who knows which firms will win the rebuilding?<br></div>
</div>


<div class="assignment">
  <div class="assignment-stamp">Case assigned</div>
  <p><br>We can't crack this case alone. So, detective, the file is yours. Forty years of climate disasters, thousands of companies, billions of dollars. Somewhere in there, someone is making money.<br> <strong>Your job is to find out who.</strong></p>
</div>

## Act I. Forensic Kit

All investigators must have the basic skills needed to conduct the investigation as effectively as possible. 


<details class="kit-box">
<summary>Exhibit A — What counts as a "climate disaster"?</summary>
<div class="kit-content">
<p>We use the <strong>NOAA Billion-Dollar Disasters</strong> database: every US weather event since 1980 whose total damage exceeded <strong>one billion dollars</strong> (adjusted for inflation).</p>
<p>Out of the seven types in the database, we keep only the three where the disaster has a clear <strong>"day 0"</strong>, the day it hits. That gives us <strong>116 events between 1980 and 2019</strong>.</p>
<details class="kit-item">
<summary>Tropical cyclones</summary>
<p>Hurricanes and tropical storms, like Katrina (2005) or Harvey (2017). They are forecast days in advance, so markets have time to anticipate them.</p>
</details>
<details class="kit-item">
<summary> Flooding</summary>
<p>River and flash floods, often caused by days of heavy rain. Harder to predict than hurricanes, so the shock can be more sudden.</p>
</details>
<details class="kit-item">
<summary>Severe storms</summary>
<p>Tornadoes, hail and violent windstorms. The most frequent type, but each event is usually smaller and more local.</p>
</details>
<details class="kit-item kit-excluded">
<summary>What we leave out</summary>
<p>Droughts, wildfires, winter storms and freezes. They build up slowly over weeks or months, so there is no single day when the market can be expected to react.</p>
</details>
</div>
</details>
<details class="kit-box">
<summary>Exhibit B — How do we know if the market reacted?</summary>
<div class="kit-content">
<p>Every day, a company's stock price goes up or down. To spot a reaction to a disaster, we need to separate the <strong>normal</strong> movements from the <strong>unusual</strong> ones.</p>
<p>Our prices come from the <strong>Nasdaq Stock Market dataset</strong>: the daily prices of every stock (<strong>5800+</strong>) traded on US exchanges through Nasdaq from 1980 to 2020, published on Kaggle. Using company filings from the <strong>SEC EDGAR</strong> database, we matched <strong>4900+ stocks</strong> to their industry and the state of their headquarters.</p>
<details class="kit-item">
<summary> What is a return?</summary>
<p>The return is simply how much a stock's price changed in one day, in percent. If a share goes from $100 to $102, its return that day is <strong>+2%</strong>.</p>
</details>
<details class="kit-item">
<summary> The tide that lifts all boats</summary>
<p>When the whole market rises, almost every stock rises with it. So a stock going up the day after a hurricane proves nothing: maybe the entire market went up. We need to know whether a boat rose <strong>more than the tide</strong>.</p>
</details>
<details class="kit-item">
<summary> The abnormal return</summary>
<p>For each company, we first learn how it usually moves with the market, during calm periods before the disaster. This tells us what its return <em>should</em> have been on any given day. The difference between what really happened and what we expected is the <strong>abnormal return</strong>, the part the market alone cannot explain.</p>
</details>
<details class="kit-item">
<summary> Adding it up</summary>
<p>A reaction can spread over several days, so we add up the abnormal returns day after day. That running total is the <strong>cumulative abnormal return (CAR)</strong>. We then average it over all the firms of a sector: if insurers as a group end up at −2%, they did 2% worse than the market predicted.</p>
</details>
<details class="kit-item">
<summary> Our time window</summary>
<p>We watch each disaster from <strong>5 trading days before</strong> it hits (to catch investors who see it coming) to <strong>20 trading days after</strong> (to catch slow reactions, as the damage becomes clear).</p>
</details>
</div>
</details>

## Act II : The Suspects



To find out, we followed the stock prices of thousands of US companies around 116 hurricanes, floods and severe storms between 1980 and 2019. For each disaster, we asked a simple question: did these companies do better or worse than the market would have predicted, and did it depend on what they do and where they are? With the help of good datascientists, we found two suspects that may use climate disaster as source of money. 


<p class="cards-hint">Click on a suspect to open their file.</p>
<div class="suspects">
  <div class="suspect" onclick="this.classList.toggle('flipped')">
    <div class="suspect-inner">
      <div class="suspect-front">
        <div class="suspect-icon"></div>
        <div class="suspect-name">The Financial Insurers</div>
        <div class="suspect-tag tag-pays">Pays</div>
      </div>
      <div class="suspect-back">
        <div class="suspect-name">The Financial Insurers</div>
        <div class="suspect-line"><strong>Who:</strong> Travelers, W.R Berkley Corporation, Prudential Financial, Allstate... </div>
        <div class="suspect-line"><strong>Role:</strong> pay the claims of homeowners and businesses after the disaster.</div>
        <div class="suspect-line"><strong>Hypothesis:</strong> their stock should fall when a climate disaster hits.</div>
      </div>
    </div>
  </div>
  <div class="suspect" onclick="this.classList.toggle('flipped')">
    <div class="suspect-inner">
      <div class="suspect-front">
        <div class="suspect-icon"></div>
        <div class="suspect-name">The Utilities</div>
        <div class="suspect-tag tag-both">Pays… then recovers?</div>
      </div>
      <div class="suspect-back">
        <div class="suspect-name">The Utilities</div>
        <div class="suspect-line"><strong>Who:</strong> electricity, gas and water companies.</div>
        <div class="suspect-line"><strong>Role:</strong> rebuild damaged lines and plants, often passing the costs on to customers later.</div>
        <div class="suspect-line"><strong>Hypothesis:</strong> losers at first, maybe winners in the end.</div>
      </div>
    </div>
  </div>
  
</div>





# What's your guess?

<div style="background:#f6f8fa; border-left:4px solid #2a78d6; padding:1em 1.2em; margin:1em 0; border-radius:4px;">

<p><strong>1. A major hurricane hits Florida. What happens to the stock of a home insurer like Allstate in the following days?</strong><br>
<label><input type="radio" name="q1"> It goes up</label> &nbsp;
<label><input type="radio" name="q1"> It goes down</label> &nbsp;
<label><input type="radio" name="q1"> It doesn't move</label></p>

<p><strong>2. Same hurricane. What about a home-improvement retailer like Home Depot?</strong><br>
<label><input type="radio" name="q2"> It goes up</label> &nbsp;
<label><input type="radio" name="q2"> It goes down</label> &nbsp;
<label><input type="radio" name="q2"> It doesn't move</label></p>

<p><strong>3. When do investors react?</strong><br>
<label><input type="radio" name="q3"> Before the hurricane reaches the coast, as soon as it is forecast</label><br>
<label><input type="radio" name="q3"> On the day it hits</label><br>
<label><input type="radio" name="q3"> Only in the weeks after, once the damage is known</label></p>

<p style="margin-bottom:0;"><em>Keep your answers in mind: we reveal them at the end of the story.</em></p>
</div>
---






## ACT III. Suspect Interrogation

You have been asked to look at suspects, and to see wether you're first assumptions looks right or not.


<details class="chart-toggle">
<summary>See how suspect reacts</summary>
<iframe src="assets/charts/sector_caar_by_type.html" width="100%" height="520px" style="border:none;"></iframe>
<p style="font-size:0.9em; color:#555; margin-top:0.5em;"><em><strong>Figure 4.</strong> Average cumulative abnormal return of insurers and utilities around billion-dollar disasters, from 5 trading days before to 20 days after. Shaded areas show 95% confidence intervals across events. Click a disaster type to switch.</em></p>
</details>



---

## 4. Winners vs. Losers: Insurers, Utilities & Rebuilders
*(RQ1 & RQ2: Compare claim-paying P&C insurers and damaged utilities against construction/home-improvement firms, plus pre-landfall anticipation in hurricanes vs. sudden flood shocks.)*

<iframe src="assets/charts/sector_caar_explorer.html" width="100%" height="550px" style="border:none;"></iframe>

---

## 5. Does Headquarters Location Matter?
*(RQ3: Compare firms headquartered in FEMA-declared disaster states vs. unaffected states within the same sector.)*

<iframe src="assets/charts/state_exposure_chart.html" width="100%" height="500px" style="border:none;"></iframe>

---

## 6. Forty Years of Storms: Is Wall Street Learning?
*(RQ4: Time trend from 1980 to 2019 controlling for disaster cost—are markets reacting faster, stronger, or becoming desensitized?)*

<iframe src="assets/charts/time_trend_chart.html" width="100%" height="500px" style="border:none;"></iframe>

---

## 7. Takeaways & Limitations
*(Summary of key findings, robustness checks, and survivorship bias caveats. Link back to the main code repository.)*




<script>
  var revealItems = document.querySelectorAll("section p, section h2, section h3, section iframe, section blockquote, section img, .wx-grid");
  var observer = new IntersectionObserver(function (entries) {
    entries.forEach(function (e) { e.target.classList.toggle("visible", e.isIntersecting); });
  }, { threshold: 0.15 });
  revealItems.forEach(function (el) { if (!el.closest("#hero")) { el.classList.add("reveal"); observer.observe(el); } });
    document.querySelectorAll(".chart-toggle").forEach(function (d) {
    d.addEventListener("toggle", function () {
      if (d.open) { var f = d.querySelector("iframe"); if (f) f.src = f.src; }
    });
  });
</script>