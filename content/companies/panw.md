---
title: "Palo Alto Networks — Principal MLE, Advanced Threat Protection (Onsite Mon 2026-12-14, Santa Clara)"
slug: "panw"
section: "companies"
nav_order: 190
nav_label: "Palo Alto Networks"
tags: ["system-design", "ml-fundamentals", "security-ml", "coding", "behavioral", "deep-dive", "interviewing"]
updated: "2026-12-11"
company: "Palo Alto Networks"
priority: "p0"
status: "interviewing"
process_sources:
  - { label: "OFFICIAL", url: "", accessed: "2026-12-11", note: "Rui's own loop (Kai/Paradox confirmation + Nicole Smith escort invitation, jobs Gmail, Dec 10, 2026): onsite Mon Dec 14, 2026, 3200 Tannery Way, Santa Clara, Bldg 3. Check-in 12:15 (host Nicole Smith, nicsmith@paloaltonetworks.com; government-issued ID required; Visitor Parking; lunch provided). Panel, all PT: 12:30-13:00 Chao Huang; 13:00-14:00 Qian Feng; 14:00-14:30 Zeyu You; 14:30-15:30 Yantian Hou; 15:30-16:30 Wenfu Feng. Block held to 17:00. Recruiter: Savion Agard. Referrer/contact: Chao Huang (PANW ML manager). HackerRank prep link: https://hr.gs/d039f68 . Coding test: own laptop welcome or one provided. PANW prep notes: mix of behavioral, situational and technical questions; past experience, specific examples; collaboration / inclusive thinking / disruptive innovation; why cybersecurity. No recording or AI tools during interviews." }
  - { label: "REPORTED", url: "https://www.interviewquery.com/guides/palo-alto-networks-ml-engineer", accessed: "2026-12-11", note: "InterviewQuery PANW MLE guide, synthesized from exactly 1 candidate report (Dec 2023, no offer): fundamentals (supervised vs unsupervised learning; overfitting — recognize and prevent/mitigate); algorithms (describe how a decision tree works and where it is applied; gradient descent in model optimization); hands-on Python coding (implement a binary classifier; write code that loads and preprocesses a dataset for an ML model); evaluation (how to assess a model; what precision and recall measure and how each is calculated). Guide itself warns: single report, other loops may differ by team and seniority." }
  - { label: "REPORTED", url: "https://ratelys.com/company/palo-alto-networks", accessed: "2026-12-11", note: "Ratelys, Machine Learning Engineer (senior), California, 2026, OFFER received, 4 stages: R1 HM went over the resume, asked for 1-2 projects in detail (not very technical); R2 domain/general-knowledge review — transformer knowledge (encoder vs decoder, attention mechanism, LoRA principles); R3 agent-related projects from the resume (no dedicated whiteboard design), ~15 min coding at the end (longest continuous substring with the same start and end characters, explain the code, no test run); R4 LLM-backend interviewer — a DL server project walked algorithm-to-deployment with system-design elements, then LLM deployment and inference-optimization questions, system drawn on a whiteboard, no coding. Comment on the same report: an algorithm-design question — train a binary classifier where each text can be thousands of lines long; LLM too expensive, plain BERT cannot handle the context, QPS requirement very high, so direct BERT/LLM modeling is not practical. Closest public match to a senior MLE loop at PANW." }
  - { label: "REPORTED", url: "https://www.jointaro.com/interviews/companies/palo-alto-networks/work-experiences/senior-solutions-architect-chicago-il-january-25-2024-2-d6cbb934/", accessed: "2026-12-11", note: "Jointaro PANW experiences page (aggregates multiple reports): AI/ML Engineer, San Francisco, Sep 30 2025, no offer — Round 0 recruiter screening; Round 1 Python skills; Round 2 cybersecurity and ML concepts; Round 3 traffic analysis, networking protocols, advanced cyber-defense strategies through practical scenarios. Also: Machine Learning Engineer, Santa Clara, Sep 22 2025, OFFER — three parts: informal coffee chat with the recruiter (non-technical), then an hour-long hiring-manager interview." }
  - { label: "REPORTED", url: "https://www.techprep.app/companies/palo-alto-networks", accessed: "2026-12-11", note: "TechPrep PANW 2026 loop overview (163 sources, 61 first-hand candidate reports incl. 9 offers through Dec 2026): recruiter screen (20-30 min, product pillar Strata/PAN-OS vs Prisma Cloud/SASE vs Cortex/XSIAM); hiring-manager screen (30-60 min, 1-2 resume project deep dives); technical phone screen / HackerRank or Codility OA (experienced US lateral hires usually skip the OA for a live CoderPad/HackerRank CodePair screen); onsite coding, debugging and AI-assisted engineering (45-60 min, typically 2 rounds — Medium-Hard DSA/LLD, refactoring messy tightly-coupled code against existing tests, debugging sliding-window rate limiters, moving goalposts); system design and security architecture (60-90 min, 1-2 rounds at Senior+ — distributed rate limiters, NAT services, firewall traffic surges, SSL decryption pipelines, SIEM logging/alerting, ML/LLM pipelines); domain, networking/OS and project deep dive (45-60 min — TCP/IP/TLS/firewalls, Linux/OS internals, SQL indexing, ML transformers); final behavioral / director bar-raiser (30-45 min — PANW 5 core values, cross-team platformization mindset, production-crisis ownership). End-to-end 4-8 weeks for US experienced hires." }
  - { label: "REPORTED", url: "https://www.cleverprep.com/companies/palo-alto-networks/machine-learning-engineer", accessed: "2026-12-11", note: "CleverPrep PANW MLE guide (editorial synthesis from public info + candidate-reported patterns): loop typically 5 rounds (application/assessment, recruiter screen, technical phone ML deep dive, virtual onsite ML system design, HM interview); onsite system design example given is 'design a malware classifier'; tips stress security-ML specifics — class imbalance, adversarial attacks, and the false-positive question ('how would you reduce false positives while maintaining detection rate' — name who absorbs the cost, the analyst triaging the alert queue, and a concrete mechanism, not just precision-recall theory)." }
  - { label: "REPORTED", url: "https://dataford.io/interview-guides/palo-alto-networks/ai-engineer", accessed: "2026-12-11", note: "Dataford PANW AI Engineer guide (updated Nov 15, 2026): 4 rounds over ~3-5 weeks (initial screening, technical deep dives, system design, behavioral). Reported question families: RAG pipeline design for high accuracy with minimal hallucination in a security application; embedding techniques and vector storage for high concurrency; fine-tuning vs prompt engineering/context injection; LLM drift and performance-degradation tracking; supervised-learning feedback loops with delayed outcomes." }
  - { label: "OFFICIAL", url: "https://www.paloaltonetworks.com/blog/security-operations/cortex-xdr-6-0.md/", accessed: "2026-12-11", note: "PANW official blog, Oct 19, 2026: Cortex XDR 6.0 / Cortex XDR One — agentic endpoint security; AI-powered behavioral threat protection with small language models (SLMs) running on the endpoint to stop zero-days, living-off-the-land attacks and obfuscated scripts; extended on-write protection (real-time hash reputation checks across all WildFire-supported file types); AI-powered YARA rule management (auto-generate, noise-validate); AI Detection and Response (AIDR) session-centric audit trail. Unit 42 incident-response report cited: AI-accelerated threats can go from breach to exfiltration in as little as 25 minutes." }
  - { label: "SEARCHED - NONE FOUND", url: "", accessed: "2026-12-11", note: "1point3acres searched FIRST (standing rule) on 2026-12-11: no readable 2025-2026 report for Palo Alto Networks ML Engineer / Principal MLE onsite exists there — search surfaced only the aggregators listed above. No Glassdoor/Blind/levels.fyi PANW MLE verbatim report was readable in this pass either. 面经 for this loop therefore rests on the single InterviewQuery report, the Ratelys senior-MLE offer report, the Jointaro reports, and the TechPrep aggregate — labeled as such everywhere on this page. No PANW-specific Principal-level onsite report was found; round-type mapping below is INFERRED from durations and these patterns, not from a leaked schedule." }
