# IMD PICKS — Stage 1 statistics specialist

**Snapshot:** 2026-12-08 00:37 UTC. Nine fixtures, all times UTC. This is a pre-odds statistical screen, not a bet slip. Every candidate has **price: not observed; availability: unverified; bookmaker settlement rules: unverified; EV: not calculated; verdict: NO BET**. A candidate remains a forecast even when it cannot be selected. No outcome or profit is guaranteed.

**Sources and method.** I extracted completed scores and fixture status from ESPN's public [Champions League September](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202609&limit=1000), [October](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202610&limit=1000), [November](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202611&limit=1000), [NFL 2026](https://site.web.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?dates=2026&limit=1000), and [NHL October](https://site.web.api.espn.com/apis/site/v2/sports/hockey/nhl/scoreboard?dates=202610&limit=1000), [November](https://site.web.api.espn.com/apis/site/v2/sports/hockey/nhl/scoreboard?dates=202611&limit=1000), [December](https://site.web.api.espn.com/apis/site/v2/sports/hockey/nhl/scoreboard?dates=202612&limit=1000) boards, retrieved at the snapshot time. I used 90 UCL league-phase matches, 192 NFL regular-season games from September 2026, and 474 NHL games through December 7 UTC; no target game or later result enters the fit. These source pages are the public URLs for the underlying observations.

For soccer and hockey, a penalized Poisson model estimates each side's scoring rate from its attack, opponent defense, and home advantage: `log(home goals) = league baseline + home edge + home attack − away defense`, with the analogous away equation. Club attack and defense log effects shrink toward zero with ridge strength 8 in UCL (only five games per club) and 10 in NHL; the home edge also has a mild prior. Soccer probabilities are sums of independent score probabilities for **90 minutes plus stoppage time**. NHL score probabilities use final scores in the source feed; overtime and shootout treatment can differ by book. For NFL, the same opponent-adjusted attack/defense structure fits points with ridge strength 8, then a normal score-difference approximation uses an observed team-score residual SD of 8.5 points. This is a transparent small-sample model, not an externally calibrated price or a claim that goals are truly independent.

**Ranges are scenario sensitivities, not statistical confidence intervals.** Soccer ranges vary each team's scoring rate independently by ±18% for lineup, rest, and tactical uncertainty; NHL ranges vary each by ±0.4 goals for starting goalie and lineup uncertainty; NFL ranges vary each expected score by ±3 points for quarterback, protection, rest, and conditions. The stated central `p` is the season-form estimate before an unmeasured player-specific adjustment. `Full win` means the named outcome settles as a win at the specified half-goal/half-point line; there is no push. Confidence describes evidence quality, not `p`. These ranges do not include model error, so actual uncertainty may be wider. The settled-pick record in the brief was **not** used as evidence or as a model input.

## 1. Vegas Golden Knights vs Montreal Canadiens

