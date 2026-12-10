<div align="center">

# Harsh Kumar Singh (HKS)
### Systems, Backend & Applied AI Infrastructure Engineer

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-OPEN%20TO%20SDE%20%26%20AI%20INTERNSHIPS-00C853?style=for-the-badge&logo=checkmarx&logoColor=white" />
  <img src="https://img.shields.io/badge/NIT%20RAIPUR-B.Tech%20IT%20'28-0F2027?style=for-the-badge&logo=googlemaps&logoColor=00F7FF" />
  <img src="https://img.shields.io/badge/ThAT%20FELLOW%20'26-TOP%20100%20GLOBAL-6366F1?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/itsmeharshkumarsingh/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:harshkumarsinghofficial@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/itsmeharshkumarsingh"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://www.youtube.com/@itsmeharshkumarsingh"><img src="https://img.shields.io/badge/YouTube-Tech%20Vault-FF0000?style=for-the-badge&logo=youtube&logoColor=white" /></a>
</p>

<p align="center">
  <a href="https://codeforces.com/profile/itsmeharshkumarsingh"><img src="https://img.shields.io/badge/Codeforces-Specialist%20(1467)-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" /></a>
  <a href="https://leetcode.com/u/itsmeharshkumarsingh/"><img src="https://img.shields.io/badge/LeetCode-Knight%20(2093)-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
  <a href="https://www.codechef.com/users/itsmehks"><img src="https://img.shields.io/badge/CodeChef-3%20Star%20(1635)-5B4638?style=for-the-badge&logo=codechef&logoColor=white" /></a>
  <a href="https://atcoder.jp/users/itsmehks"><img src="https://img.shields.io/badge/AtCoder-6%20Kyu%20(800)-222222?style=for-the-badge" /></a>
</p>

</div>

---

## 30-Second Pitch

> I am a **Systems, Backend & Applied AI Engineer** with a strong foundation in **Competitive Programming** and **Distributed AI Infrastructure**. Rather than building high-level wrapper apps, I engineer low-latency backend systems and mathematical ML pipelines from first principles—combining **Go (Gin) concurrent microservices**, **ACID-compliant PostgreSQL transactional engines (PL/pgSQL & deterministic `FOR UPDATE` row-level locking)**, **FAISS vector similarity search**, and **NLP / Multi-Criteria Decision Optimization (TextRank, SBERT, SWARA–TOPSIS)** backed by rigorous $O(n \log n)$ algorithmic optimization in **C++** and **strict TypeScript**.

---

## TL;DR for Recruiters

