<div align="center">

<img src="assets/hero.svg" alt="Vibhor Joshi, M.Sc. Data Science at Philipps-Universität Marburg: I build simulations that reason about second-order effects" width="100%" />

<br/>

<a href="https://www.vibhorjoshi.engineer"><img src="https://img.shields.io/badge/vibhorjoshi.engineer-0b0d0c?style=for-the-badge&logo=googlechrome&logoColor=f0b440" alt="Website"/></a>
<a href="https://linkedin.com/in/vibhorjoshi"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:jvibhor74@gmail.com"><img src="https://img.shields.io/badge/Email-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://img.shields.io/badge/Open_to-Werkstudent_roles_in_Germany-5bc98a?style=for-the-badge" alt="Open to Werkstudent roles in Germany"/>

<br/><br/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2600&pause=1000&color=F0B440&center=true&vCenter=true&width=760&lines=Correlation+tells+you+what+happened.;Causal+models+tell+you+why.;Simulation+tells+you+what+happens+next." alt="Correlation tells you what happened. Causal models tell you why. Simulation tells you what happens next." /></a>

</div>

<br/>

## 👋 Hi, I'm Vibhor

I'm an **M.Sc. Data Science student at Philipps-Universität Marburg** 🇩🇪. Before that I was the **Founding AI Engineer at GENAAR**, where I built a causal decision engine end to end: causal discovery, Bayesian structural models, 10,000-sample Monte Carlo do-calculus and MCTS planning. It also had a Claude layer under one strict rule: **the LLM never generates a number.**

I'm drawn to problems where the obvious answer is wrong. Double the ad budget and churn quietly eats the gain. Pit one lap early and traffic costs you the race. Discount harder and revenue falls. I turn those hunches into **models you can interrogate**, which show a *distribution* of outcomes instead of a single confident guess.

```python
class Vibhor:
    studying   = "M.Sc. Data Science @ Philipps-Universität Marburg (since Oct 2026)"
    previously = "Founding AI Engineer @ GENAAR: causal inference + LLM systems"
    toolkit    = ["causal discovery", "Bayesian SCMs", "Monte Carlo", "MCTS", "RAG", "multi-agent LLMs"]
    published  = ["IETACS 2025", "IDCIoT 2025", "ICNARI 2026 (talk)"]
    speaks     = {"English": "IELTS 7.5", "Marathi": "native", "German": "A1, learning", "Japanese": "JLPT N5"}

    def ask_me_about(self):
        return "why your forecast should be a fan chart, not a line"
```

<br/>

## 🧠 Selected work: GENAAR

<img src="assets/impact.svg" alt="GENAAR impact: 375K+ rows unified, revenue model R² from 0.01 to 0.30, spurious causal edges cut from 33 to 2, 10,000-sample Monte Carlo per do-calculus query" width="100%" />

GENAAR is a decision-intelligence platform that answers *"what happens if we do X?"* for consumer brands. I built its **7-phase causal engine** and then ran it on a live pilot with an Indian D2C beauty brand that sells across Amazon, Flipkart and Meesho.

<table>
<tr>
<td width="50%" valign="top">

**🔧 The engine**
- **Causal discovery** (PC, FCI, Granger) produces a weighted DAG. **Per-customer SCMs** are then fitted with OLS and Bayesian PyMC.
- A **Monte Carlo do-calculus** layer gives P10/P50/P90 outcomes, survival curves and ROI-ranked leverage sweeps.
- **MCTS planning** turns those into optimal multi-month *Decision Contracts*.
- A **refutation harness** blocks any causal edge that scores below 85% robustness.
- **Claude** proposes graphs, interprets SCMs and parses "what-if" questions, but every figure comes from the math engine.

</td>
<td width="50%" valign="top">

**🔍 What the pilot found**
- **Ads didn't explain revenue** (R² ≈ 0.01) because budgets *chased* sales. A **promotion calendar** built only from public sale dates matched all of the top 5 revenue weeks and lifted R² to **0.30**.
- **Price elasticity of −0.2 to −0.4.** I caught a −0.97 artefact caused by duplicate listings cannibalising each other, so the honest conclusion was that discounts destroy revenue.
- **Hidden marketplace fees:** settlement data showed a **34% effective take rate** against **0% stated commission**, enough to turn Amazon ads from profitable to loss-making.
- **Recommendations:** an estimated **₹27 L of ad spend freed** and **up to ₹80 L in added sales**, from incremental ROAS measured with instrumental-variable (IV) and lagged regressions.

</td>
</tr>
</table>

<details>
<summary><b>The bugs I caught in the engine itself</b></summary>
<br/>