---

## TL;DR

**Status: ONSITE CONFIRMED — Mon Dec 14, 2026, 3200 Tannery Way,
Santa Clara, Bldg 3. Check-in 12:15 (host Nicole Smith, government
ID required, Visitor Parking, lunch provided). Five panelists,
12:30–16:30 PT, block held to 17:00. Recruiter: Savion Agard.
HackerRank prep link: https://hr.gs/d039f68 — own laptop welcome
or one provided. No recording or AI tools during interviews.**

:::warn
**Round types are NOT stated anywhere — the mapping below is
INFERRED from durations + the reported PANW loop, not confirmed.**
PANW's own prep notes say only: a mix of behavioral, situational
and technical questions; past experience with specific examples;
collaboration / inclusive thinking / disruptive innovation; and
"why cybersecurity". The five interviewers' names are confirmed;
what each round tests is a guess. This page prepares every format
for every slot, so the order doesn't matter.
:::

**What wins this onsite, in one line:** production-ML-at-scale
credibility (your Coupang/Pinterest/Meta systems) restated in
security language — false positives priced as analyst time,
real-time scoring under a latency budget, models that survive
adversaries and drift — plus a crisp "why cybersecurity" that
pulls toward the problem, never away from search. The reported
PANW loop is unusually practical: resume projects drilled hard,
transformers/LLM deployment probed, a malware-classifier-style
design, and short hands-on coding — not LeetCode trivia.

