# IMD PICKS — Stage 2 markets specialist

**Snapshot:** prices retrieved 2026-12-08 ≈00:43–00:47 UTC, before every kickoff/puck-drop (first start 2026-12-08 20:00 UTC). Nine fixtures, all times UTC. **Event verdict for all nine: NO BET.** Forecasts are kept. No outcome or profit is guaranteed.

**Where this file lives.** The brief asks for `artifacts/specialist-markets.md`, but this task's rules say nothing under `artifacts/` is delivered. So the report sits at the repository root, next to `specialist-stats.md`, and keeps the same section layout.

**Sources and method.**
- **Price source (fact):** ESPN's public event-summary feeds (`pickcenter`/`odds` blocks) for each event ID, linked per section below. They quote **DraftKings** (American odds, current and open) and, for UCL, **Bet365** (fractional, current only). The quotes are re-published by ESPN. I did not observe them at the bookmaker. I did not bypass any login, geo-restriction or paywall.
- **Retrieval (fact):** A direct `curl` of the ESPN feeds from this machine's shell failed with `Proxy CONNECT aborted` (curl exit 56). That counts as the one attempt. The one fallback was a web-fetch tool that returns a model-written **summary** of each page, not the raw JSON. Each page was cut off after about 100k of roughly 120k–225k characters. As a result:
  - any quote below may contain summarisation errors;
  - books or markets past the cut-off were not seen;
  - ESPN gives no per-quote timestamp.

  I made no second fallback (one-fallback rule).
- **Probabilities (inference):** `p` reuses the Stage 1 goal and point rates from `specialist-stats.md`.
  - Soccer and NHL use an independent Poisson score grid. NFL uses a normal margin with SD 8.5·√2 ≈ 12.0.
  - I re-ran these locally at the observed lines. They reproduce the Stage 1 numbers: for example Bayern 90′ 0.773, Barcelona–City over 2.5 0.868, Minnesota +3.5 0.643.
  - **NHL adjustment (my assumption):** a regulation tie is split 50/50 for the moneyline and adds one goal to the final total. This roughly models books that settle NHL moneyline and totals including OT/shootout.
- **Formulas:** implied = 1/decimal odds. Two-way and 1X2 markets use EV = p·odds − 1. Bet365 Asian/quarter goal lines use EV = win·(odds−1) + halfWin·(odds−1)/2 − halfLoss/2 − loss.
- **Bet365 line inference:** I *inferred* that Bet365's `preMatchOverUnderHandicap` value is the Asian goal line its goal-line over/under prices refer to. The summary did not confirm this.
- **Not verified at any book:** settlement rules. These include soccer 90 minutes + stoppage, NHL OT/shootout inclusion, and NFL OT inclusion.
- **Calibration record:** the settled record in the brief was not used as evidence.

**Why every verdict is NO BET.** Some screens pass the numeric tier thresholds, and several show very large EVs (+20% to +70%). Edges that large against two books that agree are far more likely to show weakness in the Stage 1 model than real value:
- the soccer model rests on five UCL games per club;
- it has no lineup adjustment (Yamal and Pedri, Kane and Musiala, Maye);
- the NFL fit predates New England's quarterback change.

On top of that, price, availability and settlement were not verified at a book. Under the brief, insufficient evidence means NO BET. "Numeric tier" below shows only what the arithmetic would give if those checks passed.

## 1. Vegas Golden Knights vs Montreal Canadiens

