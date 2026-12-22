# [Visit my full portfolio — alex-severino.github.io](https://alex-severino.github.io/)

# Alex Severino

**AI & ML Technical Product Lead**  
Product strategy · Applied AI · Engineering delivery · London, UK · B2B & B2C

### Product vision. Technical depth. Real delivery.

I define the direction of intelligent products, lead their delivery with engineering teams and build AI systems hands-on. From model evaluation and APIs to complex platforms and 0-to-1 products.

My background spans AI systems, data platforms, APIs, SDKs, ad-tech infrastructure and 0-to-1 ventures.

I work directly with executive leadership on strategic investment, architecture trade-offs and commercial outcomes. I also implement, debug, test and ship software myself, using AI-assisted development where it makes sense.

My particular interest is designing and evaluating intelligent systems: retrieval, tool-using agents, verification and orchestration. I use reviewed benchmarks and held-out evaluations to determine whether added complexity earns its place in quality, latency and cost.

**[Portfolio](https://alex-severino.github.io/) · [Download CV (PDF)](https://alex-severino.github.io/Alex-Severino-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/alexseverinowork/) · [Email](mailto:alex.severino.work@gmail.com)**

## Index

- [Vivian Labs — applied AI research](#vivian-labs)
- [Selected work](#featured-projects)
- [Services — Digitangels](#services)
- [Experience](#technical-leadership)
- [What I bring & technical toolkit](#what-i-bring)
- [Public repositories](#repositories)
- [Professional testimonials](#testimonials)
- [Mentorship](#mentorship)
- [Speaking & She Shapes podcast](#speaking)
- [Shipping log](#shipping)
- [Contact](#contact)

<a name="vivian-labs"></a>

## Vivian Labs — Applied AI research

### Three labs behind Vivian AI

Vivian is the AI companion I designed, built and shipped to TestFlight. Each lab tested one design decision with a human-reviewed benchmark, a held-out evaluation, frozen results and a public final report.

### Retrieval Lab

**Is reranking worth the latency?**

Compared keyword, semantic and hybrid retrieval, cross-encoder reranking, query rewriting and abstention policies. On the held-out evaluation, reranking improved Recall@5 but roughly doubled latency and refused answerable questions.

Held-out Recall@5 · scale 0–1:
- **Hybrid baseline:** 0.78
- **+ Reranking:** 0.84

Higher recall, approximately 2× latency; quality trade-offs observed on a small benchmark.

**Decision: Keep hybrid search for routine use.**

6 retrieval strategies · 60 reviewed questions · 144 held-out runs

[Read the final report](https://github.com/alex-severino/vivian-ai-research/blob/main/experiments/vivian-retrieval-lab/FINAL_REPORT.md)

### Claim Verification Lab

**Does a citation actually support the claim?**

Compared deterministic citation checks, a local NLI model and an LLM judge on claim support. The LLM performed better on held-out claims; an additional filtering step removed supported content as well as unsupported content.

Correct classifications · 12 held-out claims:
- **Local NLI:** 6/12
- **LLM judge:** 11/12

Filtering removed both unsupported units, but also 9 of 24 supported units, on a six-answer evaluation.

**Decision: Separate verification from destructive filtering; evaluate precision and completeness.**

56 human-approved claims · 14 source families · 12 held-out

[Read the final report](https://github.com/alex-severino/vivian-ai-research/blob/main/experiments/vivian-claim-verification-lab/FINAL_REPORT.md)

### Agentic Orchestration Lab

**When should an agent have autonomy?**

Compared standard RAG, deterministic workflows, model-driven agents and a hybrid. All four achieved 5/8 on a small held-out strict rubric; the model-driven agent used 2.3× the cost per run on average.

Mean cost per run · normalized to standard RAG:
- **Standard RAG:** 1×
- **Model-driven agent:** 2.3×

Both scored 5/8; small benchmark with known evaluator limitations. This is not a general performance claim.

**Decision: Prefer standard RAG for routine questions, reserving more complex approaches for proven incremental value.**

4 architectures · 32 reviewed questions · 152 engine runs

[Read the final report](https://github.com/alex-severino/vivian-ai-research/blob/main/experiments/vivian-agentic-orchestration-lab/FINAL_REPORT.md)

Benchmarks, review records, frozen results, source and limitations are public, and the saved results re-verify offline.

**[All three labs on GitHub](https://github.com/alex-severino/vivian-ai-research)** · [Vivian demo (video)](https://alex-severino.github.io/assets/film/vivian.mp4)

<a name="featured-projects"></a>

## Selected work — From concept to production

Practical systems, research experiments and products. My role is explicit: what I built myself and what I directed with engineering teams.

<a name="vivian-ai-research"></a>

### Vivian AI

**GENERATIVE AI · AGENTIC AI**

An evidence-grounded AI companion for art discovery and fine-art printing. Designed, implemented and shipped to TestFlight.

Through Digitangels, I built its hybrid semantic and BM25 retrieval, bounded tool calls, citation checks and execution traces. See the three research labs above.

[Research & benchmarks](https://github.com/alex-severino/vivian-ai-research) · [Product case study](https://www.digitangels.com/projects/giclee-club-vivian)

<a name="lovelace-brief"></a>

### Lovelace Brief

**AI INTELLIGENCE · MOBILE**

Built an AI research intelligence app with Expo, React Native, TypeScript and Supabase. Curates and ranks developments from 19 public sources, with briefings and explicit spending limits.

Collects excerpts and links, maintains a searchable archive, and offers weekly briefings and optional AI analysis designed around evidence assessment and product implications. Built for iOS.

[Product case study](https://www.digitangels.com/projects/lovelace-brief) · *Source private*

<a name="giclee-mcp-server"></a>

### Giclée Club MCP

**APIS · MODEL CONTEXT PROTOCOL**

Personally built and tested the public MCP implementation connecting AI assistants to artwork discovery, retrieval and print tools. Deterministic checks decide; the assistant explains; humans review.

The desktop server exposes local file metadata validation and retrieval; the remote server exposes public gallery and print-size tools without accepting uploads or making embedding calls. It separates local file access from remote tools, bounds access to engine capabilities and includes runnable tests and examples.

[Explore code and tests](https://github.com/alex-severino/gicleeclub-mcp)

<a name="project-giclee-club"></a>

### Giclée Club & Preflight

**PLATFORM · AUTOMATION · ML**

Defined product strategy and directed engineering delivery of the white-label printing platform and its Preflight engine. Preflight checks artwork in the browser, so files never leave the artist’s device. It reads file type, pixel dimensions, colour mode, bit depth and colour profile, works out print resolution for every paper size, and produces a PDF report for a printmaker’s final review.

[Visit the platform](https://www.gicleeclub.com/) · [Product case study](https://www.digitangels.com/projects/giclee-club) · [Preflight case study](https://www.gicleeclub.com/ai-preflight/documentation)

<a name="almada"></a>

### Kwalee: Almada

**AD TECH · MONETISATION PLATFORM**

Owned product strategy, roadmap and technical direction for Almada, Kwalee’s proprietary ad-mediation platform, spanning integrations with 21 ad-network partners. Managed API and SDK partnerships with Google, Meta, ByteDance, Amazon and Liftoff. Controlled testing showed a 34% lift in ad revenue per daily active user.

[Visit Kwalee](https://www.kwalee.com/) · *Internal platform*

<a name="dvor"></a>

### Dvor

**GAME DEVELOPMENT · 0-TO-1**

Personally built and shipped an original Unity/C# game using AI-assisted development, with ownership of implementation, architecture, UX and commercial delivery. Out now on Steam and coming to PS5 in 2027.

An original falling-block puzzle game. Personally built using Claude Code and Cursor to accelerate development.

[View Dvor on Steam](https://store.steampowered.com/app/4881830/Dvor/) · [Dvor case study](https://www.digitangels.com/projects/dvor) · [Trailer (video)](https://alex-severino.github.io/assets/film/dvor-site.mp4) · *Source private*

<a name="project-designwise"></a>

### Designwise

**EDUCATION · WEB DEVELOPMENT**

The educational wing of Digitangels that connects creative practice with business impact, helping individuals, teams, and organisations realise and utilise the power of design innovation. I developed the site with Next.js, React, TypeScript and Tailwind CSS, deployed on Vercel.

[Visit Designwise](https://designwise.digitangels.com) · [Designwise film](https://alex-severino.github.io/assets/film/designwise.mp4)

<a name="project-studio-betonika"></a>

### Studio Betonika

**INDIE GAME STUDIO · FOUNDER**

Founded a two-person, angel-funded indie game studio. Took Dvor from concept to commercial release in under six months, secured pre-seed funding with a working MVP and set pricing through competitor and willingness-to-pay analysis.

[Visit Studio Betonika](https://www.studiobetonika.com/) · [Studio film](https://alex-severino.github.io/assets/film/betonika.mp4)

<a name="more-projects"></a>

## 💻 More projects I've built or led
 
| Project | Description | Links |
|---|---|---|
| **Studio Betonika** | Independent game studio website with custom interactive experiences and Dvor trailer integration. | [Website](https://studiobetonika.com) · [Code](https://github.com/alex-severino/studiobetonika) |
| **Digitangels** | Website for an independent brand, design and digital product consultancy, built with Next.js. | [Website](https://digitangels.com) · [Code](https://github.com/alex-severino/digitangels) |
| **Designwise** | Digital design education experience within the Digitangels platform. | [Website](https://designwise.digitangels.com) |
| <a name="project-not-all-beige"></a>**Not All Beige** | Digital presence for a London interior design practice, featuring portfolio, services and a curated colour palette. | [Website](https://notallbeige.com) · [Code](https://github.com/alex-severino/notallbeige) |
| **Giclée Club** | Fine-art printing platform featuring browser-based artwork preflight, metadata validation and print-size calculations. Led development of the original product and later personally built its AI extensions through Digitangels. | [Website](https://www.gicleeclub.com) |

<a name="services"></a>
<a name="digitangels-applied-ai"></a>
<a name="project-digitangels"></a>

## Services — Digitangels

**Brand, product and AI advisory**

I co-founded Digitangels, a Design, Product and AI transformation advisory studio for organisations that want Design to drive growth.

We unite Brand and Digital Product into a single vision, build the systems and standards that sustain it at scale, and take products from the first decision to software people use, putting AI to work where it counts.

I lead product and technical direction for clients. I designed, built and tested a tool-calling AI preflight agent using live OpenAI APIs, combining deterministic validation, evidence-based recommendations and human-review safeguards.

**[Visit Digitangels](https://digitangels.com)** · [Brand, product and AI advisory film](https://alex-severino.github.io/assets/film/digitangels-design-centric.mp4)

<a name="technical-leadership"></a>

## Experience — Product direction, at the technical edge

From strategic investment and architecture trade-offs to hands-on delivery. I bring business, design and technology together, working directly with executives and multidisciplinary engineering teams.

<a name="leadership-digitangels"></a>

### Digitangels

**2024 — present · Co-Founder · AI & Technical Product Advisor**

Lead product and technical direction for consultancy clients. Personally designed, implemented and shipped Vivian, and built a tool-calling preflight agent and public MCP server.

*Generative AI · RAG · MCP · Product direction*

<a name="leadership-studio-betonika"></a>

### Studio Betonika

**2025 — 2026 · Founder · Technical Product Manager & Product Builder**

Took Dvor from concept to commercial release in under six months. Owned product strategy, UX, architecture, implementation, debugging and delivery.

*Unity · C# · 0-to-1 delivery*

<a name="leadership-kwalee"></a>

### Kwalee

**2023 — 2025 · Technical Product Manager · Platform Strategy & Engineering Delivery**

Owned direction of Almada, an ad-mediation platform spanning 21 network partners. Led five core engineers within a multidisciplinary group of around 20 and worked directly with C-level leadership. Controlled testing showed a 34% lift in ad revenue per daily active user, and insourcing cut associated operating costs by around 66%.

*OpenRTB · APIs/SDKs · AWS · Experimentation*

<a name="leadership-multitankcard"></a>

### MultiTankcard / QRID

**2022 — 2023 · Product Manager · EV Platform**

Directed a mobile and back-office EV charging platform, led third-party OCPI and API integrations, and reported directly to the CEO and CFO.

*EV platforms · API integrations · B2B/B2C*

<a name="leadership-giclee-club"></a>

### Giclée Club

**2019 — 2022 · Founding Technical Product Manager · Preflight & ML Systems**

Defined the original product strategy, roadmap and customer requirements for a white-label fine-art printing platform and directed engineering delivery of a browser-based artwork preflight engine, including deterministic checks, OpenCV and later CLIP-assisted classification, retaining human review for high-value orders.

*ML-enabled workflows · Web-to-print · Human review*

<a name="leadership-bltc"></a>

### British Language Training Centre

**2008 — 2018 · Product Manager · Digital Transformation & Operations**

Directed the organisation’s first digital testing capability and scaled nationwide examination delivery, supporting more than 1,000 in-person examinations per month.

*Digital transformation · Service operations*

## What I bring

- **AI & ML systems:** Generative and agentic AI, hybrid retrieval, tool calling, orchestration, verification, model evaluation, OpenCV and CLIP.
- **Product strategy:** Vision, roadmap, commercial trade-offs, investment decisions, discovery and experimental validation.
- **Technical delivery:** APIs, SDKs, OpenRTB, OCPI, AWS, PostgreSQL, Redis, Elasticsearch and data platforms.
- **Hands-on software:** TypeScript, JavaScript, React, Next.js, React Native, Expo, Node.js, Unity/C# and AI-assisted development.

**[Download CV (PDF)](https://alex-severino.github.io/Alex-Severino-CV.pdf)**

<a name="how-i-build"></a>

## ⚙️ How I build
 
<a name="how-i-build-today"></a>

**How I build today**
- **Modern web:** TypeScript, JavaScript, React, Next.js, Node.js and Tailwind CSS.
- **Mobile:** React Native and Expo, with iOS builds released through TestFlight and an API on Vercel.
- **AI agents & retrieval:** live OpenAI API integrations, multi-step tool calling, hybrid semantic and keyword (BM25) retrieval, citation checks, execution traces, evaluation suites and human-review safeguards.
- **ML models in products:** embeddings, cross-encoder reranking, NLI and LLM-as-judge verification; OpenCV and CLIP in artwork preflight. Evaluated with Recall@k, MRR, nDCG, held-out sets and human-reviewed labels.
- **AI-native development:** Claude Code, Codex and Cursor for prototyping, implementation, testing and iteration.
- **Games & interactive products:** Unity, C# and Firebase integration, from prototyping and gameplay systems through testing and commercial release.
- **Development & delivery:** Git, GitHub, Vercel, automated testing and deployment workflows.

<a name="platforms-data-analytics"></a>

**Platforms, data & analytics**
- **APIs & integrations:** REST APIs, partner SDKs, OpenRTB bidding and OCPI.
- **Infrastructure & data systems:** AWS, SQL, PostgreSQL, MongoDB, Redis and Elasticsearch.
- **Analytics & decision support:** Metabase, Looker and Tableau for data monitoring, dashboards, reporting and data-informed product decisions.

<a name="earlier-full-stack"></a>

**Earlier full-stack work (Codaisseur, 2019)**  
Angular, Vue, Node.js/Express, GraphQL and WebSockets.
 
<a name="technical-product-approach"></a>

**Technical product approach:** own product direction and technical trade-offs, lead delivery with engineering, validate assumptions through experiments, and keep reliability, cost and commercial outcomes explicit.
 
I want to work on technically demanding systems where **product strategy, technical decision-making and hands-on building are integral to the role**.

<a name="repositories"></a>

## GitHub repositories — Explore the code

Browse my public repositories, including current AI research, open-source tooling and earlier software experiments. Private product repositories aren't exposed.

**[Browse all public repositories on GitHub](https://github.com/alex-severino?tab=repositories)**

### Featured repositories

- [vivian-ai-research](https://github.com/alex-severino/vivian-ai-research) — Experiments in retrieval, citation verification, agent orchestration and evaluation.
- [gicleeclub-mcp](https://github.com/alex-severino/gicleeclub-mcp) — Tool interface for print preflight and artwork workflows.
- [digitangels](https://github.com/alex-severino/digitangels) — Product and technology consultancy site and selected work.
- [studiobetonika](https://github.com/alex-severino/studiobetonika) — Game development studio and product work.
- [notallbeige](https://github.com/alex-severino/notallbeige) — Explore the source and repository details.
- [artbritannia](https://github.com/alex-severino/artbritannia) — Explore the source and repository details.
- [alex-severino.github.io](https://github.com/alex-severino/alex-severino.github.io) — Professional portfolio and public repository catalogue
- [codaisseur-multiplayer-game](https://github.com/alex-severino/codaisseur-multiplayer-game) — Explore the source and repository details.
- [alex-severino](https://github.com/alex-severino/alex-severino) — Profile, career overview and testimonials.

<details>
<summary>Public repository catalogue (60 repositories in the portfolio snapshot)</summary>

| Repository | Language | Description |
|---|---|---|
| [alex-severino.github.io](https://github.com/alex-severino/alex-severino.github.io) | HTML | Professional portfolio and public repository catalogue |
| [vivian-ai-research](https://github.com/alex-severino/vivian-ai-research) | — |  |
| [gicleeclub-mcp](https://github.com/alex-severino/gicleeclub-mcp) | — |  |
| [notallbeige](https://github.com/alex-severino/notallbeige) | — |  |
| [alex-severino](https://github.com/alex-severino/alex-severino) | — |  |
| [codaisseur-multiplayer-game](https://github.com/alex-severino/codaisseur-multiplayer-game) | — |  |
| [artbritannia](https://github.com/alex-severino/artbritannia) | — |  |
| [studiobetonika](https://github.com/alex-severino/studiobetonika) | — |  |
| [digitangels](https://github.com/alex-severino/digitangels) | — |  |
| [giclee2](https://github.com/alex-severino/giclee2) | — |  |
| [posteress2](https://github.com/alex-severino/posteress2) | — |  |
| [giclee1](https://github.com/alex-severino/giclee1) | — |  |
| [Y](https://github.com/alex-severino/Y) | — |  |
| [angular-http](https://github.com/alex-severino/angular-http) | — |  |
| [angular-reactive-form](https://github.com/alex-severino/angular-reactive-form) | — |  |
| [angular-template-form](https://github.com/alex-severino/angular-template-form) | — |  |
| [angular-observables-operators-subjects](https://github.com/alex-severino/angular-observables-operators-subjects) | — |  |
| [angular-routing](https://github.com/alex-severino/angular-routing) | — |  |
| [angular-services-2](https://github.com/alex-severino/angular-services-2) | — |  |
| [angular-services-1](https://github.com/alex-severino/angular-services-1) | — |  |
| [angular-directives-app](https://github.com/alex-severino/angular-directives-app) | — |  |
| [supermarket-app](https://github.com/alex-severino/supermarket-app) | — |  |
| [tour-of-heroes](https://github.com/alex-severino/tour-of-heroes) | — |  |
| [7Lab-assignment-angular](https://github.com/alex-severino/7Lab-assignment-angular) | — |  |
| [first-react-native](https://github.com/alex-severino/first-react-native) | — |  |
| [to-do-list-angular](https://github.com/alex-severino/to-do-list-angular) | — |  |
| [reyen-court-client](https://github.com/alex-severino/reyen-court-client) | — |  |
| [reynen-court-server](https://github.com/alex-severino/reynen-court-server) | — |  |
| [airbnb-clone-client](https://github.com/alex-severino/airbnb-clone-client) | — |  |
| [airbnb-clone-server](https://github.com/alex-severino/airbnb-clone-server) | — |  |
| [FJ-Client](https://github.com/alex-severino/FJ-Client) | — |  |
| [FJ-Data-Fetching](https://github.com/alex-severino/FJ-Data-Fetching) | — |  |
| [game-server](https://github.com/alex-severino/game-server) | — |  |
| [game-client](https://github.com/alex-severino/game-client) | — |  |
| [FJ-Server](https://github.com/alex-severino/FJ-Server) | — |  |
| [tickets-client](https://github.com/alex-severino/tickets-client) | — |  |
| [tickets-server](https://github.com/alex-severino/tickets-server) | — |  |
| [ebay-clone](https://github.com/alex-severino/ebay-clone) | — |  |
| [typescript-api](https://github.com/alex-severino/typescript-api) | — |  |
| [twit](https://github.com/alex-severino/twit) | — |  |
| [typescript-test](https://github.com/alex-severino/typescript-test) | — |  |
| [spotify-api](https://github.com/alex-severino/spotify-api) | — |  |
| [playlists-api](https://github.com/alex-severino/playlists-api) | — |  |
| [events-app](https://github.com/alex-severino/events-app) | — |  |
| [customer-api](https://github.com/alex-severino/customer-api) | — |  |
| [dog-quiz](https://github.com/alex-severino/dog-quiz) | — |  |
| [real-estate-api](https://github.com/alex-severino/real-estate-api) | — |  |
| [homework-computers](https://github.com/alex-severino/homework-computers) | — |  |
| [photo-album](https://github.com/alex-severino/photo-album) | — |  |
| [pizza-store-react-redux](https://github.com/alex-severino/pizza-store-react-redux) | — |  |
| [redux-test](https://github.com/alex-severino/redux-test) | — |  |
| [dogslist](https://github.com/alex-severino/dogslist) | — |  |
| [scoreboard](https://github.com/alex-severino/scoreboard) | — |  |
| [my-first-react-app](https://github.com/alex-severino/my-first-react-app) | — |  |
| [ib-week1-mishmash-homework](https://github.com/alex-severino/ib-week1-mishmash-homework) | — |  |
| [farm](https://github.com/alex-severino/farm) | — |  |
| [BB-HM](https://github.com/alex-severino/BB-HM) | — |  |
| [flashcard-app](https://github.com/alex-severino/flashcard-app) | — |  |
| [todo-app](https://github.com/alex-severino/todo-app) | — |  |
| [museum-app](https://github.com/alex-severino/museum-app) | — |  |

</details>

<a name="testimonials"></a>

## Testimonials — In their words

<a name="testimonial-pedro-caria"></a>

### [Pedro Caria](https://www.linkedin.com/in/pedro-caria-85353913/)

**CTO at Kwalee**

> I had the pleasure of working closely with Alex Severino during the development of a complex new mediation platform. Alex stepped into the project at a critical inflection point, the base architecture was built, and the core technology was proven, but we needed someone to establish clear product priorities and drive the platform’s development, balancing feature requirements and performance improvements across multiple teams.
>
> Alex quickly mastered the deep technical intricacies of the platform. Even more impressively, he navigated a challenging landscape of competing priorities across different internal business divisions, while simultaneously managing external vendors who needed to be persuaded to integrate with our system.
>
> Alex excelled at bridging the gap between our technical teams and our business stakeholders. He brought clarity, structure, and momentum to a high-stakes environment, ensuring everyone stayed aligned. Any organization looking for a sharp, resilient Technical Product Manager who can handle complex architectures, drive product development, and navigate delicate stakeholder dynamics would be lucky to have him.

<a name="testimonial-david-giraldo"></a>

### [David Giraldo](https://www.linkedin.com/in/david-giraldo-609682108/)

**Senior Manager of Mobile SDK at Kwalee | Leading Innovation in Software Engineering | 10+ Years of Expertise**

> I worked with Alex on the same team at Kwalee, where he was Technical Product Manager for Almada — our in-house ad mediation platform — while I led the Mobile SDK side.
>
> Alex is the rare TPM who is genuinely technical. He didn’t just write tickets and chase status; he sat in the detail with engineering on bidding, waterfalls, second-price auctions, A/B tests, and network integrations (AdMob, Vungle, BidMachine, and others). When we were shipping bid-ad caching and tuning iOS vs Android performance, he was in the threads with clear priorities, prudent rollout decisions, and enough engineering fluency that we never wasted cycles translating product intent into implementation.
>
> What I valued most was how he drove 0→1 platform work under real commercial pressure. Almada had to earn trust against established mediators, and Alex kept the team focused on what moved fill rate, revenue, and stability — without losing sight of delivery quality. He’s collaborative, decisive when it counts, and easy to partner with across SDK, server, QA, and data.
>
> If you need a hands-on technical product leader for engineering platforms, APIs, or AI-enabled products — especially someone who can go deep with engineers and still own the product outcome — Alex is an outstanding choice. I’d gladly work with him again.

<a name="testimonial-krishna-kotecha"></a>

### [Krishna Kotecha](https://www.linkedin.com/in/krishnakotecha/)

**VP of IT at Kwalee**

> I worked closely with Alex at Kwalee during my time as Vice President of Information Technology, particularly on technical product initiatives.
>
> Alex brings a strong mix of product thinking, technical understanding and commercial awareness. He's comfortable working through complex problems, challenging assumptions and finding practical ways forward, even when the requirements aren't entirely clear.
>
> One of his strengths is his ability to connect people across different teams. He listens, understands different perspectives and helps bridge the gap between engineering and business priorities. He shows leadership by bringing people together, building trust and helping teams move towards a shared goal, without needing to impose unnecessary processes.
>
> Alex takes ownership of his work, makes thoughtful decisions and remains open to ideas and feedback. He's approachable, creative and brings an entrepreneurial mindset to the challenges he takes on.
>
> I enjoyed working with Alex and would happily do so again.

<a name="testimonial-cecilia-fadul"></a>

### [Cecilia Fadul](https://www.linkedin.com/in/ceciliafadul/)

**Head of Ad Monetisation at Kwalee**

> I had Alex on my team as a Product Manager, working together on an in-house ad mediation platform. He brought a high level of organisation to our work and made a real effort to understand the product in depth, along with the needs of the people using it!
>
> I particularly valued the care he took to understand why something mattered before moving into solutions. This made our discussions productive as we worked together to shape priorities and connect product decisions with ad monetisation needs.
>
> He was approachable, collaborative and an absolute pleasure to have on the team!! I’d happily work with him again. :)

<a name="testimonial-rahul-jadhav"></a>

### [Rahul Jadhav](https://www.linkedin.com/in/rahul-jadhav/)

**AI Architect | Solution Architect | Python, AWS, Microservices | AWS Certified Solutions Architect | AWS Certified Generative AI Developer | AWS Certified DevOps Professional**

> I worked with Alex at Kwalee on our in-house strategically important platform for a game studio.
>
> Alex was good at understanding both the technical limitations of what we were building and the priorities of the business. He understood what mattered to senior management and worked with the engineering team to identify what was realistic, where we should invest our efforts and what needed to come first.
>
> He listened to engineers, understood the trade-offs and helped connect the right people to solve problems rather than relying on processes for everything. He did amazing stakeholder management for both internal and external stakeholders.
>
> I appreciated his practical approach and his ability to keep the product moving while respecting the technical realities of the project.

<a name="testimonial-jelle-jay-lansdaal"></a>

### [Jelle (Jay) Lansdaal](https://www.linkedin.com/in/jelle-jay-lansdaal-bb3250107/)

**Senior Program Manager at Microsoft**

> Alex is above all a wonderful person to work with, but more specifically I've been impressed with his way of staying positive and energetic while under pressure, and using this to keep a team going in what could be a stressful situation otherwise. He's able to keep multiple boats afloat with what seems like no effort, and always keeps the deliverables in mind. I would happily be part of his team again. Great manager!

<a name="testimonial-harry-lang"></a>

### [Harry Lang](https://www.linkedin.com/in/mrharrylang/)

**VP of Marketing at Kwalee**

> Alex was an extremely capable product manager at Kwalee while I worked there. He led product management for the Almada project, Kwalee's proprietary ad mediation platform, and managed and communicated extremely effectively. He's a thorough and personable professional.

<a name="testimonial-jon-shaw"></a>

### [Jon Shaw](https://www.linkedin.com/in/jon-s-8324b112/)

**Program Manager at Kwalee**

> I worked closely with Alex at Kwalee, where he was responsible for Almada, our in-house advertising mediation platform. Almada was a technically complex product involving APIs, SDKs, multiple advertising networks and numerous stakeholders across engineering and the business. Alex was instrumental in driving its development, translating commercial requirements into product decisions and working closely with engineering teams to bring it all together.
>
> One of Alex's strengths is his ability to operate at the intersection of product, technology and business. He has a strong technical understanding, is comfortable navigating ambiguity and brings creativity and initiative to complex challenges.
>
> He's particularly well suited to environments where products need to be built from the ground up, where there isn't always a clear playbook and where ownership and independent thinking really matter.
>
> I'd happily recommend Alex for senior technical product leadership roles.

<a name="testimonial-alankrith-shankar-mba"></a>

### [Alankrith Shankar (MBA)](https://www.linkedin.com/in/alankrith-shankar/)

**Technical Product Leader | AI, Connected Platforms, Data, APIs & Integrations | Product Strategy & Technical Delivery**

> I worked closely with Alex at Kwalee as we were both Technical Product Managers for our specific product portfolios. Alex was dealt a difficult hand where he had to keep up with constant advancements of Advertising Technology so that we could vertically integrate the tech stack rather than relying on expensive 3rd parties which were effectively monopolies. Alex’s ability to navigate such a high pressure and high learning curve product area was commendable.
>
> His ability to navigate the unknowns, undertake effective discovery by visualising end to end current state processes, and linking them to the relevant data sources to bring forth evidence for the business case taught me how grounded he was. This also effectively ensured that the roadmap consistently supported commercially valuable opportunities, making effective trade-offs with senior leaders when securing investment for initiatives.
>
> He was always someone I could rely on for guidance and mentorship regarding how to resolve product challenges. He is a team mate who I’d always work with again and his entrepreneurial nature will be an asset to any team and business.

<a name="testimonial-marios-theodorou"></a>

### [Marios Theodorou](https://www.linkedin.com/in/marios-theodorou-31b71a255/)

**Data and BI Engineer at Kwalee**

> I worked with Alex at Kwalee, where we collaborated on Almada, our internal ad mediation platform.
>
> Alex was very good at bringing clarity and structure to a technically complex product. He took the time to understand the data, the systems involved and the needs of different teams, making sure that requirements and priorities were well understood.
>
> I particularly appreciated his approach to documentation, data tracking and communication. He was organised, thoughtful and always willing to discuss problems properly before deciding how to move forward.
>
> He understood the importance of reliable data for product decisions and worked well with both technical and business stakeholders.
>
> Alex was approachable, knowledgeable and easy to collaborate with. I enjoyed working with him and would happily do so again.

<a name="testimonial-miguel-pinto"></a>

### [Miguel Pinto](https://www.linkedin.com/in/miguel-pinto-9a70033b0/)

**Lead UX/UI Designer @ Kwalee**

> I had the pleasure of working closely with Alex Severino, and I can state with certainty that he is an exceptional Product Manager. I always felt a strong sense of alignment with him as a UX/UI designer because he understands how to set a clear strategic direction while honoring and appreciating the design process. Above all, he has a strong sense of integrity, a strong bond with his team, and a degree of emotional intelligence that uplifts everyone around him. An exceptional colleague and professional.

<a name="mentorship"></a>

## Mentorship

### Sahand Sorouri

**Product Manager**

> Alex’s adept approach to mentorship shone through as he skillfully posed insightful questions, actively listened to my concerns, and remained approachable, kind, and encouraging throughout our interaction. Despite the distance of over 5,000 kilometers, the impact of our meeting was profound. It left me feeling immensely encouraged and motivated in my job search journey. Alex’s guidance has been instrumental, and I am truly grateful for the opportunity to learn from him.

### Neha Singla

**Subject Matter Expert at Elsevier**

> I had an enriching experience with Alex as my mentor, which significantly bolstered my confidence as I embarked on the path of Product Management. His practical advice and candid sharing of professional anecdotes allowed me to deeply engage with the intricacies of this field. Beyond his technical expertise, I truly appreciated his kind and patient demeanor as a listener. I am genuinely thankful for his guidance and would enthusiastically recommend him to anyone seeking career advice.

### Dario Salina

**Frontend Developer at 24i Media**

> Transitioning from software development to product management can be daunting, but my mentoring session turned out to be a game-changer. Alex totally got where I was coming from and laid out the roadmap with clarity and empathy. He didn’t just talk theory; he shared real-life stories that made the whole product management gig seem less intimidating. Besides solid and practical tips, Alex filled me up with motivation about this new possible chapter.

### Eduard-Ernest Pastor

**Data Science & Research Consultant at King’s College & City University London**

> Wasn’t sure what to expect, but we had an impactful meeting. Alex was focused and understood my position and gave me clear, objective feedback. Alex has both expertise and clear understanding of different mentorship positions.

### Hamidreza Javadizadeh

**Senior Product Manager at TAPSI**

> Very positive, honest, and a great active listener. The whole package is exactly what you expect from a perfect mentor.

### Ajay Deepak

**Product Manager at BlockFi**

> Alex was able to give great insights for me on my queries which helped a lot and displayed his expertise as a PM.

<a name="speaking"></a>

## Speaking & podcast — Talks and conversations

Keynotes and sessions on product management, careers and remote work, and She Shapes, my podcast with women shaping the games industry.

### Women in Games Ambassador

I’m an ambassador for Women in Games, the not-for-profit working for a fairer, more inclusive games industry, and host ambassador sessions at its careers expo.

[Visit Women in Games](https://www.womeningames.org/)

### Talks, keynotes and sessions

- **[Holistic Product Management: Thriving in Trust-Driven Ecosystems](https://www.youtube.com/watch?v=nDl8bbeWzzY)** — Keynote · ADPList Be More Festival (YouTube)
- **[Virtual Pioneers: Trailblazing Product Management in Remote Landscapes](https://www.youtube.com/watch?v=n1JqfmVju2A)** — Talk · ADPList Be More Festival (YouTube)
- **[Mastering the Modern Workspace: Insights on Job Seeking and Remote Working](https://www.youtube.com/watch?v=rT9QHccIGQs)** — Session · Women in Games Careers Expo (YouTube)
- **[AMA Booth: Management and Applying for Jobs](https://www.youtube.com/watch?v=biMcnjRrITQ)** — Ambassador AMA · Women in Games Careers Expo (YouTube)

### She Shapes podcast

- **[Shanda Hancock](https://open.spotify.com/episode/2MndfqToSF8zQmd6gyRlFQ)** — Talent Sourcing Manager for North America Creative at Electronic Arts, on more than 11 years at EA and finding creative talent for its studios worldwide. (Spotify)
- **[Parvathy Ashok](https://open.spotify.com/episode/2jsddmFjszE5hRQOCxzPj7)** — On her thesis, “Broadening Perspectives: Inclusivity in Video Games”, and a more inclusive, diverse future for the games industry. (Spotify)

<a name="shipping"></a>

## Shipping log — Built and shipped

Hands-on, every week: code on GitHub and live releases on Vercel, across Vivian, Giclée Club, Lovelace Brief, Digitangels and the sites I build.

| Activity | Count |
|---|---:|
| GitHub contributions | **1,689** |
| Repositories built | **67** |
| Active days on GitHub | **263** |
| Vercel deployments in 2026 Top 3% | **1,261** |
| Requests served on Vercel | **1.1M** |

*GitHub figures from July 2018 to 17 December 2026, including contributions to private repositories. Vercel figures from Vercel’s 2026 year in review.*

<a name="contact"></a>

## Get in touch — Let's talk about what we can build

Interested in ambitious AI and ML product roles where strategy, technical judgement and delivery are central.

- **[Full portfolio](https://alex-severino.github.io/)**
- [Email Alex](mailto:alex.severino.work@gmail.com)
- [LinkedIn](https://www.linkedin.com/in/alexseverinowork/)
- [GitHub](https://github.com/alex-severino)
- [Download CV (PDF)](https://alex-severino.github.io/Alex-Severino-CV.pdf)