**面经 verdict (researched 2026-12-11 — 一亩三分地 first, then
InterviewQuery, Ratelys, Jointaro, TechPrep, CleverPrep,
Dataford):** thin but real. No readable 一亩三分地 PANW MLE
report exists. The evidence base is one InterviewQuery report
(Dec 2023, fundamentals + code-a-classifier + precision/recall),
one Ratelys senior-MLE offer report (2026, 4 stages — the closest
match to your loop), Jointaro AI/ML + MLE reports (2025), and the
TechPrep 2026 aggregate (61 first-hand reports). Nothing in the
public record describes a Principal-level ATP onsite round by
round. Every process claim on this page carries its label.

## Company & product

Palo Alto Networks is the largest pure-play cybersecurity vendor,
organized as three platforms — **Strata** (network security /
NGFW, PAN-OS), **Prisma** (cloud / SASE), **Cortex** (SecOps /
XDR / XSIAM) — under a "platformization" strategy: customers
consolidate point products onto one platform. Your team,
**Advanced Threat Protection (ATP)**, sits in Strata: the inline,
ML-powered prevention layer on the firewall — malware, phishing,
DNS, URL and vulnerability-exploit blocking in the traffic path,
backed by **WildFire** (cloud sandbox: unknown files detonated in
instrumented VMs, verdict shared across all customers) and
threat-intelligence feeds.

The ML surface that matters for this role:

- **Inline prevention at line rate.** The firewall must score
  traffic in milliseconds; a heavy model that can't meet the
  latency budget is a non-starter, however accurate. This is the
  security twin of your ranking latency budgets.
- **WildFire verdict pipeline.** Unknown file → sandbox detonation
  → verdict (benign / malware / grayware) → global propagation.
  The ML problem is the classifier *and* the labeling/feedback
  loop around it.
- **On-device ML (Cortex XDR Local Analysis Engine).** An
  on-device model scores every process/file/connection in real
  time before execution, offline-capable, trained on billions of
  samples; known-bad hash lookup first, WildFire round-trip only
  for unknowns. Cortex XDR 6.0 (Oct 19, 2026) adds small language
  models on the endpoint and AI-powered YARA rule management.
- **Unit 42.** PANW's threat-research arm; its incident-response
  report is the source for "breach to exfiltration in as little
  as 25 minutes" — the urgency behind real-time detection.

**Your mapping (say it in the room):** search ranking *is*
adversarial classification at scale — spam, clickbait and
low-quality results are the same game as malware and phishing,
with the same precision/recall economics and the same drift. The
difference is the cost function: a bad search result wastes a
click; a missed threat breaches a customer. Name that difference
explicitly — it is the "why cybersecurity" answer.

## Role expectations

Principal MLE, Advanced Threat Protection, JR-024724. Principal
here means: you own production ML systems end to end, set
technical direction for the area, and your judgment is trusted
across teams. What the loop probes (REPORTED, convergent across
sources):

- **Production ML, not notebook ML.** Deploying models at scale,
  serving latency, monitoring, retraining — the CleverPrep guide
  lists this as a core expectation, and the Ratelys report shows
  interviewers walking a DL server project "algorithm to
  deployment".
- **ML fundamentals, stated plainly.** The one InterviewQuery
  report is all fundamentals + hands-on coding; at Principal
  level the same questions come with "and at our scale, what
  breaks?" attached.
