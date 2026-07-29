# Talon Townsend

Chemical engineer building production ML and agentic systems. Process R&D and machine learning at J.R. Simplot; finishing a B.S. in Chemical Engineering at the University of Utah (Computational Methods & Data Science emphasis) in May 2027.

The thread through everything here is **honest evaluation**. Building something that scores well is the easy half. The half I care about is working out whether the score means anything, and saying so when it doesn't.

---

### [so2-virtual-analyzer](https://github.com/talontownsend/so2-virtual-analyzer) – running live in a 2,200 ton/day sulfuric acid plant

An SO₂ emissions model that takes over when the regulatory monitor goes offline. Test R² 0.908, RMSE 11.7 ppm, and it passes the EPA's Relative Accuracy Test Audit, a federal field validation rather than a held-out split. Outage-safe by construction: no monitor signals or target history anywhere in the feature set, because a backup that depends on the thing it's backing up isn't a backup. Chronological calendar-day splits and forward-chaining CV that mirrors the live retrain. Scores every 15 minutes, retrains monthly.

### [LLM-Chess-Player](https://github.com/talontownsend/LLM-Chess-Player) – post-training a 1.3B model on one RTX 4090

LoRA SFT → GRPO-based RLVR → an endgame demonstration curriculum. Fixing the SFT loss function took top-1 move accuracy from 10% to 21%, and game strength barely moved. The bottleneck was never prediction. It was *conversion*: executing a technique the model already knew. RL plateaued there at 0–2%; a single SFT pass over demonstrations reached 59%. Procedures have to be demonstrated, not reward-shaped.

I hand-wrote a pure-Python alpha–beta engine (~1538 Elo at depth 4) purely to serve as an independent evaluator, because the metric I started with was measuring the wrong thing and I couldn't tell from inside it.

### [ziggy-racer](https://github.com/talontownsend/ziggy-racer) – an autonomous racing controller with no neural network in the control path

A 71 Hz sense → plan → act loop: UDP telemetry in, virtual gamepad out, OCR for the state no API exposes. Friction-circle grip model with live load-transfer measurement, so it lifts before the rear goes light rather than after. Off-track rate cut from 6.4% to 1.4%; laps within about a second of the game's built-in AI.

Every change lives behind a config flag and gets A/B tested against a continuous log. The fix I'm most pleased with landed at p ≈ 0.0001 on a Fisher's exact test. The engineering logbook records every lever that *didn't* work, with reasoning, so I don't quietly retry it six weeks later.

### [wordle-neural-solver](https://github.com/talontownsend/wordle-neural-solver) – 2.9M parameters, no dictionary at inference

Policy distillation from a classical teacher, plus DAgger iterations targeting the states where the student actually broke. 99.56% win rate across all 14,855 words; 89.81% in hard mode with zero rule violations across 66,580 guesses. It emits valid dictionary words 100% of the time having never been shown a dictionary.

---

Also here: Lua and Java patches for game mods, mostly finding performance bugs in code I didn't write, then publishing the fix along with how I found it.

### How I work

- **Validate chronologically.** Random splits on time-series data are the most comfortable way to fool yourself.
- **Build the independent evaluator before trusting the metric.** If the only thing checking your model is the thing that trained it, you don't have a measurement.
- **A/B test with significance testing.** "It feels better" is a hypothesis, not a result.
- **Publish the negative results.** The levers that didn't work are usually worth more to the next person than the one that did.

---

Salt Lake City, Utah · [LinkedIn](https://linkedin.com/in/talon-townsend-450b2b24a) · talon.townsend11@gmail.com
