# LawLingo — RAG-Powered Legal AI

> **Ask about U.S. law in plain language.**
> AI-powered answers to California tenant rights law, backed by real statutes and exact citations.

[![Live](https://img.shields.io/badge/Live-lawlingo.macrobay.kr-3b82f6?style=flat-square)](https://lawlingo.macrobay.kr)
[![Domain](https://img.shields.io/badge/Domain-Legal_Tech-8b5cf6?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Production-22c55e?style=flat-square)](#)

---

## Live Demo

🔗 **[lawlingo.macrobay.kr](https://lawlingo.macrobay.kr)**

![Hero](screenshots/hero.png)

---

## What It Does

LawLingo is a **Retrieval-Augmented Generation (RAG)** system focused on **California tenant rights law**. It lets non-lawyers ask everyday questions and get statute-backed answers with **exact code citations** — not just LLM hallucinations.

### Why It Matters
- Public law is dense, written in legalese
- LLMs alone hallucinate citations and misquote statutes
- LawLingo grounds every answer in **retrieved statutory text** and shows the references

---

## How It Works

![How it works](screenshots/how-it-works.png)

A 4-step RAG pipeline:

| # | Step | What Happens |
|---|------|--------------|
| 01 | **Ask a question** | Type in everyday language — no legal jargon needed |
| 02 | **Retrieve relevant law** | Vector search across 85 chunks from 11 California Civil Code sections |
| 03 | **Generate answer** | LLM produces a grounded response based only on retrieved text |
| 04 | **Stream with citations** | Real-time response with references to exact code sections |

### Coverage

11 California Civil Code sections indexed:

- §1940.2 — Landlord Harassment
- §1941 — Habitability
- §1941.1 — Untenantable Conditions
- §1942 — Repair & Deduct
- §1942.4 — Substandard Dwellings
- §1942.5 — Anti-Retaliation
- §1946 — Notice to Terminate
- §1946.2 — Just Cause Eviction
- §1947.12 — Rent Caps
- §1950.5 — Security Deposits
- §1954 — Landlord Entry

---

## Try It Yourself

![Try it](screenshots/try-it.png)

The live site includes a **free demo gallery** with pre-recorded questions covering:
- Deposit return timing
- Rent increase limits
- Eviction protections
- Repair rights
- Landlord entry rules
- Retaliation protection

Plus an interactive input for your own questions (rate-limited for free tier).

---

## Built With

Modern, production-grade stack:

| Layer | Tech |
|---|---|
| **AI / Orchestration** | LangChain |
| **Frontend** | Next.js (Vercel) |
| **Backend** | FastAPI (Railway) |
| **Vector Store** | ChromaDB |
| **Caching / Sessions** | Redis |
| **Auth / Rate Limiting** | JWT |

---

## Key Design Choices

- **Citation-first**: Every answer must reference retrieved statute text — no free-form generation
- **Multilingual-ready**: Question in plain English, answers grounded in U.S. statute
- **Domain-scoped**: Narrow expertise (CA tenant rights) → high accuracy
- **Disclaimer-built-in**: "This is statutory information, not legal advice"

---

## Built By

[**MACROBAY**](https://macrobay.kr) — Solo systems studio.
AI integration · RAG pipelines · Production-grade backends.

[**JuneBay**](https://github.com/JuneBay) on GitHub.

---

> Source code is private. This repo is a **public showcase** for portfolio purposes.
