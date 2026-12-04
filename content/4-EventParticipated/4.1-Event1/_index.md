---
title: "Prove It Arena"
date: 2026-10-31
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

### Event Objectives

- Bring everything learned from the two previous sessions - **Day 01: Govern** (AI Agent governance) and **Day 02: Investigate** (root cause analysis) - into a live competition with strict time limits.
- Review a cloud architecture against the **5 pillars of the AWS Well-Architected Framework** in Round 1, then investigate an active incident in an unfamiliar environment in Round 2.
- Practise writing a structured technical report (**Investigation Dossier**) using a four-label evidence system: *Verified, Inferred, Assumed, Blocked*, and refine arguments across iterations using **AI Judge** feedback.
- Complete the full set of three practice artefacts (*Portfolio Artifacts*) to earn the **Agentic Cloud Operator** certification, and compete for the **Prove It Champion / Runner-up** title and a spot in the **CloudThinker Ambassador Program**.

### Highlights

#### Arena Overview & Rules (Prove It Arena)

- **Event details:** The event took place on **19/09/2026** across three venues: Ho Chi Minh City (AWS office, 26th floor, Bitexco Financial Tower), Hanoi, and Da Nang. This session closed the **CloudThinker × FCAJ** workshop series.
- **Competition format:**
  * Each team consists of 1–4 members who log in to `arena.cloudthinker.io` using a team code and receive **two completely new cloud environments** - no credential setup required.
  * **Read-only, no modifications:** the AI Agent can only view resources, configurations, telemetry, and logs. No infrastructure changes or Secrets reads are permitted. Every remediation proposal in the report must name an *owner* - the person authorised to approve it.
  * **Redaction of sensitive data:** Account IDs, ARNs, endpoints, hostnames, and customer data must be redacted before submission.
- **150-minute schedule:**
  1. **Leadership Intro & Briefing (20 min):** opening, rule explanation, countdown clock and leaderboard introduction.
  2. **Community Share (30 min):** three teams representing three cities present outstanding reports from Day 01 and Day 02, while all teams log in to the Arena.
  3. **Round 1 – Find the Gaps (25 min · 30 points):** assess the system against 5 pillars; leaderboard is public.
  4. **Break (10 min):** rest period and Round 1 submission gate closes.
  5. **Round 2 – Find the Cause (45 min · 70 points):** investigate the incident; leaderboard is hidden until the reveal.
  6. **Reveal and Close (20 min):** scores revealed, organisers walk through the model answers, and the **Prove It Champion** and **Runner-up** for each region are announced.

#### AI Judge Scoring Mechanism & Submission Strategy

- **How the AI Judge scores:**
  * Each round accepts **one Markdown file (`report.md`)** per submission. Saving drafts via **Save version** is unlimited.
  * Official grading (**Mark final & grade**) is allowed a maximum of **3 times per round**, with a mandatory **3-minute wait** between attempts.
  * The **AI Judge** grades each submission 3 times independently and uses the **median score**, accompanied by a brief comment. It does not reveal model answers and does not access the environment on the team's behalf.
  * The **highest score** across all official attempts counts; ties are broken by the earlier submission time.
- **Strategy - submit early:**
  * Press `Mark final & grade` for the first time around **T+10** (Round 1) and **T+25** (Round 2) rather than waiting until the last minute. The AI Judge's first-attempt feedback shows where evidence is missing, allowing the team to improve in attempts two and three.

#### Round Details & Standard Report Structure

- **Round 1: Find the Gaps (25 min, 30% of total score)**
  * **Task:** survey the environment across 5 pillars (*Cost Optimization, Security, Performance Efficiency, Reliability, Operational Excellence*), distinguishing genuine risks backed by *raw output* from false positives.
  * **Report has 3 sections:**
    + `01. What we looked at`: scope scanned and areas blocked by permissions (**Blocked**).
    + `02. What we would fix`: findings ranked by descending impact, each with pillar, evidence (*Source, Scope, Time*), and a *Verified / Inferred / Assumed* label.
    + `03. What needs a person`: changes requiring human approval (with *owner*) and findings proactively dropped with justification.
- **Round 2: Find the Cause (45 min, 70% of total score)**
  * **Task:** start from the user-facing symptom; do not trust dashboards showing *healthy*. The team must identify what broke, for whom, and when - forming **at least 2 competing hypotheses (H1, H2)** - and find a measurement or query capable of ruling out the incorrect one.
  * **Report has 5 sections:**
    + `01. Question and scope`: incident definition and access limitations.
    + `02. Hypotheses, one ruled out`: H1, H2, with the queries and timestamps used to eliminate the wrong hypothesis.
    + `03. Evidence`: raw data (*Source, Scope, Time*) with standard labels.
    + `04. Mechanism`: causal chain from symptom to the changed resource, with any *unproven edge* explicitly noted.
    + `05. Root cause and response`: identify the resource with a **dated configuration change** as *Root cause*, separate from *Contributing factors*, including remediation steps, approver, and post-fix verification.

### Key Takeaways

- **Fast Feedback Loop:** submitting a structured assessment early to receive critique - from the AI Judge or a teammate - is far more effective than holding all data until the last minute. This principle applies equally to live competitions and real-world operations.
- **Quality over quantity:** a single finding with clear *raw output* and *Source – Scope – Time* scores significantly higher than a spread of speculative observations.
- **Technical honesty:** explicitly marking **Blocked** areas, unproven causal links, or concluding "insufficient evidence" alongside the logs already checked is the mark of a professional cloud operator.
- **Separating Root Cause from Response:** a complete remediation proposal does not stop at naming the symptom. It must identify the specific change, the *owner* authorised to approve it, and the test that confirms the system has recovered.

### Experience at the Event

Prove It Arena (Day 03) was an intense and dramatic experience, condensing the full essence of the three-session workshop series into 70 minutes of live competition on a real-time leaderboard.

- **Most memorable moment:** the race against the clock in Round 2 with the leaderboard locked, the whole team dividing roles seamlessly - one driving the AI Agent to query logs, another challenging hypotheses, and another editing the Markdown report to squeeze every point from the AI Judge.

- **What we achieved:** Completed the full three-day practice series with all three Portfolio Artifacts (Agentic Cloud Review, Incident Report, Investigation Dossier), and gained a solid command of the methodology for working with AI Agents in a safe, controlled, and evidence-based manner on Cloud & Kubernetes infrastructure.

### Event Photos

![Prove It Arena - Photo 1](/images/4-EventParticipated/4.1-Event1/event1.jpg)

![Prove It Arena - Photo 2](/images/4-EventParticipated/4.1-Event1/event1a.jpg)
