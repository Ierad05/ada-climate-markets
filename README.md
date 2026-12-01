# Wall Street vs. Extreme Weather
*Do US stock markets price in billion-dollar climate disasters?*  
**EPFL CS-401 Applied Data Analysis • Group 19**

---

## 1. The Hook: When a Billion-Dollar Storm Hits the Coast
*(Ines: Intro narrative setting up the 118 NOAA billion-dollar disasters from 1980–2019 and the core question—does Wall Street react when physical climate risk strikes?)*

<iframe src="assets/charts/disasters_over_time.html" width="100%" height="660px" style="border:none;"></iframe>

<p style="font-size:0.9em; color:#555; margin-top:-0.5em;"><em><strong>Figure 1.</strong> Billion-dollar weather disasters in the United States, 1980–2024, by type (top) and their total cost in billion USD, CPI-adjusted (bottom). The three types we study are in colour. Hover over a bar to see the costliest disasters of that year; switch to "By decade" for the long-term trend. The two cost peaks are 2005 (Katrina, Rita, Wilma) and 2017 (Harvey, Irma, Maria). Source: NOAA NCEI.</em></p>
---

## 2. How We Measure Market Shock (Without Finance Jargon)
*(Brief, intuitive explanation of abnormal returns $AR$, cumulative abnormal returns $CAAR$ over $[-5, +20]$ days, and how we matched 4,900+ stocks via SEC EDGAR.)*

---

## 3. Winners vs. Losers: Insurers, Utilities & Rebuilders
*(RQ1 & RQ2: Compare claim-paying P&C insurers and damaged utilities against construction/home-improvement firms, plus pre-landfall anticipation in hurricanes vs. sudden flood shocks.)*

<iframe src="assets/charts/sector_caar_explorer.html" width="100%" height="550px" style="border:none;"></iframe>

---

## 4. Does Headquarters Location Matter?
*(RQ3: Compare firms headquartered in FEMA-declared disaster states vs. unaffected states within the same sector.)*

<iframe src="assets/charts/state_exposure_chart.html" width="100%" height="500px" style="border:none;"></iframe>

---

## 5. Forty Years of Storms: Is Wall Street Learning?
*(RQ4: Time trend from 1980 to 2019 controlling for disaster cost—are markets reacting faster, stronger, or becoming desensitized?)*

<iframe src="assets/charts/time_trend_chart.html" width="100%" height="500px" style="border:none;"></iframe>

---

## 6. Takeaways & Limitations
*(Summary of key findings, robustness checks, and survivorship bias caveats. Link back to the main code repository.)*
