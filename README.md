<div align="center">
  <h1>Divayang Siddhapura</h1>
  <p><strong>Co-founder &amp; CEO, Runiverse · Software Engineer · IIIT Vadodara</strong></p>
  <p>Building consumer products, reliable software systems, and technology that connects with the real world.</p>
  <a href="https://divu.runiverse.fit/"><img src="https://img.shields.io/badge/Portfolio-20392D?style=for-the-badge&logo=vercel&logoColor=white" alt="Personal portfolio" /></a>
  <a href="https://www.linkedin.com/in/divayangsiddhapura/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:divayangofficial@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://x.com/_Imagine_X_"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://www.instagram.com/_div_18_/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</div>

## About me

I'm **Divayang Dineshbhai Siddhapura**, a Computer Science and Engineering undergraduate at the Indian Institute of Information Technology Vadodara (**IIIT Vadodara**, 2024–2028), and a co-founder of Runiverse.

My work spans backend systems, cross-platform mobile development, geospatial computation, and AI applications. I enjoy solving problems that demand both technical depth and practical product decisions, especially when software has to work with unpredictable inputs, devices, and real people.

I started with Python and an overly ambitious attempt to build JARVIS in school. College brought me into competitive programming, video editing, open source, and eventually building a running product with my friends. Along the way, I worked on a product video for a startup founder's Y Combinator application. Today, I get to work on engineering, product strategy, releases, customer feedback, and relationships with running communities.

## What I'm building

### [Runiverse](https://runiverse.fit/) — More than a running app

**Co-founder & CEO | Activity-tracking and territory engineering | 2025–present**

Runiverse combines GPS running and walking tracking with a territory-based game. Runners capture ground on a shared map, compete on leaderboards, join clubs and organised runs, and turn their activities into shareable progress. What began as a college course project grew into a cross-platform product with **5K+ users**. I build it alongside my co-founders, Meet Dhorajiya and Daksh Amalseda.