- **Domain fluency.** Jointaro's AI/ML report includes a round on
  cybersecurity concepts and traffic analysis — you don't need to
  be a network-security expert, but you must speak the domain:
  what a false positive costs, what an adversary does next.
- **Behavioral at Principal altitude.** PANW's own notes name
  collaboration, inclusive thinking, disruptive innovation. The
  TechPrep aggregate adds the director bar-raiser on the 5 core
  values, cross-team platformization mindset, and production-crisis
  ownership.

## Interview process

| # | Stage | Format | Status / source |
|---|-------|--------|-----------------|
| R0 | Referral + recruiter — Savion Agard; referrer Chao Huang | Email / call | ✅ Done; onsite confirmed Dec 10 |
| R1 | **Onsite — Mon Dec 14, 2026** | **In person, 3200 Tannery Way Bldg 3** | **This page** |
| R2 | Debrief / decision | Internal | After Dec 14 |

Inside the onsite (mapping INFERRED from durations + reported
loop — interviewer names OFFICIAL, round content INFERRED):

| Slot | When | Length | Most likely content | Why this guess |
|------|------|--------|---------------------|----------------|
| Chao Huang | 12:30–13:00 PT | 30 min | Hiring-manager round: project deep dive + behavioral + why PANW/cybersecurity | Chao is the ML manager and referrer; 30-min opener fits HM; Ratelys R1 was exactly this shape |
| Qian Feng | 13:00–14:00 PT | 60 min | ML system design (malware/phishing classifier family) | Longest technical slot; CleverPrep's reported onsite design is a malware classifier; TechPrep: 60–90 min design at Senior+ |
| Zeyu You | 14:00–14:30 PT | 30 min | Coding — Python/ML coding or DSA | Short slot fits the Ratelys 15-min coding pattern and the InterviewQuery code-a-classifier pattern |
| Yantian Hou | 14:30–15:30 PT | 60 min | ML deep dive: transformers / LLM deployment + inference optimization, or a second design | Ratelys R2/R4 probed transformers, LoRA, attention, LLM serving; 60 min fits a deep technical round |
| Wenfu Feng | 15:30–16:30 PT | 60 min | Project deep dive + behavioral / bar-raiser, or coding + design | TechPrep: final behavioral/director bar-raiser runs 30–45 min; a 60-min closer fits deep dive + values |

Logistics already in the calendar event: check in at Building 3
reception, escort block 12:15–12:30, government ID, Visitor
Parking, lunch provided. Coding test: own laptop welcome or one
provided — **bring your laptop, charged, with a Python env that
runs offline** (no AI tools in the room regardless). Automated
note-taking consent may be asked — opt out in advance via Kai
(Paradox) chat if desired.

## Priority 1 — ML fundamentals, cold and plain-spoken

The one verbatim-reported question set (REPORTED, InterviewQuery,
Dec 2023) is the floor — at Principal level you answer each in
one crisp minute, then volunteer the production follow-through:

- **Supervised vs unsupervised learning** — definitions + one
  security example each (supervised: malware classification on
  labeled WildFire verdicts; unsupervised: anomaly detection on
  traffic baselines, UEBA-style).
- **Overfitting — recognize and prevent/mitigate.** Training vs
  held-out gap, regularization, early stopping, cross-validation,
  more/better data. Then the Principal add: in security, the
  held-out set lies — the adversary *adapts*, so overfitting to
  last quarter's malware family is the failure mode; say how
  you'd detect it (time-split validation, drift monitors).
- **Decision tree — how it works, where it is applied.** Splits
  by information gain / Gini, leaf majorities; applied where
  interpretability and fast inference matter — and where it
  loses (high-cardinality, smooth boundaries → ensembles /
  GBDTs). Know why a single tree is rarely the production model.
- **Gradient descent in model optimization.** Update rule,
  learning rate, batch vs stochastic vs mini-batch, what the
  loss surface looks like; then the serving-relevant cousin:
  why GBDTs still dominate tabular security features.
- **Precision and recall — formulas, from memory.** Precision =
  TP / (TP + FP): "of the alarms, how many were real." Recall =
  TP / (TP + FN): "of the real cases, how many did we catch."
  Accuracy = (TP + TN) / total — and why accuracy misleads under
  class imbalance (99.9 percent benign traffic makes a
  do-nothing classifier look 99.9 percent accurate).