- **AOV aggregation bug:** the pipeline *summed* average order values across marketplace files (₹594 vs a true ₹167.5). The fix applies to every client that uploads more than one file.
- **Accounting identity:** discovery promoted the identity `Revenue = Orders × AOV` as its top causal edge. The fix tags derived metrics so they are excluded.
- **Price fields:** Flipkart price fields are line totals, not unit prices. Fixing this removed an **18.7% revenue overstatement**.
- **Boundary weeks:** partial weeks at the edges inflated one channel's ad correlation from **+0.03 to +0.32**. That fabricated signal is gone.
- **Grain:** I rebuilt the panel at daily grain, going from 4.1 to **18.2 rows per parameter**, with zero identities and VIFs no longer above 80.
- **LLM review:** the review layer gave different verdicts on the same borderline edge across runs. I flagged this for regression testing.

Overall, blind-run noise fell from **33 spurious edges to 2 defensible ones**.

</details>

### How a causal graph changed the answer

<img src="assets/dag.svg" alt="Causal graph: sale events drive revenue; ad budgets follow revenue with near-zero effect once sales are controlled; hidden fees of 34% turn ad ROAS negative" width="100%" />


<br/>

## 🚀 Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://omnitrix-chronicles.vercel.app"><img src="https://raw.githubusercontent.com/vibhorrrrr/Omnitrix-Chronicles/main/docs/screenshots/campaign-lobby.png" alt="Omnitrix Chronicles campaign lobby with live chat, NPC narration, dice and quests" width="100%"/></a>

### [Omnitrix Chronicles](https://github.com/vibhorrrrr/Omnitrix-Chronicles)
**A multiplayer tabletop RPG you can play with friends.** Characters and alien transformations, turn-based combat with **server-rolled dice** and enemy AI, and a **Game Master toolkit** (narration, NPCs, quest chains, group encounters). A sequence-numbered event log lets dropped players recover exactly what they missed.

`119 tests` `full campaign run in CI` `demo campaign included`

