# Hi, I'm Alex 👋

**Portfolio:** [alex-severino.github.io](https://alex-severino.github.io/)


**AI & ML Technical Product Lead**  
Hands-on Generative & Agentic AI · Product Strategy · Engineering Delivery · Data Platforms & APIs · London, UK

I define product and technical direction for complex software systems, lead multidisciplinary engineering delivery, and build products hands-on. My background spans AI systems, data platforms, APIs, SDKs, ad-tech infrastructure and 0-to-1 ventures.

I work directly with executive leadership on strategic investment, architecture trade-offs and commercial outcomes. I also implement, debug, test and ship software myself, using AI-assisted development where it makes sense.

My particular interest is designing and evaluating intelligent systems: retrieval, tool-using agents, verification and orchestration. I use reviewed benchmarks and held-out evaluations to determine whether added complexity earns its place in quality, latency and cost.

[Download CV (PDF)](https://alex-severino.github.io/Alex-Severino-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/alexseverinowork/)

## Index

- **[Featured projects](#featured-projects)** — [Vivian AI Research](#vivian-ai-research) · [Giclée Club MCP server](#giclee-mcp-server) · [Digitangels](#digitangels-applied-ai) · [Lovelace Brief](#lovelace-brief) · [Dvor](#dvor)
- **[More projects](#more-projects)** — [Studio Betonika](#project-studio-betonika) · [Digitangels](#project-digitangels) · [Designwise](#project-designwise) · [Not All Beige](#project-not-all-beige) · [Giclée Club](#project-giclee-club)
- **[Product strategy & technical delivery](#technical-leadership)** — [Digitangels](#leadership-digitangels) · [Studio Betonika](#leadership-studio-betonika) · [Kwalee](#leadership-kwalee) · [QRID / MultiTankcard](#leadership-multitankcard) · [Giclée Club](#leadership-giclee-club)
- **[How I build](#how-i-build)** — [Technical toolkit](#how-i-build-today) · [Platforms, data & analytics](#platforms-data-analytics) · [Earlier full-stack work](#earlier-full-stack) · [Technical product approach](#technical-product-approach)
- **[Testimonials](#testimonials)** — [Pedro Caria](#testimonial-pedro-caria) · [Jon Shaw](#testimonial-jon-shaw) · [Krishna Kotecha](#testimonial-krishna-kotecha) · [Harry Lang](#testimonial-harry-lang) · [David Giraldo](#testimonial-david-giraldo) · [Rahul Jadhav](#testimonial-rahul-jadhav) · [Alankrith Shankar (MBA)](#testimonial-alankrith-shankar-mba) · [Miguel Pinto](#testimonial-miguel-pinto) · [Jelle (Jay) Lansdaal](#testimonial-jelle-jay-lansdaal) · [Marios Theodorou](#testimonial-marios-theodorou) · [Cecilia Fadul](#testimonial-cecilia-fadul)

- **[Speaking, podcast & mentorship](#speaking)** — [BeMore](#speaking) · [Women in Games](#speaking) · [She Shapes](#speaking)

<a name="featured-projects"></a>

## 🚀 Featured projects

<a name="vivian-ai-research"></a>

### 🔬 Vivian AI Research

[Browse the experiments, benchmarks and final reports](https://github.com/alex-severino/vivian-ai-research)

Through Digitangels, I personally designed, implemented and shipped **Vivian**, Giclée Club’s AI companion for art discovery and fine-art printing, to TestFlight. Vivian extends the printing platform whose original engineering development I led. I built its hybrid semantic and BM25 retrieval, bounded tool calls, citation checks and execution traces, then ran three research experiments on when additional model calls and orchestration improve results.

- **Retrieval and reranking.** Compared keyword, semantic and hybrid retrieval, cross-encoder reranking, query rewriting and abstention policies on a human-reviewed benchmark. Reranking lifted held-out Recall@5 from 0.78 to 0.84 but roughly doubled latency and refused answerable questions, so production kept hybrid search.
- **Claim-level citation verification.** Tested whether cited passages supported individual claims, comparing a deterministic citation check, a local NLI model and an LLM judge (11/12 vs 6/12 on held-out claims). Filtering removed both unsupported units in a six-answer evaluation and also removed 9 of 24 supported units.
- **Agent orchestration.** Compared standard RAG, deterministic workflows, model-driven agents and a hybrid. All four scored 5/8 on the strict held-out rubric, with known scorer limitations. The model-driven agent cost 2.3× as much per run on average as standard RAG, so I recommended the simpler path for routine queries.

<a name="giclee-mcp-server"></a>

### 🔌 Giclée Club MCP server

[Explore the public implementation, tools and tests](https://github.com/alex-severino/gicleeclub-mcp)

I personally built and tested this Model Context Protocol server connecting AI assistants to artwork discovery, retrieval and print tooling. The desktop server exposes local file metadata validation and retrieval; the remote server exposes public gallery and print-size tools without accepting uploads or making embedding calls.

**Design principle:** deterministic checks decide, the assistant explains, and a human reviews. The implementation separates local file access from remote tools, bounds access to engine capabilities and includes runnable tests and examples.

<a name="digitangels-applied-ai"></a>

### 🧩 Digitangels: applied AI & technical delivery

**Technical Direction · Applied AI · API Integration · Hands-on Software Development**

Independent brand, design and digital product consultancy. I lead product and technical direction for clients. For Giclée Club, I extended the platform I previously led through hands-on AI development, personally building and shipping Vivian and its related tooling.

Designed, built and tested a **tool-calling AI preflight agent** using live OpenAI APIs, combining deterministic validation, evidence-based recommendations and human-review safeguards.

**[Digitangels website](https://digitangels.com)**
 
<a name="lovelace-brief"></a>

### 📡 Lovelace Brief: AI research & product intelligence

**AI Intelligence · Data Ingestion · Relevance Ranking · Expo & Supabase**

A personal intelligence app designed to track AI and ML research, emerging technologies and product developments without information overload. The current implementation collects excerpts and links from 19 public sources, ranks relevant developments and maintains a searchable archive. Weekly briefings and optional AI analysis are designed around evidence assessment, product implications and explicit spending limits.

Built with Expo, React Native, TypeScript and Supabase for iOS.

*Source repository is private.*

<a name="dvor"></a>

### 🎮 Dvor: from concept to commercial release
 
**Unity · C# · AI-Assisted Development · PC & Console**
 
An original falling-block puzzle game built through Studio Betonika, taking the product from concept to commercial release on Steam in under six months.
 
Personally built in Unity/C#, using Claude Code and Cursor to accelerate development. Owned product strategy, technical implementation, UX, testing and delivery.
 
**[Available on Steam](https://store.steampowered.com/app/4881830/Dvor/) · [Studio Betonika](https://studiobetonika.com)**
 
*Game source is private.*
 
<a name="more-projects"></a>

## 💻 More projects I've built or led
 
| Project | Description | Links |
|---|---|---|
| <a name="project-studio-betonika"></a>**Studio Betonika** | Independent game studio website with custom interactive experiences and Dvor trailer integration. | [Website](https://studiobetonika.com) · [Code](https://github.com/alex-severino/studiobetonika) |
| <a name="project-digitangels"></a>**Digitangels** | Website for an independent brand, design and digital product consultancy, built with Next.js. | [Website](https://digitangels.com) · [Code](https://github.com/alex-severino/digitangels) |
| <a name="project-designwise"></a>**Designwise** | Digital design education experience within the Digitangels platform. | [Website](https://designwise.digitangels.com) |
| <a name="project-not-all-beige"></a>**Not All Beige** | Digital presence for a London interior design practice, featuring portfolio, services and a curated colour palette. | [Website](https://notallbeige.com) · [Code](https://github.com/alex-severino/notallbeige) |
| <a name="project-giclee-club"></a>**Giclée Club** | Fine-art printing platform featuring browser-based artwork preflight, metadata validation and print-size calculations. Led development of the original product and later personally built its AI extensions through Digitangels. | [Website](https://www.gicleeclub.com) |
 
<a name="technical-leadership"></a>

## 🧠 Product strategy & technical delivery
 
<a name="leadership-digitangels"></a>

**Digitangels: Co-Founder | AI & Technical Product Advisor**  
Lead product and technical direction for clients. For Giclée Club, I extended the original platform with AI capabilities that I personally designed, implemented, tested and shipped, including Vivian and its public MCP tooling.
 
<a name="leadership-studio-betonika"></a>

**Studio Betonika: Founder, Technical Product Manager & Product Builder (2025 - 2026)**  
Directed 0-to-1 product development and owned architecture, implementation, UX and delivery, personally building and shipping Dvor through an AI-assisted development workflow.
 
<a name="leadership-kwalee"></a>

**Kwalee: Technical Product Manager — Platform Strategy & Engineering Delivery (2023 - 2025)**  
Owned product strategy and technical direction for Almada, a proprietary ad-mediation platform spanning APIs, SDKs, infrastructure and integrations across a 21-network advertising ecosystem. Led engineering delivery and strategic investment in OpenRTB, working directly with executive leadership. Controlled testing showed a 34% lift in ad revenue per daily active user; insourcing cut associated operating costs by around 66%.
 
<a name="leadership-multitankcard"></a>

**QRID / MultiTankcard: Product Manager — EV Platform Leadership (2022 - 2023)**  
Directed product development for an EV-charging platform spanning mobile applications, operational systems and third-party OCPI API integrations, leading multidisciplinary delivery and reporting to C-level leadership.
 
<a name="leadership-giclee-club"></a>

**Giclée Club: Founding Technical Product Manager — Preflight & ML Systems (2019 - 2022)**  
Defined strategy, roadmap and customer requirements for a white-label fine-art printing platform. Directed the engineering team's development and launch of the browser-based preflight engine and led engineering delivery of its automated pipeline: deterministic print checks, OpenCV image analysis and later CLIP-assisted classification, retaining human review for high-value orders.
 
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
 
---
 
📍 London, UK · [LinkedIn](https://www.linkedin.com/in/alexseverinowork/)

<a name="speaking"></a>

## 🎙️ Speaking, podcast & mentorship

- [Holistic Product Management: Thriving in Trust-Driven Ecosystems](https://www.youtube.com/watch?v=nDl8bbeWzzY) — ADPList BeMore 2024
- [Virtual Pioneers: Trailblazing Product Management in Remote Landscapes](https://www.youtube.com/watch?v=n1JqfmVju2A) — ADPList BeMore 2023
- [Mastering the Modern Workspace: Insights on Job Seeking and Remote Working](https://www.youtube.com/watch?v=rT9QHccIGQs) — Women in Games Careers Expo
- [AMA Booth: Management and Applying for Jobs](https://www.youtube.com/watch?v=biMcnjRrITQ) — Women in Games Careers Expo
- **She Shapes podcast:** [Shanda Hancock](https://open.spotify.com/episode/2MndfqToSF8zQmd6gyRlFQ) · [Parvathy Ashok](https://open.spotify.com/episode/2jsddmFjszE5hRQOCxzPj7)
- [Official speaker cards and more](https://alex-severino.github.io/#speaking) · [Mentorship testimonials](https://alex-severino.github.io/#mentorship)

<a name="testimonials"></a>

## 💬 Testimonials

Testimonials from former colleagues and leaders on LinkedIn.

<a name="testimonial-pedro-caria"></a>

### [Pedro Caria](https://www.linkedin.com/in/pedro-caria-85353913/)

CTO at Kwalee  
*November 26, 2026, Pedro was senior to Alex but didn’t manage Alex directly*

> I had the pleasure of working closely with Alex Severino during the development of a complex new mediation platform. Alex stepped into the project at a critical inflection point, the base architecture was built, and the core technology was proven, but we needed someone to establish clear product priorities and drive the platform’s development, balancing feature requirements and performance improvements across multiple teams.
>
> Alex quickly mastered the deep technical intricacies of the platform. Even more impressively, he navigated a challenging landscape of competing priorities across different internal business divisions, while simultaneously managing external vendors who needed to be persuaded to integrate with our system.
>
> Alex excelled at bridging the gap between our technical teams and our business stakeholders. He brought clarity, structure, and momentum to a high-stakes environment, ensuring everyone stayed aligned. Any organization looking for a sharp, resilient Technical Product Manager who can handle complex architectures, drive product development, and navigate delicate stakeholder dynamics would be lucky to have him.

<a name="testimonial-jon-shaw"></a>

### [Jon Shaw](https://www.linkedin.com/in/jon-s-8324b112/)

Program Manager at Kwalee  
*November 16, 2026, Jon managed Alex directly*

> I worked closely with Alex at Kwalee, where he was responsible for Almada, our in-house advertising mediation platform.
> Almada was a technically complex product involving APIs, SDKs, multiple advertising networks and numerous stakeholders across engineering and the business. Alex was instrumental in driving its development, translating commercial requirements into product decisions and working closely with engineering teams to bring it all together. 
>
> One of Alex's strengths is his ability to operate at the intersection of product, technology and business. He has a strong technical understanding, is comfortable navigating ambiguity and brings creativity and initiative to complex challenges.
>
> He's particularly well suited to environments where products need to be built from the ground up, where there isn't always a clear playbook and where ownership and independent thinking really matter.
>
> I'd happily recommend Alex for senior technical product leadership roles.

<a name="testimonial-krishna-kotecha"></a>

### [Krishna Kotecha](https://www.linkedin.com/in/krishnakotecha/)

VP of IT at Kwalee  
*November 16, 2026, Krishna was senior to Alex but didn’t manage Alex directly*

> I worked closely with Alex at Kwalee during my time as Vice President of Information Technology, particularly on technical product initiatives.
>
> Alex brings a strong mix of product thinking, technical understanding and commercial awareness. He's comfortable working through complex problems, challenging assumptions and finding practical ways forward, even when the requirements aren't entirely clear.
>
> One of his strengths is his ability to connect people across different teams. He listens, understands different perspectives and helps bridge the gap between engineering and business priorities. He shows leadership by bringing people together, building trust and helping teams move towards a shared goal, without needing to impose unnecessary processes.
>
> Alex takes ownership of his work, makes thoughtful decisions and remains open to ideas and feedback. He's approachable, creative and brings an entrepreneurial mindset to the challenges he takes on.
>
> I enjoyed working with Alex and would happily do so again.

<a name="testimonial-harry-lang"></a>

### [Harry Lang](https://www.linkedin.com/in/mrharrylang/)

VP of Marketing at Kwalee  
*December 1, 2026, Harry was senior to Alex but didn’t manage Alex directly*

> Alex was an extremely capable product manager at Kwalee while I worked there. He led product management for the Almada project, Kwalee's proprietary ad mediation platform, and managed and communicated extremely effectively. He's a thorough and personable professional.

<a name="testimonial-david-giraldo"></a>

### [David Giraldo](https://www.linkedin.com/in/david-giraldo-609682108/)

Senior Manager of Mobile SDK at Kwalee | Leading Innovation in Software Engineering | 10+ Years of Expertise  
*November 25, 2026, David worked with Alex on the same team*

> I worked with Alex on the same team at Kwalee, where he was Technical Product Manager for Almada — our in-house ad mediation platform — while I led the Mobile SDK side.
>
> Alex is the rare TPM who is genuinely technical. He didn’t just write tickets and chase status; he sat in the detail with engineering on bidding, waterfalls, second-price auctions, A/B tests, and network integrations (AdMob, Vungle, BidMachine, and others). When we were shipping bid-ad caching and tuning iOS vs Android performance, he was in the threads with clear priorities, prudent rollout decisions, and enough engineering fluency that we never wasted cycles translating product intent into implementation.
>
> What I valued most was how he drove 0→1 platform work under real commercial pressure. Almada had to earn trust against established mediators, and Alex kept the team focused on what moved fill rate, revenue, and stability — without losing sight of delivery quality. He’s collaborative, decisive when it counts, and easy to partner with across SDK, server, QA, and data.
>
> If you need a hands-on technical product leader for engineering platforms, APIs, or AI-enabled products — especially someone who can go deep with engineers and still own the product outcome — Alex is an outstanding choice. I’d gladly work with him again.

<a name="testimonial-rahul-jadhav"></a>

### [Rahul Jadhav](https://www.linkedin.com/in/rahul-jadhav/)

AI Architect | Solution Architect | Python, AWS, Microservices | AWS Certified Solutions Architect | AWS Certified Generative AI Developer | AWS Certified DevOps Professional  
*November 16, 2026, Rahul worked with Alex on the same team*

> I worked with Alex at Kwalee on our in-house strategically important platform for a game studio.
>
> Alex was good at understanding both the technical limitations of what we were building and the priorities of the business. He understood what mattered to senior management and worked with the engineering team to identify what was realistic, where we should invest our efforts and what needed to come first.
>
> He listened to engineers, understood the trade-offs and helped connect the right people to solve problems rather than relying on processes for everything. He did amazing stakeholder management for both internal and external stakeholders.
>
> I appreciated his practical approach and his ability to keep the product moving while respecting the technical realities of the project.

<a name="testimonial-alankrith-shankar-mba"></a>

### [Alankrith Shankar (MBA)](https://www.linkedin.com/in/alankrith-shankar/)

Technical Product Leader | AI, Connected Platforms, Data, APIs & Integrations | Product Strategy & Technical Delivery  
*November 16, 2026, Alankrith worked with Alex on the same team*

> I worked closely with Alex at Kwalee as we were both Technical Product Managers for our specific product portfolios. Alex was dealt a difficult hand where he had to keep up with constant advancements of Advertising Technology so that we could vertically integrate the tech stack rather than relying on expensive 3rd parties which were effectively monopolies. Alex’s ability to navigate such a high pressure and high learning curve product area was commendable. 
>
> His ability to navigate the unknowns, undertake effective discovery by visualising end to end current state processes, and linking them to the relevant data sources to bring forth evidence for the business case taught me how grounded he was. This also effectively ensured that the roadmap consistently supported commercially valuable opportunities, making effective trade-offs with senior leaders when securing investment for initiatives. 
>
> He was always someone I could rely on for guidance and mentorship regarding how to resolve product challenges. He is a team mate who I’d always work with again and his entrepreneurial nature will be an asset to any team and business.

<a name="testimonial-miguel-pinto"></a>

### [Miguel Pinto](https://www.linkedin.com/in/miguel-pinto-9a70033b0/)

Lead UX/UI Designer @ Kwalee  
*December 2, 2026, Miguel worked with Alex on the same team*

> I had the pleasure of working closely with Alex Severino, and I can state with certainty that he is an exceptional Product Manager. I always felt a strong sense of alignment with him as a UX/UI designer because he understands how to set a clear strategic direction while honoring and appreciating the design process. Above all, he has a strong sense of integrity, a strong bond with his team, and a degree of emotional intelligence that uplifts everyone around him. An exceptional colleague and professional.

<a name="testimonial-jelle-jay-lansdaal"></a>

### [Jelle (Jay) Lansdaal](https://www.linkedin.com/in/jelle-jay-lansdaal-bb3250107/)

Senior Program Manager at Microsoft  
*November 22, 2022, Jelle (Jay) worked with Alex on the same team*

> Alex is above all a wonderful person to work with, but more specifically I've been impressed with his way of staying positive and energetic while under pressure, and using this to keep a team going in what could be a stressful situation otherwise. He's able to keep multiple boats afloat with what seems like no effort, and always keeps the deliverables in mind. I would happily be part of his team again. Great manager!

<a name="testimonial-marios-theodorou"></a>

### [Marios Theodorou](https://www.linkedin.com/in/marios-theodorou-31b71a255/)

Data and BI Engineer at Kwalee  
*November 19, 2026, Marios worked with Alex on the same team*

> I worked with Alex at Kwalee, where we collaborated on Almada, our internal ad mediation platform.
>
> Alex was very good at bringing clarity and structure to a technically complex product. He took the time to understand the data, the systems involved and the needs of different teams, making sure that requirements and priorities were well understood.
>
> I particularly appreciated his approach to documentation, data tracking and communication. He was organised, thoughtful and always willing to discuss problems properly before deciding how to move forward.
>
> He understood the importance of reliable data for product decisions and worked well with both technical and business stakeholders.
>
> Alex was approachable, knowledgeable and easy to collaborate with. I enjoyed working with him and would happily do so again.

<a name="testimonial-cecilia-fadul"></a>

### [Cecilia Fadul](https://www.linkedin.com/in/ceciliafadul/)

Head of Ad Monetisation at Kwalee  
*November 16, 2026, Cecilia worked with Alex on the same team*

> I had Alex on my team as a Product Manager, working together on an in-house ad mediation platform. He brought a high level of organisation to our work and made a real effort to understand the product in depth, along with the needs of the people using it!
>
> I particularly valued the care he took to understand why something mattered before moving into solutions. This made our discussions productive as we worked together to shape priorities and connect product decisions with ad monetisation needs.
>
> He was approachable, collaborative and an absolute pleasure to have on the team!! I’d happily work with him again. :)