[![Google Play](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.imagine_x.Runiverse)
[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=for-the-badge&logo=appstore&logoColor=white)](https://apps.apple.com/us/app/runiverse-app/id6782767668)
[![Case Study](https://img.shields.io/badge/Engineering_Case_Study-20392D?style=for-the-badge)](https://divu.runiverse.fit/work/runiverse/)

**My engineering and product contributions**

- **Background GPS tracking and recovery.** Implemented Android foreground services, iOS background location modes, append-only route journaling, and restoration of interrupted activities by merging, ordering, and deduplicating saved and in-memory GPS points.
- **Reliable activity uploads.** Persisted pending uploads, introduced stable activity identities and user-scoped duplicate handling, and designed a MongoDB outbox to retry territory delivery independently of activity storage.
- **Live running leaderboards.** Implemented in-run rankings using Redis for fast ranking operations, MongoDB for persistence, and Zustand for client-side state.
- **Mobile releases and observability.** Led iOS porting work and managed cross-platform builds and store submissions with EAS Build, TestFlight, App Store Connect, and Google Play Console. Integrated Firebase Crashlytics and Analytics to understand issues encountered by runners.
- **Product and community.** Co-organised running events with institutes and clubs, represented the company in partnership and sponsorship conversations, and used runner feedback to guide product decisions. Runiverse Technologies served as the [official digital tracking partner for Ananta Run 2026 at IIT Gandhinagar](https://www.linkedin.com/posts/activity-7500565713649217536-tfof).

### [UNI-X](https://divu.runiverse.fit/work/uni-x/) — Geospatial territory engine

UNI-X is the backend system behind Runiverse's territory mechanics. I led work on ownership representation, capture algorithms, map geometry, and background processing.

- Modelled real-world territory using **H3 hierarchical hexagonal cells**, with mixed-resolution compaction to reduce redundant ownership rows.
- Implemented trail and enclosed-area capture logic, partial parent-cell expansion, and preservation of untouched territory when ownership changes.
- Developed a custom **edge-cancellation dissolve** to remove shared interior cell edges and assemble ownership boundaries for Mapbox rendering.
- Investigated hierarchical ownership inconsistencies, corrected resolution handling, and addressed oversized BullMQ job payloads while preserving compatibility with older jobs.

In an October 2026 local Node.js benchmark, the custom dissolve was **2.8–4.5× faster than `cellsToMultiPolygon`** on two synthetic inputs of roughly 20,000 H3 cells. An earlier July experiment recorded 137–268 ms at roughly 20,000 cells and 1.0–2.5 s at roughly 150,000 cells. These figures measure geometry generation on development hardware.

**Technologies** — Node.js, Express, PostgreSQL, Supabase, H3, Redis, BullMQ, Mapbox.

### [UNI-AI](https://divu.runiverse.fit/work/uni-ai/) — Activity artwork and rendering

UNI-AI is Runiverse's shared server-side rendering service, turning routes, distance, pace, duration, and club identities into visual activity cards.

I contributed card variants, adaptive text and route layouts, logo fitting, and service hardening. The rendering pipeline shares preparation across multiple variants, keeps route proportions intact, and handles individual rendering failures independently.

The October 2026 catalogue contained **24 base designs**, including **eight club collaboration designs**. The team also migrated rendering workloads to AWS Lambda to support on-demand generation.

**Technologies** — Python, FastAPI, SVG, CairoSVG, Pillow, Cloudinary, AWS Lambda.

### Runiverse Advanced Analysis+

A development effort focused on deterministic activity reports and weekly/monthly recaps. The analysis uses timed GPS data, structured comparisons, and predefined rules to explain the opening, middle, and finish of a run, with timezone-aware aggregation and explicit unavailable states for incomplete recordings.

October 2026 development QA recorded **244 backend tests across 19 suites**, 51 adapter contract checks, and offline Android/iOS JavaScript and Hermes export checks.

### [Runiverse Technologies](https://tech.runiverse.fit/) — Digital product studio

Alongside our running product, I'm building a studio focused on websites, mobile apps, software platforms, and AI services. The studio brings the product development experience gained from Runiverse into client-focused work, from understanding a problem and defining scope to designing, building, and launching the solution.

[Explore the studio](https://tech.runiverse.fit/) · [Case study](https://divu.runiverse.fit/work/runiverse-tech/)

## Other projects

| Project | What I explored |
| --- | --- |
| **[Div-AI](https://divu.runiverse.fit/work/div-ai/)** | A personal Telegram AI assistant with local Ollama inference, ChromaDB document and conversation retrieval, persistent per-chat memory, and network integrations for Tavily search and Google Calendar/Tasks. Built with Python and LangChain text splitting, with progressive Telegram message updates. |
| **[Starbucks UI concept](https://divu.runiverse.fit/work/starbucks/)** | An unofficial React Native and Expo interaction study featuring an animated membership-card form, tactile wallet interactions, keyboard/focus coordination, and Mapbox store discovery. [Source](https://github.com/Divayang-2006/Starbucks) |
| **[Im_agine](https://divu.runiverse.fit/)** | My personal portfolio, built with Astro, JavaScript, CSS, and GSAP. Includes interactive project exhibits, prerendered pages, keyboard/touch and reduced-motion behavior, structured SEO metadata, and an AI-assisted portfolio exploration experience. |
| **GuardFace / AI-SLERP** | A face-verification research prototype exploring presentation-attack detection, IR-50 face embeddings, SLERP transformations, and feature dropout using PyTorch and OpenCV. |
| **Satellite imagery change detection** | Deep-learning exploration of identifying real-world changes in satellite imagery, developed at Tic Tech Toe '26. |

<details>
<summary><strong>More experiments and learning projects</strong></summary>

- **[Python and classical machine learning notebooks](https://github.com/Divayang-2006/Python-Jupyter-Notebooks)** — NumPy, Pandas, Matplotlib, regression, classification, and model evaluation.
- **Image classification** — dense and convolutional neural network experiments with MNIST, CIFAR-10, and flower images.
- **GuardFace evaluation** — the prototype's saved synthetic evaluation contained 90 examples (30 genuine, 30 print attacks, and 30 screen replays) and reported 0% APCER, BPCER, and ACER at threshold 0.60 on that synthetic set.
- **Vehicle counting** — classical computer vision with OpenCV background subtraction, morphology, centroid tracking, and line-based counting.
- **ImagineX-HACKIIITV** — agriculture-themed React/TypeScript interface prototype for product browsing, farmer dashboards, and soil-analysis workflows.
- **Dhokla and TH-Tiffin** — food-themed web interface prototypes. Dhokla uses React, TypeScript, and Vite, while TH-Tiffin explores Next.js, Chakra UI, and Framer Motion.
- **[Three.js experiments](https://github.com/Divayang-2006/ThreeJS) and maze studies** — 3D model loading, rendering, JavaScript, and interactive frontend experiments.

</details>

## Open source and competitive programming

I value the direct feedback that comes from contributing to codebases maintained by people with more experience than me. I have contributed to Graycore, Pinely International, and NativeScript, and earned **Hacktoberfest 2024 Super Contributor** recognition.

Selected merged contributions to [Daffodil](https://github.com/graycoreio/daffodil) in 2025.

- [#4109](https://github.com/graycoreio/daffodil/pull/4109) — replaced deprecated raised-card usage with the elevated card property.
- [#4117](https://github.com/graycoreio/daffodil/pull/4117) — refactored external-router error handling across memory, testing, and Magento drivers.

I also practise data structures, algorithms, and problem-solving through competitive programming. By November 2026, I had solved 100+ problems on LeetCode and reached a maximum Codeforces rating of 1143.

[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/Imagine_X/)
[![Codeforces](https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white)](https://codeforces.com/profile/Divayang2006)

## Achievements and milestones

- **Ideathon finalist**, Cerebro 2024–25, IIIT Vadodara — selected from a pool of 26,000+ applicants.
- **Runner-up**, Startup Pitching Competition at Karnavati University — presented Runiverse to a judging panel.
- **Runner-up**, Startup Pitching Competition at the Entrepreneurship Development Institute of India (EDII).
- **Pitch stage**, VibeCon 2025 — presented Runiverse's architecture and product vision to judges.

## Technical toolkit

| Area | Technologies and concepts |
| --- | --- |
| **Languages** | C++, Python, JavaScript, TypeScript, SQL |
| **Computer science** | Data structures and algorithms, object-oriented programming, DBMS, operating systems, computer networks |
| **Mobile and frontend** | React, React Native, Expo, Zustand, Reanimated, Astro, HTML, CSS, Tailwind CSS, Three.js, GSAP |
| **Backend and APIs** | Node.js, Express, FastAPI, REST APIs, HTTP, asynchronous processing, idempotency, outbox patterns |
| **Databases and queues** | PostgreSQL, Supabase, MongoDB, Redis, BullMQ |
| **Geospatial** | Mapbox, H3, GPS tracking, hierarchical indexing, geometry processing, map rendering |
| **AI and computer vision** | Ollama, ChromaDB, retrieval-augmented generation, LangChain, LangGraph (exploration), PyTorch, OpenCV, NumPy, Pandas |
| **Cloud, testing and delivery** | AWS Lambda, Cloudinary, Firebase Crashlytics and Analytics, Jest, Postman, Git, GitHub, EAS Build, Vercel |

## GitHub activity

<div align="center">
  <a href="https://github.com/Divayang-2006"><img src="https://awesome-github-stats.azurewebsites.net/user-stats/Divayang-2006" alt="Divayang Siddhapura's GitHub contribution statistics" /></a>
</div>

## Let's connect

I'm interested in software engineering, distributed and geospatial systems, mobile product development, applied AI, and the work that goes into building a consumer brand.

If you're working on a difficult engineering problem, building a product, or interested in collaborating with Runiverse, feel free to reach out.

**[Explore my portfolio](https://divu.runiverse.fit/) · [Runiverse](https://runiverse.fit/) · [LinkedIn](https://www.linkedin.com/in/divayangsiddhapura/) · [Email](mailto:divayangofficial@gmail.com)**

<div align="center">
  <em>Build something people can use. Learn from what breaks. Keep shipping.</em>
</div>
