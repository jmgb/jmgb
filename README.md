# 👋 Hi, I'm Miguel

**Software engineer + MBA** building and shipping **AI-powered SaaS products end-to-end**.

[![Presupuestor](https://img.shields.io/badge/Building-presupuestor.com-blueviolet)](https://presupuestor.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Miguel_Gutiérrez--Barquín-blue)](https://www.linkedin.com/in/miguelgutierrezbarquin/)
[![PyPI](https://img.shields.io/pypi/v/neutral-llm-gateway?label=neutral-llm-gateway)](https://pypi.org/project/neutral-llm-gateway/)

**TL;DR**

- 🚀 Two exits: **PlayGiga** (acquired by **Facebook**, 2019) and co-founder of **Draftea** (sold my equity to **Sequoia Capital**).
- 🧠 Currently building and scaling **AI SaaS for the construction industry** ([Presupuestor](https://presupuestor.com/)) as a **solo founder** at [**Empresa de Uno**](https://empresadeuno.com/) — a *company of one* running on **multiple AI agents**.
- ⚡ Strong bias for shipping: idea → production fast, measured against real business KPIs, not vanity metrics.
- 🤝 Comfortable talking about both **code and unit economics** — I bridge complex technical systems, product strategy and business goals.

<img src="assets/motto-bc-animated.svg" width="100%" alt="If you want to go fast, go alone. If you want to go far, go together. If you want to go fast and far, go with agents." />

---

## 🚀 What I'm building

<table>
  <thead>
    <tr>
      <th width="24%">Product</th>
      <th>What it does</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>🧱 <a href="https://presupuestor.com/"><strong>Presupuestor</strong></a></td><td>AI that generates professional construction &amp; renovation budgets in minutes, using up-to-date market prices. Built for pros tired of quoting by hand.</td></tr>
    <tr><td>📣 <a href="https://comunicador.org/"><strong>Comunicador</strong></a></td><td>Helps organizations turn the news that matters into clear, timely social media content.</td></tr>
    <tr><td>💼 <a href="https://pymechat.com"><strong>PymeChat</strong></a></td><td>AI sales &amp; support agent for SMEs on web and WhatsApp, set up from your website URL.</td></tr>
    <tr><td>🏙️ <a href="https://licenciator.es/"><strong>Licenciator</strong></a></td><td>B2B AI for Spanish urban-planning entities (ECUs): automatic document verification, virtual assistant for license queries, and AI-drafted technical reports.</td></tr>
    <tr><td>⚖️ <a href="https://residenciafiscal.org/"><strong>Residencia Fiscal</strong></a></td><td>Experimental, open-source research tool for tax professionals, built on 106 Spanish court rulings (2015–2025) on tax residency (Art. 9 LIRPF): what evidence courts accept, what they reject and why.</td></tr>
    <tr><td>📈 <a href="https://aiship.co/"><strong>AIShip</strong></a></td><td>Financial-intelligence software that reads SEC filings and press releases in real time, for research reports and automated trading.</td></tr>
    <tr><td>🐾 <a href="https://tuli.es/"><strong>Tuli</strong></a></td><td>AI-powered pet photo service that turns your pet into a new creative adventure every week.</td></tr>
  </tbody>
</table>

---

## 🤖 How a company of one runs on agents

Systems I've designed and built to run my own products and for clients:

- **Autofix control plane** — agents that pick up production errors from Sentry across several product repos. One agent writes the fix and an independent one reviews it; both must confirm a regression test, and a fix only counts as done once it is merged and its deployment is confirmed.
- **Field inspection & AI reports** *(client project, in production)* — a mobile app that captures voice notes, photos and video on site, even offline, and drafts the inspection report in Word. Every AI-written paragraph cites its source or is left flagged for a human to complete.
- **Accounting over WhatsApp** *(in development)* — an MCP server that lets business owners query their accounting software in plain language. Any change to the data needs explicit confirmation first.

<details>
<summary><strong>Earlier AI &amp; automation work</strong></summary>

- **AI Algotrader** — trading bot that analyzes SEC filings from publicly traded companies to derive signals.
- **AI Setter Chatbot** — multichannel agent (Instagram, WhatsApp, web) that qualifies leads and automates customer engagement.
- **Outbound Email AI** — analyzes incoming email, drafts replies and automates follow-ups; improved campaign conversion by **+25%**.
- **Robo AI Caller** — voice AI for outbound & inbound calls with personalized conversations for conversion and retention.
- **Meeting Transcript Service** — listens to in-person meetings, produces a structured legally-oriented summary, collects signatures and emails the PDF to all attendees.
- **Influencer Digital Clone** — replicates an influencer's tone and knowledge to engage followers at scale, on-brand.
- **LinkedIn Automation** — Chrome extension that automates content engagement to grow visibility and reach.
- **Pet Owners Chatbot** — WhatsApp-style assistant answering pet care, behavior and lifestyle questions.

</details>

---

## 🔓 Open source

- 🧰 [**neutral-llm-gateway**](https://github.com/jmgb/llm-gateway-python) — a small, honest gateway for LLM calls in Python, [on PyPI](https://pypi.org/project/neutral-llm-gateway/). Typed contracts, thin provider adapters (OpenAI, Gemini, Groq, OpenRouter and more) and explicit accounting of retries, fallbacks, tokens and cost: unreported usage is `None`, unknown cost is never a fake `$0`, and a fallback is never silent. Extracted from the LLM plumbing behind several of my products.
- ⚖️ [**residenciafiscal**](https://github.com/jmgb/residenciafiscal) — the code and source rulings behind Residencia Fiscal. The pipeline is designed so other countries can be added by contributing their case law.

---

## 📦 Earlier projects & other launches

- 🎮 [**PlayGiga**](https://cincodias.elpais.com/cincodias/2019/12/19/companias/1576740983_574323.html) — cloud gaming platform acquired by Facebook in 2019.
- ⚽ [**Draftea**](https://www.draftea.mx/) — co-founded as a fantasy sports platform for Mexico; now a sports betting product.
- ⚡ [**RapidTicker**](https://rapidticker.com) — real-time stock alerts from SEC filings and press releases.
- 📊 [**TopInvestors**](https://topinvestors.net) — stock analysis through the lens of the top 100 market analysts.
- 🏋️ [**ReservaGym**](https://reservagym.com/) — auto-books gym classes the second slots open.
- 💬 [**Guapify**](https://guapify.netlify.app) — AI photo enhancement for dating profiles.
- 📱 [**MencantaBrand**](https://mencantabrand.com/) — started as a “Tinder for fashion” app and became a women's clothing brand.
- 🏛️ [**Nieves Calvo**](https://nievescalvo.com) — portfolio site for an architect & interior designer.

---

## 🛠️ Tech stack

**Languages** · Python · TypeScript / JavaScript · Bash

**Web** · React (SPA / PWA) · Tailwind CSS · HTML5 / CSS3 · SEO-friendly architectures

**Backend & infra** · FastAPI · PostgreSQL (Supabase) · Redis · Docker · Cloudflare Workers / Pages · Netlify

**AI & automation** · LLM agents & assistants (OpenAI, Gemini, Claude) · Claude Code & Codex · MCP servers · REST APIs / webhooks · n8n · Make

---

![If you want to go fast and far, go with agents. — Miguel Gutiérrez-Barquín, solo founder, Presupuestor](assets/motto-d2-photo.svg)

---

## 📫 Get in touch

- 👥 LinkedIn: [linkedin.com/in/miguelgutierrezbarquin](https://www.linkedin.com/in/miguelgutierrezbarquin/)
- 🧱 Building: [presupuestor.com](https://presupuestor.com/)
- 🌐 Website: [miguelgutierrezbarquin.com](https://miguelgutierrezbarquin.com/)
