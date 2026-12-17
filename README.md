# Hi, I'm Alex 👋

**Technical Product Lead | AI & ML Systems**  
Hands-on Generative & Agentic AI · Technical Strategy · Engineering Leadership · Data Platforms & APIs · London, UK

I define product and technical direction for complex software systems, lead multidisciplinary engineering delivery, and build products hands-on. My background spans AI systems, data platforms, APIs, SDKs, ad-tech infrastructure and 0-to-1 ventures.

I work directly with executive leadership on strategic investment, architecture trade-offs and commercial outcomes. I also implement, debug, test and ship software myself, using AI-assisted development where it makes sense.

My particular interest is designing and evaluating intelligent systems: retrieval, tool-using agents, verification and orchestration. I use reviewed benchmarks and held-out evaluations to determine whether added complexity earns its place in quality, latency and cost.

## 🚀 Featured projects

### 🔬 Vivian AI Research

[Browse the experiments, benchmarks and final reports](https://github.com/alex-severino/vivian-ai-research)

I built **Vivian**, Giclée Club’s AI companion for art discovery and fine-art printing. It uses hybrid semantic and BM25 search, bounded tool calls, citation checks and execution traces. I used Vivian as the basis for three experiments on when extra model calls and orchestration improve results.

- **Retrieval and reranking.** Compared keyword, semantic and hybrid retrieval, cross-encoder reranking, query rewriting and abstention policies on a human-reviewed benchmark. Reranking lifted held-out Recall@5 from 0.78 to 0.84 but roughly doubled latency and refused answerable questions, so production kept hybrid search.
- **Claim-level citation verification.** Tested whether cited passages supported individual claims, comparing a deterministic citation check, a local NLI model and an LLM judge (11/12 vs 6/12 on held-out claims). Filtering removed both unsupported units in a six-answer evaluation and also removed 9 of 24 supported units.
- **Agent orchestration.** Compared standard RAG, deterministic workflows, model-driven agents and a hybrid. All four scored 5/8 on the strict held-out rubric, with known scorer limitations. The model-driven agent cost 2.3× as much per run on average as standard RAG, so I recommended the simpler path for routine queries.

### 🔌 Giclée Club MCP server

[Explore the public implementation, tools and tests](https://github.com/alex-severino/gicleeclub-mcp)

A Model Context Protocol server connecting AI assistants to artwork discovery, retrieval and print tooling. The desktop server exposes local file metadata validation and retrieval; the remote server exposes public gallery and print-size tools without accepting uploads or making embedding calls.

**Design principle:** deterministic checks decide, the assistant explains, and a human reviews. The implementation separates local file access from remote tools, bounds access to engine capabilities and includes runnable tests and examples.

### 🧩 Digitangels: product advisory & development

**Product Strategy · Agentic AI · API Integration · Digital Product Development**

Independent brand, design and digital product consultancy. I lead product and technical direction, commercial validation, implementation and delivery, including personally building and shipping software.

Designed, built and tested a **tool-calling AI preflight agent** using live OpenAI APIs, combining deterministic validation, evidence-based recommendations and human-review safeguards.

**[Digitangels website](https://digitangels.com)**
 
### 📡 Lovelace Brief: AI research & product intelligence

**AI Intelligence · Data Ingestion · Relevance Ranking · Expo & Supabase**

A personal intelligence app designed to track AI and ML research, emerging technologies and product developments without information overload. The current implementation collects excerpts and links from 19 public sources, ranks relevant developments and maintains a searchable archive. Weekly briefings and optional AI analysis are designed around evidence assessment, product implications and explicit spending limits.

Built with Expo, React Native, TypeScript and Supabase for iOS.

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
 
## 🧠 Technical product & engineering leadership
 
**Digitangels: Co-Founder & Product Advisor — AI Systems & Technical Delivery**  
Lead product and technical direction, from product discovery and commercial validation through hands-on AI and software implementation and delivery.
 
**Studio Betonika: Founder, Technical Product Manager & Product Builder (2025 - 2026)**  
Directed 0-to-1 product development and owned architecture, implementation, UX and delivery, personally building and shipping Dvor through an AI-assisted development workflow.
 
**Kwalee: Technical Product Manager — Platform & Engineering Leadership (2023 - 2025)**  
Owned product strategy and technical direction for Almada, a proprietary ad-mediation platform spanning APIs, SDKs, infrastructure and integrations across a 21-network advertising ecosystem. Led engineering delivery and strategic investment in OpenRTB, working directly with executive leadership.
 
**QRID / MultiTankcard: Product Manager — EV Platform Leadership (2022 - 2023)**  
Directed product development for an EV-charging platform spanning mobile applications, operational systems and third-party OCPI API integrations, leading multidisciplinary delivery and reporting to C-level leadership.
 
**Giclée Club: Founding Technical Product Manager — Preflight & ML Systems (2019 - 2022)**  
Owned product direction for a white-label fine-art printing platform and directed development of an automated artwork preflight pipeline: rules-based print checks, OpenCV image analysis and CLIP-assisted classification, with human review retained for high-value orders.
 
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
 
**Technical product approach:** own product direction and technical trade-offs, lead delivery with engineering, validate assumptions through experiments, and keep reliability, cost and commercial outcomes explicit.
 
I want to work on technically demanding systems where **product strategy, engineering leadership and hands-on building are integral to the role**.
 
---
 
📍 London, UK · [LinkedIn](https://www.linkedin.com/in/alexseverinowork/)