**Drill before Monday:** each of the five above, out loud, 60
seconds, no notes — then the security twist sentence each time.

## Priority 2 — The security-ML themes (where Principal is decided)

These are the themes every aggregator converges on for PANW MLE.
Have a 90-second position on each, with one scar or number from
your own systems:

- **False positives are a cost, not a metric.** CleverPrep's
  reported prompt: "How would you reduce false positives while
  maintaining detection rate?" The graded answer names who
  absorbs the cost — the SOC analyst triaging the alert queue —
  and a concrete mechanism: threshold tuning per segment, tiered
  confidence scoring (auto-block / auto-allow / human review),
  active learning on analyst feedback. Your bridge: search
  ranking's precision/recall economics, where a false positive
  demotes a good result and the "analyst" is the user.
- **Real-time scoring under a hard latency budget.** Inline
  prevention is milliseconds, not 200 ms. Levers: cheap model
  first (hash lookup → light model → heavy model only on
  uncertainty), feature cost accounting (a feature that needs a
  network call is a feature you can't afford), model distillation,
  quantization, on-device inference. Walk a budget out loud.
- **Adversarial robustness.** Malware authors mutate to evade
  the classifier — the exact analogue of search spam adapting to
  your ranker. Defenses: adversarial training, feature sets that
  are expensive for the attacker to change (behavioral, not
  cosmetic), ensemble diversity, monitoring for evasion-shaped
  drift, and a human-in-the-loop verdict path (WildFire) for the
  uncertain tail.
- **Model drift and the retraining loop.** Threats evolve weekly;
  a model frozen at train time decays. Design the loop: label
  ingestion from WildFire verdicts + analyst adjudication,
  time-split evaluation, shadow deployment, canary rollout,
  rollback triggers on FP-rate alerts. The Dataford-reported
  question family (feedback loops with delayed outcomes, LLM
  drift tracking) is the same muscle.
- **Threat-intel data: labels are the product.** WildFire
  verdicts, analyst labels, sandbox traces — biased, delayed,
  sometimes wrong. Talk about label quality like a search
  relevance-labeling problem: adjudication, inter-annotator
  agreement, per-family slicing (one broken malware family hides
  inside a green pooled metric).
- **Privacy and data minimization.** Security telemetry is
  sensitive by definition. Know the stance: minimize what leaves
  the device (on-device scoring first), aggregate before central
  training, retention limits — and say it unprompted when
  designing any telemetry-fed system.

## Priority 3 — Likely system-design domains

Design in the framework from [#/ml-system-design](/ml-system-design)
— clarify, scale math, architecture, data, model, serving, eval,
failure modes. The prompt family, from REPORTED sources:

1. **Design a malware classifier (REPORTED, CleverPrep's named
   example).** The flagship. Data: file static features (hashes,
   PE headers, strings, entropy), dynamic sandbox traces
   (API calls, network, registry), reputation signals. Model:
   GBDT baseline → deep model on sequences; cost-sensitive
   thresholding. Serving: hash lookup → on-device light model →
   WildFire sandbox for unknowns. Eval: precision/recall per
   family, FP rate per million files, time-to-verdict.
2. **Design a phishing / malicious-URL classifier.** Near-twin
   of (1) with URL lexical features, page content, hosting
   reputation; inline verdict in the DNS/URL-filtering path;
   the false-positive cost is blocking a legitimate site.
3. **Real-time threat scoring for network traffic.** Streaming
   pipeline: feature extraction on flows, model scoring with a
   millisecond budget, alert aggregation to keep the SOC queue
   usable. Follow-ups: 10x traffic surge (firewall traffic
   surges are in the TechPrep-reported design list), backpressure,
   sampling under overload without losing the attack.
4. **Long-document classification at high QPS (REPORTED,
   Ratelys).** Train a binary classifier where each text can be
   thousands of lines; LLM too expensive, plain BERT can't hold
   the context, QPS very high. The graded answer: chunk +
   hierarchical encoding (segment embeddings → pooling /
   attention over segments), a distilled small model, caching
   of segment embeddings, batching; say what you lose vs the
   LLM and how you measure it. This is your strongest bridge —
   it is a retrieval/ranking-scale problem in security clothes.
5. **LLM deployment and inference optimization (REPORTED,
   Ratelys R4).** On-device SLMs (Cortex XDR 6.0's own
   direction), quantization, KV-cache management, batching,
   latency vs quality; draw the serving stack on the whiteboard.
6. **RAG for security operations (REPORTED, Dataford).** A
   retrieval pipeline over threat intel / incident data with
   hallucination controls — chunking, relevance, grounding,
   eval. Only if the round goes GenAI; the ATP team is more
   likely to stay on (1)–(4).

## Priority 4 — Project deep-dive emphasis

REPORTED PANW loops drill 1–2 resume projects hard (Ratelys R1/R3,
Jointaro HM hour, TechPrep HM screen). Your flagship is the
Coupang generative-retrieval / search-ranking work — walk it as:
problem and stakes → architecture with the data path → two hardest
decisions and what you rejected → failure story → metrics
before/after → what you'd rebuild today. Pre-answer the probes:

- Why this model family over the alternative? (Same question
  they'd ask about GBDT vs deep model for malware.)
- Where did offline gains fail to transfer online — skew,
  feedback loops, label delay? (Security's version: sandbox
  labels vs live traffic.)
- What broke at 10x? Where did the platform end and the model
  begin? Who consumed your system and how did you prioritize
  them?
- **Five numbers, memorized:** corpus/index size, peak QPS, p99
  latency and its split, one flagship offline-to-online delta,
  one cost figure. Deploy them in the design round too — they
  are also the scope evidence for Principal.

Second project, ready in 3 minutes: a Pinterest search-discovery
story — the candidate-generation / multi-source blend angle, which
maps directly onto WildFire's layered verdict pipeline
(hash → local model → sandbox).

## Recent work worth knowing

- **Cortex XDR 6.0, Oct 19, 2026 (OFFICIAL, PANW blog).**
  Cortex XDR One; small language models running on the endpoint
  for zero-day / living-off-the-land / obfuscated-script
  detection; AI-powered YARA rule management; extended on-write
  hash reputation checks; AIDR session audit trails. Know it by
  name — it is the freshest public signal of where PANW's ML is
  going, and a natural "what have you been following" answer.
- **WildFire's global verdict sharing.** One customer's unknown
  file becomes every customer's protection within seconds — the
  network-effect argument for the platform, and the reason label
  quality compounds.
- **Platformization.** Strata / Prisma / Cortex consolidation is
  the company strategy; a Principal answer that mentions
  cross-platform reuse (one model, three enforcement points)
  reads as understanding the business, not just the math.

## Practice questions

Labeled per the repo schema. REPORTED items are verbatim from
candidate reports; everything else is REPRESENTATIVE PRACTICE.

- [ ] **REPORTED — fundamentals set (InterviewQuery, Dec
  2023):** supervised vs unsupervised; overfitting (recognize +
  mitigate); how a decision tree works + where applied;
  gradient descent in optimization; precision/recall definitions
  and formulas. 60 seconds each, out loud.
- [ ] **REPORTED — code a binary classifier from a blank file
  (InterviewQuery):** implement + data loading/preprocessing in
  Python, no libraries beyond numpy/sklearn assumptions stated
  out loud. 20 minutes, narrated.
- [ ] **REPORTED — transformer knowledge (Ratelys, 2026):**
  encoder vs decoder; attention mechanism, end to end; LoRA
  principles — why low-rank updates work, where they fail.
- [ ] **REPORTED — longest continuous substring with the same
  start and end characters (Ratelys, 2026):** write it, then
  explain the code without running it. 15 minutes.
- [ ] **REPORTED — long-document binary classifier under high
  QPS (Ratelys, 2026):** thousands of lines per text, LLM too
  expensive, BERT context too short. Design it: chunking,
  hierarchical encoding, distillation, caching, batching.
- [ ] **REPRESENTATIVE PRACTICE — design a malware classifier:**
  45 minutes, out loud, whiteboard. Clarify → scale → data →
  model → serving (hash → light model → sandbox) → eval per
  family → drift/retraining loop. Name the FP cost explicitly.
- [ ] **REPRESENTATIVE PRACTICE — design a phishing-URL
  classifier:** same drill, 30 minutes; the twist is the
  inline DNS/URL-filtering latency budget and the cost of
  blocking a legitimate site.
- [ ] **REPRESENTATIVE PRACTICE — false positives:** "How would
  you reduce false positives while maintaining detection rate?"
  Answer with the analyst-queue cost + tiered confidence +
  active learning, not just threshold theory.
- [ ] **REPRESENTATIVE PRACTICE — adversarial:** "Malware authors
  adapt to your classifier. What breaks first, and what do you
  do?" Adversarial training, behavior-level features, ensemble
  diversity, evasion-drift monitoring, human verdict path.
- [ ] **REPRESENTATIVE PRACTICE — drift:** "Your model's FP rate
  doubled over a month. Walk me through the diagnosis." Label
  shift vs feature drift vs adversary adaptation; time-split
  eval; shadow/canary; rollback triggers.
- [ ] **REPRESENTATIVE PRACTICE — streaming at scale:** "Design
  real-time threat scoring for firewall traffic; now 10x the
  volume." Budget the milliseconds; sampling under overload;
  backpressure; what degrades first.
- [ ] **REPRESENTATIVE PRACTICE — LLM serving:** "How would you
  deploy and optimize LLM inference for a security product?"
  Quantization, KV cache, batching, on-device SLMs, latency vs
  quality — draw the stack.
- [ ] **REPRESENTATIVE PRACTICE — RAG for SecOps:** "Design a
  RAG pipeline over threat intel that minimizes hallucination."
  Chunking, grounding, eval, human-in-the-loop for high-stakes
  answers.
- [ ] **REPRESENTATIVE PRACTICE — behavioral (PANW's own
  words):** collaboration across teams you don't own; inclusive
  thinking in a technical decision; a disruptive-innovation bet
  you made; a production crisis you owned end to end. One STAR
  story each, 3 minutes max, ending on what changed.
- [ ] **REPRESENTATIVE PRACTICE — why cybersecurity, why PANW,
  why ATP:** 3 sentences, pulled toward the problem (adversarial
  ML at line rate, verdicts that protect every customer) — never
  a push away from search.
- [ ] **REPRESENTATIVE PRACTICE — project deep dive, timed:**
  flagship Coupang project, 12-minute version + 30-minute
  version, five numbers embedded, two rejected alternatives
  named.

## Questions to ask

For Chao Huang (HM):
1. What does ATP own end to end today — which models, which
   enforcement points — and what would this role own in its
   first two quarters?
2. How does the team split work between the inline prevention
   path and the WildFire/cloud verdict pipeline?

For the design interviewer:
1. Where does the detection stack hurt most right now —
   latency, false positives, label quality, or drift?
2. How are analyst adjudications fed back into training today
   — is there a closed active-learning loop?

For the deep-dive / LLM interviewer:
1. Where do on-device SLMs sit in the roadmap vs cloud models —
   what stays on the endpoint and why?
2. How do you evaluate a model change before it ships to every
   customer — shadow, canary, or staged rollout?

For Savion (logistics, before Monday):
1. Is there anything about the onsite format (whiteboard vs
   laptop, HackerRank link use) to confirm ahead of time?
2. What are the remaining steps and timeline after the onsite?

## 30-minute checklist — Monday morning, Dec 14

- [ ] Gym 8:00–9:30 as usual; out the door by ~11:00 — Santa
  Clara is ~20 minutes from Cupertino, check-in is 12:15 and
  arriving early is the plan, not the buffer.
- [ ] Government ID (driver license or passport) + laptop,
  charged, Python env verified offline; charger in the bag.
  HackerRank link opens: https://hr.gs/d039f68
- [ ] On paper next to you: precision / recall / accuracy
  formulas; the five fundamentals answers; the five numbers
  from your flagship project.
- [ ] One warm-up: malware-classifier design, 10 minutes out
  loud — clarify, scale, serving cascade (hash → light model →
  sandbox), FP cost, drift loop. Then stop; no cramming in the
  car.
- [ ] Lunch is provided on site — eat light before, save
  appetite; the panel runs 12:30–16:30 with no long break.
- [ ] Opening line ready: brief, warm; the search-ranking-is-
  adversarial-classification mapping in one sentence, plus
  "why cybersecurity" in three.
- [ ] Evening: write down interviewer names, the exact design
  prompt wording, and every follow-up asked, while fresh —
  they set up any next-round prep.