**Fixture/facts — confirmed:** [ESPN event 401892881](https://site.web.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892881) lists 2026-12-09 00:00 UTC; the completed season scores show Vegas 104 for/89 against in 30 games and Montreal 83/90 in 30 games. **Inference:** opponent-adjusted expected goals are Montreal 2.77, Vegas 3.07.

**Primary:** Vegas +1.5 puck line, full-win `p=0.776`, scenario range `0.666–0.864`, confidence **MODERATE**. **Alternative:** total under 6.5, full-win `p=0.632`, range `0.505–0.756`, confidence **LOW**. **Unknown:** starting goalies, final skater availability, price, market availability, and settlement rules.

**Evidence:** The [ESPN NHL boards](https://site.web.api.espn.com/apis/site/v2/sports/hockey/nhl/scoreboard?dates=202612&limit=1000) support Vegas's stronger scoring form, while [Montreal's December 4 practice update](https://www.nhl.com/canadiens/news/lines-and-defense-pairings-at-practice-dec-4-2026) confirms Fowler for the *Florida* game only. **Limitation:** The December 8 starters remain unconfirmed, and the ±0.4-goal goalie scenario is an assumption rather than a measured effect.

## 2. Minnesota Vikings vs New England Patriots

**Fixture/facts — confirmed:** [ESPN event 401873109](https://site.web.api.espn.com/apis/site/v2/sports/football/nfl/summary?event=401873109) lists 2026-12-11 01:15 UTC; completed 2026 scores show Minnesota 244 for/192 against and New England 282/276, each in 12 games. **Inference:** opponent-adjusted expected points are New England 19.6, Minnesota 20.5.

**Primary:** Minnesota +3.5 spread, full-win `p=0.645`, scenario range `0.448–0.809`, confidence **LOW**. **Alternative:** game total under 42.5, full-win `p=0.580`, range `0.382–0.759`, confidence **LOW**. **Expected/unknown:** [New England says DeVito was replacing Maye](https://www.patriots.com/news/patriots-gameplan-how-will-the-offense-adjust-for-qb-tommy-devito-in-sunday-s-week-12-matchup-vs-the-chargers); Thursday's final quarterback/injury designations and weather remain unknown.

**Evidence:** Minnesota's 192 points allowed in 12 games is stronger than New England's 276, and the opponent-adjusted fit retains a small Vikings edge ([ESPN 2026 scores](https://site.web.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?dates=2026&limit=1000)). **Limitation:** The season fit mixes Maye and DeVito starts, and the short week plus quarterback uncertainty makes the ±3-point scenarios material.

## 3. Slavia Prague vs Bayern Munich

**Fixture/facts — confirmed:** [ESPN event 401915284](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915284) lists 2026-12-08 20:00 UTC; UCL form is Bayern 13 for/7 against and Slavia 5/10 in five games each. [Bayern's match preview](https://fcbayern.com/de/news/vorberichte/2026/12/vorschau-champions-league-fc-bayern-slavia-prag) says Kane, Gnabry, Musiala and Neuer are unavailable.

**Primary:** Bayern win in 90 minutes, full-win `p=0.773`, scenario range `0.651–0.864`, confidence **LOW**. **Alternative:** over 2.5 goals, full-win `p=0.772`, range `0.648–0.857`, confidence **LOW**. **Inference:** pre-lineup opponent-adjusted goal rates are Bayern 3.03, Slavia 1.03; an illustrative 18% Bayern attacking reduction moves the Bayern-win estimate downward within the shown range.

**Evidence:** Bayern's 13–7 UCL goal record exceeds Slavia's 5–10, even after opponent and home adjustment ([ESPN UCL scores](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202611&limit=1000)). **Limitation:** The confirmed Bayern absences make the central historical-form estimate optimistic if replacements cannot sustain the attack.

## 4. Manchester City vs Barcelona

**Fixture/facts — confirmed:** [ESPN event 401915285](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915285) lists 2026-12-08 20:00 UTC; UCL form is Barcelona 18 for/7 against and City 14/9 in five games each. [Barcelona says Yamal is sidelined for the rest of 2026](https://www.fcbarcelona.com/en/football/first-team/news/4618752/preview--fc-barcelona-v-celta-vigo), while [Pedri has a groin injury with availability dependent on recovery](https://www.fcbarcelona.com/en/football/first-team/news/4619700/pedri-medical-update).

**Primary:** over 2.5 goals, full-win `p=0.869`, scenario range `0.768–0.929`, confidence **LOW**. **Alternative:** both teams to score, full-win `p=0.780`, range `0.693–0.842`, confidence **LOW**. **Inference:** pre-lineup opponent-adjusted goal rates are Barcelona 3.26, City 1.66; lowering Barcelona's rate 18% is included in the scenario envelope.

**Evidence:** Both teams have scored at least 14 goals in five UCL games, and the opponent-adjusted fit projects a high combined rate ([ESPN UCL scores](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202611&limit=1000)). **Limitation:** Yamal's absence and Pedri's uncertain availability could lower Barcelona's scoring, and a five-game Poisson fit may overstate high-score tails.

## 5. Paris Saint-Germain vs Aston Villa

**Fixture/facts — confirmed:** [ESPN event 401915286](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915286) lists 2026-12-08 20:00 UTC; PSG's UCL form is 22 for/7 against and Villa's 12/7 in five games each. [PSG's medical report](https://www.psg.fr/en/content/medical-update-before-aston-villa-ucl-2026-2027) lists Kvaratskhelia and Doué in treatment, with Ruiz in individual recovery.

**Primary:** over 2.5 goals, full-win `p=0.796`, scenario range `0.676–0.876`, confidence **LOW**. **Alternative:** both teams to score, full-win `p=0.773`, range `0.678–0.842`, confidence **LOW**. **Inference:** pre-lineup opponent-adjusted goal rates are Villa 1.99, PSG 2.25; the lower PSG-rate scenario represents diminished attacking depth.

**Evidence:** PSG's 22 UCL goals and Villa's 12 create a high projected total even after adjustment for opponents ([ESPN UCL scores](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202611&limit=1000)). **Limitation:** PSG's named treatment cases and the unconfirmed starting XI leave the central scoring estimate vulnerable to lineup changes.

## 6. Club Brugge vs Napoli

**Fixture/facts — confirmed:** [ESPN event 401915287](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915287) lists 2026-12-08 20:00 UTC; UCL form is Brugge 11 for/10 against and Napoli 8/13 in five games each. **Unknown:** final starting XIs and any actionable match-day fitness changes.

**Primary:** over 2.5 goals, full-win `p=0.782`, scenario range `0.659–0.865`, confidence **LOW**. **Alternative:** both teams to score, full-win `p=0.764`, range `0.667–0.834`, confidence **LOW**. **Inference:** opponent-adjusted goal rates are Napoli 2.06, Brugge 2.08.

**Evidence:** Each side has allowed at least 10 goals in five UCL matches, and the opponent-adjusted fit produces nearly balanced scoring rates ([ESPN UCL scores](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202611&limit=1000)). **Limitation:** Napoli's 8-goal attack and Brugge's small five-game sample could make the high total a model artifact if either side adopts a cautious setup.

## 7. Sporting CP vs AS Roma

**Fixture/facts — confirmed:** [ESPN event 401915288](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915288) lists 2026-12-08 20:00 UTC; UCL form is Sporting 10 for/6 against and Roma 12/10 in five games each. [Roma's coach](https://www.asroma.com/en/news/76342/gasperini-looks-ahead-to-sporting-clash) says Wesley and Rensch are injured and defensive flank alternatives are being considered.

**Primary:** over 2.5 goals, full-win `p=0.678`, scenario range `0.546–0.779`, confidence **LOW**. **Alternative:** both teams to score, full-win `p=0.670`, range `0.568–0.749`, confidence **LOW**. **Inference:** opponent-adjusted goal rates are Roma 2.01, Sporting 1.49; increased Sporting scoring is one tested defensive-lineup scenario.

**Evidence:** Roma's 12 UCL goals and 10 conceded support goals at both ends after accounting for opponent strength ([ESPN UCL scores](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202611&limit=1000)). **Limitation:** Roma's confirmed flank injuries and the unknown replacement shape make both markets lineup sensitive.

## 8. Galatasaray vs AEK Athens

**Fixture/facts — confirmed:** [ESPN event 401915289](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915289) lists 2026-12-08 20:00 UTC; UCL form is Galatasaray 9 for/9 against and AEK 5/12 in five games each. **Unknown:** final XIs and whether AEK's low five-game scoring rate persists at home.

**Primary:** both teams to score, full-win `p=0.646`, scenario range `0.543–0.728`, confidence **LOW**. **Alternative:** over 2.5 goals, full-win `p=0.633`, range `0.500–0.739`, confidence **LOW**. **Inference:** opponent-adjusted goal rates are AEK 1.55, Galatasaray 1.71.

**Evidence:** Galatasaray has scored nine UCL goals while AEK has conceded 12, supporting an away scoring chance ([ESPN UCL scores](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202611&limit=1000)). **Limitation:** AEK has scored only five in five, so the both-score forecast depends heavily on its home attack reaching the shrunk model rate.

## 9. RB Leipzig vs Manchester United

**Fixture/facts — confirmed:** [ESPN event 401915371](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/summary?event=401915371) lists 2026-12-08 20:00 UTC; UCL form is Leipzig 8 for/12 against and United 10/10 in five games each. [United's team update](https://www.manutd.com/en/news/team-news-for-leipzig-clash-from-mauricio-pochettino) reports Martinez and Yoro set to miss out.

**Primary:** over 2.5 goals, full-win `p=0.723`, scenario range `0.593–0.818`, confidence **LOW**. **Alternative:** both teams to score, full-win `p=0.682`, range `0.583–0.758`, confidence **LOW**. **Inference:** opponent-adjusted goal rates are United 2.35, Leipzig 1.40; the higher Leipzig-rate scenario reflects United's defensive absences.

**Evidence:** Both defenses have conceded at least 10 UCL goals in five games, and the adjusted fit projects 3.75 combined goals ([ESPN UCL scores](https://site.web.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard?dates=202611&limit=1000)). **Limitation:** United's missing defenders may raise Leipzig's chance, but lineup effects cannot be identified reliably from five UCL scores.

## Agent

- **Role:** Statistics specialist, Stage 1 of 3.
- **Model:** OpenAI GPT-6 Codex, with local regularized score models described above; this agent performed the source checks and calculations in this report only. No other agent activity is claimed.
- **Gaps for later stages:** Obtain live, accessible odds; verify each exact line, availability, 90-minute or full-game scope, and bookmaker settlement terms; refresh starting XIs, NHL goalies, NFL quarterback status and conditions before calculating implied probability, EV, tier, or any actionable verdict. No prices were observed here.
