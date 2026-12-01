# Wall Street vs. Extreme Weather
*Do US stock markets price in billion-dollar climate disasters?*  
**EPFL CS-401 Applied Data Analysis • Group 19**

---

## 1. Does Wall Street see the storm coming?

<p style="font-size:1.15em; color:#555;"><em>Do stock markets react to extreme climate disasters?</em></p>

<!-- TODO: add a photo of the Katrina damage (public-domain NOAA image), e.g.
<img src="assets/img/katrina.jpg" alt="Flooded New Orleans after Hurricane Katrina" width="100%">
<p style="font-size:0.85em; color:#777;">New Orleans after Hurricane Katrina, 2005. Credit: NOAA.</p>
-->

On the morning of 29 August 2005, Hurricane Katrina hits the coast of Louisiana. Within hours, levees fail and New Orleans floods. A thousand miles away, on Wall Street, trading goes on as usual. Somewhere in those stock prices are the companies that will have to pay for this.

<iframe src="assets/charts/disasters_over_time.html" width="100%" height="660px" style="border:none;"></iframe>

<p style="font-size:0.9em; color:#555; margin-top:-0.5em;"><em><strong>Figure 1.</strong> Billion-dollar weather disasters in the United States, 1980–2024, by type (top) and their total cost in billion USD, CPI-adjusted (bottom). The three types we study are in colour. Hover over a bar to see the costliest disasters of that year; switch to "By decade" for the long-term trend. The two cost peaks are 2005 (Katrina, Rita, Wilma) and 2017 (Harvey, Irma, Maria). Source: NOAA NCEI.</em></p>

Katrina was not an exception. Between 1980 and 2024, the United States was hit by 403 weather disasters that each cost more than a billion dollars, and they come more and more often. Someone always pays the bill. Insurers cover the claims. Utilities rebuild their power lines. And some may even profit: someone has to sell the building materials and rebuild the roofs.

So here is our question:

<p style="font-size:1.2em; text-align:center; margin:1.2em 0;"><strong>Does Wall Street "see" climate disasters, and does it see them better today than forty years ago?</strong></p>

To find out, we followed the stock prices of thousands of US companies around 118 hurricanes, floods and severe storms between 1980 and 2019. For each disaster, we asked a simple question: did these companies do better or worse than the market would have predicted, and did it depend on what they do and where they are?

# Before we start: what's your guess?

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


## 2. Where does it hit?

<iframe src="assets/charts/disasters_by_state.html" width="100%" height="560px" style="border:none;"></iframe>

<p style="font-size:0.9em; color:#555; margin-top:-0.5em;"><em><strong>Figure 2.</strong> Number of billion-dollar disasters that hit each US state, by decade (1980–2019). A disaster that affects several states counts once in each of them. Move the slider to compare decades; the colour scale is the same for all of them. Hover over a state to see its costliest disasters. Sources: NOAA NCEI, FEMA disaster declarations.</em></p>

## 3. How We Measure Market Shock (Without Finance Jargon)
*(Brief, intuitive explanation of abnormal returns $AR$, cumulative abnormal returns $CAAR$ over $[-5, +20]$ days, and how we matched 4,900+ stocks via SEC EDGAR.)*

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
