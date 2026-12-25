<div align="center">
    <a href="https://x.com/karpathy" target="_blank">
        <img src="media/karpathy_english.png" alt="Andrej Karpathy: The hottest new programming language is English" width="55%" />
    </a>
</div>

<h2 align="center">Eric Townes</h2>
<p align="center"><em>Data analytics roots. Founder at EQ Catalyst. I write system specs in plain English, enforce them with deterministic Python tests, and ship practical tools for human emotional literacy.</em></p>

<p align="center">
    <a href="https://www.linkedin.com/in/eric-townes-137279286" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    &nbsp;
    <a href="https://eqcatalyst.substack.com" target="_blank"><img src="https://img.shields.io/badge/Substack-FF6719?style=for-the-badge&logo=substack&logoColor=white" alt="Substack"/></a>
    &nbsp;
    <a href="https://eqcatalyst.life" target="_blank"><img src="https://img.shields.io/badge/eqcatalyst.life-4D654D?style=for-the-badge" alt="EQ Catalyst"/></a>
</p>

---

## EQ Catalyst 🧠

Founder and **Six Seconds Certified Practitioner** building a publication and interactive toolkit for emotional literacy: book breakdowns mapped through Plutchik's wheel and the Six Seconds model, with free tools on the website.

* 🌐 &nbsp; <a href="https://eqcatalyst.life" target="_blank">eqcatalyst.life</a><br>
* 🧭 &nbsp; <a href="https://tools.eqcatalyst.life/emo-lit-guide/" target="_blank">3D Emotion Navigator</a> (live interactive tool)<br>
* ✉️ &nbsp; <a href="https://eqcatalyst.substack.com" target="_blank">eqcatalyst.substack.com</a><br>

## What I'm Building 🧪

I run a small multi-agent workbench that ships real content and real sites. It is private, so here is the shape of it:

* **Peer agents with scoped lanes:** a chief-of-staff agent plus specialists for the website, the Substack channel, the engineering and git lane, and a few others. Each owns its own folders and commits only its own files.
* **Rules and skills as the "source code":** `AGENTS.md`, rule files, and on-demand skills are plain English programs. Root context stays lean; detail loads only when needed, plus explicit authorization gates and strict IP/client air-gaps.
* **One upstream source of truth:** canonical Markdown specs govern voice, design tokens, pricing, and legal boundaries; web and publication surfaces compile from them without drift.
* **Pipelines that call Gemini:** Python scripts on the `google-genai` Interactions API with zero server-side retention, multimodal extraction and schema-enforced JSON evaluations scored in Python (fail-closed, never regex-scraped), shared thinking-token cost metering, and model/caching config driven from a single Markdown doc.
* **Two-stage pseudonymization pipeline:** raw client files stay in a separate Google Workspace account/drive (external sharing off), distinct from the personal account used for AI dev tooling; local zero-AI Python scripts destructively redact PDFs and strip CSVs (PyMuPDF `apply_redactions`, salted HMAC-SHA256 -> base36 `cid_<8char>` IDs, metadata wiping, residual re-scan gate, zero-PII stdout), pushing only sanitized files one way into a transient inbox before any model reads them.
* **Two-tier static + API web app on GCP/Firebase:** `tools.eqcatalyst.life/emo-lit-guide/` serves a `21 KB` zero-prose graph skeleton from Firebase Hosting (strict CSP, zero analytics cookies, 3-theme shell) backed by a stdlib Python Cloud Run API (`--max-instances=1`, in-RAM pre-serialized JSON, `private` `Cache-Control`, LRU-bounded right-most untrusted `X-Forwarded-For` sliding-window rate limiter, `USD 0/mo` free tier).

## How I Work 🧭

* **Human in the loop:** build a stage, double-check it, commit, then move to the next stage.
* **Local first:** every edit and commit stays local. Anything live (site deploy, git push) needs an explicit command.
* **Tests over vibes:** deterministic Python checks (unit tests, prompt-to-code schema contracts, governance specs, byte budgets, Node `vm` JS smoke tests, formatting rules) catch what an LLM would eyeball and miss.

## Tools 🛠️

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat&logo=firebase&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