**Market facts — observed:** [ESPN 401892881](https://site.web.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892881), DraftKings only:
- Moneyline: VGK −112 (open −108), MTL −108 (open −112).
- Puck line: VGK −1.5 +230 / MTL +1.5 −285. The summary gives the opening sides reversed (MTL −1.5 +205 / VGK +1.5 −250). I treat that as a possible feed or summary error.
- Total: o6.5 +114 / u6.5 −135, unchanged since open.
- Goalies listed, none marked probable: Fowler and Dobeš (MTL), Hart and Hill (VGK).

**Primary:** VGK moneyline −112 (1.893), implied 0.528, `p=0.548`, EV **+3.8%**, confidence **LOW**. Numeric tier would be BEST VALUE. **Verdict NO BET.**

**Alternative:** under 6.5 −135 (1.741), implied 0.574, `p=0.582`, EV **+1.4%**, confidence **LOW**. Numeric tier NO BET.

**Other screens:**
- Stage 1's VGK +1.5 (`p=0.777`) is **not observed** at the current line.
- VGK −1.5 +230: `p=0.304`, EV +0.2%.

**Evidence:** The model edge over a near pick'em price is small (+2 points of probability). Movement is minimal (−108 → −112 toward Vegas). **Limitation:** Starting goalies are unconfirmed, the OT split is my assumption, and the puck-line opening data looks inconsistent.

## 2. Minnesota Vikings vs New England Patriots

**Market facts — observed:** [ESPN 401873109](https://site.web.api.espn.com/apis/site/v2/sports/football/nfl/summary?event=401873109), DraftKings only:
- Spread: MIN −5.5 −105 / NE +5.5 −114 (open NE −4.5 / MIN +4.5).
- Moneyline: MIN −246 / NE +203 (open NE −225 / MIN +185).
- Total: 39.5, o −111 / u −108 (open 43.5).
- The same feed lists **Drake Maye (NE) out**, with a right lower-leg fracture.

**Primary:** NE +5.5 −114 (1.877), implied 0.533, `p=0.649`, EV +21.8%, confidence **LOW**. **Verdict NO BET.**

**Alternative:** over 39.5 −111 (1.901), implied 0.526, `p=0.520`, EV **−1.2%**, confidence **LOW**.

**Other screens:** Stage 1's MIN +3.5 and under 42.5 are **not observed**. The market moved straight through both numbers.

**Evidence:** A 10-point spread move and a 4-point total drop line up with Maye being out (feed fact). **Limitation:** The Stage 1 fit includes Maye starts and does not price this. The apparent NE edge is most likely model staleness, not value.

## 3. Slavia Prague vs Bayern Munich

**Market facts — observed:** [ESPN 401915284](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915284):
- DraftKings 1X2: Bayern −700 (open −650), draw +850, Slavia +1500.
- DraftKings spread: Bayern −2.5 −115 / Slavia +2.5 −120.
- DraftKings total: o4.5 +130 / u4.5 −160.
- Bet365: Bayern 1/7, draw 15/2, Slavia 16/1; goal line 4 at over 7/8 / under 39/40 (inferred).

**Primary:** Bayern 90′ win at 1.143 (both books), implied 0.875, `p=0.773`, EV **−11.6%**, confidence **LOW**. **Verdict NO BET.**

**Alternative:** under 4.5 −160 (1.625), `p=0.617`, EV **+0.3%**. On Bet365 Asian U4.0 at 1.975, EV is **+2.8%**, using a push at exactly 4 goals. Confidence **LOW**. Numeric tier NO BET.

**Other screens:**
- Stage 1's over 2.5 is **not observed**; only 4.5 and 4.0 lines were visible.
- Slavia +2.5 −120: `p=0.617`, EV +13.2%.

**Evidence:** The market prices Bayern above the model even with Kane, Musiala, Gnabry and Neuer out (Stage 1 fact). **Limitation:** The lineup-free model cannot judge whether that gap reflects depth the five-game fit misses.

## 4. Manchester City vs Barcelona

**Market facts — observed:** [ESPN 401915285](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915285):
- DraftKings 1X2: Barcelona −105 (open −130), City +220 (open +250), draw +330.
- DraftKings total: o3.5 −135 (open −170) / u3.5 +110.
- Bet365: Barcelona 10/11, City 9/4, draw 7/2; goal line 3.75 at over 19/20 / under 9/10 (inferred).

**Primary:** over 3.5 −135 (1.741), implied 0.574, `p=0.724`, EV +26.0%, confidence **LOW**. Numeric tier would be HIGH PROBABILITY. **Verdict NO BET.**

**Alternative:** Barcelona 90′ −105 (1.952), implied 0.512, `p=0.688`, EV +34.4%, confidence **LOW**.

**Other screens:** Stage 1's over 2.5 and BTTS are **not observed**.

**Evidence:** Both books drifted away from Barcelona and away from the over since open. That is consistent with Yamal's absence and Pedri's doubt (Stage 1 facts). **Limitation:** The model ignores those absences, so its edge is not credible as value.

## 5. Paris Saint-Germain vs Aston Villa

**Market facts — observed:** [ESPN 401915286](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915286):
- DraftKings 1X2: PSG −110 (open −120), Villa +260, draw +300.
- DraftKings total: o3.5 +115 (open +105) / u3.5 −140.
- Bet365: PSG 10/11, Villa 5/2, draw 3/1; goal line 3.25 at 37/40 each side (inferred).

**Primary:** over 3.5 +115 (2.150), implied 0.465, `p=0.612`, EV +31.6%, confidence **LOW**. Bet365 O3.25 EV +27.0%. **Verdict NO BET.**

**Alternative:** both teams to score, `p=0.772`, price **not observed** (no BTTS market visible). No EV calculated.

**Other screens:** PSG 90′ `p=0.449`, EV −14.3%.

**Evidence:** The over price lengthened since open (+105 → +115), so the market moved against the model. **Limitation:** PSG's treatment list (Kvaratskhelia, Doué, Ruiz) and a five-game sample make the high-total rate fragile.

## 6. Club Brugge vs Napoli

**Market facts — observed:** [ESPN 401915287](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915287):
- DraftKings 1X2: Napoli −125, Brugge +290, draw +330.
- DraftKings total: o3.5 +105 / u3.5 −130.
- Bet365: Napoli 3/4, Brugge 29/10, draw 16/5; goal line 3.25 at over 7/8 / under 39/40 (inferred).

**Primary:** over 3.5 +105 (2.050), implied 0.488, `p=0.593`, EV +21.6%, confidence **LOW**. **Verdict NO BET.**

**Alternative:** both teams to score, `p=0.764`, price **not observed**.

**Other screens:** Brugge 90′ at 3.90 has `p=0.402`, EV +56.9%. I report this as a model-versus-market disagreement flag, not a selection.

**Evidence:** The market rates Napoli well above the model, which gives the sides roughly equal scoring rates. **Limitation:** A 57% "edge" against two agreeing books signals model error from five games and no lineups.

## 7. Sporting CP vs AS Roma

**Market facts — observed:** [ESPN 401915288](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915288):
- DraftKings 1X2: Roma −210 (open −175), Sporting +500 (open +390), draw +390.
- DraftKings spread: Roma −1.5 +115 / Sporting +1.5 −160.
- DraftKings total: o3.5 +105 / u3.5 −135.
- Bet365: Roma 12/25, Sporting 11/2, draw 7/2; goal line 3.25 at over 17/20 / under 1/1 (inferred).

**Primary:** over 2.5, `p=0.679`, price **not observed**. At the observed o3.5, `p=0.463` and EV −5.0%; Bet365 O3.25 EV −3.5%. Confidence **LOW**. **Verdict NO BET.**

**Alternative:** Sporting +1.5 −160 (1.625), implied 0.615, `p=0.712`, EV +15.8%, confidence **LOW**.

**Evidence:** There is strong movement toward Roma (−175 → −210). Information outside the model, such as Sporting's lineup or rotation, is unknown to this stage. **Limitation:** The Sporting-side edge runs against that movement and should not be trusted without team news.

## 8. Galatasaray vs AEK Athens

**Market facts — observed:** [ESPN 401915289](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915289):
- DraftKings 1X2: AEK +160, Galatasaray +160, draw +265.
- DraftKings total: o2.5 −175 / u2.5 +140. The open is given as a 3.5 line, so the open and current lines differ.
- Bet365: AEK 13/8, Galatasaray 31/20, draw 5/2; goal line 3 at over 19/20 / under 9/10 (inferred).

**Primary:** both teams to score, `p=0.645`, price **not observed**. Confidence **LOW**. **Verdict NO BET.**

**Alternative:** over 2.5 −175 (1.571), implied 0.636, `p=0.632`, EV **−0.6%**. Bet365 O3.0 EV +2.3%, which includes the push at 3 goals. Confidence **LOW**.

**Other screens:** Galatasaray 90′ +160: `p=0.418`, EV +8.8%. At Bet365 2.55 the EV is +6.7%.

**Evidence:** The two books agree closely on a near coin-flip, and the model differs only modestly. **Limitation:** AEK's five UCL goals in five games make any total- or BTTS-based forecast depend on shrinkage assumptions.

## 9. RB Leipzig vs Manchester United

**Market facts — observed:** [ESPN 401915371](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915371):
- DraftKings 1X2: United −105 (open −140), Leipzig +230 (open +285), draw +320.
- DraftKings total: o3.5 −125 / u3.5 +100.
- Bet365: United 19/20, Leipzig 9/4, draw 10/3; goal line 3.75 at over 1/1 / under 17/20 (inferred).

**Primary:** United 90′ −105 (1.952), implied 0.512, `p=0.587`, EV +14.5%, confidence **LOW**. **Verdict NO BET.**

**Alternative:** over 3.5 −125 (1.800), `p=0.516`, EV **−7.1%**, confidence **LOW**.

**Other screens:** Stage 1's over 2.5 and BTTS are **not observed**.

**Evidence:** The market drifted sharply away from United (−140 → −105). That fits the reported absences of Martinez and Yoro (Stage 1 fact). **Limitation:** The model holds no lineup information, so its United edge is likely overstated.

## Agent

- **Role:** Markets specialist, Stage 2 of 3.
- **Model:** Anthropic Claude Opus 5.5 (Claude Code).
  - It did the price retrieval, the local Poisson/normal re-computation and this write-up only.
  - The web-fetch fallback's page summaries were produced by a separate summariser model inside that tool, not by another agent.
  - No other agent activity is claimed.
- **Reused:** all `p` inputs and team facts come from `specialist-stats.md` (Stage 1, OpenAI GPT-6 Codex, as stated there).
- **Gaps for Stage 3:**
  - Read the raw ESPN JSON or a bookmaker page to confirm each quote and its timestamp.
  - Read past the truncated parts for BTTS, over 2.5 and team totals.
  - Confirm Bet365 goal-line values.
  - Verify settlement rules: soccer 90′, NHL OT/shootout, NFL OT.
  - Get confirmed NHL goalies, UCL XIs and the NE quarterback.
  - Rebuild `p` with lineup adjustments before any tier can become actionable.
