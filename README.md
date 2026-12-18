# LawLingo — Multilingual, Multi-Jurisdiction Legal RAG (v3)

> **Ask about U.S. & Korean law in your own language.**
> Statute-grounded answers across two jurisdictions, in English / 한국어 / 日本語 / Español — with exact citations in the original legal text. Plus "chat with your own PDF."

[![Live](https://img.shields.io/badge/Live-lawlingo.macrobay.kr-3b82f6?style=flat-square)](https://lawlingo.macrobay.kr)
[![Languages](https://img.shields.io/badge/Languages-EN·KO·JA·ES-8b5cf6?style=flat-square)](#)
[![Jurisdictions](https://img.shields.io/badge/Jurisdictions-US·KR-0ea5e9?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Production-22c55e?style=flat-square)](#)

---

## Live Demo

🔗 **[lawlingo.macrobay.kr](https://lawlingo.macrobay.kr)**

![Hero](screenshots/hero.png)

---

## What It Does

LawLingo is a **Retrieval-Augmented Generation (RAG)** system that answers legal questions across **two jurisdictions — U.S. (California Civil Code) and Korea (주택임대차보호법)** — in the **language you ask in**, grounding every answer in **retrieved statutory text** with **exact citations in the original language**.

It runs **two modes on one engine**:

| Mode | Input | Output |
|------|-------|--------|
| **1 — Legal Q&A** | A question in EN / KO / JA / ES | Answer **in your question's language**, citing the relevant statute (e.g. `Cal. Civ. Code §1950.5`, `주택임대차보호법 제○조`), streamed token-by-token |
| **2 — Document Analysis** | Any text PDF you upload | Structured report — overview · risks · obligations · key terms |
| **⭐ Chat with your document** | Mode 2 result → "ask about this document" | Answers grounded **only** in your uploaded PDF, quoting the source sentence — any document, any language |

### Why It Matters
- Public law is dense and written in legalese — and non-English speakers are doubly shut out
- LLMs alone hallucinate citations and misquote statutes
- LawLingo grounds every answer in **retrieved statutory text**, mirrors your language, and shows the references — and refuses out-of-scope questions instead of inventing law

---

## How It Works

![How it works](screenshots/how-it-works.png)

A cross-lingual, cross-jurisdiction RAG pipeline:

| # | Step | What Happens |
|---|------|--------------|
| 01 | **Ask in any language** | EN / 한국어 / 日本語 / Español — no legal jargon needed |
| 02 | **Retrieve the right law** | Vector search over the source-language statutes of the relevant jurisdiction (US CA Civil Code · KR 주택임대차보호법) |
| 03 | **Generate, language-mirrored** | The model answers **in the language you asked**, grounded only in retrieved text |
| 04 | **Stream with original citations** | Real-time answer, citing the article in its **original** language (`§…` for US, `제…조` for KR) |

**Hallucination refusal** — out-of-scope questions return *"Not found in the provided sections"* (in the answer's language) instead of inventing law.

### Coverage

**🇺🇸 U.S. — 11 California Civil Code sections indexed:**

- §1940.2 — Landlord Harassment
- §1941 / §1941.1 — Habitability / Untenantable Conditions
- §1942 / §1942.4 — Repair & Deduct / Substandard Dwellings
- §1942.5 — Anti-Retaliation
- §1946 / §1946.2 — Notice to Terminate / Just Cause Eviction
- §1947.12 — Rent Caps
- §1950.5 — Security Deposits
- §1954 — Landlord Entry

**🇰🇷 Korea — 주택임대차보호법 (Housing Lease Protection Act)** core provisions indexed for KR-jurisdiction questions.

---

## Try It Yourself

![Try it](screenshots/try-it.png)

The live site includes a guided **demo** with sample questions (deposit timing, rent caps, eviction protection, repair rights, entry rules, retaliation), an **EN / KO / JA / ES** toggle, and a **"chat with your own PDF"** upload. Free tier is rate-limited.

---

## Built With

Modern, production-grade stack:

| Layer | Tech |
|---|---|
| **AI / Orchestration** | LangChain + OpenAI (GPT-4o) |
| **Frontend** | Next.js 16 / React 19 (Vercel) |
| **Backend** | FastAPI (Railway) |
| **Vector Store** | ChromaDB + `text-embedding-3-small` |
| **Caching / Sessions** | Redis |
| **Auth / Rate Limiting** | JWT |

---

## Key Design Choices

- **Citation-first**: every answer must reference retrieved statute text — no free-form generation
- **Truly multilingual**: ask in EN / KO / JA / ES → answer mirrors your language, citations stay in the statute's original language
- **Multi-jurisdiction**: one engine, two legal systems (US CA + KR), retrieving each in its source language
- **Generalizable RAG**: the same engine powers "chat with your own document" — not a single-domain toy
- **Hallucination refusal**: out-of-scope → "Not found", never invented law
- **Disclaimer-built-in**: "This is statutory information, not legal advice"

---

## Built By

[**MACROBAY**](https://work.macrobay.kr) — Solo systems studio.
AI integration · RAG pipelines · Production-grade backends.

[**JuneBay**](https://github.com/JuneBay) on GitHub.

---

> Source code is private. This repo is a **public showcase** for portfolio purposes.