* **Daily:** Python, Pydantic, SQLite FTS5, PyMuPDF, Gemini API, Cloud Run, Docker, MCP servers, agent rules and skills, HTML/CSS/JS, unit testing.
* **Roots:** R and the Tidyverse, Tableau, Alteryx.
* **Trained:** full-stack Python with JavaScript and MySQL.

## About Me 🧑🏽‍💻

* 📚 &nbsp; USF B.S. in Information Studies (Data Science & Analytics, R)
* 🧠 &nbsp; Certified by Six Seconds, The Emotional Intelligence Network
* 🪖 &nbsp; U.S. military veteran; Python & JavaScript software training (VET TEC)
* 🗺️ &nbsp; Bilingual in English and Dutch

<br>

* <details>
    <summary><b>🗄️ Archive: analytics projects</b></summary><br>

    📑 &nbsp; <b>Surly 😡 Data:</b> a little statistical counseling for bad-tempered data (machine learning). Mostly captures USF's <em>Predictive Analytics</em> course.

    * R and the tidy paradigm: predict credit worthiness for new applications at Small Bank USA.
        * <a href="https://www.youtube.com/watch?v=bW47QDyInDo" target="_blank">Business summary on YT</a> and the <a href="https://github.com/surlydata/Surly-Data/blob/main/Credit%20Worthiness/Credit%20Worthiness.pptx" target="_blank">PowerPoint on GitHub</a> (hint: 'view raw').
        * <a href="https://www.youtube.com/watch?v=-j7Wko_C374" target="_blank">Code review on YT</a> and the <a href="https://github.com/surlydata/Surly-Data/tree/main/Credit%20Worthiness" target="_blank">GitHub directory</a>.
    * <a href="https://www.alteryx.com/" target="_blank">Alteryx</a> no-code analytics: predict diabetes with the Pima Indians Diabetes Dataset.
        * <a href="https://www.youtube.com/watch?v=T2I1sy6X38s&t=4s" target="_blank">GUI-based ML workflow on YT</a> and the <a href="https://github.com/surlydata/Surly-Data/tree/main/Pima%20Indians%20Diabetes" target="_blank">GitHub directory</a>.
        * <a href="https://www.youtube.com/watch?v=HIquVB1o3DM" target="_blank">Confusion Matrix deep dive on YT</a> and the <a href="https://github.com/surlydata/Surly-Data/tree/main/Confusion%20Matrix" target="_blank">GitHub directory</a>.

    📑 &nbsp; An experimental R package that explores the CoinGecko crypto API (<a href="https://github.com/eltownes/CryptoR/blob/main/CryptoR_Vignette.pdf" target="_blank">pdf vignette</a>).<br>
    📑 &nbsp; A <a href="https://public.tableau.com/app/profile/eric.townes/viz/WorldReligions_15880970461920/Panorama" target="_blank">Tableau dashboard</a> exploring world religions (a warning pops up because it links to a YT video). The <a href="https://github.com/eltownes/USF-LIS4317/tree/master/Final%20Project" target="_blank">GitHub README</a>.<br>
    📑 &nbsp; Micro blog posts from USF analytics courses:

    * <a href="https://et-lis4761.blogspot.com" target="_blank">Data & Text Mining</a> and its <a href="https://github.com/eltownes/USF-LIS4761" target="_blank">GitHub README</a>.
    * <a href="https://et-lis4317.blogspot.com" target="_blank">Visual Analytics</a> and its <a href="https://github.com/eltownes/USF-LIS4317" target="_blank">GitHub README</a>.
    * <a href="https://et-lis4273.blogspot.com" target="_blank">Statistics and Analytics</a> and its <a href="https://github.com/eltownes/USF-LIS4273" target="_blank">GitHub README</a>.
    * <a href="https://et-lis4370.blogspot.com" target="_blank">R Programming</a> and its <a href="https://github.com/eltownes/USF-LIS4370" target="_blank">GitHub README</a>.

    🗒️ &nbsp; <a href="notes.md" target="_blank">Hodge podge of tech snippets</a>

</details>

<br>

<div align="center">
    <img src="media/debugging_is_twice_as_hard.png" alt="Brian Kernighan: debugging is twice as hard as writing the code in the first place" width="45%" />
</div>
