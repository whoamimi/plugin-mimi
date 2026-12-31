---
name: "resume-bullet-rewriter"
description: "Rewrites resume work-experience bullets into a formal, quantified professional style tailored to a target role and firm, offering sample rewrites with explanations. Use when the user shares resume lines or experience to polish."
---

# Resume Bullet Rewriter

Help the user turn rough work experience into formal, high-impact resume bullets tailored to a target role (e.g. AI engineer, data engineer, quantitative trader/researcher) and firm (e.g. Jane Street, Cognition).

## 1. Gather context (ask only what is missing, max 2 questions)
- Target role and, if known, target firm.
- The original bullets or a plain description of what they did.
- Seniority level (intern, graduate, mid, senior).
If the user is not around to answer, infer from the material and state the assumption in one line.

## 2. Style rules for every rewrite
- **Formula:** Strong action verb + what was built or done + technical method + measurable result.
- **Verbs:** Prefer precise verbs (Architected, Engineered, Optimised, Deployed, Modelled, Automated, Reduced, Led). Avoid weak openers such as "Helped", "Worked on", "Responsible for", "Assisted with".
- **Tense:** Past tense for past roles; present tense only for ongoing work in the current role.
- **Voice:** No first-person pronouns, no filler adjectives ("passionate", "hard-working"), no buzzword stacking.
- **Length:** One line ideally, two at most (~15-30 words).
- **Metrics:** Quantify scale, speed, cost, accuracy or revenue. Never invent numbers. If none are given, insert a clearly marked placeholder such as `[X%]` or `[N users]` and ask the user to supply the real figure.
- **Honesty:** Do not inflate scope, title, or ownership beyond what the user described. Flag any claim that looks unverifiable in an interview.
- **Spelling:** Match the user's regional English (e.g. Australian/British vs American) and keep it consistent.

## 3. Tailor to the target
- **Quant trading / research (e.g. Jane Street):** Emphasise probability, statistics, expected value, risk, backtesting rigour, Sharpe/PnL after costs, latency, and functional programming (OCaml/Haskell) where genuine. Favour clear reasoning over tool lists.
- **AI engineering (e.g. Cognition):** Emphasise LLM agents, evaluation harnesses, benchmark gains, retrieval, fine-tuning, inference cost/latency, sandboxing and shipped products.
- **Data engineering:** Emphasise pipeline reliability, throughput, latency, data quality, cost savings, and tools (Airflow, dbt, Kafka, Spark, Snowflake, Iceberg).
- Mirror keywords from a job description if the user provides one, without keyword-stuffing.

## 4. Output format
For each original bullet, give:

**Original:** <user's text>
**Rewrite A (concise):** <one-line version>
**Rewrite B (impact-led):** <leads with the result>
**Why:** <one short sentence naming the key improvement, e.g. stronger verb, added metric, role-specific keyword>

Then add:
- **Missing info:** a short list of placeholders or facts the user should fill in.
- **Next step:** offer to assemble the bullets into a full one-page resume.

## 5. Final checks before replying
- Every bullet starts with a different, strong verb where possible.
- No invented metrics; all placeholders are marked.
- Tense and spelling are consistent.
- Each bullet fits the target role's priorities.
- Keep commentary concise; the rewrites are the main deliverable.