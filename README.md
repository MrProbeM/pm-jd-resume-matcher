# PM JD–Resume Matcher — match score and skill gaps from a job description (Demo)

**Live demo:** https://mrprobem.github.io/pm-jd-resume-matcher/

Paste a product manager job description and a resume, and see — transparently —
how well they match: a weighted match score, the PM skills the JD asks for
split into *matched* and *missing*, the resume lines that already prove the
matched skills, and what to fix first.

> **Demo with sample data.** The three sample JD/resume pairs on the page are
> fictional and labelled as sample data. Anything you paste yourself is
> analysed only in your browser and never uploaded anywhere.

## The problem

Product managers apply to roles whose job descriptions ask for a specific mix —
payments, discovery, experimentation, AI, marketplaces — but most resumes are
written once and sent everywhere. The candidate cannot see which of the JD's
asks their resume already proves, which are missing, and which missing ones
matter most. Generic "ATS score" tools hide their logic and encourage keyword
stuffing.

## What the demo does

- **Transparent weighted score (0–100)** — the share of JD-asked PM skills the
  resume shows, where skills the JD repeats count more (capped, so repetition
  cannot dominate). The formula is stated on the page and visible in the source.
- **A 30-skill PM dictionary** across strategy, discovery, delivery, data,
  design, domain (payments, marketplace, credit, e-commerce), AI/ML, technical,
  growth, leadership and tools — each with real-world aliases (PRD, RICE, GTM,
  KYC, GA4…), grouped by category in the result.
- **Matched vs missing, biggest gap first** — missing skills sorted by how
  hard the JD emphasises them, so tailoring starts where it counts.
- **Evidence lines** — the actual resume lines that prove each matched skill,
  because recruiters read evidence, not keywords.
- **Experience and keyword checks** — years asked vs years stated, and the
  JD's top repeated keywords with presence/absence.
- **Honest tailoring tips** — add a missing skill only if you genuinely did
  the work, quantify impact, fix length, mirror the JD's words where true.
  The demo explicitly warns against keyword stuffing and inflating years.
- **Three labelled samples** — a strong fintech match, the same resume against
  an AI PM JD (partial), and a thin resume against a marketplace JD (weak) —
  so the score's behaviour is visible immediately.
- **Copyable summary** of score, matched and missing skills.

## How it works

**This demo:** a single self-contained `index.html` (hand-written CSS/JS, no
frameworks, no backend). Matching is a hand-built **skill dictionary +
keyword analysis** running entirely client-side; pasted text never leaves the
browser.

**Production concept:** the same product shape with semantic matching
(embeddings/LLM extraction of requirements and evidence), seniority and domain
calibration per role family, and outcome feedback from real applications —
while keeping the explanation layer (matched/missing/evidence) that makes the
score trustworthy.

## Honest limits

- This is keyword and dictionary matching, **not a trained ML model, not an
  ATS, and not a hiring prediction**. Synonyms outside the dictionary are
  missed; a skill mentioned once counts the same as deep expertise.
- The score measures *stated* overlap, not competence. A high score with thin
  evidence still fails an interview; the tips say so on the page.
- Sample JDs and resumes are fictional. No real candidate data is in this repo.

## Built by

**Yeasin Ahammed** — Product Manager (fintech & logistics), Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) ·
[GitHub](https://github.com/MrProbeM)

Part of AI Projects Week (13–19 December 2026): one AI project shipped to
GitHub every day.