| Dimension | Highlights |
| :--- | :--- |
| **Target Roles** | **Software Development Engineer (SDE)** · **Backend & Distributed Systems** · **Applied AI / ML Infrastructure** |
| **Core Architecture** | Sub-millisecond Go (Gin) proxies ($82\mu s$ overhead) · PostgreSQL (PL/pgSQL) & ordered `FOR UPDATE` row-level locking · FAISS vector search ($L_2 \le 0.05$) · NLP/MCDM pipelines (TextRank, SBERT, TOPSIS) · FastAPI, TypeScript & Docker |
| **Algorithmic Pedigree** | [**Codeforces Specialist (1467)**](https://codeforces.com/profile/itsmeharshkumarsingh) · [**LeetCode Knight (2093)**](https://leetcode.com/u/itsmeharshkumarsingh/) · [**CodeChef 3-Star (1635)**](https://www.codechef.com/users/itsmehks) · **ICPC Prelims Global Rank 955** |
| **Global Recognition** | **ThAT Fellow '26 (Top 100 Globally)** — AE Global Summit 2026 (London), collaborating with researchers from Google DeepMind, Microsoft, NVIDIA & Oxford |
| **Experience** | **Problem Setter Intern @ AskSenior** (Authoring CP problems, test cases & editorials) · [**Technical Creator**](https://www.youtube.com/@itsmeharshkumarsingh) (25+ C++ & OA optimization breakdowns) |
| **Education** | **B.Tech in Information Technology**, National Institute of Technology (NIT) Raipur (2024–2028 · **CGPA: 8.38/10.0**) |
| **Direct Contact** | [harshkumarsinghofficial@gmail.com](mailto:harshkumarsinghofficial@gmail.com) · [LinkedIn](https://www.linkedin.com/in/itsmeharshkumarsingh/) · +91-9631462130 |

---

## Flagship Systems & Architecture

```mermaid
flowchart LR
    Client([Merchant Traffic]) --> Proxy[Go / Gin Edge Proxy<br/>82µs Routing<br/>HS256 JWT]
    Proxy --> Engine[FastAPI Core Compute<br/>Async Worker Pool]
    Engine --> FAISS[(FAISS Vector Index<br/>L2 Distance ≤ 0.05)]
    Engine --> Gemini[Gemini 2.5 Flash<br/>Dispute Adjudicator]
    Engine --> DB[(PostgreSQL / PL/pgSQL<br/>ACID Compliant<br/>Ordered Row Locks)]
```

| System | Architecture & Engineering Constraints | Tech Stack |
| :--- | :--- | :--- |
| [**PayPal Merchant AI Gateway & Dispute Adjudicator**](https://github.com/itsmeharshkumarsingh/fintech-polyglot-platform) | • Decoupled ingress proxy routing from core compute for PayPal Sandbox v2 orders.<br/>• Achieved **$82\mu s$ routing overhead** via concurrent Go (Gin) goroutines & stateless **HS256 JWT** auth.<br/>• Engineered an async retrieval pipeline using **FAISS vector search** ($L_2 \le 0.05$) and **Gemini 2.5 Flash** to query historical fraud precedents. | `Go` `Gin` `Python` `FastAPI` `FAISS` `Gemini 2.5 Flash` `PostgreSQL` `Docker` |
| [**Review-to-Ranking Decision Engine**](https://github.com/itsmeharshkumarsingh/review-to-ranking-engine)<br/>*(Applied NLP & MCDM)* | • Decoupled a modular **FastAPI NLP/MCDM compute microservice** from an interactive **Streamlit analytics dashboard** to automate product prioritization across **10,000+ e-commerce reviews**.<br/>• Built unsupervised **LDA topic modeling**, **NetworkX TextRank co-occurrence graphs** ($d = 0.85$), and **200d Word2Vec / SBERT** semantic similarity modulated by **aspect-level sentiment polarity**.<br/>• Engineered **SWARA–TOPSIS** multi-criteria ranking validated via **Mean Deviation** ($\bar{D} = 0.3620$) and **Spearman rank correlation** ($\rho$) across 4-way ablations. | `Python` `FastAPI` `NetworkX` `Gensim` `SBERT` `SciPy` `NumPy` `Streamlit` `Docker` |
| [**HKS Bank & Co.**](https://github.com/itsmeharshkumarsingh/HKS-Bank-Co)<br/>*(Enterprise SPA Banking)* | • High-frequency financial portal ensuring strict **ACID compliance** during system failures via **PostgreSQL (PL/pgSQL) Stored Functions** and atomic transactions.<br/>• Prevented concurrent race conditions and circular deadlocks during multi-user transfers via deterministic **`ORDER BY id ASC FOR UPDATE` row-level locking** and dynamic REST data isolation. | `Node.js` `Express.js` `PostgreSQL` `PL/pgSQL` `JavaScript (ES6+)` `HTML5/CSS3` `Chart.js` |
| [**SegDP_Visualizer**](https://github.com/itsmeharshkumarsingh/SegDP_Visualizer)<br/>*(Algorithmic Engine)* | • Interactive visualizer engineered in **strict TypeScript** demonstrating how **Dynamic Programming**, **Coordinate Compression**, and an **Iterative Segment Tree** optimize an $O(n^2)$ recurrence down to **$O(n \log n)$**.<br/>• Features real-time, step-by-step **DOM-native SVG rendering** of binary-searched range queries, leaf point updates, and bottom-up parent merges for the Longest Flat Subsequence problem. | `TypeScript` `JavaScript (ES2020)` `HTML5` `TailwindCSS` `SVG` |

---

## Pinned Repositories

<p align="center">
  <a href="https://github.com/itsmeharshkumarsingh/fintech-polyglot-platform">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=itsmeharshkumarsingh&repo=fintech-polyglot-platform&theme=tokyonight&hide_border=true&border_radius=10&v=2" width="48%" />
  </a>
  <a href="https://github.com/itsmeharshkumarsingh/review-to-ranking-engine">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=itsmeharshkumarsingh&repo=review-to-ranking-engine&theme=tokyonight&hide_border=true&border_radius=10&v=2" width="48%" />
  </a>
</p>
<p align="center">
  <a href="https://github.com/itsmeharshkumarsingh/HKS-Bank-Co">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=itsmeharshkumarsingh&repo=HKS-Bank-Co&theme=tokyonight&hide_border=true&border_radius=10&v=3" width="48%" />
  </a>
  <a href="https://github.com/itsmeharshkumarsingh/SegDP_Visualizer">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=itsmeharshkumarsingh&repo=SegDP_Visualizer&theme=tokyonight&hide_border=true&border_radius=10&v=3" width="48%" />
  </a>
</p>

---

## Honors & Competitive Milestones

- **ThAT Fellow '26 (Top 100 Globally):** Selected by *Thinking About Thinking* for the **AE Global Summit 2026 (London)**, collaborating with researchers from **Google DeepMind, Microsoft, NVIDIA, and Oxford**.
- **National Semifinalist — Flipkart GRiD 8.0:** Advanced among **1,65,729+ registrations** nationwide in a multi-stage software engineering crucible.
- **Winner — CodeRush '25:** 1st Place at the national-level competitive programming contest during **Infotsav '25 at ABV-IIITM Gwalior**.
- **Global Rank 955 — ICPC 2025–26 Prelims:** Led team to secure AC solutions across complex algorithmic challenges.
- **100th Percentiler (Physics) — JEE Mains 2024:** Secured a perfect 100 percentile in Physics (**98.82 Percentile Overall**).

---

## Experience & Technical Leadership

- **Problem Setter Intern @ AskSenior** *(Sep 2026 – Mar 2027)*
  - Authored and curated original competitive programming problems, rigorous corner-case test suites, and algorithmic breakdowns using **Obsidian**.
- [**Technical Content Creator @ YouTube (`@itsmeharshkumarsingh`)**](https://www.youtube.com/@itsmeharshkumarsingh) *(Aug 2025 – Present)*
  - Produced **25+ deep-dive video breakdowns** analyzing C++ execution efficiency ($10^8\text{ ops/sec}$), bitwise optimizations, and advanced **DP, Graphs, and Segment Tree** paradigms for Tier-1 OA preparation.

---

## Tech Arsenal

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,c,go,python,java,ts,js,nodejs,express,fastapi,postgres,mysql,sklearn,docker,git,github,linux,tailwind,html,css,obsidian&perline=7" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go%20(Gin)-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript%20(Strict)-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/FAISS%20Vector%20Search-4267B2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Gemini%202.5%20Flash-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/NLP%20(LDA%20·%20TextRank%20·%20SBERT)-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/SWARA–TOPSIS%20(MCDM)-009688?style=for-the-badge&logo=scipy&logoColor=white" />
  <img src="https://img.shields.io/badge/NetworkX%20%26%20Gensim-4B8BBE?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SciPy%20%26%20NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/ACID%20%26%20Row--Level%20Locking-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/HS256%20JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
  <img src="https://img.shields.io/badge/Data%20Structures%20%26%20Algorithms-FFA116?style=for-the-badge" />
</p>

---

## 📊 GitHub Telemetry

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=itsmeharshkumarsingh&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" />
</p>
