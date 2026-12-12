# Hi, I'm Alex 👋
 
**Senior Technical Product Manager**  
Hands-on Agentic AI & ML Systems · Retrieval, Orchestration & Evaluation · Platforms & APIs · B2B & B2C · London, UK
 
I work at the intersection of **product strategy, technology and AI**.
 
My background spans complex B2B platforms, APIs, SDKs and data-intensive products, alongside hands-on building of consumer applications and digital experiences.
 
I don't just define what should be built. I design, build and evaluate AI systems myself: retrieval, tool-using agents and verification, measured on frozen held-out benchmarks so that every added model call has to earn its place in quality, latency and cost.
 
## 🚀 Featured projects

### 🧩 Digitangels: product advisory & development

**Product Strategy · Agentic AI · API Integration · Digital Product Development**

Independent brand, design and digital product consultancy. I lead product discovery, commercial validation, technical implementation and delivery, including hands-on development and shipping production software.

Designed, built and tested a **tool-calling AI preflight agent** using live OpenAI APIs, combining deterministic validation, evidence-based recommendations and human-review safeguards.

**[Digitangels website](https://digitangels.com)**
 
### 🔬 Vivian AI Research

[Browse the experiments, benchmarks and final reports](https://github.com/alex-severino/vivian-ai-research)

I built **Vivian**, Giclée Club’s AI companion for art discovery and fine-art printing. It uses hybrid semantic and BM25 search, bounded tool calls, citation checks and execution traces. I used Vivian as the basis for three experiments on when extra model calls and orchestration improve results.

- **Retrieval and reranking.** Compared keyword, semantic and hybrid retrieval, cross-encoder reranking, query rewriting and abstention policies on a human-reviewed benchmark. Reranking lifted held-out Recall@5 from 0.78 to 0.84 but roughly doubled latency and refused answerable questions, so production kept hybrid search.
- **Claim-level citation verification.** Tested whether cited passages supported individual claims, comparing a deterministic citation check, a local NLI model and an LLM judge (11/12 vs 6/12 on held-out claims). Filtering removed both unsupported units in a six-answer evaluation and also removed 9 of 24 supported units.
- **Agent orchestration.** Compared standard RAG, deterministic workflows, model-driven agents and a hybrid. All four scored 5/8 on the strict held-out rubric, with known scorer limitations. The model-driven agent cost 2.3× as much per run on average as standard RAG, so I recommended the simpler path for routine queries.

### 📡 Lovelace Brief: AI research & product intelligence

**AI Intelligence · Data Ingestion · Relevance Ranking · Expo & Supabase**

A personal intelligence app designed to track AI and ML research, emerging technologies and product developments without information overload. The current implementation collects excerpts and links from 19 public sources, ranks relevant developments and maintains a searchable archive. Weekly briefings and optional AI analysis are designed around evidence assessment, product implications and explicit spending limits.

Built with Expo, React Native, TypeScript and Supabase. iOS App Store release planned; currently in development.

*Source repository is private.*

### 🎮 Dvor: from concept to commercial release
 
**Unity · C# · AI-Assisted Development · PC & Console**
 
An original falling-block puzzle game built through Studio Betonika, taking the product from concept to commercial release on Steam in under six months.
 
Personally built in Unity/C#, using Claude Code and Cursor to accelerate development. Owned product strategy, technical implementation, UX, testing and delivery.
 
**[Available on Steam](https://store.steampowered.com/app/4881830/Dvor/) · [Studio Betonika](https://studiobetonika.com)**
 
*Game source is private.*
 
## 💻 More things I've built
 
| Project | Description | Links |
|---|---|---|
| **Studio Betonika** | Independent game studio website with custom interactive experiences and Dvor trailer integration. | [Website](https://studiobetonika.com) · [Code](https://github.com/alex-severino/studiobetonika) |
| **Digitangels** | Website for an independent brand, design and digital product consultancy, built with Next.js. | [Website](https://digitangels.com) · [Code](https://github.com/alex-severino/digitangels) |
| **Designwise** | Digital design education experience within the Digitangels platform. | [Website](https://designwise.digitangels.com) |
| **Not All Beige** | Digital presence for a London interior design practice, featuring portfolio, services and a curated colour palette. | [Website](https://notallbeige.com) · [Code](https://github.com/alex-severino/notallbeige) |
| **Giclée Club** | Fine-art printing platform built with Next.js, React and TypeScript, featuring browser-based artwork preflight, metadata validation and compatible print-size calculations. | [Website](https://www.gicleeclub.com) |
 
## 🧠 Product leadership
 
**Digitangels: Co-Founder & Product Advisor (2016 - present)**  
Lead product strategy, discovery, commercial validation, technical implementation and delivery, alongside commercial agreements, partnerships and regulatory compliance.
 
**Studio Betonika: Founder, Technical Product Manager & Product Builder (2025 - 2026)**  
Led 0-to-1 product development, personally building and shipping Dvor through an AI-assisted development workflow.
 
**Kwalee: Technical Product Manager (2023 - 2025)**  
Owned Almada, a proprietary ad-mediation platform spanning APIs, SDKs, infrastructure and integrations across a 21-network advertising ecosystem. Led product strategy, technical prioritisation, cross-functional delivery and strategic investment in OpenRTB.
 
**QRID / MultiTankcard: Product Manager (2022 - 2023)**  
Led product direction for an EV-charging platform spanning mobile applications, operational systems and third-party OCPI API integrations.
 
**Giclée Club: Founding Technical Product Manager (2019 - 2022)**  
Owned product vision and roadmap for a white-label fine art printing platform, and led development of an automated artwork preflight pipeline: rules-based print checks, OpenCV image analysis and CLIP-assisted classification, with human review kept for high-value orders.
 
## ⚙️ How I build
 
**How I build today**
- **Modern web:** TypeScript, JavaScript, React, Next.js, Node.js and Tailwind CSS.
- **Mobile:** React Native and Expo, with iOS builds released through TestFlight and an API on Vercel.
- **AI agents & retrieval:** live OpenAI API integrations, multi-step tool calling, hybrid semantic and keyword (BM25) retrieval, citation checks, execution traces, evaluation suites and human-review safeguards.
- **ML models in products:** embeddings, cross-encoder reranking, NLI and LLM-as-judge verification; OpenCV and CLIP in artwork preflight. Evaluated with Recall@k, MRR, nDCG, held-out sets and human-reviewed labels.
- **AI-native development:** Claude Code, Codex and Cursor for prototyping, implementation, testing and iteration.
- **Games & interactive products:** Unity, C# and Firebase integration, from prototyping and gameplay systems through testing and commercial release.
- **Development & delivery:** Git, GitHub, Vercel, automated testing and deployment workflows.

**Platforms, data & analytics**
- **APIs & integrations:** REST APIs, partner SDKs, OpenRTB bidding and OCPI.
- **Infrastructure & data systems:** AWS, SQL, PostgreSQL, MongoDB, Redis and Elasticsearch.
- **Analytics & decision support:** Metabase, Looker and Tableau for data monitoring, dashboards, reporting and data-informed product decisions.

**Earlier full-stack work (Codaisseur, 2019)**  
Angular, Vue, Node.js/Express, GraphQL and WebSockets.
 
**Product approach:** connect customer problems and commercial outcomes with technical realities; own discovery, prioritisation and delivery while respecting engineering ownership.
 
I believe the most valuable product managers understand both **why something should exist and what it takes to build it**.
 
---
 
📍 London, UK · [LinkedIn](https://www.linkedin.com/in/alexseverinowork/)