[**▶ Play live**](https://omnitrix-chronicles.vercel.app) · Next.js 16 · PostgreSQL · Socket.IO

</td>
<td width="50%" valign="top">

<a href="https://github.com/vibhorrrrr/fintel-ai"><img src="https://raw.githubusercontent.com/vibhorrrrr/fintel-ai/main/docs/home.webp" alt="Fintel" width="100%"/></a>

### [Fintel](https://github.com/vibhorrrrr/fintel-ai)
**Quant research for the NIFTY 50.** Five-factor scores, a three-model fair-value ensemble with a **reverse DCF**, 2,000-path **block-bootstrap** risk ranges and a **walk-forward backtest**, refreshed daily from NSE data.

`20.0% CAGR vs 8.9% NIFTY (backtest)` `12 engine tests`

[**▶ Live demo**](https://fintel-vibhor.vercel.app) · Next.js 16 · TypeScript

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/vibhorrrrr/SecondOrder"><img src="https://raw.githubusercontent.com/vibhorrrrr/SecondOrder/main/docs/images/home.webp" alt="SecondOrder" width="100%"/></a>

### [SecondOrder](https://github.com/vibhorrrrr/SecondOrder)
**What happens after the obvious effect.** A stock-and-flow simulator of a SaaS company with five switchable **feedback loops**. **Loop ablation** on shared random scenarios splits each decision into first-, second- and third-order effects.

`2× ads: +$480k → −$912k → net −$462k`

[**▶ Live demo**](https://second-order-45sf.onrender.com) · React 19 · TypeScript

</td>
<td width="50%" valign="top">

<a href="https://github.com/vibhorrrrr/F1-Intelligence-Suite"><img src="https://raw.githubusercontent.com/vibhorrrrr/F1-Intelligence-Suite/main/docs/images/strategy.webp" alt="F1 Intelligence Suite" width="100%"/></a>

### [F1 Intelligence Suite](https://github.com/vibhorrrrr/F1-Intelligence-Suite)
**A pit wall in a browser.** A vectorised Monte Carlo race simulator with **exhaustive pit-strategy search**, tyre-cliff modelling, a 20-car replay and a lap-time model trained on real OpenF1 telemetry.

`0.733s lap MAE vs 0.990s baseline · 5,991 laps` `⭐ 7`

[**▶ Live demo**](https://f1-intelligence-suite.onrender.com) · Python · Plotly Dash

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://contractiq-vibhor.vercel.app"><img src="https://raw.githubusercontent.com/vibhorrrrr/ContractIQ/main/docs/home.webp" alt="ContractIQ contract review" width="100%"/></a>

### [ContractIQ](https://github.com/vibhorrrrr/ContractIQ)
**Contract risk review in the browser.** 21 red-flag rules that quote the exact clause as evidence, scoring from the reader's side of the deal, and an optional AI review whose quotes are **verified against the contract text**.

`78.2% macro F1 on CUAD (held-out test split)`

[**▶ Live demo**](https://contractiq-vibhor.vercel.app) · Next.js · TypeScript

</td>
<td width="50%" valign="top">

<a href="https://github.com/Agilesh23/SFD-Solar-Flare-Detector"><img src="https://raw.githubusercontent.com/Agilesh23/SFD-Solar-Flare-Detector/main/docs/dashboard.gif" alt="Solar Flare Detector live dashboard" width="100%"/></a>

### [Solar Flare Detector](https://github.com/Agilesh23/SFD-Solar-Flare-Detector)
**Space weather on ISRO Aditya-L1 telemetry.** A physics solver turns X-ray fluxes into GOES-equivalent flux for **flare nowcasting**, a blended **LSTM + gradient-boosting** model forecasts ahead, and **KS/TSS drift monitoring** watches the inputs. *Built with @Agilesh23.*

`1 Hz ingestion` `live WebSocket dashboard`

Python · PyTorch · FastAPI

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/SaladWAV/Fovea-Technologies"><img src="assets/fovea-dashboard.webp" alt="Fovea customer dashboard for Sunrise Bakery: pickups and today's breads with live prices and allergens" width="100%"/></a>

### [Fovea](https://github.com/SaladWAV/Fovea-Technologies)
**AI agents that can act, without letting the model authorise itself.** The model proposes a tool call, a deny-by-default controller runs seven checks, the service executes and an **independent verifier** re-reads the database. Includes prompt-injection tests and a 15-scenario evaluation. *Built with @SaladWAV.*

`0% policy violations vs 38% for a plain form` `144 tests`

FastAPI · PostgreSQL + pgvector · React · Claude / Gemini

<a href="assets/fovea-order-desk.webp"><img src="assets/fovea-order-desk.webp" alt="Fovea Order Desk: order slip with the live model, controller, service and verifier pipeline" width="32%"/></a> <a href="assets/fovea-trace.webp"><img src="assets/fovea-trace.webp" alt="Fovea execution trace: every stage attributed to the model, controller, service or verifier" width="32%"/></a> <a href="assets/fovea-evaluation.webp"><img src="assets/fovea-evaluation.webp" alt="Fovea evaluation: policy violations fall from 38% with a plain form to 0% under the controller" width="32%"/></a><br/>
<sub>Order Desk with the live pipeline · execution trace · evaluation</sub>

</td>
<td width="50%" valign="top">

<a href="https://shift-ml.vercel.app"><img src="https://raw.githubusercontent.com/vibhorrrrr/SHIFT/main/docs/results.webp" alt="SHIFT report: the model breaks under scale shift, with ranked failures and a stress map" width="100%"/></a>

### [SHIFT](https://github.com/vibhorrrrr/SHIFT)
**Find where a trained model breaks.** Seeded distribution shifts (noise, missing values, scale and mean shifts, unseen categories, subgroup and temporal splits) re-score the model and rank its failures, backed by **KS / chi-square tests with Bonferroni correction**, PSI, a **domain-classifier AUC**, calibration and subgroup gaps. CPU only, no external AI APIs.

`37 seeded scenarios` `breast-cancer F1 0.954 → 0.000 under a 2× scale shift` `13 tests`

[**▶ Live demo**](https://shift-ml.vercel.app) · Python · scikit-learn · FastAPI · React

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/vibhorrrrr/VAJRA"><img src="https://img.shields.io/badge/⚖️_VAJRA-Multilingual_legal_RAG_on_WhatsApp-131715?style=for-the-badge&labelColor=f0b440" alt="VAJRA" /></a>

### [VAJRA](https://github.com/vibhorrrrr/VAJRA)
**Legal help for India's new criminal laws** (BNS, BNSS, BSA), delivered over WhatsApp. Multilingual, citation-backed **RAG** with FAISS and MiniLM embeddings, a Flask and Twilio backend, and Gemini Flash, deployed on Render.

`~7s median latency` `4.5 / 5 answer accuracy` `🎤 ICNARI 2026, NIT Patna`

Python · FAISS · Flask · Twilio

</td>
<td width="50%" valign="top">

<a href="https://github.com/vibhorrrrr/twokey"><img src="https://raw.githubusercontent.com/vibhorrrrr/twokey/main/docs/demo.png" alt="twokey: a prompt-injected agent's proposals checked by the gate; the transfer waits for confirmation and is verified, injected calls are rejected" width="100%"/></a>

### [twokey](https://github.com/vibhorrrrr/twokey)
**AI agents that can't act alone.** The model only proposes a tool call; a deny-by-default gate checks policy and roles, writes wait for a person to confirm the **exact arguments** (single-use, hash-bound token), run once with an idempotency key, and must pass an **independent verifier**. Adapters for Claude and OpenAI.

`attack benchmark: 0/13 got through` `29 tests` `pip install twokey-agents`

[**📦 PyPI**](https://pypi.org/project/twokey-agents/) · Python · Pydantic

</td>
</tr>
</table>

<details>
<summary><b>🧪 More: causal-inference labs and simulations</b></summary>
<br/>

| Project | What it shows |
|---|---|
| [counterfactual-lab](https://github.com/vibhorrrrr/counterfactual-lab) | Difference-in-Differences with parallel-trend checks and bootstrap CIs. It recovers a known effect of **+4.84 (95% CI 3.79–5.85)**. |
| [placebo_causal_lab](https://github.com/vibhorrrrr/placebo_causal_lab) | Falsification by design: placebo-time and placebo-group tests against an **empirical null** built from 500+ fake interventions. |
| [dating-retention-lab](https://github.com/vibhorrrrr/dating-retention-lab) | A simulation of what happens when a dating app optimises its matcher for retention instead of relationships. |
| [AI-ML-DS](https://github.com/vibhorrrrr/AI-ML-DS) | Notebooks from music analytics to world-happiness modelling. |

</details>

<br/>

## 💼 Experience

| | Role | |
|:--|:--|:--|
| **Jun 2026 – Sep 2026** | **Founding AI Engineer · GENAAR** | Built the causal decision engine and led the D2C pilot (see above). |
| **Dec 2025 – Jun 2026** | **AI Engineering Intern · GENAAR** | Unified multi-platform exports into modelling datasets, sanity-checked SCM fits and ran refutation QA before pilot onboarding. |
| **Oct 2023 – Mar 2024** | **ML & Data Science Intern · Spedite** | Built a gradient-boosting cost model with **~15–20% lower RMSE** on 10K+ logistics records. |

## 📄 Publications and talks

- **Adaptive Reasoning Collaboration (ARC): A Hybrid Intelligence Framework for Efficient Multi-Agent Reasoning.** A. Das, A. Rajurkar, **V. Joshi**, C. Dhule, R. Agrawal, N. C. Morris. *IETACS 2025*, pp. 83–88.
- **Quantifying Effectiveness of Governmental Agriculture Policies Using RNN-Transformer Based Sentiment Analysis.** **V. Joshi**, N. Yede, P. Parihar, C. Dhule, R. Agrawal, N. C. Morris. *IDCIoT 2025*, pp. 14–19.
- 🎤 **VAJRA: a multilingual RAG framework for legal assistance.** Presented at *ICNARI 2026*, NIT Patna.

## 🎓 Education

| | |
|:--|:--|
| 🇩🇪 **M.Sc. Data Science** · Philipps-Universität Marburg | Oct 2026 – present |
| 🇮🇳 **B.Tech, Data Science** · G H Raisoni College of Engineering, Nagpur · **CGPA 8.61 / 10** | 2022 – 2026 |
| 🎓 **Minor, Modern Machine Learning** · iHub-Data, **IIIT Hyderabad** | completed Nov 2024 |
| 🟩 **Fundamentals of Deep Learning** · NVIDIA DLI | Aug 2024 |

## 🏆 Hackathons

🏆 **Grand Finalist**, Smart India Hackathon 2023 (Kolkata) · 🥇 **1st place** Tech Vision and 🥈 **2nd place** Hackverse, TechnoVent 2K25 · 🥈 **Runner-up**, Elevate-23 (IEEE CS) · 🥇 **1st place**, Pythathon

## 🧰 Toolkit

<p>
  <img src="https://skillicons.dev/icons?i=python,r,cpp,java,ts,postgres,react,nextjs,fastapi,flask&theme=dark&perline=10" alt="Languages and frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,docker,aws,linux,git,github,vercel,vscode&theme=dark&perline=10" alt="ML and infrastructure" />
</p>

| | |
|:--|:--|
| **Causal and probabilistic** | DoWhy · CausalML · PyMC · SCMs · PC / FCI / Granger discovery · DiD · IV · Monte Carlo · MCTS |
| **Machine learning** | scikit-learn · PyTorch · TensorFlow · Transformers · gradient boosting · NLP |
| **LLMs and GenAI** | Anthropic Claude · Gemini · RAG · FAISS · embeddings · multi-agent reasoning |
| **Data and visualisation** | Pandas · NumPy · SQL · Plotly · Tableau · Power BI · Hadoop |

## 🐍 Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vibhorrrrr/vibhorrrrr/output/snake-dark.svg" />
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/vibhorrrrr/vibhorrrrr/output/snake-light.svg" width="100%" />
</picture>

<div align="center">
<br/>

**Working student roles in data science, ML or causal analytics in Germany: let's talk.**

<a href="mailto:jvibhor74@gmail.com">Email</a> · <a href="https://linkedin.com/in/vibhorjoshi">LinkedIn</a> · <a href="https://www.vibhorjoshi.engineer">Website</a>

<sub>GENAAR figures are model estimates from a client pilot, shared without client identifiers.</sub>

</div>
