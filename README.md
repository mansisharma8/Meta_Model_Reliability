#📊 ML Model Health, Experimentation & Product Analytics at Meta

This repository documents my end-to-end work as a Data Scientist on Instagram’s Relevance Foundations / ML Model Fundamentals team at Meta.
The focus of this work was ensuring reliability, correctness, and product alignment of large-scale ML ranking systems that serve billions of users daily.

The content here is intentionally written at a production, system-design, and decision-making level, rather than as isolated notebooks or toy examples.

🔍 What This Repository Covers

This repo captures how I worked across ML systems, experimentation, analytics, and cross-functional decision-making:

ML model health monitoring & regression detection

Severity incident (SEV) investigations and root-cause analysis

Experimentation (A/B testing) deep dives

Metric design and alignment (ML → product → business)

Stakeholder communication under ambiguity and pressure

All examples are privacy-safe, anonymized, and expressed via pseudocode and frameworks, not proprietary code.

🧠 Problem Space

Instagram ranking systems involve:

Multiple ML models (candidate generation, ranking, re-ranking)

Complex feature pipelines (online + offline)

Continuous experimentation

Multiple product surfaces (Reels, Stories, Feed)

Failures often do not present as clear infra errors.
Instead, they surface as subtle metric shifts that require:

Careful segmentation

Causal reasoning

Product intuition

Fast, clear communication

This repository shows how I approached those problems.

🛠 Core Areas of Work
1️⃣ ML Model Health Monitoring

Designed and operationalized monitoring frameworks to:

Detect regressions early

Identify feature drift and prediction distribution shifts

Tie ML signals to downstream engagement metrics

Outcome:
Reduced time-to-detection of model regressions by ~35%.

2️⃣ SEV (Severity Incident) Investigations

Led structured investigations into unexplained metric drops by:

Validating signal integrity

Segmenting across user, device, geo, and content dimensions

Correlating ML rollouts with product impact

Outcome:
Cut investigation time by ~40% and prevented silent regressions from scaling.

3️⃣ Experimentation & A/B Test Deep Dives

Ensured experiment results reflected true causal impact, not noise:

Checked randomization and exposure

Detected Simpson’s paradox

Interpreted metric tradeoffs holistically

Outcome:
Improved confidence in experiment decisions across ML and Product teams.

4️⃣ Metric Design & Alignment

Bridged the gap between:

ML proxy metrics

User engagement metrics

Business KPIs (retention, revenue)

Flagged misaligned incentives early and influenced metric selection.

5️⃣ Cross-Functional Collaboration

Worked closely with:

ML Engineers

Product Managers

Infrastructure teams

Senior leadership

Translated complex analyses into decision-ready summaries.


📊 Style & Philosophy

This repository emphasizes:

Frameworks over tools

Reasoning over metrics

Decision impact over statistical trivia

The goal is to demonstrate how to think and operate as a Data Scientist at scale, not just how to write queries.

👩‍💻 Intended Audience

This repo is useful for:

Hiring managers evaluating senior DS / Product Analytics candidates

Data scientists transitioning into ML-heavy product roles

Anyone interested in how ML systems are monitored and evaluated in production

⚠️ Notes on Confidentiality

No proprietary code or internal tools are shared

All examples are generalized and anonymized

Metrics, thresholds, and system names are illustrative
