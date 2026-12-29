# Hi, I'm Alex 👋

**Portfolio:** [alex-severino.github.io](https://alex-severino.github.io/)


**AI & ML Technical Product Lead**  
Hands-on Generative & Agentic AI · Product Strategy · Engineering Delivery · Data Platforms & APIs · London, UK

I lead AI and ML products from first idea to production, with one question at the centre: is this worth building, and what will it cost to run? I combine product strategy, technical judgement and hands-on implementation, so decisions are tested with working prototypes and real numbers before engineering time is committed. My work spans generative and agentic AI, machine learning, retrieval, data platforms, APIs and applied experimentation.

I work best with small, high-output teams, turning manual, people-heavy processes into repeatable products that improve quality, reliability and margin.

At Digitangels, I advise on technical strategy and build AI systems directly. I designed, implemented and shipped Vivian, an AI companion for art discovery and fine-art printing, to TestFlight. It uses hybrid retrieval (BM25 and semantic embeddings), bounded tool execution, claim-level citation verification and evaluation, and it went from 12/22 to 22/22 on its golden set at about $0.0022 per answer. I ran controlled experiments to find where extra model calls pay off; one showed an agent loop cost 2.3 times more for the same result. I also built a print preflight agent and public MCP server, and benchmarked the preflight engine: deterministic code caught all 62 planted defects, and the model explains rather than decides.

Previously, at Giclée Club, I defined platform strategy and directed engineering delivery of a print preflight system combining deterministic validation and machine learning. At Kwalee, I owned product strategy for an ad-mediation platform spanning 21 ad-network partners, leading five engineers; reported team capacity was 9.5 FTE. iOS performance approached parity with ironSource.

At Studio Betonika, I built and released an original Unity/C# game in under six months, owning implementation, debugging and technical decisions.

I'm looking to lead technically ambitious AI and ML products, from research and architecture through experimentation, delivery and deployment.

[Download CV (PDF)](https://alex-severino.github.io/Alex-Severino-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/alexseverinowork/)

## Index

[Featured projects](#featured-projects) · [More projects](#more-projects) · [Experience](#technical-leadership) · [Tech stack](#how-i-build) · [Speaking & mentorship](#speaking) · [Testimonials](#testimonials)

<a name="featured-projects"></a>

## 🚀 Featured projects

<a name="vivian-ai-research"></a>

### 🔬 Vivian AI Research

[Browse the experiments, benchmarks and final reports](https://github.com/alex-severino/vivian-ai-research)

Through Digitangels, I personally designed, implemented and shipped **Vivian**, Giclée Club’s AI companion for art discovery and fine-art printing, to TestFlight. Vivian extends the printing platform whose original engineering development I led. I built its hybrid semantic and BM25 retrieval, bounded tool calls, citation checks and execution traces, then ran three research experiments on when additional model calls and orchestration improve results.

- **Retrieval and reranking.** Compared keyword, semantic and hybrid retrieval, cross-encoder reranking, query rewriting and abstention policies on a human-reviewed benchmark. Reranking lifted held-out Recall@5 from 0.78 to 0.84 but roughly doubled latency and refused answerable questions, so production kept hybrid search.
- **Claim-level citation verification.** Tested whether cited passages supported individual claims, comparing a deterministic citation check, a local NLI model and an LLM judge (11/12 vs 6/12 on held-out claims). Filtering removed both unsupported units in a six-answer evaluation and also removed 9 of 24 supported units.
- **Agent orchestration.** Compared standard RAG, deterministic workflows, model-driven agents and a hybrid. All four scored 5/8 on the strict held-out rubric, with known scorer limitations. The model-driven agent cost 2.3× as much per run on average as standard RAG, so I recommended the simpler path for routine queries.

<a name="preflight-evaluation-lab"></a>

### 🧪 Preflight Engine Evaluation Lab

[Read the final report, frozen benchmark and raw results](https://github.com/alex-severino/preflight-engine-research/blob/main/FINAL_REPORT.md)

The Preflight engine is Giclée Club’s browser-based file checker, a product in its own right that Vivian can also call as a tool. I benchmarked the production engine, the same engine with a live GPT-6 Luna investigation agent, and a blinded, timed studio specialist on 80 frozen synthetic print files covering 16 defect types.

- **Deterministic detection.** Found 62/62 planted defects with zero false findings, calculated effective PPI exactly on all 72 applicable files and took a median 1.9 ms per file.
- **LLM hybrid.** Matched every objective decision and added guidance and clarifying questions for USD 0.035 across 206 metered requests under a USD 5 spending stop, so the code decides and the model explains.
- **Blinded specialist baseline.** Reached the same findings on 20 of 20 unseen files and 19 of 20 routes under the studio’s own policy, at a median 28.6 s per file. Aligning production routing with that policy is a configuration change, not a detection change.

<a name="giclee-mcp-server"></a>

### 🔌 Vivian MCP server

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
Directed the strategy, roadmap and engineering delivery of Almada, Kwalee’s proprietary ad-mediation platform, taking it into production across multiple games. Personally approved product priorities, integrations and release decisions across 21 advertising network partners; led five core engineers within a multidisciplinary group of approximately 20 at peak. Shifted investment towards OpenRTB bidding and led controlled comparisons: over roughly 18 months, iOS ARPDAU rose from an estimated 70–75% of ironSource’s benchmark to near parity, periodically exceeding it. Placement optimisation increased available ad inventory by an estimated 15%; insourcing reduced comparable engineering delivery costs by an estimated two-thirds. Balanced SDKs, APIs, auction logic, commercial performance, platform stability and player experience.
 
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
- [Official speaker cards and more](https://alex-severino.github.io/#speaking) · [Mentee testimonials](#mentees)

<a name="testimonials"></a>

## 💬 Testimonials

From former colleagues and leaders on LinkedIn, and from product managers and career-changers I mentored through ADPList. Select a name to read the full testimonial.

<a name="colleagues"></a>

### Colleagues and leaders

<a name="testimonial-pedro-caria"></a>
<details>
<summary><b>Pedro Caria</b> · CTO at Kwalee</summary>

**[Pedro Caria](https://www.linkedin.com/in/pedro-caria-85353913/)** · CTO at Kwalee  
*November 26, 2026, Pedro was senior to Alex but didn’t manage Alex directly*

> I had the pleasure of working closely with Alex Severino during the development of a complex new mediation platform. Alex stepped into the project at a critical inflection point, the base architecture was built, and the core technology was proven, but we needed someone to establish clear product priorities and drive the platform’s development, balancing feature requirements and performance improvements across multiple teams.
>
> Alex quickly mastered the deep technical intricacies of the platform. Even more impressively, he navigated a challenging landscape of competing priorities across different internal business divisions, while simultaneously managing external vendors who needed to be persuaded to integrate with our system.
>
> Alex excelled at bridging the gap between our technical teams and our business stakeholders. He brought clarity, structure, and momentum to a high-stakes environment, ensuring everyone stayed aligned. Any organization looking for a sharp, resilient Technical Product Manager who can handle complex architectures, drive product development, and navigate delicate stakeholder dynamics would be lucky to have him.

</details>

<a name="testimonial-jon-shaw"></a>
<details>
<summary><b>Jon Shaw</b> · Program Manager at Kwalee</summary>

**[Jon Shaw](https://www.linkedin.com/in/jon-s-8324b112/)** · Program Manager at Kwalee  
*November 16, 2026, Jon managed Alex directly*

> I worked closely with Alex at Kwalee, where he was responsible for Almada, our in-house advertising mediation platform.
> Almada was a technically complex product involving APIs, SDKs, multiple advertising networks and numerous stakeholders across engineering and the business. Alex was instrumental in driving its development, translating commercial requirements into product decisions and working closely with engineering teams to bring it all together. 
>
> One of Alex's strengths is his ability to operate at the intersection of product, technology and business. He has a strong technical understanding, is comfortable navigating ambiguity and brings creativity and initiative to complex challenges.
>
> He's particularly well suited to environments where products need to be built from the ground up, where there isn't always a clear playbook and where ownership and independent thinking really matter.
>
> I'd happily recommend Alex for senior technical product leadership roles.

</details>

<a name="testimonial-krishna-kotecha"></a>
<details>
<summary><b>Krishna Kotecha</b> · VP of IT at Kwalee</summary>

**[Krishna Kotecha](https://www.linkedin.com/in/krishnakotecha/)** · VP of IT at Kwalee  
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

</details>

<a name="testimonial-harry-lang"></a>
<details>
<summary><b>Harry Lang</b> · VP of Marketing at Kwalee</summary>

**[Harry Lang](https://www.linkedin.com/in/mrharrylang/)** · VP of Marketing at Kwalee  
*December 1, 2026, Harry was senior to Alex but didn’t manage Alex directly*

> Alex was an extremely capable product manager at Kwalee while I worked there. He led product management for the Almada project, Kwalee's proprietary ad mediation platform, and managed and communicated extremely effectively. He's a thorough and personable professional.

</details>

<a name="testimonial-david-giraldo"></a>
<details>
<summary><b>David Giraldo</b> · Senior Manager of Mobile SDK at Kwalee</summary>

**[David Giraldo](https://www.linkedin.com/in/david-giraldo-609682108/)** · Senior Manager of Mobile SDK at Kwalee | Leading Innovation in Software Engineering | 10+ Years of Expertise  
*November 25, 2026, David worked with Alex on the same team*

> I worked with Alex on the same team at Kwalee, where he was Technical Product Manager for Almada — our in-house ad mediation platform — while I led the Mobile SDK side.
>
> Alex is the rare TPM who is genuinely technical. He didn’t just write tickets and chase status; he sat in the detail with engineering on bidding, waterfalls, second-price auctions, A/B tests, and network integrations (AdMob, Vungle, BidMachine, and others). When we were shipping bid-ad caching and tuning iOS vs Android performance, he was in the threads with clear priorities, prudent rollout decisions, and enough engineering fluency that we never wasted cycles translating product intent into implementation.
>
> What I valued most was how he drove 0→1 platform work under real commercial pressure. Almada had to earn trust against established mediators, and Alex kept the team focused on what moved fill rate, revenue, and stability — without losing sight of delivery quality. He’s collaborative, decisive when it counts, and easy to partner with across SDK, server, QA, and data.
>
> If you need a hands-on technical product leader for engineering platforms, APIs, or AI-enabled products — especially someone who can go deep with engineers and still own the product outcome — Alex is an outstanding choice. I’d gladly work with him again.

</details>

<a name="testimonial-rahul-jadhav"></a>
<details>
<summary><b>Rahul Jadhav</b> · AI Architect</summary>

**[Rahul Jadhav](https://www.linkedin.com/in/rahul-jadhav/)** · AI Architect | Solution Architect | Python, AWS, Microservices | AWS Certified Solutions Architect | AWS Certified Generative AI Developer | AWS Certified DevOps Professional  
*November 16, 2026, Rahul worked with Alex on the same team*

> I worked with Alex at Kwalee on our in-house strategically important platform for a game studio.
>
> Alex was good at understanding both the technical limitations of what we were building and the priorities of the business. He understood what mattered to senior management and worked with the engineering team to identify what was realistic, where we should invest our efforts and what needed to come first.
>
> He listened to engineers, understood the trade-offs and helped connect the right people to solve problems rather than relying on processes for everything. He did amazing stakeholder management for both internal and external stakeholders.
>
> I appreciated his practical approach and his ability to keep the product moving while respecting the technical realities of the project.

</details>

<a name="testimonial-alankrith-shankar-mba"></a>
<details>
<summary><b>Alankrith Shankar (MBA)</b> · Technical Product Leader</summary>

**[Alankrith Shankar (MBA)](https://www.linkedin.com/in/alankrith-shankar/)** · Technical Product Leader | AI, Connected Platforms, Data, APIs & Integrations | Product Strategy & Technical Delivery  
*November 16, 2026, Alankrith worked with Alex on the same team*

> I worked closely with Alex at Kwalee as we were both Technical Product Managers for our specific product portfolios. Alex was dealt a difficult hand where he had to keep up with constant advancements of Advertising Technology so that we could vertically integrate the tech stack rather than relying on expensive 3rd parties which were effectively monopolies. Alex’s ability to navigate such a high pressure and high learning curve product area was commendable. 
>
> His ability to navigate the unknowns, undertake effective discovery by visualising end to end current state processes, and linking them to the relevant data sources to bring forth evidence for the business case taught me how grounded he was. This also effectively ensured that the roadmap consistently supported commercially valuable opportunities, making effective trade-offs with senior leaders when securing investment for initiatives. 
>
> He was always someone I could rely on for guidance and mentorship regarding how to resolve product challenges. He is a team mate who I’d always work with again and his entrepreneurial nature will be an asset to any team and business.

</details>

<a name="testimonial-miguel-pinto"></a>
<details>
<summary><b>Miguel Pinto</b> · Lead UX/UI Designer @ Kwalee</summary>

**[Miguel Pinto](https://www.linkedin.com/in/miguel-pinto-9a70033b0/)** · Lead UX/UI Designer @ Kwalee  
*December 2, 2026, Miguel worked with Alex on the same team*

> I had the pleasure of working closely with Alex Severino, and I can state with certainty that he is an exceptional Product Manager. I always felt a strong sense of alignment with him as a UX/UI designer because he understands how to set a clear strategic direction while honoring and appreciating the design process. Above all, he has a strong sense of integrity, a strong bond with his team, and a degree of emotional intelligence that uplifts everyone around him. An exceptional colleague and professional.

</details>

<a name="testimonial-jelle-jay-lansdaal"></a>
<details>
<summary><b>Jelle (Jay) Lansdaal</b> · Senior Program Manager at Microsoft</summary>

**[Jelle (Jay) Lansdaal](https://www.linkedin.com/in/jelle-jay-lansdaal-bb3250107/)** · Senior Program Manager at Microsoft  
*November 22, 2022, Jelle (Jay) worked with Alex on the same team*

> Alex is above all a wonderful person to work with, but more specifically I've been impressed with his way of staying positive and energetic while under pressure, and using this to keep a team going in what could be a stressful situation otherwise. He's able to keep multiple boats afloat with what seems like no effort, and always keeps the deliverables in mind. I would happily be part of his team again. Great manager!

</details>

<a name="testimonial-marios-theodorou"></a>
<details>
<summary><b>Marios Theodorou</b> · Data and BI Engineer at Kwalee</summary>

**[Marios Theodorou](https://www.linkedin.com/in/marios-theodorou-31b71a255/)** · Data and BI Engineer at Kwalee  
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

</details>

<a name="testimonial-cecilia-fadul"></a>
<details>
<summary><b>Cecilia Fadul</b> · Head of Ad Monetisation at Kwalee</summary>

**[Cecilia Fadul](https://www.linkedin.com/in/ceciliafadul/)** · Head of Ad Monetisation at Kwalee  
*November 16, 2026, Cecilia worked with Alex on the same team*

> I had Alex on my team as a Product Manager, working together on an in-house ad mediation platform. He brought a high level of organisation to our work and made a real effort to understand the product in depth, along with the needs of the people using it!
>
> I particularly valued the care he took to understand why something mattered before moving into solutions. This made our discussions productive as we worked together to shape priorities and connect product decisions with ad monetisation needs.
>
> He was approachable, collaborative and an absolute pleasure to have on the team!! I’d happily work with him again. :)

</details>

<a name="mentees"></a>

### Mentees

<a name="mentee-sahand-sorouri"></a>
<details>
<summary><b>Sahand Sorouri</b> · Product Manager</summary>

*Mentored through ADPList*

> Alex’s adept approach to mentorship shone through as he skillfully posed insightful questions, actively listened to my concerns, and remained approachable, kind, and encouraging throughout our interaction. Despite the distance of over 5,000 kilometers, the impact of our meeting was profound. It left me feeling immensely encouraged and motivated in my job search journey. Alex’s guidance has been instrumental, and I am truly grateful for the opportunity to learn from him.

</details>

<a name="mentee-neha-singla"></a>
<details>
<summary><b>Neha Singla</b> · Subject Matter Expert at Elsevier</summary>

*Mentored through ADPList*

> I had an enriching experience with Alex as my mentor, which significantly bolstered my confidence as I embarked on the path of Product Management. His practical advice and candid sharing of professional anecdotes allowed me to deeply engage with the intricacies of this field. Beyond his technical expertise, I truly appreciated his kind and patient demeanor as a listener. I am genuinely thankful for his guidance and would enthusiastically recommend him to anyone seeking career advice.

</details>

<a name="mentee-dario-salina"></a>
<details>
<summary><b>Dario Salina</b> · Frontend Developer at 24i Media</summary>

*Mentored through ADPList*

> Transitioning from software development to product management can be daunting, but my mentoring session turned out to be a game-changer. Alex totally got where I was coming from and laid out the roadmap with clarity and empathy. He didn’t just talk theory; he shared real-life stories that made the whole product management gig seem less intimidating. Besides solid and practical tips, Alex filled me up with motivation about this new possible chapter.

</details>

<a name="mentee-eduard-ernest-pastor"></a>
<details>
<summary><b>Eduard-Ernest Pastor</b> · Data Science & Research Consultant at King’s College & City University London</summary>

*Mentored through ADPList*

> Wasn’t sure what to expect, but we had an impactful meeting. Alex was focused and understood my position and gave me clear, objective feedback. Alex has both expertise and clear understanding of different mentorship positions.

</details>

<a name="mentee-hamidreza-javadizadeh"></a>
<details>
<summary><b>Hamidreza Javadizadeh</b> · Senior Product Manager at TAPSI</summary>

*Mentored through ADPList*

> Very positive, honest, and a great active listener. The whole package is exactly what you expect from a perfect mentor.

</details>

<a name="mentee-ajay-deepak"></a>
<details>
<summary><b>Ajay Deepak</b> · Product Manager at BlockFi</summary>

*Mentored through ADPList*

> Alex was able to give great insights for me on my queries which helped a lot and displayed his expertise as a PM.

</details>
